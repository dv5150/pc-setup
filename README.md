# Laptop Setup

## Gear

- MSI Vector 16 HX (i7-14700HX + RTX 4080 175W)
- LG UltraGear 27GR83Q-B @ 240Hz
- Durgod Taurus K310 (Cherry MX2A Silent Red)
- Zowie FK2-C @ 1600 DPI, 1000 Hz (28.86 cm / 360)
- AKG K712 Pro
- Focusrite Scarlett 2i2 Anniversary Edition

## BIOS

- Enable undervolting:
  - Unlock overclocking
  - Unlock undervolting
  - Unlock CFG

- Fix PCH temperature:
  - Reduce DMI Link Speed to slowest possible value
  - Set PCI Express Root Port #1 and #3 speed to Gen 1
  - Set PCI Express Root Port #2 speed to Gen 3
  - Set all other enabled PCI Express ports' speed to Gen 1

## Windows 11

- Install Windows -> Time and currency format -> English (World)
- Install Windows updates -> reboot -> repeat
- Disable `Memory Integrity`, `Kernel-mode Hardware-enforced Stack Protection`, `Local Security Authority Protection` and `Microsoft Vulnerable Driver Blocklist`
- Use ChrisTitus Windows 11 tool to optimize stuff (Run PowerShell as admin): `iwr -useb https://christitus.com/win | iex`
- Uninstall NVidia driver with `Display Driver Uninstaller` if there's any
- Install NVidia driver with `NVCleanstall`
- Disable NVidia Audio Driver in device manager
- Install `ThrottleStop`, `MSI Afterburner`, `RivaTuner Statistics Server`, `ProcessLasso` and `Revo Uninstaller`
- Unpark CPU cores
- Disable HPET
- Set Timer Resolution to 0.5ms
- Set `Win32PrioritySeparation` to `0x24`
- Disable ingame app overlays
- Disable hardware acceleration in all applications

## ThrottleStop

- FIVR
  - P Cores @ 4.0 GHz
  - E Cores @ 3.0 GH
  - Undervolt [ CPU Core / CPU P Cache / CPU E Cache ] @ -139.6 mV
  - Undervolt [ Intel GPU ] @ -49.8 mV
  - Undervolt [ System Agent ] @ -40.0 mV
  - CPU Core IccMax @ 215.00 A
  - CPU P Cache - Cache Ratio: 40
  - Cache Ratio: Min 35 / Max 40

- TPL
  - Long power 45W Clamp
  - Short power 45W Clamp

## MSI Afterburner

- 2100MHz @ 825mV

## RivaTuner

- DO NOT USE SUCH TOOLS TO CAP FPS AS IT ADDS INPUT LAG, USE THE INGAME FPS LIMITER INSTEAD

## NVidia Control Panel

`Adjust image settings with preview`

1. Apply performance preset
2. Use the advanced 3D image settings
3. Click "take me there"

`Manage 3D Settings`

- Low latency mode: Ultra
- G-Sync: Off
- Vertical sync: Off
- Background frame rate: 30 FPS
- Max frame rate: Off
- Power management: Normal
- Texture filtering - Negative LOD bias: Allow
- Texture filtering - Quality: High performance

## Overwatch

- Set all graphics settings to lowest quality (off, where possible), then raise graphics until the GPU boosts enough
- Set Reduce Buffering to ON
- Use Exclusive Fullscreen mode
- Max frame rate: 240
- V-Sync: OFF
- NVidia Reflex: Enabled + Boost
- Use `ProcessLasso` to set high CPU priority on Overwatch.exe
- Use `ProcessLasso` to remove Overwatch.exe from CPU core #0

## Fix VST popping:

- `powercfg /powerthrottling disable /path "C:\Program Files\REAPER (x64)\reaper.exe"`
- `powercfg /powerthrottling disable /path "C:\Program Files\Arobas Music\Guitar Pro 8\GuitarPro.exe"`
- Use `ProcessLasso` to set CPU affinity (4 cores) and High I/O priority on Reaper and Guitar Pro
- Use `PowerSettingsExplorer` to disable `Processor Idle Demote Threshold` and `Processor Idle Promote Threshold`
