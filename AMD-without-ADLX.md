# AMD without ADLX

Most AMD machines are read through **ADLX**, the modern AMD SDK that ships with a current
Adrenalin driver. Some are not: an older or OEM driver, or a laptop whose integrated GPU
was never covered, has no `amdadlx64.dll` at all. On those, NativeHardwareMonitor falls
back to **ADL2**, the legacy API, and what you get there depends on the silicon rather than
on the plugin.

This page says what to expect, because "some metrics read -1 on my AMD laptop" has a real
answer and it is not the same answer for every chip.

## How to tell which one you are on

The Rainmeter log says so once, when the plugin first initialises — at the first gather
after Rainmeter starts, **not** on every skin refresh, so look at the top of a fresh log:

```
GpuResolver: ADLX initialized (1 device(s)), ADL2 available as metric backup
```

means ADLX is answering. Whereas:

```
AdlxProvider: ADLX initialization failed
Adl2Provider: initialized (1 device(s))
GpuResolver: ADL2 fallback initialized (1 device(s))
```

means you are on the fallback path this page describes. One line below it reports which of
the optional ADL2 calls your driver actually exports:

```
Adl2Provider: optional calls - PMLog=yes VRAMUsage=yes MemoryInfo2=yes VideoBios=yes
```

## What the fallback reads

Before 2.1.6 this path loaded three Overdrive5 entry points and nothing else, so it
answered usage and two clocks and left everything else at -1 — not because the driver
refused, but because nothing asked. It now also calls:

| call | fills |
|---|---|
| `ADL2_New_QueryPMLogData_Get` | temperature, hotspot, memory temp, fan, power, board power, voltage, PCIe gen/width, GFX activity, both clocks, throttle reasons |
| `ADL2_Adapter_VRAMUsage_Get` | `VramUsed` |
| `ADL2_Adapter_MemoryInfo2_Get` | `VramTotal` |
| `ADL2_Adapter_VideoBiosInfo_Get` | `VbiosVersion` |
| `AdapterInfo.strPNPString` | `PciDeviceId`, parsed to `1002:13C0` |

**PMLog** is the sensor block GPU-Z and HWiNFO read. It needs no ADLX, no Overdrive support
and no `PMLog_Start` call, and **every sensor carries its own support flag** — so a chip
that reports fourteen of them gets fourteen and the rest stay -1. A driver older than PMLog
exports no such call, and then ADL2 is back to usage, both clocks and fan.

## Measured, on two real chips

Both from `Debug=2` dumps, which is the way to find out for your own hardware.

| Metric | Raphael iGPU (desktop, `1002:13C0`) | Renoir iGPU (laptop, `1002:1638`, driver 27.20.22025.1006) |
|---|---|---|
| `Usage` | ✅ | ✅ |
| `CoreClock` / `MemoryClock` | ✅ | ✅ |
| `Temperature` | ✅ 53 °C | ✅ 41 °C |
| `VramUsed` / `VramTotal` | ✅ 6.3 MB / 536.9 MB | ✅ 128 MB / 512 MB |
| `Voltage` | ✅ 1339 mV | ✅ 987 mV |
| `Power` / `TotalBoardPower` | ✅ 50 W / 63 W | ✅ 2 W / 5 W |
| `PcieLinkGen` / `PcieLinkWidth` | ✅ Gen 3 ×16 | ❌ sensor absent |
| `VbiosVersion` | ✅ `032.019.000.008` | ✅ `017.010.000.031` |
| `PciDeviceId` | ✅ | ✅ |
| `ThrottleReasons` | ✅ `None` | ✅ `None` |
| `HotspotTemperature` / `MemoryTemperature` | ❌ | ❌ |
| `MaxCoreClock` | ❌ | ❌ |
| `FanSpeed` / `FanSpeedRPM` | ❌ no fan sensor | ❌ no fan sensor |

Four live metrics became thirteen or fourteen. The gaps that remain are the hardware's, not
the plugin's.

## The complete PMLog sensor set on a Raphael APU (enumerated 2026-10-17)

Rather than inferring from blank metrics, every `ADL_PMLOG_*` id was walked and its
`supported` flag read. The Raphael iGPU exposes **17 of the 74** sensors the header defines:

