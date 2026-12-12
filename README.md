# vmtools - VMware Tools Installer & Updater

```powershell
irm https://andrewpayne68.github.io/vmtools | iex
```

Run it inside a Windows virtual machine on VMware ESXi / vSphere, Workstation, Fusion or Player. It works out which VMware Tools suits that Windows and that VMware product, then downloads it from [packages.vmware.com](https://packages.vmware.com/tools/releases/) and installs or updates it.

It elevates itself if needed (UAC prompt, then continues in an admin Windows Terminal tab), shows what it found, and opens a menu:

```
  Computer:     SERVER2022-VM1
  Windows:      Windows Server 2022 Standard 21H2  (build 20348.2849, x64)
  Platform:     VMware ESX 8.0.3 build-25205845  (reported by the host)
  Installed:    VMware Tools 12.5.4 build 24964629  (service Running)
  Recommended:  VMware Tools 13.1.10 build 25901045
  Installer:    VMware-tools-13.1.10-25901045-x64.exe

  Update available: 12.5.4 -> 13.1.10

  VMWARE TOOLS MENU
  ---------------------------------------------------------------
    1  Install or Update VMware Tools (recommended version)
    2  VMware Tools Status and Recommendation
    3  Install a Specific Version
    4  Download Installer or ISO Only
    5  Check Prerequisites
    6  Uninstall VMware Tools
    7  Add 'vmtools' Command

    r  Reboot
    q  Quit
```

## Which version it recommends

It reads the list of releases from packages.vmware.com each time, so "latest" is always current. It then picks the newest release that suits this Windows and CPU:

| Windows | Recommended | Why |
|---|---|---|
| 64-bit Windows 7 SP1 / Server 2008 R2 SP1 and later (8, 8.1, 10, 11, Server 2012-2025) | Latest (13.x) | Supported by the current release |
| 32-bit Windows 7 SP1 and later | Newest 12.4.x | 12.5 and 13.x have 64-bit installers only |
| Windows 11 on Arm | Latest Arm installer | |
| Windows Vista / Server 2008 | Newest 11.0.x | 11.1 dropped them |
| Windows XP / Server 2003 | Newest 10.0.x | 10.1 dropped them |
| Windows 7 / 2008 R2 without SP1 | None | Install SP1 first |

For a Windows type it hasn't seen yet, it looks back through older releases until it finds one with a Windows installer for that CPU (x64, x86 or Arm).

## ESXi or Workstation

It works out which VMware product the VM runs on:

1. If VMware Tools is already installed, it asks the host (`VMwareToolboxCmd stat raw text session`), which gives the exact product and version, for example *VMware ESX 8.0.3 build-25205845*.
2. Otherwise it reads the VM's BIOS UUID. ESXi VMs get one starting `42`, and Workstation, Fusion and Player VMs one starting `56 4d`. This is shown as "likely".

The version it recommends is the same on both. Each product gets its own notes:

- **ESXi:** the Tools from packages.vmware.com are usually newer than the copy bundled with your host. That's supported; vCenter may show the VM's Tools as *Guest Managed* or newer than the host's. On ESXi 8.0.3 or later with a vTPM, use 13.1.0 or later: older Tools have SHA-1 signed EFI drivers that can be blocked.
- **Workstation / Fusion / Player:** this replaces the copy that *VM > Install VMware Tools* offers, which is often older.

On a PC that isn't a VMware VM, it says so and doesn't install anything (VMware's setup refuses anyway).

## 1. Install or Update VMware Tools

1. Shows what's installed and the recommended version, then checks the prerequisites (below).
2. Asks before it changes anything. If the recommended version is already installed, it just says so.
3. Downloads the installer with a progress bar (percent, MB done / total, speed).
4. Checks the installer's digital signature is valid and from VMware or Broadcom. If it isn't, nothing is run.
5. Installs with Windows Installer's own progress bar and no questions (`/s /v"/qb-! REBOOT=R"`), while the console shows the elapsed time and the current step (for example *Copying new files*). The network adapter and display drivers are updated, so the network can drop for a few seconds and RDP may reconnect. The install carries on regardless.
6. Waits until setup has really finished. VMware's `setup.exe` is only a launcher: it starts the real setup and exits within a second or two, so vmtools waits for everything it started and for Windows Installer to go idle.
7. Checks Windows' installed-apps list to confirm the new version is really installed, rather than trusting the exit code. If it failed, it shows the reason from the logs and keeps them in `C:\ProgramData\vmtools\`.
8. Asks **Restart now? (Y/n)** when a restart is needed, which it usually is: the new drivers load after it.

With `-Install` (no menu) it installs fully silently (`/qn`) and doesn't ask about restarting; add `-AutoReboot` to restart after 15 s.

VMware's setup doesn't downgrade. If a newer version than the recommended one is installed, it says so and suggests option 6 first.

## 3. Install a Specific Version

Lists the releases that suit this Windows (newest first) and installs the one you type, for example `12.5.4`. Useful to match the version your other VMs run.

## 4. Download Installer or ISO Only

Saves to your Downloads folder without installing:

- `e` the installer for this PC (`.exe`, signature checked)
- `i` the Windows ISO image: mount it in another VM, or upload it to an ESXi datastore

## 5. Check Prerequisites

| Check | When |
|---|---|
| KB4474419 (SHA-2 code signing) | Windows 7 / Server 2008 R2. Monthly rollups from September 2019 or later already include it. |
| KB2919355 | Windows 8.1 / Server 2012 R2 |
| Visual C++ 2015-2022 runtime 14.40.33816 or later | 13.x. Setup normally installs it itself; if setup fails, it shows the Microsoft download link. |
| No Windows restart pending | Always. Restarting first avoids failed driver installs. |

## 6. Uninstall VMware Tools

Asks first (the VM loses its VMware display, mouse and VMXNET3 network drivers until Tools is reinstalled), then removes it silently with Windows Installer.

## 7. Add 'vmtools' Command

Adds a small `vmtools` function to your PowerShell 7 and Windows PowerShell profiles, so from then on you just type:

```powershell
vmtools
```

It always runs the latest version from GitHub Pages. Existing profiles are backed up first (`*.bak-<date>`), and running option 7 again doesn't add a second copy.

## Options

These skip the menu:

```powershell
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -ListOnly
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install -AutoReboot
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install -Version 12.5.4
```

| Option | Meaning |
|---|---|
| `-ListOnly` | Show what's installed, the platform and the recommended version. Changes nothing, doesn't need admin. |
| `-Install` | Install or update to the recommended version without prompting |
| `-Version <x.y.z>` | With `-Install`: use this release instead |
| `-Interactive` | Run VMware's own setup wizard instead of a silent install |
| `-AutoReboot` | Restart after 15 s if the install needs it |
| `-Force` | Reinstall even if already up to date |

`-Install` makes it easy to update many VMs, for example with `Invoke-Command`.

## How it's hosted

GitHub Pages serves `index.html`, which is an exact copy of `vmtools.ps1` (Pages serves `.ps1` files as downloads, which `irm` handles badly). After editing `vmtools.ps1`, copy it over `index.html` before committing:

```powershell
Copy-Item vmtools.ps1 index.html
```

Works in Windows PowerShell 5.1 and PowerShell 7+.
