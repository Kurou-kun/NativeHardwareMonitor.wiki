# Quirks & Troubleshooting

## Value semantics

Every numeric read means one of three things:

| Value | Meaning |
|---|---|
| `-2` | Plugin-level error — bad handle, or the module/category failed to initialize |
| `-1` | Not supported on this hardware/driver/BIOS — **not an error**, genuinely unavailable |
| `0` or positive | A real reading |

`-1` is common and expected — no vendor SDK or motherboard exposes *every* value. It's
distinct from a real `0`: internally an unsupported metric carries `supported = false`,
never conflated with a zero reading.

## `NumOfDecimals` does nothing to a section variable

`NumOfDecimals` formats a **measure's** value. A [section variable](Section-Variables) is
already text when the meter receives it, and `Text=` does not evaluate formulas, so there
is nothing left to round. Pass the decimals to the call instead:

```ini
Text=[NHM:CPU(usage)]      ; 13.69  - up to 3 decimals, trailing zeros trimmed
Text=[NHM:CPU(usage,,0)]   ; 14
Text=[NHM:CPU(usage,,15)]  ; 13.690476190476
```

The empty middle argument is the `Device`, which still defaults to `0`.

## A device index clamped against the device count lands on -2 — fixed in 2.1.8

Scrolling a device selector quickly could drive the index to -2 and every reading to -1.
A skin that clamps against the count:

```ini
Clamp(#device# + 1, 0, [NHM:GPU(count)] - 1)
```

depends on `count` never being negative, and before 2.1.8 it could be. `GetValue` returns
a measure's last reported value when it cannot take the module lock within 2 ms, and a
freshly registered handle's last value is -1 — so rapid scrolling, which registers a new
handle per device touched while the poller is gathering, could see `count` as -1 and turn
the clamp into `Clamp(x, 0, -2)`.

**Fixed in 2.1.8:** a device count needs no hardware snapshot, so the poller publishes it
and `GetValue` answers it before taking any lock. It is 0 until the first gather lands and
the true count afterwards — never negative.

**Floor it anyway in your own skins.** `Max(0, [NHM:GPU(count)] - 1)` costs nothing and
means a count of 0 cannot become an index of -1:

```ini
MouseScrollUpAction=[!SetVariable device "(Clamp(#device# + 1, 0, Max(0, [NHM:GPU(count)] - 1)))"][!UpdateMeasure *][!UpdateMeter *][!Redraw]
```

## A metric reads -1 right after the skin loads

Every category is gathered on a background thread, and before 2.1.8 that thread waited a
full interval before its *first* gather — so a freshly loaded skin could read -1 for up to
a second, and a device count could still be unknown after the skin was on screen. Since
2.1.8 the poller gathers first and waits afterwards; the count is correct within about
120 ms of a refresh.

A metric that stays -1 after that is genuinely unsupported on your hardware. Use `Debug=2`
to see the whole category at once.

## Rainmeter crashes when the last measure goes away — fixed in 2.1.5

Deactivating the only skin that used NativeHardwareMonitor killed Rainmeter outright.
Refreshing until no NHM measure was left did the same. Windows Error Reporting named it:

```
P1: Rainmeter.exe
P4: NativeHardwareMonitor.dll_unloaded
P5: 2.1.4.0
P8: c0000005
```

`dll_unloaded` is the whole story. Rainmeter calls `FreeLibrary` on a plugin the moment its
last measure disappears. 2.1.4 moved every category onto its own polling thread and stopped
joining those threads at unload — that is what fixed the freeze above — but nothing else
stopped them either, so the unload pulled the code out from under threads still running it.
The crash was the direct cost of the freeze fix.

**Fix: upgrade to 2.1.5 or later.** The module is pinned now, so Rainmeter's unload is a
no-op and the plugin's code stays mapped for the life of the process; dropping the last
measure also stops every poller, so a pinned plugin with no measures does no work and calls
no driver. Nothing is lost by pinning — a DLL a loaded skin has mapped was never replaceable
anyway, which is why you close Rainmeter before installing.

