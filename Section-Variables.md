# Section Variables

*Since 2.1.0.*

A measure reads **one** metric. A skin that wants ten readings normally declares ten
measures. Section variables let one measure answer for all of them:

```ini
[NHM]
Measure=Plugin
Plugin=NativeHardwareMonitor

[MeterStats]
Meter=String
Text=[NHM:GPU(name)] — [NHM:GPU(temp)] °C — [NHM:CPU(usage,,0)] % — [NHM:GPU(count)] GPUs
DynamicVariables=1
```

That skin has **one** plugin measure. `[NHM]` is the measure's section name, so call it
whatever you like.

## Syntax

```
[<MeasureName>:<Category>(<Metric>[, <Device>[, <Decimals>]])]
```

| Argument | Required | Default | Notes |
|---|---|---|---|
| `Metric` | yes | — | Same names and [aliases](Metrics-Reference#short-names-aliases) as `Metric=` on a measure |
| `Device` | no | `0` | Same meaning as [`Device=`](Configuring-Measures#device--default-0) for that category |
| `Decimals` | no | up to `3`, trailing zeros trimmed | `0`–`15`. Ignored by string metrics |

One function per category — `GPU`, `CPU`, `Memory`, `Network`, `Storage`, `Ping`,
`Battery`, `System`, `Motherboard`, `Display` — so the category is the function name:

```ini
[NHM:GPU(temp)]              ; device 0
[NHM:GPU(temp, 1)]           ; device 1
[NHM:CPU(usage,, 0)]         ; device 0, rounded to a whole number
[NHM:Storage(readspeed, 2)]  ; third disk
[NHM:Display(count)]
```

An omitted middle argument is an empty string, which is why `[NHM:CPU(usage,,0)]`
still means device 0.

## The hub measure

A measure with **no `Category=`** exists only to host section variables. It has no
reading of its own — it reads `0` — and logs nothing:

```ini
[NHM]
Measure=Plugin
Plugin=NativeHardwareMonitor
```

A *wrong* `Category=` is still a configuration error: it warns in the log and reads `-2`.

Any measure can host section variables, including a normal one with a `Category=`. The
hub is just the tidy way to do it when the measure has no reading of its own to show.

**Ping** is the exception that still needs options on the measure: ping targets are
resolved from a host string, not a device index, so `Host=` and `PingInterval=` are read
from the measure that hosts the call.

```ini
[NHM]
Measure=Plugin
Plugin=NativeHardwareMonitor
Host=1.1.1.1
PingInterval=1000

[MeterPing]
Meter=String
Text=[NHM:Ping(rtt)] ms
DynamicVariables=1
```

## DynamicVariables

Rainmeter resolves section variables in **options** only when the section has
`DynamicVariables=1`. In **actions** it resolves them every time the action fires, so no
flag is needed there:

```ini
[Background]
Meter=Shape
Shape=Rectangle 0,0,200,100 | Fill Color 20,20,20,255
; no DynamicVariables needed for the section variable in the action
MouseScrollUpAction=[!SetVariable device "(Clamp(#device# + 1, 0, [NHM:GPU(count)] - 1))"][!UpdateMeter *][!Redraw]
DynamicVariables=1
```

This is also the robust way to switch devices at runtime. `[NHM:GPU(usage, #device#)]` on
a meter re-resolves on each update without reloading any measure.

## Rounding and scaling

**Rainmeter's own formatting cannot reach a section variable that calls a plugin, and no
syntax exists to make it.** `NumOfDecimals`, `AutoScale` and `Percentual` are meter options
that act on a *measure's value*; a section variable has already become text by the time the
meter sees it. Nor can you chain Rainmeter's section-variable modifiers onto the call —
`[NHM:GPU(vramused):/1048576]` is not valid, because Rainmeter hands the whole
`GPU(vramused):/1048576` selector to the plugin and substitutes whatever string comes back.
(`:%`, `:/1024`, `:MaxValue` and `,decimals` are parsed only on the branch that reads a
measure.)

So the plugin does the printing, and it deliberately prints **a bare number in the metric's
raw base unit** — bytes, hertz, bytes per second — because that is the one form a skin can
compute with. Scaling it here was built and removed in 2.2.8: it would have put unit and
locale decisions in the plugin, and a skin using section variables is already composing its
own text, where one division costs less than a formatting dialect.

### Decimals

Up to three decimals, trailing zeros trimmed:

| Call | Result |
|---|---|
| `[NHM:CPU(usage)]` | `13.69` |
| `[NHM:CPU(usage,,0)]` | `14` |
| `[NHM:CPU(usage,,15)]` | `13.690476190476` |
| `[NHM:GPU(usage)]` | `35` — whole numbers stay whole |
| `[NHM:GPU(vramused)]` | `3302912000` — byte counts stay exact, never exponent form |
| `[NHM:GPU(voltage)]` | `-1` — [sentinels](Quirks-and-Troubleshooting#value-semantics) pass through unchanged |

Pass `,,15` whenever a value feeds a formula or Lua and you want every digit.

### Scaling it yourself

In Lua, where a skin reading section variables usually already is:

```lua
local bytes = tonumber(SKIN:ReplaceVariables('[NHM:GPU("vramused",,15)]'))
local text  = string.format('%.1f GB', bytes / 1073741824)
```

Pass `,,15` whenever the number feeds arithmetic, and do not expect `tonumber` to survive
anything but a bare number: a string metric returns text and `tonumber` gives `nil`, while
`-1` arrives as the number `-1`, so test for it rather than printing it.

### Getting back to Rainmeter's formatting, if you need it

The plugin cannot hand Rainmeter a *number* here — a section-variable export returns
`LPCWSTR`, and the numeric channel (`Update()`'s `double`) belongs to a measure. But the
skin can parse the text back, and then every meter option applies again — `AutoScale`
included:

```ini
[MeasureVram]
Measure=Calc
Formula=[NHM:GPU(vramused)]
MinValue=0
MaxValue=8589934592
DynamicVariables=1

[Vram]
Meter=String
MeasureName=MeasureVram
Text=%1B
AutoScale=1
NumOfDecimals=1
```

That gives `2.4 GB`, and the same measure drives a `Bar` or a `Roundline` over the range.

Worth being honest about the trade: this is a measure again, so if you need one measure per
value anyway, declare the **plugin** measure instead — `Category=` / `Metric=` directly,
with no text round-trip. The `Calc` form earns its place only when you want the hub pattern
*and* something only Rainmeter can do, such as `Percentual` or a bar range.

**`DynamicVariables=1` on the `Calc` is mandatory.** Without it the formula keeps the number
it was parsed with when the skin loaded — a frozen reading, which looks like a plugin bug
and is not one.

## From Lua

`SKIN:ReplaceVariables` resolves section variables exactly as a meter option would, so a
script can read any metric without the skin declaring a measure for it:

```lua
function Update()
    local usage = tonumber(SKIN:ReplaceVariables('[NHM:GPU("usage",,15)]'))
    local name  = SKIN:ReplaceVariables('[NHM:GPU("name")]')
    local vram  = tonumber(SKIN:ReplaceVariables('[NHM:GPU("vramused")]'))

    print(name .. ' ' .. usage .. '% ' .. vram)
end
```

Compare with the per-measure form, which needs one measure declared in the skin for every
value the script touches:

```lua
local usage = SKIN:GetMeasure('Measure_Usage'):GetValue()
```

Both read the same snapshot and return the same numbers. `package/Skins/NHM/lua.ini`
in the repo runs the two side by side and logs them.

## Cost

Each distinct `category/metric/device` combination registers one internal handle the first
time it is read, and the handles are released with the measure. The background poller still
runs **once per category** no matter how many metrics a skin reads, so the saving over one
measure per metric is the measures themselves, not the hardware polling.

Reading a metric keeps its category polling until the skin unloads.

## Caveats

- **32-bit Rainmeter** gets `-1` from every call. The x86 build is a stub (the vendor SDKs
  are x64-only) and exports the same functions so a skin written for x64 still resolves
  instead of leaving the literal `[NHM:GPU(...)]` text in the meter.
- An unknown metric name logs an error **once** and then returns `-1` quietly, rather than
  repeating the error on every update.
- String metrics (`Name`, `DriverVersion`, `ThrottleReasons`, …) return their text and
  ignore `Decimals`. Unlike the measure path, this works in any meter, since the result is
  text before the meter ever sees it.
