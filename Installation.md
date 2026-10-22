# Installation

Two ways in: drop in a prebuilt DLL, or build it yourself.

## Requirements

- Windows 10/11, **x64**
- [Rainmeter](https://www.rainmeter.net/) (64-bit — the only edition)
- NVIDIA GPU metrics: NVML/NVAPI ship with the GeForce/Studio driver — nothing extra
- AMD GPU metrics: ADLX/ADL2 ship with the Adrenalin driver — nothing extra
- Intel GPU metrics: IGCL (`ControlLib.dll`) ships with the Arc/Xe driver — nothing extra
- **No** kernel driver, **no** service, **no** elevated install. It's one DLL.

## Option A — drop in the DLL

1. Get `NativeHardwareMonitor.dll` (a release download, or your own build).
2. Copy it into `%APPDATA%\Rainmeter\Plugins\`
   (`C:\Users\<you>\AppData\Roaming\Rainmeter\Plugins\`).
3. Restart Rainmeter.
4. Reference it from any measure with `Plugin=NativeHardwareMonitor`.

That's the whole install. The plugin loads on demand when a skin uses it.

## Option A2 — install the .rmskin package

A release `.rmskin` carries both architecture DLLs and the `NHM` skins, and
puts a copy of the plugin in `@Vault` for later reuse. It opens **`NHM\overview\overview.ini`**
when it finishes — one panel with CPU, memory, GPU, network and drive at a glance.

The per-category skins show every metric the plugin exposes, with `Debug=2` set, and are what to
open when something needs diagnosing. **Each is its own config in its own folder**, so any number
of them can run at the same time:

```
Skins\NHM\
    @Resources\Styles.inc      one palette and style set, shared by all of them
    @Resources\lua_test.lua
    overview\overview.ini
    gpu\gpu.ini
    cpu\cpu.ini
    network\network.ini
    ...
```

Before 2.3.1 they were variants of a single `NHM` config, which meant Rainmeter would only run
one at a time — opening `cpu.ini` closed `gpu.ini`. Upgrading needs no cleanup: the installer
moves the existing `Skins\NHM` aside to `Skins\@Backup\NHM` and installs a fresh one, so the old
flat `.ini` files do not linger (the next install replaces that backup). Since 2.2.9 `gpu.ini`, `cpu.ini` and `network.ini` start with
a variable — `device=0`, and `adapter=0` for the network one — that every measure in the file
reads, so pointing the whole skin at a second GPU, a different CPU core or another adapter is
one edit and a refresh. (`display.ini` instead shows two monitors side by side on purpose.) **Close Rainmeter first** — the
installer cannot overwrite a plugin that a loaded skin is using, and it quits partway
through if it tries. See
[Installing over a plugin that is in use](Quirks-and-Troubleshooting#installing-over-a-plugin-that-is-in-use).

Build the package yourself from a clone with:

```powershell
# after building both platforms
.\tools\build-package.ps1
```

## Option B — build from source

**Toolchain:** Visual Studio 2022, C++17, x64. No CMake — MSBuild against the `.vcxproj` directly.

```powershell
# from the repo root
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe" `
  NativeHardwareMonitor.vcxproj /p:Configuration=Release /p:Platform=x64
```

> The VS2022 install folder here is literally named `18`, not `2022`. If your path
> differs, find it with
> `& "C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe" -latest -property installationPath`.

- **Output:** `x64\Release\NativeHardwareMonitor.dll`
- **Post-build:** the project auto-copies the DLL to `%APPDATA%\Rainmeter\Plugins\` with a plain `copy /Y`.
- **Links against:** `sdk\rainmeter\API\x64\Rainmeter.lib`, `advapi32.lib`, `psapi.lib`, `iphlpapi.lib`.

### Deploying over a running Rainmeter

Rainmeter keeps the DLL loaded, so the post-build copy fails with *"file in use"* while
it's running. Stop it, build, restart:

```powershell
Stop-Process -Name Rainmeter -Force
# ...run the MSBuild command above...
Start-Process "$env:ProgramFiles\Rainmeter\Rainmeter.exe"
```

## Vendored SDKs

Everything needed to build is already in `sdk/` — nothing to fetch.

| Dir | Library | Role |
|---|---|---|
| `sdk/rainmeter/` | Rainmeter plugin SDK | `RainmeterAPI.h` + `Rainmeter.lib` |
| `sdk/nvml/` | NVIDIA Management Library | Primary NVIDIA GPU metrics |
| `sdk/nvapi/` | NVIDIA API | NVIDIA fallback |
| `sdk/adlx/` | AMD Display Library eXtended | Primary AMD GPU metrics |
| `sdk/adl/` | AMD Display Library | Legacy AMD fallback |
| `sdk/igcl/` | Intel Graphics Control Library | Intel GPU metrics |

Next: **[Configuring Measures](Configuring-Measures)**.
