# Metrics that will not ship

Some readings other tools show are not here, and will not be. This page says which, and why,
so the question does not have to be asked twice — and so a *no* can be told apart from a *not
on your hardware*, which is a different thing entirely (see [the last section](#a-metric-that-reads--1-on-your-machine-is-not-on-this-page)).

Everything below follows from one rule and some measurements.

## The rule

**No kernel driver, no service, no third-party dependency.** This plugin is a single user-mode
DLL that Rainmeter loads, and it installs nothing else, ever. That is the whole reason it
exists: everything else that reports CPU temperature or fan RPM on Windows does it by loading a
signed kernel driver (WinRing0 or a vendor's own) and running a service alongside it.

So the test for any proposed metric is not "is it useful" — it is "can a user-mode process read
it from an API the vendor already ships". Where the answer is no, the metric is out of scope
rather than pending.

## CPU die temperature and per-core voltage

**Out of scope, permanently.** Tctl/Tdie and real per-core voltage live in Model-Specific
Registers or in the vendor's SMU mailbox. Reading either needs ring 0. Every tool that shows
you a Ryzen or Core temperature — HWiNFO, LibreHardwareMonitor, Core Temp, Ryzen Master — is
loading a driver to do it.

`Category=CPU` `Metric=Voltage` does try `Win32_Processor.CurrentVoltage` over WMI, and on most
boards that field is a legacy placeholder, so it reads `-1`. That is a BIOS/WMI limitation, not
something a driverless fix can route around.

**One driverless route is still open and is not this one.** A machine whose firmware declares an
ACPI thermal zone exposes a *system* thermal zone through WMI, and some do: a reporter's HP
laptop reads 51.1 °C from `ACPI\ThermalZone\THRM_0` while the AM5 desktop this was investigated
on declares no zone at all. That is a chassis-level reading rather than a die sensor, and it is
tracked in [issue #6](https://github.com/Kurou-kun/NativeHardwareMonitor/issues/6) — including
the open question of whether it survives without administrator rights, which Rainmeter does not
have. If it ships it will be named for what it is, not as "CPU temperature".

`tools/cpu_temp_probe.ps1` in the repository runs every driverless route in one pass, so nobody
has to redo this by hand. Details and the measured results:
[No CPU temperature or real voltage without a driver](Quirks-and-Troubleshooting#no-cpu-temperature-or-real-voltage-without-a-driver).

## Motherboard fan speeds, board voltage rails, chassis sensors

**Out of scope, same reason.** Those sensors hang off a Super I/O chip (Nuvoton, ITE) reached
over ISA/LPC port I/O — ring 0 again, through the same drivers. `Category=Motherboard` is
therefore board and BIOS *identity* only (`Manufacturer`, `Product`, `BiosVersion`, …), all
strings, and its numeric side always reads `-1`. That is the shape it will keep.

GPU fan speed is the exception that proves the rule: it ships, because the vendor SDKs expose it
to user mode on the card itself.

## GPU temperature, power, voltage and fan where no vendor SDK is present

Windows' own GPU counters (`GPU Engine`, `GPU Adapter Memory`) plus DXGI supply **`Usage`,
`VramUsed` and `VramTotal`** and nothing else — those three work on any card, including one
whose SDK is missing or too old. Temperature, power, voltage and fan have no Windows-side source
at all without a kernel driver, so on a machine with no NVML/NVAPI, no ADLX/ADL2 and no IGCL
they stay `-1`.

The fix there is a working driver, not plugin code. For AMD specifically,
[AMD without ADLX](AMD-without-ADLX) measures exactly what an older driver still answers.

## `EffectiveClock` on AMD and Intel

**NVIDIA-only, and that is not a gap.** `EffectiveClock` is a figure the NVIDIA GPU itself
measures over an interval (NVML's graphics clock, the sensor HWiNFO calls *GPU Effective
Clock*). Neither other vendor exposes one:

- **AMD** — every clock in the PMLog telemetry block is instantaneous. Measured on a Raphael
  iGPU, the complete supported set is 17 sensors: `CLK_GFXCLK`, `CLK_MEMCLK`, `CLK_SOCCLK`,
  `CLK_VCNCLK`, `INFO_ACTIVITY_GFX`, voltages, currents, powers, two temperatures, the
  throttler status and the bus width. No averaged clock among them, and ADLX's `GPUClockSpeed()`
  returns the same instantaneous number. Run `tools/adl2_probe.py` to see your own driver's set.
- **Intel** — `ctl_freq_state_t.efficient` looks like the answer and is not: it is *"the
  efficient minimum frequency"*, a power-efficiency operating point, not a measurement over
  time. Mapping it to `EffectiveClock` would mislabel it.

**Why not compute one?** HWiNFO's AMD "effective clock" is its own arithmetic — roughly clock ×
busy ratio — and `INFO_ACTIVITY_GFX` means we could do the same. We don't, for two reasons.
Multiplying *this tick's* clock by *this tick's* activity is not the average of the clock over
the interval: at idle it collapses to `0` while the domain is genuinely running at 600 MHz. And
publishing our arithmetic under the same name as NVIDIA's hardware measurement would put two
different quantities behind one metric, which is the mistake the
[clock selection](Metrics-Reference#coreclock-vs-effectiveclock-nvidia-since-223) was changed to
stop making.

A skin that wants the derived figure can have it in one line, and own the definition:

```ini
[MeasureActivityWeightedClock]
Measure=Calc
Formula=([NHM:GPU(clock)] * [NHM:GPU(usage)] / 100)
DynamicVariables=1
```

## Reading another monitoring tool's data

**Out of scope.** HWiNFO, LibreHardwareMonitor and MSI Afterburner all publish their sensor
readings in shared memory, and reading those would be easy. It would also mean every "driverless"
number here came from a tool that does ship a kernel driver, and that the plugin silently stopped
working when that tool was closed. If you are already running one of those, use its own Rainmeter
plugin — it will be more complete than this one.

## A metric that reads `-1` on your machine is not on this page

Everything above is a decision. A `-1` usually is not: it means the sensor is absent on your
hardware, or the SDK is missing, or the first gather has not landed yet. Tell those apart before
assuming something is refused:

- **`Metric=ProviderStatus`** (any category) — `1` provider up and gathering, `0` not up yet,
  `-1` no provider on this machine at all.
- **A `Debug=2` dump** names the API behind every value, so you can see which provider answered
  and which one returned nothing. See [Debug](Configuring-Measures#debug--default-0).
- The per-vendor support tables in [Metrics Reference](Metrics-Reference) mark genuine SDK and
  hardware ceilings.

And if your hardware answers something this page calls unavailable — an AMD APU whose driver
marks PMLog sensor 32 (`TEMPERATURE_CPU`) supported, say — that is worth an issue. These
conclusions are measurements on specific machines, and a machine that disagrees changes them.