| id | sensor | sample | used for |
|---:|---|---|---|
| 1 | `CLK_GFXCLK` | 600 MHz | `CoreClock` |
| 2 | `CLK_MEMCLK` | 3000 MHz | `MemoryClock` |
| 3 | `CLK_SOCCLK` | 1200 MHz | — |
| 7 | `CLK_VCNCLK` | 25 MHz | — |
| 16 | `SOC_VOLTAGE` | 1204 mV | — |
| 17 | `SOC_POWER` | 14 W | — |
| 18 | `SOC_CURRENT` | 11 A | — |
| 19 | `INFO_ACTIVITY_GFX` | 0 % | `Usage` |
| 21 | `GFX_VOLTAGE` | 1345 mV | `Voltage` |
| 23 | `ASIC_POWER` | 63 W | `TotalBoardPower` |
| 28 | `TEMPERATURE_GFX` | 58 °C | `Temperature` |
| 29 | `TEMPERATURE_SOC` | 63 °C | `Temperature` fallback |
| 30 | `GFX_POWER` | 37 W | `Power` |
| 31 | `GFX_CURRENT` | 27 A | — |
| 35 | `THROTTLER_STATUS` | 0 | `ThrottleReasons` |
| 40 | `BUS_SPEED` | 3 | `PcieLinkGen` |
| 41 | `BUS_LANES` | 16 | `PcieLinkWidth` |

**Confirmed absent on this chip:** `TEMPERATURE_EDGE`, `TEMPERATURE_MEM`,
`TEMPERATURE_HOTSPOT`, `TEMPERATURE_INTAKE`, `FAN_RPM`, `FAN_PERCENTAGE`, `BOARD_POWER` and
every throttle-percentage sensor.

That matters because it is a **second, independent** API agreeing with the first: ADLX reports
`ADLX_NOT_SUPPORTED` for hotspot, memory temperature, intake and fan on the same chip
([Metrics Reference](Metrics-Reference#what-an-amd-apu-actually-answers-through-adlx-measured-2026-10-17)).
Two vendor APIs, two independent "no". Those `-1`s are the silicon.

The seven sensors marked **—** are real readings the plugin currently discards — SoC clock,
voltage, power and current, the video-codec engine clock, and GFX current. They are AMD-only
with no NVIDIA or Intel counterpart, so publishing them would mean metrics that are blank on
most hardware; noted here rather than shipped.

## Why some of those are permanently blank

- **`MaxCoreClock`** — comes from `ADL2_Overdrive5_ODParameters_Get`, which returns an error
  on an APU. There is no other source for it on this path.
- **`HotspotTemperature` / `MemoryTemperature`** — an APU shares the memory controller with
  system RAM and exposes no hotspot sensor, so PMLog has nothing to report.
- **Fan** — an integrated GPU has no fan of its own. The chassis fan belongs to the
  motherboard, not the GPU.

## Which sensor is behind `Temperature`

PMLog exposes several temperatures and not every chip has the same ones. `Temperature`
takes **the first of these that answers**:

```
TEMPERATURE_EDGE → TEMPERATURE_GFX → TEMPERATURE_SOC → TEMPERATURE_HOTSPOT
```

A discrete card normally reports `EDGE`. Both APUs measured above report neither `EDGE` nor
`HOTSPOT`, but do report `GFX` and `SOC` — which is why a naive "read EDGE" implementation
shows nothing on an APU and this one shows 41 °C.

## Finding out for your own chip

A `Debug=2` dump is the easy way — it writes every metric for every device in the category
to `%TEMP%\NativeHardwareMonitor\GPU_dev<N>.txt`:

```ini
[MeasureGpu]
Measure=Plugin
Plugin=NativeHardwareMonitor
Category=GPU
Metric=usage
Debug=2
```

Since 2.2.9 each value in that dump is followed by the API that produced it — `[ADLX]`,
`[ADL2]` or `[Windows]` — which answers this page's question directly: you can see, metric by
metric, which path your driver is actually serving.

For the raw sensor list, including sensors the plugin does not currently map,
[`tools/adl2_probe.py`](https://github.com/Kurou-kun/NativeHardwareMonitor/blob/master/tools/adl2_probe.py)
in the repository queries the driver directly and needs no build:

```
python tools/adl2_probe.py
```

It prints the Overdrive generation, VRAM usage and totals, the VBIOS string, and every
PMLog sensor your driver reports with its value.

**Dumps from other AMD chips are welcome** — Cezanne, Vega integrated graphics, and any
discrete card running without ADLX would all extend the table above. Post them on the
[forum thread](https://forum.rainmeter.net/viewtopic.php?t=45832) or open an issue.

## If nothing reads at all

An AMD adapter that enumerates no devices at all is a different fault, fixed in 2.1.2: ADL
reports AMD's vendor id as the decimal number `1002`, not the PCI id `0x1002`, and comparing
against the latter dropped every AMD adapter. If you are on 2.1.1 or earlier and the log
says `Adl2Provider: no active AMD adapters found`, upgrade.
