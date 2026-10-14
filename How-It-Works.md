# How It Works

One DLL, four layers, no shared mutable state between the SDK code and the Rainmeter
boundary. Each layer only knows about the one below it.

```
Plugin  →  Core  →  Module  →  Providers
```

| Layer | Location | Job | Knows about |
|---|---|---|---|
| **Plugin** | `source/Plugin/` | Rainmeter entry points (`Initialize`/`Reload`/`Update`/`Finalize`/`GetString`). Reads measure options, hands them to Core. | Rainmeter only — no hardware |
| **Core** | `source/Core/` | `HardwareCore` singleton + poller. Deduplicates the gather so each category is read once per tick; `GetValue`/`GetString` are pure cache reads. | Modules only — no SDKs |
| **Module** | `source/Core/Module.h` | **One class, shared by all ten categories.** Owns the per-device `Snapshot[]` cache and answers metric queries from it. Built with the provider its category uses. | Its provider — no SDKs |
| *GpuResolver* | `source/Modules/GPU/` | The one exception, and an `IProvider` itself so the Module holds it like any other: the vendor-aware priority chain that assigns each GPU to the provider that wins for it, merges a backup's metrics into the gaps (letting NVAPI override NVML for the two NVIDIA clocks), puts Windows' own counters behind both, and stamps each value with the API that produced it. | Providers |
| **Providers** | `source/Providers/<SDK>/` | Leaf nodes. **The only place an SDK is touched.** | One SDK each |

## The read path, one tick

1. Rainmeter calls `Update` on a measure → `HardwareCore::GetValue(handle)`.
2. Core makes sure the owning module has gathered this tick (once, shared across every
   measure of that category), then returns the cached value. No SDK call happens inside
   `GetValue` — gathering and reading are separated.
3. The module gathers by asking its provider, per device, to fill a `Snapshot` (a
   `metricId → {value, supported}` map). For GPU that provider is `GpuResolver`, which
   forwards to whichever vendor SDK won that device and merges in what the primary left
   unset.

**Until 2.2.6 every category carried a `Module` and a `Resolver` class of its own.** Nine of
the ten pairs were identical boilerplate — they differed only in which provider they named —
so they are one class now, and the layer count went from five to four.

`supported = false` is **not** `value = 0`. A metric the hardware genuinely can't report
is marked unsupported and surfaces as `-1`; a real zero reading stays `0`. See
**[Quirks & Troubleshooting](Quirks-and-Troubleshooting)**.

## Reading from Lua

Because every reading is a normal Rainmeter measure, a
[Script measure](https://docs.rainmeter.net/manual/lua-scripting/) can read it from Lua
with the standard measure API — no plugin-specific support needed. Rainmeter ships
**Lua 5.1**.

```lua
function Update()
  local usage = SKIN:GetMeasure('MeasureGpuUsage'):GetValue()       -- numeric side
  local name  = SKIN:GetMeasure('MeasureGpuName'):GetStringValue()  -- string side
  if usage == -1 then usage = 0 end   -- -1 = metric unsupported on this hardware
  return usage, name
end
```

`GetValue()` returns the numeric side — including the `-1` (unsupported) and `-2` (error)
sentinels as plain numbers you can test — and `GetStringValue()` returns the string side
for identity metrics (`Name`, `Vendor`, `VolumeLabel`, …).

## Polling model

**Since 2.1.4 every category is gathered on its own background thread**, whether or not a
skin asks for it, at 1 s by default. Set
[`UpdateOverride=<ms>`](Configuring-Measures#updateoverride--default-0-follow-rainmeter)
on a measure to tighten that cadence for its category — so a fast network readout can live
under a slow skin.

A measure read is only ever a cache read, and it never waits: `GetValue`/`GetString` take
the category lock with a 2 ms timeout and return the value last reported if a gather holds
it. That is deliberate. Before 2.1.4, a category with no `UpdateOverride` was gathered
inline from the measure read — on Rainmeter's own thread, holding the lock — so provider
initialisation and every vendor call ran there, and one slow NVML or ADL call froze the
whole application. Nothing in the plugin calls a driver from Rainmeter's thread now.

The trade is freshness: with no override, a value can be up to a second old, and a metric
read right after a skin loads can return `-1` for a tick until the first gather completes.

## Every value remembers which provider produced it

Since 2.2.9 each reading carries the name of the API that supplied it, and a
[`Debug=2` dump](Configuring-Measures#debug--default-0) prints it in square brackets. It costs one pointer
per value: whoever drives a provider stamps the name, so the provider classes themselves know
nothing about it. It exists because two providers can answer for the same metric and disagree —
which is exactly what the NVIDIA clocks do on a gated laptop dGPU — and a dump that reports a
number without its source turns a bug report into guesswork.

## GPU vendor fallback

GPU is the only multi-provider category. NVIDIA, AMD, and Intel are enumerated
**simultaneously** — whichever card(s) are present show up. NVIDIA and AMD have a primary
provider and a backup; Intel is a single driverless API:

- **NVIDIA:** NVML *(primary)* → NVAPI *(backup)*
- **AMD:** ADLX *(primary)* → ADL2 *(legacy backup, Overdrive5 + PMLog since 2.1.6 —
  see [AMD without ADLX](AMD-without-ADLX))*
- **Intel:** IGCL *(single provider — `ControlLib.dll`, no vendor backup)*
- **Any vendor:** Windows' own GPU counters *(since 2.1.6, behind all of the above)*

Fallback is **per metric, not per card**: if the primary can't supply a given value, the
vendor's backup fills just that one.

**One metric pair inverts that, deliberately.** For NVIDIA, NVAPI is not a fallback behind
NVML — it *overrides* NVML for `CoreClock` and `MemoryClock` whenever it answers, because it is
the API every other tool on the machine reads
(see [CoreClock vs EffectiveClock](Metrics-Reference#coreclock-vs-effectiveclock-nvidia-since-223)).
NVML's own reading is still published, as `EffectiveClock`. Behind every vendor sits `WinApiGpuProvider`, which
reads the `GPU Engine` and `GPU Adapter Memory` performance counters — the ones Task
Manager shows — plus DXGI for the memory totals, matched to a card by adapter LUID. It
supplies only `Usage`, `VramUsed` and `VramTotal`, and it is merged last so a real vendor
reading always wins, but it means those three work on hardware no SDK covers: an AMD GPU
with no ADLX, an Intel GPU with no `ControlLib.dll`, anything whose SDK is missing or too
old. Temperature, power, voltage and fan are not offered there and will not be — Windows
has no source for them without a kernel driver, which is the thing this plugin exists so
you do not need. For `Name` and `DriverVersion` there's a final Windows DXGI/registry last
resort so those are never blank. A blank cell in the
[Metrics Reference](Metrics-Reference) support tables is a real SDK/hardware ceiling, not a
missing fallback.

The other categories (CPU, Memory, Network, Storage, Ping, Battery, System, Motherboard,
Display) each have a single Windows-API provider — no vendor chain.

## Why no driver

Every reading comes from a user-mode source: vendor SDKs (NVML/NVAPI/ADLX/ADL2/IGCL) and
Windows APIs (WMI, PDH, Win32, IP Helper, ICMP). Values that only exist behind Model-Specific
Registers or vendor SMU telemetry — real per-core CPU voltage, true Tctl/Tdie temperature —
would require a signed kernel driver and a service to load it. That's a permanent scope
boundary, not a TODO. Such metrics report `-1`. See
**[Quirks & Troubleshooting](Quirks-and-Troubleshooting#no-cpu-temperature-or-real-voltage-without-a-driver)**.