## Rainmeter freezes and never comes back — fixed in 2.1.4

**Symptom.** Rainmeter stops responding completely. The skins stay on screen, the tray icon
does nothing, the CPU sits idle, and `Rainmeter.log` ends mid-tick with no error. `!Quit`
never returns, so the process has to be killed. It happens whenever Rainmeter **unloads the
plugin**: a skin refresh that removes the last NativeHardwareMonitor measure, `!Quit`, or a
Skin Installer package that needs to replace the DLL — which is why it most often shows up
right after an install with *load included skins* checked.

**Cause.** The ADLX SDK ships its `ADLXHelper` as a file-scope global, and its destructor
calls `ADLXTerminate()`. That ran during `DllMain(DLL_PROCESS_DETACH)`, with the Windows
loader lock held, and `ADLXTerminate` waits there on an `amdadlx64` worker thread that
cannot finish until the lock is released — a deadlock with no timeout:

```
Rainmeter -> KERNELBASE!FreeLibrary -> ntdll!LdrUnloadDll -> LdrpProcessDetachNode
  -> NativeHardwareMonitor!dllmain_crt_process_detach -> ucrtbase!execute_onexit_table
  -> dynamic atexit destructor for 'g_ADLX' -> ADLXHelper::Terminate
  -> amdadlx64!ADLXTerminate -> atiadlxx!ADL2_FeatureSync_Stop -> NtWaitForSingleObject
```

The same teardown could instead crash: freeing a module while a gather was still in flight
produced access violations inside `nvml.dll`.

