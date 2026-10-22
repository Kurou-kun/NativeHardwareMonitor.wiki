# Configuring Measures

Every reading is one Rainmeter measure with `Measure=Plugin` and
`Plugin=NativeHardwareMonitor`. What it reads is set by `Category` + `Metric`;
which device by `Device`. All option names and values are **case-insensitive**
and **whitespace-trimmed**.

```ini
[MeasureGpuTemp]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=GPU
Metric=Temperature
Device=0
```

A measure can also serve as a **hub** for [section variables](Section-Variables), reading
any metric in any category without a measure of its own per value. Leave `Category=` out
entirely for that:

```ini
[NHM]
Measure=Plugin
Plugin=NativeHardwareMonitor
```

## Options

### `Category` — *required*

Which subsystem. One of `GPU`, `CPU`, `Memory`, `Network`, `Storage`, `Ping`,
`Battery`, `System`, `Motherboard`, `Display`. Short
[aliases](Metrics-Reference#short-names-aliases) (e.g. `net`, `mb`, `monitor`) also work.
An unknown category makes the measure inert (it reads `-2`) and logs a note.

Omitted entirely, the measure becomes a [section-variable hub](Section-Variables#the-hub-measure):
it reads `0`, logs nothing, and answers `[MeasureName:GPU(temp)]` style calls. A
*misspelled* `Category=` is still an error — it warns and reads `-2`.

### `Metric` — *required*

Which reading, within the category. Values are category-dependent — see the full
list in **[Metrics Reference](Metrics-Reference)**, which also lists the short
[aliases](Metrics-Reference#short-names-aliases) each metric accepts. An unknown metric
for a valid category behaves like an unknown category (inert).

### `Device` — default `0`

Which instance. Meaning depends on the category:

| Category | `Device` means |
|---|---|
| GPU | GPU index in enumeration order (`0` = first detected) |
| CPU | `0` = whole-CPU aggregate; `1..N` = individual logical core. Topology/identity metrics live on `0` |
| Memory | `0` = RAM, `1` = Virtual (commit), `2` = Swap (pagefile) |
| Network | Interface index (loopback/tunnel excluded) |
| Storage | Drive-lettered volume, sorted by drive letter |
| Ping | **not used** — use `Host=` instead |
| Battery | **not used** — always a single battery (`0`) |
| System | **not used** — single machine-wide device (`0`) |
| Motherboard | **not used** — single device (`0`), all-string identity |
| Display | Monitor index (`0` = primary/first active monitor) |

### `Host` — Ping only

Hostname or IP to ping (e.g. `1.1.1.1`, `google.com`). Replaces `Device=` for the
Ping category. Each distinct host gets its own background poller.

### `PingInterval` — Ping only, default `1000`

Milliseconds between ICMP echoes for this host.

### `UpdateOverride` — default `0` (follow Rainmeter)

Milliseconds. When set, this category is polled on a background thread at this rate,
independent of the skin's `Update=`. Omit it to gather in step with Rainmeter's tick.
Useful for a fast network/storage readout under a slow skin, or to throttle an
expensive category.

> **Do not use `UpdateRate`** — that's a reserved Rainmeter keyword. The option is
> named `UpdateOverride` precisely to avoid the collision.

#### `UpdateOverride` vs `UpdateDivider` — sampling vs display

These are two different knobs and they do **not** conflict:

- **`UpdateOverride`** (plugin) sets how often the hardware is *sampled*.
- **`UpdateDivider`** (built-in Rainmeter) sets how often the measure is *read/displayed*
  — it just changes how often the cached value is shown, never how often it's sampled.

Set both freely: the hardware is sampled every `UpdateOverride` ms, and the meter shows
the latest cached value every `Update × UpdateDivider`. Rate metrics (network/storage
speed, ping) divide by real elapsed time, so they stay correct at any combination.

The common mistake is reaching for the wrong one. A big `UpdateDivider` on a
`Download` speed measure with **no** `UpdateOverride` samples only when the meter is
read, so "speed" becomes an average over the whole divider window. Add
`UpdateOverride=1000` and the background thread samples every 1 s while the meter still
refreshes slowly — a true 1-second speed shown at your chosen display rate.

> **`UpdateOverride` is per-category, not per-measure.** All measures of one category
> (e.g. every `Category=GPU` measure) share one background poller running at the
> *smallest* `UpdateOverride` set among them. Setting it on one measure sets the
> sampling floor for the whole category. To make a single measure update *slower* on
> screen, use `UpdateDivider` on that measure — it's free and doesn't touch sampling.

### `TemperatureUnit` — default `C` *(2.3.2+)*

`C`, `F` or `K` (either case): Celsius, Fahrenheit or Kelvin for the temperature metrics —
GPU `Temperature`, `HotspotTemperature`, `MemoryTemperature`, `IntakeTemperature` and
Storage `Temperature`. Every other metric ignores it.

```ini
[MeasureGpuTemp]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=GPU
Metric=temp
TemperatureUnit=F
```

- `-1` (unsupported) and `-2` (error) are **never converted** — a missing sensor stays `-1`
  in every unit, instead of turning into a believable 30.2 °F the way a hand-written
  `C*1.8+32` Calc would.
- On a **hub measure** (no `Category=`) it also applies to the section variables it serves:
  a hub with `TemperatureUnit=F` makes `[NHM:GPU(temp)]` Fahrenheit.
- **Any other value disables the measure:** it reads `-2`, its section variables read `-2`,
  and the Rainmeter log says `TemperatureUnit=… is not C, F or K - measure disabled`
  regardless of `Debug`. `Fahrenheit` spelled out is rejected on purpose, not guessed at.
- A `Bar` on a temperature needs its `MaxValue` set for the new unit (0–100 °C is 32–212 °F).
- `Debug=2` dumps always show Celsius — what the hardware reported.

### `Debug` — default `0`

Diagnostic logging to the Rainmeter log (About → Log), plus an optional metric dump.

| Value | Behaviour |
|---|---|
| `0` | Silent (plus always-on init/error events) |
| `1` | Log this measure's registration/reload |
| `2` | All registration/reload events **+ dump every metric for this measure's category+device to a file** |

At `Debug=2` the plugin writes `%TEMP%\NativeHardwareMonitor\<Category>_dev<N>.txt`
(overwritten each update, throttled to ~2 s) listing every metric for that
category and device — numeric values (with `unsupported` / `error` annotations)
and strings. This is the file to send back when helping verify hardware the
author can't test locally (see [Intel GPU — help verify](Quirks-and-Troubleshooting#intel-igcl-gpu--help-verify)).

The header carries the provider chain as it initialised, and **since 2.2.9 every value names
the API that produced it**:

```
--- providers ---
  NvmlProvider: initialized (1 device(s))
  GpuResolver: NVML initialized (1 device(s)), NVAPI available as metric backup
  ...

Usage               = 34  [NVML]
CoreClock           = 5.1e+08  [NVAPI]
EffectiveClock      = 4.95e+08  [NVML]
HotspotTemperature  = -1  (unsupported)
VramUsed            = 6.29146e+06  [ADLX]
Name                = "NVIDIA GeForce RTX 4060"
```

Those names are the useful part of a bug report: a GPU metric can come from any of NVML, NVAPI,
ADLX, ADL2, IGCL or `Windows` (the performance counters), and a number that looks wrong usually
means one specific API is answering oddly rather than that the plugin converted it badly. An
unsupported metric has no source, because nothing produced it.

The plugin tracks the **max** `Debug` across all measures, so one measure at `2`
raises verbosity globally.

## Reading the value in a meter

Rainmeter measures expose a numeric side and a string side; the plugin fills whichever
the metric is.

- **Numeric** metrics (`Usage`, `Temperature`, clocks, bytes…) → `%1` shows the number.
  Bind these to any meter (String, Bar, Line, Histogram, Roundline…).
- **String** metrics (`Name`, `Vendor`, `VolumeLabel`, `ThrottleReasons`, `MemoryType`…)
  → `%1` shows the text, but **only in a `Meter=String`**. Bound to a numeric-only meter
  (Bar/Line/Histogram) a string metric reads `-1`.

```ini
; numeric — clocks come out in Hz, so autoscale
[MeasureCoreClock]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=GPU
Metric=CoreClock
[MeterClock]
Meter=String
MeasureName=MeasureCoreClock
AutoScale=2k
; without this AutoScale shows one decimal: 1750 and 1800 MHz both read 1.8 GHz
NumOfDecimals=3
Text=Core: %1Hz

; string — must be a String meter
[MeasureGpuName]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=GPU
Metric=Name
[MeterName]
Meter=String
MeasureName=MeasureGpuName
Text=%1
```

## Units at a glance

- Clocks: **Hz** (converted from MHz — `AutoScale=2k` needs `NumOfDecimals=3` to be exact, and
  shows `-1` as `-0.0 kHz`; see [Quirks](Quirks-and-Troubleshooting#clocks-look-tiny--theyre-in-hz)).
- Sizes / throughput: **bytes** (or bytes/sec).
- Percentages: `0–100`.
- Temperatures: **°C**, or °F / K with [`TemperatureUnit`](#temperatureunit--default-c-232).
- Network link speed: **bits/sec**.

Full per-metric detail: **[Metrics Reference](Metrics-Reference)**.
For what `-1` / `-2` mean and common surprises: **[Quirks & Troubleshooting](Quirks-and-Troubleshooting)**.
