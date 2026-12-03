---
title: "[Technical Summary] python-stk secondary development (stklib)"
date: 2026-01-15
categories:
  - Technical Summary
tags:
  - stk
  - comtypes
  - python
  - automation
toc: true
toc_sticky: true
---

This document summarizes how my lightweight helper library `stklib.py` wraps AGI STK's COM API for secondary development, including design choices, usage workflow, and an API reference.

---

## Technology Stack

- **Python**: 3.8 (COM interop stability)
- **STK**: STK11 Application via COM (must be installed and registered)
- **Libraries**: `comtypes`, `numpy`, `matplotlib`, `scipy`, `python-docx` (doc export), `datetime`
- **OS**: Windows (COM requirement)

---

## Architecture and Workflow

### Connection Strategy

- Try attaching to an existing STK11 Application via `GetActiveObject`.
- If unavailable, create a new instance with optional visibility and scenario name.
- Cache the `root` and `scenario` handles on the singleton `STK` instance for reuse across helpers.
- `attach_only=True` forces an error when no live STK instance is present; useful for scripts that must not spawn a new UI session.


### Time Handling

- `toStkTime(dt)` converts `datetime` or `"YYYYMMDD HH:MM:SS"` string to STK UTCG (`"%d %b %Y %H:%M:%S.%f"` trimmed to milliseconds) with `en_US` locale.
- `fromStkTime(stk_str)` parses UTCG strings back to `datetime`.
- `resetTime(start, end)` dispatches `SetAnalysisTimePeriod` for the scenario or specific objects.


### Reporting and Analysis

- `report(obj_path, style, interval, *args, **kwargs)` issues `Report_RM` and returns parsed dictionaries.
- `access(sat1, sat2, start, end)` runs an Access report between two satellites over a custom interval.
- `Interval` objects model windows; helpers compute intersections, plot broken-bar timelines, and search closest pairs under a threshold.

## The COM Interface

COM (Component Object Model) is Microsoft's standard for cross-language, cross-process component interaction: a COM-enabled application exposes a set of callable interfaces, so an external program can drive its behaviour.

The usual Python route into COM is `win32com.client` from `pywin32`, which covers almost all Python COM automation on Windows. This library uses `comtypes` instead, which provides comparable access with lighter generated wrappers.

Scope: automating COM-enabled Windows desktop applications — generating Word documents in bulk, driving spreadsheets, controlling AutoCAD, and so on. Windows only, since COM is a Microsoft-specific standard.


## Data Sources

Plenty of TLE data is available from:
https://celestrak.org/NORAD/elements/

---

## API Reference


### Time & TLE utilities

- `toStkTime(time: datetime | str) -> str` — convert a `datetime` or a `"YYYYMMDD HH:MM:SS"` string to STK UTCG (millisecond precision)。
- `fromStkTime(time_str: str) -> datetime` — parse a STK UTCG string back into a `datetime`。
- `parse_tle_file(path: str) -> list[(name, l1, l2)]` — handles multi-satellite files; a missing name is generated as `tle-<catalog>`。
- `angle(a, b) -> float`、`format_time_english(time)`、`my_time(fn)` — small math / time / timing helpers。

### STK Singleton (Connection, Time, Reports, Visibility)

- `STK(name=-1, start=-1, end=-1, visible=True, tmp='.//STK//', attach_only=False)` — attaches via `GetActiveObject` first, and raises when no instance is running if `attach_only=True`; on first use it may create a scenario, then caches `root/scenario`。
- `resetTime(start, end, object='*')` / `getTime(object='*')` — set / query the analysis window (`SetAnalysisTimePeriod` / `GetTimePeriod`)。
- `importTle(path, start, end)` — wraps `ImportTLEFile` with a 30 s step and advances the epoch to `[start, end]` automatically。
- `creatSatFromTle(name, l1, l2)` — calls `addObject` first, then `SetState ... TLE ... TimePeriod <scenario window>`。
- `addSat(name, a, e, inc, PA, RAAN, theta, time, num)` — feeds classical orbital elements straight into an SGP4 propagator (altitude sanity check on `a*(1-e)`)。
- `report(obj_path, style, *args, **kwargs) -> list[dict]` — generic `Report_RM` parsing; `access(sat1, sat2, start, end)` is the common wrapper。
- `generatTle(name, num, path='', time='"UseAnalysisStartTime"')` — runs `GenerateTLE` and returns the report; can also write it to a file。
- `allName(substr)` / `unload(name)` / `findExist(name, type)` / `is_show(name, show=True)` — enumerate, unload, existence check, and show/hide control (`Graphics */Satellite/<name> Show On|Off`)。