**Fix: upgrade to 2.1.4 or later.** It does no vendor-API teardown at unload at all, and it
no longer calls a driver from Rainmeter's own thread — every category polls on its own
thread, and a measure read never waits on hardware. Remember that a running Rainmeter keeps
the old DLL mapped, so close it first (see
[Installing over a plugin that is in use](#installing-over-a-plugin-that-is-in-use)) —
otherwise the build still loaded is the one that freezes.

**If you see a freeze on 2.1.4 or later**, it is worth reporting with evidence. Windows
records the faulting module for free:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1001; StartTime=(Get-Date).AddHours(-12)} |
  Where-Object { $_.Message -match 'APPCRASH|AppHang' } |
  ForEach-Object { $_.TimeCreated; $_.Message -split "`n" | Select-Object -First 12 }
```

`P1` is the application, `P4` the faulting module, `P7` the exception code. For a live hang,
a stack is better still — attach read-only with `cdb` (WinDbg, `winget install
Microsoft.WinDbg`) so the hung process survives:

```powershell
cdbX64.exe -pv -p <pid> -c "~0kn; q"
```

## "Invalid package" on Rainmeter 4.5 - fixed in 2.3.0

**Symptom:** the Skin Installer refuses the download outright:

> Invalid package: NativeHardwareMonitor_x.y.z.rmskin
> The Skin Packager tool must be used to create valid .rmskin packages.

The message blames the file, so the natural response is to re-download it. That will not help:
the published packages are intact, and checking the size and SHA256 against the release page
confirms it.

**Cause:** `RMSKIN.ini` inside the package was saved with a UTF-8 **byte order mark**. Rainmeter
4.5's installer then reads the first line as `<EF BB BF>[rmskin]` instead of `[rmskin]`, never
finds the section, and rejects the whole package. **Rainmeter 5 tolerates the BOM**, which is why
it was never seen during development.

**Affected releases: 2.1.2, 2.1.3, 2.1.4, 2.1.6, 2.1.8, 2.2.5, 2.2.7 and 2.2.9.** On Rainmeter
4.5 the only one of those that installs is **2.0.0**, which predates the BOM.

**If you are on an affected release and cannot upgrade yet**, either update Rainmeter to 5.x, or
unpack the `.rmskin` as a zip and copy `Plugins\64bit\NativeHardwareMonitor.dll` into
`%APPDATA%\Rainmeter\Plugins\` by hand ([Option A](Installation#option-a--drop-in-the-dll)).

Fixed in 2.3.0 - and `tools/build-package.ps1` now writes `RMSKIN.ini` into the archive
normalised (no BOM, CRLF), so an editor cannot reintroduce it.

## Installing over a plugin that is in use

The skin installer cannot replace `%APPDATA%\Rainmeter\Plugins\NativeHardwareMonitor.dll`
while a loaded skin is using it. It reports

> Unable to create file: C:\Users\…\Rainmeter\Plugins\NativeHardwareMonitor.dll

and quits, having already installed the skins and the `@Vault` copies — so the files look
installed but the running plugin is still the old one. **Close Rainmeter before installing
the package**, then start it again. On builds before 2.1.4 this also matters because the old
plugin is the one that deadlocks on unload — see
[Rainmeter freezes and never comes back](#rainmeter-freezes-and-never-comes-back--fixed-in-214).

To confirm which build is actually loaded, check the DLL's file version:

```powershell
(Get-Item "$env:APPDATA\Rainmeter\Plugins\NativeHardwareMonitor.dll").VersionInfo.FileVersion
```

## A string metric reads `-1`

String metrics (`Name`, `Vendor`, `VolumeLabel`, `ThrottleReasons`, `MemoryType`,
`Architecture`, …) only fill the measure's **string** side. Bind one to a numeric-only
meter (Bar, Line, Histogram, Roundline) and you get `-1`, because those meters read the
number. Put string metrics in a `Meter=String` and reference `%1`. See
[Configuring Measures](Configuring-Measures#reading-the-value-in-a-meter).

## No CPU temperature or real voltage without a driver

There is no CPU temperature metric, and CPU `Voltage` usually reads `-1`.

This is a scope decision, not a backlog item — see
[Metrics That Will Not Ship](Metrics-That-Will-Not-Ship) for the full list and the rule behind
them.

Real per-core voltage and true die temperature (Tctl/Tdie) are only readable through
Model-Specific Registers (MSR) or vendor SMU telemetry — both need a signed **kernel
driver** plus a service to load it. This plugin ships a single user-mode DLL and installs
nothing else, permanently, by design. So these values aren't "coming later"; they're out
of scope.

`Voltage` does try `Win32_Processor.CurrentVoltage` over WMI, but on most boards that
field is a legacy placeholder, so it returns `-1` even where a number might appear in other
tools (those tools use a driver). This is a BIOS/WMI limitation a driverless fix can't
solve anyway.

**The Windows-side routes were measured, not assumed** (2026-10-12, Ryzen 7 9700X on an MSI
AM5 board). `MSAcpi_ThermalZoneTemperature` answered *not supported*; Windows had enumerated
**zero ACPI thermal-zone devices**, so the board declares no `_TZ` and the `Thermal Zone
Information` PDH counter set and `Win32_TemperatureProbe` were empty for the same reason;
`root/Hardware`'s CIM sensors (the SMASH profile that server BMCs populate) held nothing; and
AMD's PMLog block does not mark `TEMPERATURE_CPU` supported on a Raphael iGPU. Elevation does
not help — it cannot conjure an ACPI object the firmware never declared.

`tools/cpu_temp_probe.ps1` in the repository runs all of those checks. **A laptop or OEM
desktop may differ**, since those usually do declare a thermal zone, and an AMD APU whose
driver answers PMLog sensor 32 would be a genuine driverless reading — if yours does, say so on
[issue #6](https://github.com/Kurou-kun/NativeHardwareMonitor/issues/6) and it becomes
buildable.

## First reading is garbage/zero (rate metrics)

Storage speeds/IOPS/throughput and other PDH-counter-based rates need **two samples** to
compute a delta. On the very first update cycle after a measure loads, expect a zero or
junk value — it settles on the second tick.

## Clocks look tiny — they're in Hz

All clocks report in **Hz**, converted from the SDK's MHz. A "5000" MHz core clock reads
`5000000000`.

`AutoScale=2k` on the measure works and gives you `1.8 GHz`. **Know what it costs before you
use it**, because both costs are easy to mistake for plugin bugs:

- **It defaults to one decimal, which above 1 GHz is 100 MHz steps.** 1750 MHz and 1800 MHz both
  render as `1.8 GHz`. A skin showing that next to MSI Afterburner looks like the plugin
  disagreeing with it when the two hold the identical number — this is exactly what happened on
  the forum. **`NumOfDecimals` fixes it**, and is the thing most skins forget to set: measured on
  Rainmeter 5.0.0.5293 with a 3105 MHz clock, `AutoScale=2k` alone gives `3.1 GHz`, with
  `NumOfDecimals=2` gives `3.10 GHz`, and with **`NumOfDecimals=3` gives `3.105 GHz`** — exact to
  the megahertz. So if you want GHz, use `AutoScale=2k` *and* `NumOfDecimals=3`, never AutoScale
  on its own.
- **It mangles the `-1` sentinel, and `NumOfDecimals` does not help.** An unsupported clock
  becomes `-0.0 kHz` (or `-0.00 kHz`), which reads as a broken sensor rather than an absent one,
  and `Substitute="-1":"n/a"` cannot match it — the substitution runs after the scaling, so there
  is no longer a `-1` to find. Verified both ways on the same skin: with AutoScale the Substitute
  does nothing, without it the meter prints `n/a`. This one has no AutoScale-side fix.

If you want exact values and a surviving sentinel, convert yourself instead:

```ini
[Measure_Core_Clock_MHz]
Measure=Calc
Formula=(Measure_Core_Clock < 0 ? -1 : Round(Measure_Core_Clock / 1000000))
```

```ini
MeasureName=Measure_Core_Clock_MHz
Postfix=" MHz"
NumOfDecimals=0
```

The `< 0` branch is not optional: without it `-1` divides to `-0.000001`, rounds to `0`, and the
skin shows a plausible `0 MHz` where there is no sensor at all.

**Do not combine the two.** `AutoScale` on the `_MHz` measure scales an already-scaled number —
1800 becomes `1.8 k`. Point `AutoScale` at the raw measure, or use the Calc, never both.

The reference skins use the Calc form as of 2.3.0; before that they used `AutoScale=2k` and had
the rounding problem described above.

## Windows GPU counters silently supplied nothing — fixed in 2.3.0

**Symptom:** on a machine whose vendor SDK is missing — an AMD GPU with no ADLX, an Intel GPU
with no `ControlLib.dll` — every GPU metric read `-1` even though a `Debug=2` dump said
`GpuResolver: Windows GPU counters attached to N of N device(s)`.

**Cause:** the Windows counters are matched to a device by the adapter's LUID, which PDH
spells into its instance names as `luid_0x00000000_0x0000EFE0_phys_0` — **uppercase** hex on
current Windows builds. The plugin built its key with `swprintf`'s `%x`, which is lowercase,
and compared with a case-sensitive `find`. The two therefore matched only on an adapter whose
LUID happened to contain no hex letter at all, and silently matched nothing on one that did —
so the fallback that exists precisely for SDK-less hardware contributed nothing, on every
metric, without logging a thing.

**Fixed in 2.3.0**: the comparison is case-insensitive, and a dump's provider section now
lists each DXGI adapter with the LUID key it will match on, so the pairing can be checked
rather than assumed.

## RAM identity may say `Unknown`

`Manufacturer` and similar RAM-identity strings come from SMBIOS/WMI. If the motherboard
leaves an SMBIOS field unpopulated, the value is `Unknown` — a firmware gap, not a plugin
bug. Identity is read from the first module (sticks are near-always identical) plus a
total `ModuleCount`.

## AMD PCIe gen/width unverified

`PcieLinkGen` and `PcieLinkWidth` on the **ADLX** path are implemented and now known to
execute correctly on AMD hardware, but have still never been seen returning a real link —
see [issue #3](https://github.com/Kurou-kun/NativeHardwareMonitor/issues/3). The NVIDIA/NVML
path is verified.

**First AMD data point (2026-10-17), on a Raphael iGPU.** The ADLX path was instrumented and
every call succeeds: `QueryInterface(IADLXGPU1)` returns `ADLX_OK`, `PCIBusType()` returns
`ADLX_OK` with bus type **`PCI`** (enum value 1 — *not* `PCIE`, which is 3), and
`PCIBusLaneWidth()` returns `ADLX_OK` with **0** lanes. So ADLX's answer for an on-die GPU is
"this is not a PCI Express device", the mapping correctly publishes nothing, and ADL2's PMLog
reading fills in behind it.

Three sources therefore disagree about the same device:

| source | reading |
|---|---|
| ADLX | no PCIe bus, 0 lanes |
| ADL2 (`ADL_PMLOG_BUS_SPEED` / `BUS_LANES`) | Gen 3, x16 |
| Windows `DEVPKEY_PciDevice_CurrentLinkSpeed` / `Width` | Gen 4, x16 |

On an integrated GPU, treat `PcieLinkGen` and `PcieLinkWidth` as **unreliable** — the device has
no real link to describe and each API invents a different answer. On a discrete card the NVIDIA
reading is verified; the AMD one still is not, which is what #3 is waiting for.

## Intel (IGCL) GPU — help verify

The entire Intel path (IGCL via `ControlLib.dll`) is implemented but **not yet
runtime-tested on Intel hardware** — neither of the author's machines has an Intel GPU. All
metrics in the IGCL column of the [Metrics Reference](Metrics-Reference) are provisional
until confirmed on an Arc/Xe GPU. Two known caveats even once verified: `EncoderUsage` and
`DecoderUsage` return the **same** value (IGCL reports media engines combined, no
encode/decode split), and `VbiosVersion` is often blank (Intel drivers frequently leave the
firmware version unpopulated). Where `ControlLib.dll` is absent (no Intel driver), the
provider simply reports no Intel device — other vendors are unaffected.

**Have an Intel Arc/Xe GPU? You can help confirm the readings:**

1. Add `Debug=2` to a GPU measure (the bundled `NHM/gpu.ini` already has it), or a
   minimal one:
   ```ini
   [MeasureIntelDump]
   Measure=Plugin
   Plugin=NativeHardwareMonitor
   Category=GPU
   Device=0        ; the Intel GPU's index — try 0, or 1/2 if you also have a dGPU
   Metric=Usage
   Debug=2
   ```
2. Refresh the skin and let it run a few seconds (so counter-based values like `Usage` /
   `Power` seed past the first tick).
3. Grab the file it writes: **`%TEMP%\NativeHardwareMonitor\GPU_dev0.txt`**
   (paste `%TEMP%` into Explorer's address bar). It lists every GPU metric with its value.
4. Open an issue with that file attached, plus your GPU model and driver version.

Values that read `-1 (unsupported)` are expected for sensors your GPU doesn't expose;
what's most useful is spotting anything that looks *wrong* (e.g. clocks or temps off by an
order of magnitude, or a metric stuck at `0`).

Since 2.2.9 each value is followed by the API that produced it — `CoreClock = 5.1e+08 [NVAPI]`
— so a report can say *which* provider is misbehaving rather than only that a number looks off.
If a value disagrees with another tool, that bracket is the first thing to quote.

## Ping specifics

- `Rtt` is milliseconds. On a timeout **or** an unresolved host it reads `9999` — a
  sentinel, not a real 9.999 s round-trip.
- `PacketLoss` is a percentage over recent samples.
- Ping ignores `Device=`. Each measure names a `Host=`; every distinct host becomes its own
  target with its own background poller, firing every `PingInterval` ms (default `1000`).
- An unresolvable host keeps being retried on the interval, so a name that resolves later
  starts reporting without a reload.

## Nothing shows up / measure is inert

- Confirm the DLL is at `%APPDATA%\Rainmeter\Plugins\NativeHardwareMonitor.dll` and you
  restarted Rainmeter after copying it.
- A `-2` means the category or metric name didn't parse. They're case-insensitive but must
  match a known value — check spelling against [Metrics Reference](Metrics-Reference).
- Set `Debug=1` on the measure and read the Rainmeter log (About → Log) to see whether it
  registered. It never logs metric values, only registration/init events.
