# Metrics Reference

All `Category` and `Metric` values are **case-insensitive and whitespace-trimmed** (`Category=GPU`, `gpu`, ` GpU ` are identical).

Units: clocks are reported in **Hz** (converted from MHz — in a meter use `AutoScale=2k` *with* `NumOfDecimals=3`, or a Calc; see [Quirks](Quirks-and-Troubleshooting#clocks-look-tiny--theyre-in-hz)). Temperatures are **°C** unless the measure sets [`TemperatureUnit`](Configuring-Measures#temperatureunit--default-c-232). Sizes are in **bytes**. Percentages are `0–100`.

**`Count`** works in *every* category: it returns how many devices that category has, so a
skin can clamp a `Device=` index against the real number instead of a hardcoded maximum.
It is also the natural companion to [section variables](Section-Variables) —
`[NHM:GPU(count)]`.

**`ProviderStatus`** (alias `provider`, since 2.2.7) works in every category too, and answers
what `-1` on an ordinary metric cannot — whether this category has a working provider at all:

| Value | Meaning |
|:---:|---|
| `1` | provider initialised and gathering |
| `0` | not up yet — nothing has triggered initialisation, or the first gather is still in flight |
| `-1` | no provider on this machine: the vendor SDK is absent, or initialisation failed |

`-1` on a metric means any of four things — the sensor is absent, the SDK is missing, the call
failed, or the first gather has not landed. With this, a skin can tell "this card has no
hotspot sensor" from "there is no Intel driver on this machine" and show a message instead of
a number that looks like a bug. It is read without the module lock, so it cannot itself come
back as a stale `-1`.

It is **not** called `Status`: Battery and Ping already use that name for a string metric of
their own, which is unchanged.

Jump to: [GPU](#gpu) · [CPU](#cpu) · [Memory](#memory) · [Network](#network) · [Storage](#storage) · [Ping](#ping) · [Battery](#battery) · [System](#system) · [Motherboard](#motherboard) · [Display](#display) · [Short names](#short-names-aliases)

Metrics that are deliberately absent — CPU die temperature, motherboard fan speeds, AMD
`EffectiveClock` — are listed with their reasons in
[Metrics That Will Not Ship](Metrics-That-Will-Not-Ship).

Every measure value is also readable from **Lua** script measures (`SKIN:GetMeasure(...):GetValue()` / `:GetStringValue()`); the `-1`/`-2` sentinels pass through as plain numbers. See [How It Works](How-It-Works#reading-from-lua). Any metric listed here can equally be read without a measure of its own — see [Section Variables](Section-Variables).

### Showing `-1` as something friendlier

`-1` is left as a plain number on purpose, so a skin can decide what to do with it. The
one-line way to hide it is `Substitute` on the meter:

```ini
[Meter_HotspotTemp]
Meter=String
MeasureName=Measure_Hotspot
Text=%1
Postfix=" C"
Substitute="-1":"n/a"
```

**`AutoScale` breaks this**, which is worth knowing before you reach for it. AutoScale rewrites
the number before `Substitute` ever sees it, so `-1` arrives as `-0.0` and the rule never
matches. `NumOfDecimals` does not rescue it either — it only makes the mangled value longer
(`-0.00`). For clocks, convert to MHz yourself and keep the sentinel intact:

```ini
[Measure_Core_Clock_MHz]
Measure=Calc
Formula=(Measure_Core_Clock < 0 ? -1 : Round(Measure_Core_Clock / 1000000))
```

Without the `< 0` branch the sentinel divides away to `0` and the skin shows `0 MHz` — a
plausible-looking reading where there is in fact no sensor.

---

## GPU

`Device=0,1,2…` = which GPU (0 = first detected, enumeration order). NVIDIA (NVML primary, NVAPI backup), AMD (ADLX primary, ADL2 legacy backup), and Intel (IGCL — single driverless API via `ControlLib.dll`, no backup) are supported simultaneously — whichever vendor(s) are present get enumerated. A metric a provider can't supply is filled from the vendor's backup provider (NVIDIA/AMD only — with one deliberate exception: NVAPI *overrides* NVML for `CoreClock` and `MemoryClock`, see below), then from **Windows' own GPU counters** (`Usage`, `VramUsed`, `VramTotal` — the Win column below, since 2.1.6), then from a Windows DXGI/registry last resort for `Name`/`DriverVersion`. A blank cell below is a genuine hardware/SDK ceiling, not a bug.

### Numeric metrics

| Metric | Description | NVML | NVAPI | ADLX | ADL2 | IGCL | Win |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `Usage` | GPU utilization % | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `CoreClock` | Core clock, Hz | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `EffectiveClock` | Effective (averaged) core clock, Hz — see below | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `MemoryClock` | Memory clock, Hz | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `MaxCoreClock` | Max core clock, Hz | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `Temperature` | Core temp, °C | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `HotspotTemperature` | Hotspot temp, °C | ❌ | ❌ | ✅ | ✅¹ | ❌ | ❌ |
| `MemoryTemperature` | VRAM temp, °C | ✅ | ✅ | ✅ | ✅¹ | ✅ | ❌ |
| `IntakeTemperature` | Intake air temp, °C | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `VramUsed` / `VramTotal` | VRAM, bytes | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `VramShared` | System memory in use by this adapter, bytes | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `FanSpeed` | Fan speed, % | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ |
| `FanSpeedRPM` | Fan speed, RPM | ✅ | ✅ | ❌ | ✅¹ | ✅ | ❌ |
| `Power` | Power draw, W | ✅ | ❌ | ✅ | ✅¹ | ✅ | ❌ |
| `PowerLimit` | Power limit, W | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `TotalBoardPower` | Total board power, W | ❌ | ❌ | ✅ | ✅¹ | ✅ | ❌ |
| `Voltage` | Core voltage, mV | ❌ | ❌ | ✅ | ✅¹ | ✅ | ❌ |
| `PcieLinkGen` | Current PCIe generation (1–5) | ✅ | ❌ | ✅² | ✅¹ | ✅³ | ❌ |
| `PcieLinkWidth` | Current PCIe lane count (e.g. 8, 16) | ✅ | ❌ | ✅² | ✅¹ | ✅³ | ❌ |
| `EncoderUsage` | NVENC video-encoder load, % | ✅ | ❌ | ❌ | ❌ | ✅⁴ | ❌ |
| `DecoderUsage` | NVDEC video-decoder load, % | ✅ | ❌ | ❌ | ❌ | ✅⁴ | ❌ |
| `PerfState` | Performance state, `0`–`15` (`0` = max) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

¹ **Since 2.1.6, via PMLog** (`ADL2_New_QueryPMLogData_Get`) — the telemetry block GPU-Z and
HWiNFO read. Every sensor carries its own support flag, so what you get depends on the chip,
not on the plugin: a discrete card reports `TEMPERATURE_EDGE`, an APU often reports neither
edge nor hotspot but does report GFX and SOC temperatures. `Temperature` takes the first of
EDGE → GFX → SOC → HOTSPOT that answers. Drivers older than PMLog export no such call at all,
and then ADL2 is back to usage, both clocks and fan. Measured on a Raphael iGPU: 14 live
metrics where 2.1.5 produced 4. Measured coverage for two chips, and how to probe your own, is in
[AMD without ADLX](AMD-without-ADLX).

² ADLX PCIe gen/width are implemented but **not yet runtime-tested on AMD hardware** — verify
on an AMD GPU. The ADL2 PMLog equivalents (`BUS_SPEED` / `BUS_LANES`) *are* tested, and read
PCIe 3.0 x16 on the dev machine's iGPU.
³ **The entire IGCL column is implemented but not yet runtime-tested on Intel hardware** — the dev machine has no Intel GPU. Verify on Arc/Xe. Sensors the hardware doesn't populate self-report as unsupported.
⁴ IGCL exposes media engines **combined** (no encode/decode split), so `EncoderUsage` and `DecoderUsage` return the **same** media-engine utilization %.

#### What an AMD APU actually answers through ADLX (measured 2026-10-17)

The matrix above is per-**API**: a ✅ means the provider implements the metric, not that your
silicon has the sensor. On an **integrated** Radeon the two diverge sharply. Measured on a
Raphael iGPU with Adrenalin 25.10, querying ADLX's own
`IADLXGPUMetricsSupport::IsSupportedGPU*` alongside the metric calls:

| metric | ADLX says supported | call returns |
|---|:---:|---|
| `Usage`, `CoreClock`, `MemoryClock`, `Temperature`, `VramUsed`, `Voltage` | ✅ | value |
| `HotspotTemperature` | ❌ | `ADLX_NOT_SUPPORTED` |
| `MemoryTemperature` | *(no support query exists)* | `ADLX_NOT_SUPPORTED` |
| `IntakeTemperature` | ❌ | `ADLX_NOT_SUPPORTED` |
| `FanSpeed` | ❌ | `ADLX_NOT_SUPPORTED` |
| `TotalBoardPower` | ❌ | `ADLX_NOT_SUPPORTED` |

Every support query itself returned `ADLX_OK`, so these are the driver's own answers, not
failures to ask. **A `-1` for any of those on an APU is correct and final** — there is no
hotspot diode, no fan of the GPU's own, and no board-level power rail to read. Do not open a
bug for them; `TotalBoardPower` may still appear from ADL2's PMLog, which exposes a different
sensor set.

#### `VramShared` — the pool no vendor SDK can see (since 2.3.0)

`VramUsed` is the adapter's **own** memory: a discrete card's VRAM, or on an integrated GPU
the fixed carve-out the BIOS reserved for it — typically 512 MB regardless of what the GPU
actually does. Work past that lands in system RAM, and no vendor SDK reports it: NVML, ADLX
and IGCL each answer for the card's memory only.

`VramShared` is that system-memory pool, read from the same `GPU Adapter Memory` counter
Task Manager's GPU tab uses, so it is available on **any** adapter including one whose
vendor SDK is missing. On an AMD iGPU it is usually several times larger than `VramUsed`.

**It is not what MSI Afterburner's "memory usage" shows.** Measured on a two-GPU machine
(2026-10-17), Afterburner reports the same figure this plugin publishes as `VramUsed`, to the
decimal — 3,793.41 MB against NVML's 3,793.4 MB on an RTX 4060, and 13.20 MB against ADLX's
13.0 MB on a Raphael iGPU — not the sum of both pools (which would have been 4,099 MB and
47.1 MB). So if `VramUsed` disagrees with Afterburner on your card, the shared pool is not the
explanation; compare the provider tag in a `Debug=2` dump instead.

On a device with no dedicated memory at all, `VramUsed` and `VramShared` are deliberately
the same number: there is one pool, and both names point at it.

#### `CoreClock` vs `EffectiveClock` (NVIDIA, since 2.2.3)

They are two different measurements and both are real:

- **`CoreClock`** is the P-state clock — the number MSI Afterburner, GPU-Z and HWiNFO show,
  read from **NVAPI**.
- **`EffectiveClock`** is what NVML reports for the graphics clock, which is the sensor HWiNFO
  calls *GPU Effective Clock*: a figure averaged over the sampling interval.

On a card that is awake they are the same number — an RTX 4060 under light load reads 510 MHz
and 495 MHz. On a **power-gated laptop dGPU** they are nowhere near each other: an idle Optimus
GTX 1650 reported 9 MHz where Afterburner showed 300. `nvidia-smi` agreed with NVML, so neither
tool was wrong; they were reading different things.

**Which source wins is decided by the source, not by the number (since 2.2.9).** Where NVAPI
answers, NVAPI *owns* `CoreClock` and `MemoryClock` — it is the API the other tools on your
machine read, so the plugin agrees with them by construction — and NVML's graphics clock is
published as `EffectiveClock`. Where NVAPI is absent, NVML's reading stands as the only one
available, and a [`Debug=2` dump](Configuring-Measures#debug--default-0) names NVML as its source so you
can see that rather than infer it.

> **2.2.3 to 2.2.8 did this with a threshold instead** — an NVML clock below 100 MHz was
> ignored for `CoreClock` — and it was wrong in principle and in practice. A magnitude cannot
> tell you whether a reading is valid: on a GTX 1650 doing light decode work, NVML returned
> **150 MHz**, which is *above* the threshold, so it was taken as the core clock while every
> other tool on that machine showed **375 MHz**. Thanks to Yincognito for arguing the point
> and then supplying the data that proved it.

`EffectiveClock` is NVIDIA-only — AMD exposes no such sensor, and Intel's `efficient` frequency
is a different quantity (the efficient *minimum*, not a measurement). The measured evidence, and
why a computed stand-in is not shipped under this name, are in
[Metrics That Will Not Ship](Metrics-That-Will-Not-Ship#effectiveclock-on-amd-and-intel).

### String metrics

| Metric | Description | NVML | NVAPI | ADLX | ADL2 | IGCL | Windows fallback |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `Name` | GPU model name | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (last resort) |
| `DriverVersion` | Driver version | ✅ (system-wide) | ✅ | ✅ | ❌ | ❌ | ✅ (last resort) |
| `VbiosVersion` | Video BIOS version | ✅ | ✅ | ✅ | ✅ | ✅⁵ | ❌ |
| `PciDeviceId` | PCI `vendor:device` ID, hex (e.g. `10DE:2882`) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `ThrottleReasons` | Why clocks are capped: `None` / `Idle` / `Power Limit` / `Thermal (HW)` / `Thermal (SW)` / `HW Slowdown` / `Thermal` / `Current` / `Voltage` / `Utilization` / … (comma-joined) | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |

ADL2 `VbiosVersion` and `PciDeviceId` arrived in 2.1.6 — the first from
`ADL2_Adapter_VideoBiosInfo_Get`, the second parsed out of the adapter's PnP string — and
`ThrottleReasons` comes from PMLog's throttler status (`Power` / `Thermal` / `Current`).

⁵ IGCL VBIOS comes from the adapter's firmware version, which Intel drivers often leave unpopulated — may be blank. IGCL `DriverVersion` is an opaque integer, so it routes to the Windows fallback instead.

---

## CPU

`Device=0` = whole-CPU aggregate. `Device=1..N` = individual logical core (`N` = logical processor count). Topology and identity metrics live on **device 0**.

### Numeric metrics

| Metric | Description | Per-core? |
|---|---|:---:|
| `Usage` | Usage % | ✅ |
| `Clock` | Current clock, Hz | ✅ |
| `MaxClock` | Max clock, Hz (device 0 = peak across cores) | ✅ |
| `Voltage` | Core voltage, mV — usually `-1` (see below) | ❌ (device 0) |
| `CoreCount` | Physical core count | device 0 |
| `ThreadCount` | Logical processor (thread) count | device 0 |
| `CacheL1` / `CacheL2` / `CacheL3` | Total cache per level, bytes | device 0 |
| `Architecture` | *(string)* `x64` / `ARM64` / `ARM` / `x86` | device 0 |

`Voltage` reads `Win32_Processor.CurrentVoltage` via WMI; on most boards this is a legacy placeholder, so it returns `-1`. Real per-core voltage needs SMU/MSR access via a kernel driver — out of scope. See [Quirks](Quirks-and-Troubleshooting#no-cpu-temperature-or-real-voltage-without-a-driver).

> **Note:** `ThreadCount` reflects the actual OS view. With SMT/Hyper-Threading disabled in BIOS, `ThreadCount == CoreCount`.

### String metrics (device-independent — same value on any `Device`)

| Metric | Description |
|---|---|
| `Name` | Full CPU name (e.g. `AMD Ryzen 7 9700X 8-Core Processor`) |
| `Vendor` | `AuthenticAMD` / `GenuineIntel` |
| `Identifier` | Architecture string (e.g. `AMD64 Family 26 Model 68 Stepping 0`) |
| `MicrocodeVersion` | Microcode revision, hex (e.g. `0xB404023`) |

---

## Memory

`Device=0` = RAM, `Device=1` = Virtual, `Device=2` = Swap. Windows conflates "swap" and "virtual memory"; this plugin keeps them distinct:

| Device | What it is | Source |
|---|---|---|
| `0` — RAM | Physical memory installed | `GlobalMemoryStatusEx` |
| `1` — Virtual | **Commit Charge** (Task Manager's "Committed": RAM + pagefile combined) | `GetPerformanceInfo` |
| `2` — Swap | The literal `pagefile.sys` size/usage on disk | WMI `Win32_PageFileUsage` |

### Usage metrics (all three devices unless noted)

| Metric | Description |
|---|---|
| `Used` / `Free` / `Total` | Bytes |
| `UsedPercent` | % |
| `Cached` | Cached/standby memory, bytes — **RAM (device 0) only** |

### RAM hardware identity — **device 0 only**

| Metric | Description |
|---|---|
| `Speed` | Configured (EXPO/XMP) memory speed, MT/s — falls back to rated speed |
| `MemoryType` | *(string)* `DDR4` / `DDR5` / `LPDDR5` / … |
| `Manufacturer` | *(string)* module maker — may read `Unknown` if the SMBIOS field is unpopulated |
| `PartNumber` | *(string)* module part number (e.g. `F5-6000J3636F16G`) |
| `ModuleCount` | Number of installed modules |

Identity is read from the first module (sticks are near-always identical) plus a total count.

---

## Network

`Device=0,1,2…` = network interface index (device-index order). Loopback/tunnel adapters are excluded.

### Numeric metrics

| Metric | Description |
|---|---|
| `Download` / `Upload` | Current throughput, bytes/sec |
| `DownloadTotal` / `UploadTotal` | Cumulative bytes on the interface |
| `Speed` | Transmit link speed, bits/sec |
| `ReceiveLinkSpeed` | Receive link speed, bits/sec |
| `PacketsReceived` / `PacketsSent` | Cumulative packet counts |
| `ErrorsReceived` / `ErrorsSent` | Cumulative error counts |
| `DiscardsReceived` / `DiscardsSent` | Cumulative discard counts |
| `Mtu` | Interface MTU, bytes |
| `WifiSignal` | Wi-Fi signal quality, % (0-100). Wireless adapters only; `-1` on wired/disconnected |
| `WifiRxRate` / `WifiTxRate` | Wi-Fi receive/transmit link rate, Mbps |

### String metrics

| Metric | Description |
|---|---|
| `Alias` | Friendly interface name (e.g. `Ethernet`, `Wi-Fi`) |
| `Description` | Adapter description (driver/model string) |
| `PhysicalAddress` | MAC address |
| `ConnectionStatus` | `Up` / `Down` (operational status) |
| `Ssid` | Connected Wi-Fi network name. Empty on wired/disconnected |
| `WifiRadioType` | Wi-Fi standard, e.g. `802.11ax`, `802.11be` |

> Wi-Fi metrics come from `WlanQueryInterface` and are matched to the adapter by
> interface GUID. They populate only for the wireless adapter that's actually
> connected; every other adapter reads `-1` / empty.

---

## Storage

`Device=0,1,2…` = a drive-lettered volume, sorted by drive letter, **followed by any disk that carries no mounted volume** (since 2.2.0 — a Linux partition, an unformatted disk). A letterless disk reports `Temperature` and the read/write counters; its space and string metrics read `-1`, because there is no volume to ask.

### Numeric metrics

| Metric | Description |
|---|---|
| `ReadBytes` / `WriteBytes` | Cumulative bytes |
| `ReadSpeed` / `WriteSpeed` | Current throughput, bytes/sec |
| `ReadsPerSec` / `WritesPerSec` | IOPS |
| `QueueLength` | Average disk queue length (unitless) |
| `BusyPercent` | Disk busy %, `100 − idle%` |
| `UsedSpace` / `FreeSpace` / `TotalSpace` | Bytes |
| `Temperature` | Drive temperature, °C — see below (since 2.2.0) |

### String metrics

| Metric | Description |
|---|---|
| `VolumeLabel` | Volume label; unlabeled drives fall back to `Local Disk` / `Removable Disk` (Explorer style) |
| `FileSystem` | e.g. `NTFS`, `exFAT` |
| `DriveType` | `Fixed` / `Removable` / `Network` / `CD-ROM` / `RAM Disk` |

Rate metrics (speeds, IOPS, throughput) read from PDH counters and need **two samples** — expect a garbage/zero value on the very first update cycle.

#### `Temperature` — support is per drive, not per bus

Read from the drive itself via `IOCTL_STORAGE_QUERY_PROPERTY`, with no kernel driver and **no administrator** — the handle is opened with zero access rights, which is all a property query needs.

A drive whose firmware does not implement it answers `ERROR_IO_DEVICE` and the metric reads `-1`; the plugin asks once per drive and then remembers. **Two NVMe drives in the same machine can disagree** — on the development machine one answers 43 °C and the other does not — so test rather than assume. Temperature belongs to the physical disk, so every volume on one drive reports the same reading.

---

## Ping

Ping does **not** use `Device=`. Each measure specifies a `Host=` (hostname or IP); every distinct host becomes its own target with its own background poller. `PingInterval=` (ms, default `1000`) sets how often the ICMP echo fires.

All RTT metrics are milliseconds; the min/max/avg/jitter set is computed over a rolling window of the most recent successful replies (last 20).

| Metric | Description |
|---|---|
| `Rtt` | Round-trip time of the latest reply, ms. On timeout or unresolved host, reads `9999` |
| `PacketLoss` | Packet loss, % over recent samples |
| `MinRtt` | Lowest RTT in the window, ms (`9999` until the first reply) |
| `MaxRtt` | Highest RTT in the window, ms |
| `AvgRtt` | Mean RTT over the window, ms |
| `Jitter` | Mean absolute difference between consecutive RTTs, ms — network stability |
| `Ttl` | TTL of the last reply (hop-count hint); `0` until the first reply |
| `PacketsSent` | Total ICMP echoes sent to this host since load |
| `PacketsReceived` | Total successful replies since load |
| `ResolvedIp` | *(string)* The IPv4 the host resolved to. Read with a String meter |
| `Status` | *(string)* `reachable`, `timeout`, or `dns-fail`. Read with a String meter |

```ini
[MeasurePing]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=Ping
Host=1.1.1.1
PingInterval=2000
Metric=Rtt
```

See [Quirks](Quirks-and-Troubleshooting#ping-specifics) for DNS-retry and reachability behavior.

---

## Battery

Always a **single device** (`Device=0`) representing the system battery, read driverlessly from `GetSystemPowerStatus` + `ROOT\WMI`. On a desktop with no battery, every metric reads `-1`.

### Numeric metrics

| Metric | Description |
|---|---|
| `ChargeLevel` | Charge, % (`0–100`) |
| `Charging` | `1` charging / `0` not |
| `AcOnline` | `1` on AC / `0` on battery |
| `TimeToEmpty` | Runtime left, seconds (`-1` while charging or unknown) |
| `Rate` | Charge/discharge rate, mW (signed: `+` charging, `−` discharging) |
| `Voltage` | Battery voltage, mV |
| `RemainingCapacity` | Current capacity, mWh |
| `FullChargeCapacity` | Capacity at full charge, mWh |
| `DesignCapacity` | Factory design capacity, mWh |
| `WearLevel` | Battery wear, % = `100 × (1 − Full/Design)` |
| `CycleCount` | Charge cycles (often `-1` — most batteries don't expose it) |

### String metrics

| Metric | Description |
|---|---|
| `Status` | `Charging` / `Discharging` / `Full` / `AC` |
| `Chemistry` | Cell chemistry, e.g. `LION` |
| `Manufacturer` | Battery maker |
| `SerialNumber` | Battery serial |
| `DeviceName` | Battery model name |

---

## System

Single machine-wide device (`Device=0`). OS runtime + identity, all driverless.

### Numeric metrics

| Metric | Description |
|---|---|
| `Uptime` | Seconds since boot |
| `ProcessCount` | Running processes |
| `ThreadCount` | Total threads system-wide |
| `HandleCount` | Total open handles system-wide |

### String metrics

| Metric | Description |
|---|---|
| `OsName` | e.g. `Microsoft Windows 11 Pro` |
| `OsVersion` | e.g. `10.0.26200` |
| `OsBuild` | e.g. `26200` |
| `Hostname` | Machine name |
| `UserName` | Logged-in user |
| `BootTime` | Localized boot timestamp, `YYYY-MM-DD HH:MM:SS` |

---

## Motherboard

Single device (`Device=0`). **All metrics are strings** — board/BIOS identity from WMI (`Win32_BaseBoard`, `Win32_BIOS`, `Win32_ComputerSystem`). The numeric side always reads `-1`.

| Metric | Description |
|---|---|
| `Manufacturer` | Board maker (`Win32_BaseBoard.Manufacturer`) |
| `Product` | Board model (`Win32_BaseBoard.Product`) |
| `SerialNumber` | Board serial — often empty without admin |
| `BiosVersion` | `Win32_BIOS.SMBIOSBIOSVersion` |
| `BiosDate` | BIOS release date, `YYYY-MM-DD` |
| `SystemManufacturer` | System maker, e.g. `ASUS` (`Win32_ComputerSystem.Manufacturer`) |
| `SystemProduct` | System model (`Win32_ComputerSystem.Model`) |

---

## Display

`Device=0,1,…` = one device **per active monitor**. `Count` reports the same total on every device for convenience.

### Numeric metrics

| Metric | Description |
|---|---|
| `Width` / `Height` | Current mode resolution, px |
| `RefreshRate` | Refresh rate, Hz |
| `BitsPerPixel` | Color depth, bpp |
| `Primary` | `1` if this is the primary monitor, else `0` |
| `Count` | Total active monitors (same value on every device) — the universal `Count`, available in every category |

### String metrics

| Metric | Description |
|---|---|
| `Name` | Friendly monitor name, e.g. `Generic PnP Monitor` |
| `DeviceName` | GDI device, e.g. `\.\DISPLAY1` |
| `Resolution` | `WIDTHxHEIGHT`, e.g. `2560x1440` |

---

## Short names (aliases)

Both `Category=` and `Metric=` accept optional **short aliases** in addition to the canonical names above. Aliases are case-insensitive and interchangeable — `Category=GPU Metric=temp` is identical to `Category=GPU Metric=Temperature`. Canonical names always keep working.

### Category aliases

| Canonical | Also accepts |
|---|---|
| `GPU` | `graphics` |
| `CPU` | `processor` |
| `Memory` | `mem` |
| `Network` | `net` |
| `Storage` | `disk`, `drives` |
| `System` | `sys` |
| `Motherboard` | `mb` |
| `Display` | `monitor`, `screen` |

`Ping` and `Battery` have no category alias.

### Metric aliases

Only metrics that have a short form are listed (canonical → alias):

- **Every category:** `Count`→`devicecount`, `ProviderStatus`→`provider`
- **GPU:** `CoreClock`→`clock`, `EffectiveClock`→`effclock`, `MemoryClock`→`memclock`, `Temperature`→`temp`, `HotspotTemperature`→`hotspot`, `MemoryTemperature`→`memtemp`, `VramUsed`→`vram`, `FanSpeed`→`fan`, `FanSpeedRPM`→`fanrpm`, `IntakeTemperature`→`intaketemp`, `TotalBoardPower`→`tbp`, `DriverVersion`→`driver`, `VbiosVersion`→`vbios`, `PciDeviceId`→`pciid`, `MaxCoreClock`→`maxclock`, `PcieLinkGen`→`pciegen`, `PcieLinkWidth`→`pciewidth`, `EncoderUsage`→`encoder`, `DecoderUsage`→`decoder`, `PerfState`→`pstate`, `ThrottleReasons`→`throttle`
- **CPU:** `Identifier`→`id`, `MicrocodeVersion`→`microcode`, `CoreCount`→`cores`, `ThreadCount`→`threads`, `Architecture`→`arch`
- **Memory:** `UsedPercent`→`usedpct`, `MemoryType`→`type`, `Manufacturer`→`mfr`, `PartNumber`→`part`, `ModuleCount`→`modules`
- **Network:** `DownloadTotal`→`dltotal`, `UploadTotal`→`ultotal`, `ReceiveLinkSpeed`→`linkspeed`, `PacketsReceived`→`rxpackets`, `PacketsSent`→`txpackets`, `ErrorsReceived`→`rxerrors`, `ErrorsSent`→`txerrors`, `DiscardsReceived`→`rxdiscards`, `DiscardsSent`→`txdiscards`, `Description`→`desc`, `PhysicalAddress`→`mac`, `ConnectionStatus`→`status`, `WifiSignal`→`signal`, `WifiRxRate`→`rxrate`, `WifiTxRate`→`txrate`, `WifiRadioType`→`radiotype`
- **Storage:** `UsedSpace`→`used`, `FreeSpace`→`free`, `TotalSpace`→`total`, `QueueLength`→`queue`, `BusyPercent`→`busy`, `ReadsPerSec`→`readiops`, `WritesPerSec`→`writeiops`, `VolumeLabel`→`label`, `FileSystem`→`fs`, `DriveType`→`type`
- **Ping:** `PacketLoss`→`loss`, `PacketsSent`→`sent`, `PacketsReceived`→`received`, `ResolvedIp`→`ip`
- **Battery:** `ChargeLevel`→`charge`, `TimeToEmpty`→`timeleft`, `RemainingCapacity`→`remaining`, `FullChargeCapacity`→`fullcapacity`, `DesignCapacity`→`design`, `WearLevel`→`wear`, `CycleCount`→`cycles`, `Manufacturer`→`mfr`, `SerialNumber`→`serial`, `DeviceName`→`name`
- **System:** `ProcessCount`→`processes`, `ThreadCount`→`threads`, `HandleCount`→`handles`, `UserName`→`user`
- **Motherboard:** `Manufacturer`→`mfr`, `Product`→`model`, `SerialNumber`→`serial`, `BiosVersion`→`bios`, `SystemManufacturer`→`sysmfr`, `SystemProduct`→`sysmodel`
- **Display:** `RefreshRate`→`refresh`, `BitsPerPixel`→`bpp`, `DeviceName`→`device`, `Resolution`→`res`