### `Satellitle` (TLE → elements → STK object)

- `from_tle(name, l1, l2)` — stores the two TLE lines and derives `time` / `formatTime`。
- `.elements` — parses the TLE into `a/alt/e/inc/RAAN/PA/theta` (eccentric anomaly inverted with SciPy)。
- `.to_stk(stk)` — writes the satellite into the scenario by reusing `stk.creatSatFromTle(...)`。
- `.tle` / `.time` / `.formatTime` / `.num` — direct access to the underlying fields。

### `Repository` (batch search across files; still under development)

- `Repository(path, tmp='.//Rep//')` — walks the directory recursively and prepares the export directory。
- `search(dirPath='', **cond)` — filters by `time`, a `name` regex, or element ranges; matches can be exported per satellite。
- `all()` — iterates over all TLE files; `toSameTime(formatTime=-1, save=False)` aligns the scenario to the newest epoch and can re-import and regenerate normalized TLEs in bulk。

### Time Windows and Visualization

- `Interval(start, end)` / `intersection(other)` / `fromAccessReport(accesslist)` — convert Access reports into time windows, with intersection support。
- `plot(intvList, title="时间窗口", color='blue', figsize=(14, 2))` — draw a broken-bar timeline。
- `searchInterSet(a, b)` / `search_closest_intervals(a, b, threshold)` — intersection, and pairing by a start-time difference threshold。

---

## Usage Example

> All time arguments must be STK UTCG strings (e.g., `01 Jan 2024 00:00:00.000`). Use `toStkTime(datetime_obj)` to format Python `datetime` values before calling helpers.

### Connect to an existing scenario

```python
from stklib import STK

stk = STK()  # attaches to the open STK11 instance
start, end = stk.getTime()
print("Scenario interval:", start, end)
```

### Create a new scenario with custom interval

```python
import datetime
from stklib import STK

start = datetime.datetime(2024, 1, 1, 0, 0, 0)
end = start + datetime.timedelta(days=7)

stk = STK(name="Scenario1", visible=True, start=toStkTime(start), end=toStkTime(end))
```

### Import a TLE and propagate

```python
from stklib import STK, toStkTime
import datetime as dt

stk = STK()
start = dt.datetime(2024, 1, 1, 0, 0, 0)
end = start + dt.timedelta(days=7)
stk.importTle(path="./tle.txt", start=toStkTime(start), end=toStkTime(end))
```

### Access between two satellites

```python
from stklib import STK, toStkTime
import datetime as dt

stk = STK()
start = dt.datetime(2024, 1, 1, 0, 0, 0)
end = start + dt.timedelta(days=1)
access = stk.access("Satellite1", "Satellite2", toStkTime(start), toStkTime(end))
for row in access:
	print(row["Start Time (UTCG)"], row["Duration (sec)"])
```

### Interval intersection and visualization

```python
from stklib import Interval, plot, searchInterSet
import datetime as dt

a = [Interval(dt.datetime(2024, 1, 1, 0, 0), dt.datetime(2024, 1, 1, 1, 0))]
b = [Interval(dt.datetime(2024, 1, 1, 0, 30), dt.datetime(2024, 1, 1, 2, 0))]

overlaps = searchInterSet(a, b)
plot(overlaps, title="Access intersection")
```
