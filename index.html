<#
    vmtools.ps1 - VMware Tools Installer & Updater

    Quick start (paste into an admin or normal PowerShell / Terminal inside the VM):
        irm https://andrewpayne68.github.io/vmtools | iex
    The VMWARE TOOLS MENU then offers:
        1) Install or Update VMware Tools (recommended version)
        2) VMware Tools Status and Recommendation
        3) Install a Specific Version
        4) Download Installer or ISO Only
        5) Check Prerequisites
        6) Uninstall VMware Tools
        7) Add 'vmtools' Command (then just type vmtools)
        r) Reboot   q) Quit

    With options (skip the menu):
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -ListOnly
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install -AutoReboot
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/vmtools))) -Install -Version 12.5.4

    Options:
        -ListOnly        Show what's installed, the platform (ESXi / Workstation) and the
                         recommended version. Changes nothing, doesn't need admin.
        -Install         Install or update to the recommended version without prompting.
        -Version <x.y.z> Use this release instead of the recommended one (with -Install).
        -Interactive     Run VMware's own setup wizard instead of a silent install.
        -AutoReboot      Restart after 15 s if the install needs it.
        -Force           Reinstall even if already up to date.

    Downloads from https://packages.vmware.com/tools/releases/ and checks the installer's
    VMware/Broadcom digital signature before running it. Works in Windows PowerShell 5.1
    and PowerShell 7+.
#>

function Invoke-VMToolsCli {
    [CmdletBinding()]
    param(
        [switch]$ListOnly,
        [switch]$Install,
        [string]$Version,
        [switch]$Interactive,
        [switch]$AutoReboot,
        [switch]$Force
    )

    $ErrorActionPreference = 'Stop'
    $vmUrl   = 'https://andrewpayne68.github.io/vmtools'
    $baseUrl = 'https://packages.vmware.com/tools/releases/'
    $FULL  = [string][char]0x2588
    $LIGHT = [string][char]0x2591
    $spin  = '|', '/', '-', '\'
    if ($Version -and $Version -notmatch '^\d+\.\d+\.\d+$') {
        Write-Host "  -Version must look like 13.1.10 (major.minor.patch)." -ForegroundColor Red
        return
    }
    try { [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12 } catch { }

    # ------------------------------------------------------------ helpers
    function Write-Line([string]$Text = '', [ConsoleColor]$Color = 'Gray', [switch]$NoNewline) {
        Write-Host $Text -ForegroundColor $Color -NoNewline:$NoNewline
    }
    function Get-ConsoleWidth {
        try { [Math]::Max(60, $Host.UI.RawUI.WindowSize.Width) } catch { 100 }
    }
    function Format-Size([double]$Bytes) {
        if ($Bytes -le 0) { return '-' }
        $units = 'B', 'KB', 'MB', 'GB'
        $i = 0
        while ($Bytes -ge 1024 -and $i -lt $units.Count - 1) { $Bytes /= 1024; $i++ }
        if ($i -eq 0) { return '{0:N0} {1}' -f $Bytes, $units[$i] }
        '{0:N1} {1}' -f $Bytes, $units[$i]
    }
    function Format-Elapsed([TimeSpan]$t) {
        if ($t.TotalHours -ge 1) { return $t.ToString('h\:mm\:ss') }
        $t.ToString('mm\:ss')
    }
    function Limit-Text([string]$s, [int]$max) {
        if ($s.Length -le $max) { return $s }
        $s.Substring(0, [Math]::Max(1, $max - 3)) + '...'
    }
    function Write-Status([string]$Text, [ConsoleColor]$Color = 'Cyan') {
        $w = (Get-ConsoleWidth) - 1
        $Text = Limit-Text $Text $w
        Write-Host ("`r" + $Text.PadRight($w)) -NoNewline -ForegroundColor $Color
    }
    function Get-Bar([double]$Pct, [int]$Width = 28) {
        $Pct = [Math]::Min([double]100, [Math]::Max([double]0, $Pct))
        $n = [int][Math]::Round($Pct / 100 * $Width)
        ($FULL * $n) + ($LIGHT * ($Width - $n))
    }
    # Word-wraps text to the window, indenting the continuation lines.
    function Write-Wrapped([string]$Text, [string]$First = '  ', [string]$Rest = '  ', [ConsoleColor]$Color = 'Gray') {
        $max = [Math]::Max(30, (Get-ConsoleWidth) - 2)
        $line = $First
        foreach ($word in ($Text -split '\s+' | Where-Object { $_ })) {
            if ($line.Trim() -and ($line.Length + 1 + $word.Length) -gt $max) { Write-Line $line.TrimEnd() $Color; $line = $Rest }
            $line += $(if ($line.EndsWith(' ')) { '' } else { ' ' }) + $word
        }
        if ($line.Trim()) { Write-Line $line.TrimEnd() $Color }
    }
    function Write-Heading([string]$Text) { Write-Line ("  {0}" -f $Text.ToUpper()) Green; Write-Line }
    function Write-Field([string]$Name, [string]$Value, [ConsoleColor]$Color = 'White') {
        Write-Line ('  {0,-14}' -f "$Name`:") DarkGray -NoNewline
        Write-Line $Value $Color
    }
    function Read-YesNo([string]$Question, [bool]$Default = $true) {
        $hint = if ($Default) { '(Y/n)' } else { '(y/N)' }
        $a = ([string](Read-Host ("  {0} {1}" -f $Question, $hint))).Trim()
        if (-not $a) { return $Default }
        $a -match '^(y|yes)$'
    }

    # ------------------------------------------------------------ elevation
    $isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
        [Security.Principal.WindowsBuiltInRole]::Administrator)

    if (-not $isAdmin -and -not $ListOnly) {
        Write-Line 'Administrator rights are needed to install VMware Tools - relaunching elevated...' Yellow
        $tmp = Join-Path $env:TEMP 'vmtools-cli.ps1'
        $self = "function Invoke-VMToolsCli {`n$(${function:Invoke-VMToolsCli})`n}`nInvoke-VMToolsCli @args`n"
        Set-Content -Path $tmp -Value $self -Encoding UTF8
        $argList = @('-ExecutionPolicy', 'Bypass', '-NoExit', '-File', "`"$tmp`"")
        if ($Install)     { $argList += '-Install' }
        if ($Version)     { $argList += '-Version'; $argList += $Version }
        if ($Interactive) { $argList += '-Interactive' }
        if ($AutoReboot)  { $argList += '-AutoReboot' }
        if ($Force)       { $argList += '-Force' }
        $exe = (Get-Process -Id $PID).Path
        if ($exe -like '*\Program Files\WindowsApps\*') {
            $alias = Get-Command (Split-Path $exe -Leaf) -ErrorAction SilentlyContinue
            if ($alias) { $exe = $alias.Source }
        }
        $wt = Get-Command wt.exe -ErrorAction SilentlyContinue
        $cancelled = $false
        $launched  = $false
        if ($wt) {
            $wtArgs = @('new-tab', '--title', '"VMware Tools"', "`"$exe`"") + $argList
            try {
                Start-Process -FilePath $wt.Source -Verb RunAs -ArgumentList $wtArgs | Out-Null
                $launched = $true
            } catch {
                if ($_.Exception.InnerException.NativeErrorCode -eq 1223 -or $_.Exception.NativeErrorCode -eq 1223) { $cancelled = $true }
            }
        }
        if (-not $launched -and -not $cancelled) {
            try {
                Start-Process -FilePath $exe -Verb RunAs -ArgumentList $argList | Out-Null
                $launched = $true
            } catch { $cancelled = $true }
        }
        if ($launched) { Write-Line 'Continuing in the new administrator window.' Green }
        else { Write-Line 'Elevation was cancelled. Run PowerShell as administrator, or use -ListOnly.' Red }
        return
    }

    # ================================================================ DETECTION
    # Windows version, CPU architecture and whether this is a VMware VM (and on which product).
    function Get-SystemProfile {
        $os   = Get-CimInstance Win32_OperatingSystem
        $cs   = Get-CimInstance Win32_ComputerSystem
        $bios = Get-CimInstance Win32_BIOS
        $cv   = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -ErrorAction SilentlyContinue
        $ver  = [version]$os.Version
        $cpu  = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
        $arch = switch ($cpu) { 'AMD64' { 'x64' } 'ARM64' { 'arm64' } default { 'x86' } }
        $release = if ($cv -and $cv.PSObject.Properties['DisplayVersion']) { $cv.DisplayVersion }
                   elseif ($cv -and $cv.PSObject.Properties['ReleaseId']) { $cv.ReleaseId } else { '' }
        $ubr = if ($cv -and $cv.PSObject.Properties['UBR']) { ".$($cv.UBR)" } else { '' }
        $caption = "$($os.Caption)".Trim() -replace '^Microsoft\s+', ''
        # Windows 11 still reports "Windows 10" in some places; the build number settles it.
        if ($ver.Major -eq 10 -and $ver.Build -ge 22000 -and $os.ProductType -eq 1) { $caption = $caption -replace 'Windows 10', 'Windows 11' }
        $isVMware = ("$($cs.Manufacturer) $($cs.Model) $($bios.SerialNumber)" -match 'VMware')
        [pscustomobject]@{
            ComputerName = $env:COMPUTERNAME
            Caption      = $caption
            Release      = $release
            Version      = $ver
            BuildText    = "$($ver.Build)$ubr"
            Arch         = $arch
            IsServer     = ($os.ProductType -ne 1)
            SPMajor      = [int]$os.ServicePackMajorVersion
            Manufacturer = "$($cs.Manufacturer)".Trim()
            Model        = "$($cs.Model)".Trim()
            Serial       = "$($bios.SerialNumber)".Trim()
            IsVMware     = $isVMware
        }
    }

    # The installed VMware Tools (if any), from Windows' installed-apps list.
    function Get-InstalledTools {
        $keys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
        $e = Get-ItemProperty $keys -ErrorAction SilentlyContinue |
             Where-Object { "$($_.DisplayName)" -eq 'VMware Tools' } | Select-Object -First 1
        $path = $null
        try { $path = (Get-ItemProperty 'HKLM:\SOFTWARE\VMware, Inc.\VMware Tools' -ErrorAction Stop).InstallPath } catch { }
        if (-not $path) { $path = Join-Path $env:ProgramFiles 'VMware\VMware Tools' }
        $svc = Get-Service vmtools -ErrorAction SilentlyContinue
        if (-not $e) { return $null }
        $v = $null; $build = ''
        if ("$($e.DisplayVersion)" -match '^(\d+)\.(\d+)\.(\d+)(?:\.(\d+))?') {
            $v = [version]("{0}.{1}.{2}" -f $Matches[1], $Matches[2], $Matches[3]); $build = $Matches[4]
        }
        # Windows lists 13.x as e.g. 13.1.10.0, so ask VMware Tools for the real build number
        # ("13.1.10.xxxxx (build-25901045)").
        if (-not $build -or $build -eq '0') {
            $build = ''
            foreach ($exe in 'vmtoolsd.exe', 'VMwareToolboxCmd.exe') {
                $fp = Join-Path $path $exe
                if ($build -or -not (Test-Path -LiteralPath $fp)) { continue }
                try {
                    $vi = (Get-Item -LiteralPath $fp).VersionInfo
                    if ("$($vi.ProductVersion) $($vi.FileVersion)" -match 'build-?\s*(\d{6,})') { $build = $Matches[1] }
                } catch { }
            }
            if (-not $build) {
                $tb = Join-Path $path 'VMwareToolboxCmd.exe'
                if (Test-Path -LiteralPath $tb) {
                    try { $o = (& $tb -v 2>&1) -join ' '; if ($o -match 'build-?\s*(\d{6,})') { $build = $Matches[1] } } catch { }
                }
            }
        }
        [pscustomobject]@{
            Version     = $v
            Build       = $build
            DisplayText = "$($e.DisplayVersion)"
            ProductCode = $e.PSChildName
            Path        = $path
            Service     = if ($svc) { "$($svc.Status)" } else { 'not found' }
        }
    }

    # ESXi or Workstation/Fusion/Player? First ask the host through VMware Tools (exact), then
    # fall back to the BIOS serial: ESXi VMs get a UUID starting 42, the desktop products 56 4d.
    function Get-VMwarePlatform($sys, $tools) {
        if (-not $sys.IsVMware) {
            return [pscustomobject]@{ Kind = 'None'; Name = "Not a VMware VM ($($sys.Manufacturer) $($sys.Model))"; Source = '' }
        }
        if ($tools -and $tools.Path) {
            $tb = Join-Path $tools.Path 'VMwareToolboxCmd.exe'
            if (Test-Path -LiteralPath $tb) {
                try {
                    $out = (& $tb stat raw text session 2>$null) -join "`n"
                    if ($out -match 'VMware\s+ESXi?[^\r\n"]*') {
                        return [pscustomobject]@{ Kind = 'ESXi'; Name = $Matches[0].Trim(); Source = 'reported by the host' }
                    }
                    if ($out -match 'VMware\s+(Workstation|Fusion|Player)[^\r\n"]*') {
                        return [pscustomobject]@{ Kind = 'Workstation'; Name = $Matches[0].Trim(); Source = 'reported by the host' }
                    }
                } catch { }
            }
        }
        if ($sys.Serial -match '^VMware-42') {
            return [pscustomobject]@{ Kind = 'ESXi'; Name = 'VMware ESXi / vSphere'; Source = 'likely - from the VM''s BIOS UUID' }
        }
        if ($sys.Serial -match '^VMware-56\s*4d') {
            return [pscustomobject]@{ Kind = 'Workstation'; Name = 'VMware Workstation / Fusion / Player'; Source = 'likely - from the VM''s BIOS UUID' }
        }
        [pscustomobject]@{ Kind = 'Unknown'; Name = 'VMware (product not identified)'; Source = '' }
    }

    # ================================================================ RECOMMENDATION
    # Which VMware Tools line suits this Windows, from VMware's release notes:
    #  - 64-bit Windows 7 SP1 / Server 2008 R2 SP1 and later: the latest release (13.x).
    #  - 32-bit Windows 7 SP1 and later: 12.4.x, the last line with a 32-bit installer.
    #  - Windows 11 on Arm: the latest Arm installer.
    #  - Vista / Server 2008: 11.0.x (11.1 dropped them).  XP / Server 2003: 10.0.x (10.1 dropped them).
    function Get-Recommendation($sys, $platform) {
        $v = $sys.Version
        $r = [pscustomobject]@{
            Supported    = $true
            Arch         = $sys.Arch
            Below        = $null        # newest release must be lower than this
            Line         = 'latest'
            Reason       = ''
            Prereqs      = @()
            Notes        = @()
        }
        $nt = $v.Major * 10 + $v.Minor   # 61 = 7/2008 R2, 62 = 8/2012, 63 = 8.1/2012 R2, 100 = 10/11/2016+
        if ($sys.Arch -eq 'arm64') {
            if ($v.Major -ge 10 -and $v.Build -ge 22000) { $r.Reason = 'Windows 11 on Arm: the latest Arm build of VMware Tools.' }
            else { $r.Supported = $false; $r.Reason = 'VMware Tools for Arm needs Windows 11 Arm 64-bit or later.' }
        }
        elseif ($nt -lt 60) {
            $r.Below = [version]'10.1.0'; $r.Line = '10.0.x'
            $r.Reason = 'Windows XP / Server 2003: VMware Tools 10.0.x is the last line that supports them.'
        }
        elseif ($nt -eq 60) {
            $r.Below = [version]'11.1.0'; $r.Line = '11.0.x'
            $r.Reason = 'Windows Vista / Server 2008: VMware Tools 11.0.x is the last line that supports them.'
        }
        elseif ($nt -eq 61 -and $sys.SPMajor -lt 1) {
            $r.Supported = $false
            $r.Reason = 'Windows 7 / Server 2008 R2 needs Service Pack 1 before current VMware Tools will install.'
        }
        elseif ($sys.Arch -eq 'x86') {
            $r.Below = [version]'12.5.0'; $r.Line = '12.4.x'
            $r.Reason = '32-bit Windows: VMware Tools 12.4.x is the last line with a 32-bit installer (12.5 and 13.x are 64-bit only).'
        }
        else {
            $r.Reason = '64-bit Windows 7 SP1 / Server 2008 R2 SP1 or later: the latest VMware Tools release supports it.'
        }
        if ($r.Supported -and $nt -eq 61) {
            $r.Prereqs += 'KB4474419'
            $r.Notes += 'Windows 7 / 2008 R2 needs SHA-2 code signing support (KB4474419) for the drivers to load. Newer VMware Tools no longer adds new drivers for this Windows.'
        }
        if ($r.Supported -and $nt -eq 63) { $r.Prereqs += 'KB2919355' }
        if ($r.Supported -and ($nt -eq 62 -or $nt -eq 63)) {
            $r.Notes += 'Drivers for Windows 8/8.1 and Server 2012/2012 R2 are in maintenance mode: VMware says a future release will freeze them.'
        }
        switch ($platform.Kind) {
            'ESXi' {
                $r.Notes += 'ESXi: this installs the newest Tools straight from VMware, usually newer than the copy bundled with your ESXi host. That is supported; vCenter may show the VM''s Tools as "Guest Managed" or newer than the host''s.'
                $r.Notes += 'ESXi 8.0.3 or later with a vTPM: use VMware Tools 13.1.0 or later (older EFIFW drivers are SHA-1 signed and can be blocked).'
            }
            'Workstation' {
                $r.Notes += 'Workstation / Fusion / Player: this replaces the copy that "VM > Install VMware Tools" offers, which is often older. Shared folders, drag and drop and display resizing work with the latest Tools.'
            }
            'None' {
                $r.Supported = $false
                $r.Reason = 'This computer is not a VMware virtual machine, so VMware Tools will refuse to install.'
            }
        }
        $r
    }

    # ================================================================ RELEASES
    function Get-Links([string]$Url) {
        $html = (Invoke-WebRequest -Uri $Url -UseBasicParsing -UserAgent 'vmtools').Content
        [regex]::Matches($html, 'href="([^"?#]+)"') | ForEach-Object { $_.Groups[1].Value } |
            Where-Object { $_ -notmatch '^(\.\./?|/.*)$' }
    }

    $script:releases = $null
    function Get-Releases {
        if (-not $script:releases) {
            Write-Status '  Reading packages.vmware.com...'
            $script:releases = @(Get-Links $baseUrl | Where-Object { $_ -match '^\d+\.\d+\.\d+/?$' } |
                ForEach-Object { [version]$_.TrimEnd('/') } | Sort-Object -Descending)
            Write-Status ''; Write-Host "`r" -NoNewline
        }
        $script:releases
    }

    # The newest release (or the given one) that has a Windows installer for this CPU.
    function Find-Installer([string]$Arch, $Below, [string]$Exact) {
        $sub = @{ x64 = 'x64'; x86 = 'x86'; arm64 = 'arm' }[$Arch]
        $list = if ($Exact) { @([version]$Exact) } else { @(Get-Releases | Where-Object { -not $Below -or $_ -lt $Below }) }
        $tries = 0
        foreach ($v in $list) {
            if (++$tries -gt 25) { break }
            Write-Status ("  Looking for the Windows {0} installer in {1}..." -f $sub, $v)
            $url = "$baseUrl$v/windows/$sub/"
            $exe = $null
            try { $exe = @(Get-Links $url | Where-Object { $_ -match '\.exe$' })[0] } catch { }
            if ($exe) {
                Write-Status ''; Write-Host "`r" -NoNewline
                $name = Split-Path $exe -Leaf
                $build = if ($name -match '-(\d{6,})-') { $Matches[1] } else { '' }
                $full = if ($exe -match '^https?://') { $exe } else { "$url$name" }
                # The matching ISO (all Windows installers plus drivers) sits one folder up.
                $iso = $null
                try {
                    $isoPat = if ($Arch -eq 'arm64') { '-arm-.*\.iso$' } else { '^(?!.*-arm-).*\.iso$' }
                    $isoName = @(Get-Links "$baseUrl$v/windows/" | ForEach-Object { Split-Path $_ -Leaf } | Where-Object { $_ -match $isoPat })[0]
                    if ($isoName) { $iso = "$baseUrl$v/windows/$isoName" }
                } catch { }
                return [pscustomobject]@{ Version = $v; Build = $build; FileName = $name; Url = $full; IsoUrl = $iso; Arch = $Arch }
            }
        }
        Write-Status ''; Write-Host "`r" -NoNewline
        $null
    }

    # ================================================================ DOWNLOAD / VERIFY
    function Save-File([string]$Url, [string]$Path) {
        $req = [Net.HttpWebRequest]::Create($Url)
        $req.UserAgent = 'vmtools'
        $resp = $req.GetResponse()
        $total = [double]$resp.ContentLength
        $in = $resp.GetResponseStream()
        $out = [IO.File]::Create($Path)
        $buf = New-Object byte[] 262144
        $done = [double]0
        $sw = [Diagnostics.Stopwatch]::StartNew(); $last = -1000
        try {
            while (($n = $in.Read($buf, 0, $buf.Length)) -gt 0) {
                $out.Write($buf, 0, $n); $done += $n
                if ($sw.ElapsedMilliseconds - $last -ge 200) {
                    $last = $sw.ElapsedMilliseconds
                    $pct = if ($total -gt 0) { $done / $total * 100 } else { 0 }
                    $speed = $done / [Math]::Max([double]0.5, $sw.Elapsed.TotalSeconds)
                    Write-Status ("        {0} {1,3:N0}%  {2} / {3}  {4}/s" -f (Get-Bar $pct), $pct, (Format-Size $done), (Format-Size $total), (Format-Size $speed)) Green
                }
            }
        } finally { $out.Dispose(); $in.Dispose(); $resp.Close() }
        Write-Status ("        {0} 100%  {1}  downloaded in {2}" -f (Get-Bar 100), (Format-Size $done), (Format-Elapsed $sw.Elapsed)) Green
        Write-Line
    }

    function Test-VMwareSignature([string]$Path) {
        $sig = Get-AuthenticodeSignature -LiteralPath $Path
        $who = if ($sig.SignerCertificate) { $sig.SignerCertificate.GetNameInfo('SimpleName', $false) } else { '' }
        if ($sig.Status -ne 'Valid') { throw "the installer's digital signature is $($sig.Status), so it wasn't run" }
        if ($who -notmatch 'VMware|Broadcom') { throw "the installer is signed by '$who', not VMware/Broadcom, so it wasn't run" }
        Write-Line ("        signed by {0} - signature valid" -f $who) DarkGray
    }

    # ================================================================ PREREQUISITES
    function Get-VcRuntime([string]$a) {
        $k = "HKLM:\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\$a"
        $k32 = "HKLM:\SOFTWARE\WOW6432Node\Microsoft\VisualStudio\14.0\VC\Runtimes\$a"
        foreach ($p in $k, $k32) {
            try { $i = Get-ItemProperty $p -ErrorAction Stop; if ($i.Installed -eq 1) { return [version]("{0}.{1}.{2}" -f $i.Major, $i.Minor, $i.Bld) } } catch { }
        }
        $null
    }
    function Test-PendingReboot([switch]$IncludeFileRenames) {
        if ((Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending') -or
            (Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired')) { return $true }
        if ($IncludeFileRenames) {
            # Drivers and files that were in use are swapped in at the next restart.
            try { if ((Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager' -ErrorAction Stop).PendingFileRenameOperations) { return $true } } catch { }
        }
        $false
    }

    # Windows Installer holds this mutex while any MSI install is running.
    function Test-MsiBusy {
        try { [Threading.Mutex]::OpenExisting('Global\_MSIExecute').Dispose(); $true }
        catch [Threading.WaitHandleCannotBeOpenedException] { $false }
        catch { $true }
    }

    # Reads what has been added to a log file since the last call (MSI logs are UTF-16 or ANSI).
    function Read-LogTail([string]$Path, $State) {
        if (-not (Test-Path -LiteralPath $Path)) { return '' }
        try {
            $fs = [IO.File]::Open($Path, 'Open', 'Read', 'ReadWrite, Delete')
            try {
                if ($fs.Length -le $State.Pos) { return '' }
                $fs.Position = $State.Pos
                $buf = New-Object byte[] ([int][Math]::Min(4MB, $fs.Length - $State.Pos))
                $n = $fs.Read($buf, 0, $buf.Length)
                if ($null -eq $State.Unicode) { $State.Unicode = ($State.Pos -eq 0 -and $n -ge 2 -and $buf[0] -eq 0xFF -and $buf[1] -eq 0xFE) }
                if ($State.Unicode -and ($n % 2)) { $n-- }
                $State.Pos += $n
                if ($State.Unicode) { [Text.Encoding]::Unicode.GetString($buf, 0, $n) } else { [Text.Encoding]::Default.GetString($buf, 0, $n) }
            } finally { $fs.Dispose() }
        } catch { '' }
    }

    # VMware's setup.exe is a launcher: it unpacks the real setup and starts it as a separate
    # process, then exits within a second or two. So wait for every process it started (and
    # anything they start), and for Windows Installer to go idle, not just for setup.exe.
    # Shows the current install step from the logs while waiting. Returns the MSI result code
    # from the log, or $null if the log doesn't have one.
    function Wait-Setup($Proc, [string[]]$Logs, $Sw) {
        $known = @{}; $known[$Proc.Id] = $true
        $tails = @{}; foreach ($l in $Logs) { $tails[$l] = [pscustomobject]@{ Pos = 0; Unicode = $null } }
        $step = 'starting setup'; $result = $null; $i = 0; $lastScan = [long]-1000; $finished = $false
        while (-not $finished) {
            if ($Sw.ElapsedMilliseconds - $lastScan -ge 400) {
                $lastScan = $Sw.ElapsedMilliseconds
                $procs = @(Get-CimInstance Win32_Process -Property ProcessId, ParentProcessId -ErrorAction SilentlyContinue)
                do {
                    $added = $false
                    foreach ($x in $procs) {
                        if ($known.ContainsKey([int]$x.ParentProcessId) -and -not $known.ContainsKey([int]$x.ProcessId)) { $known[[int]$x.ProcessId] = $true; $added = $true }
                    }
                } while ($added)
                $alive = @($procs | Where-Object { $known.ContainsKey([int]$_.ProcessId) }).Count
                # Give Windows Installer a few seconds to start before deciding setup is over.
                # (The logs are still read once more below, for lines written just before the end.)
                if (-not $alive -and -not (Test-MsiBusy) -and ($Sw.Elapsed.TotalSeconds -ge 8 -or $null -ne $result)) { $finished = $true }
            }
            foreach ($l in $Logs) {
                $text = Read-LogTail $l $tails[$l]
                if (-not $text) { continue }
                foreach ($line in ($text -split "`r?`n")) {
                    if ($line -match 'Executing op: ActionStart\(Name=([^,)]+)(?:,Description=([^,)]+))?') {
                        $step = if ($Matches[2]) { $Matches[2] } else { $Matches[1] }
                    } elseif ($line -match 'Action start [\d:]+: ([\w.]+)\.') { $step = $Matches[1] }
                    if ($line -match 'Installation success or error status: (\d+)') { $result = [int]$Matches[1] }
                    elseif ($line -match 'MainEngineThread is returning (\d+)' -and $null -eq $result) { $result = [int]$Matches[1] }
                }
            }
            if ($finished) { break }
            Write-Status ("        {0}  {1}  {2}" -f $spin[$i++ % 4], (Format-Elapsed $Sw.Elapsed), $step) Cyan
            Start-Sleep -Milliseconds 250
        }
        Write-Status ''; Write-Host "`r" -NoNewline
        $result
    }
    function Show-Prereqs($sys, $rec) {
        $ok = $true
        foreach ($kb in $rec.Prereqs) {
            $hf = Get-HotFix -Id $kb -ErrorAction SilentlyContinue
            if ($hf) { Write-Line ("  [ OK ] {0} installed" -f $kb) Green }
            else {
                Write-Line ("  [WARN] {0} not found. Install it from Windows Update or the Microsoft Update Catalog first" -f $kb) Yellow
                if ($kb -eq 'KB4474419') { Write-Line '         (monthly rollups from September 2019 or later already include it).' Yellow }
                $ok = $false
            }
        }
        if ($sys.Arch -ne 'x86' -and $rec.Line -eq 'latest') {
            $need = [version]'14.40.33816'
            foreach ($a in 'x64', 'x86') {
                if ($sys.Arch -eq 'arm64' -and $a -eq 'x86') { continue }
                $have = Get-VcRuntime $a
                if ($have -and $have -ge $need) { Write-Line ("  [ OK ] Visual C++ 2015-2022 runtime ({0}) {1}" -f $a, $have) Green }
                else {
                    $h = if ($have) { "$have" } else { 'not installed' }
                    Write-Line ("  [INFO] Visual C++ 2015-2022 runtime ({0}) {1} - needs {2}. VMware Tools setup normally installs it;" -f $a, $h, $need) Yellow
                    Write-Line ("         if setup fails, install https://aka.ms/vs/17/release/vc_redist.{0}.exe first." -f $a) Yellow
                }
            }
        }
        if (Test-PendingReboot) { Write-Line '  [WARN] Windows has a restart pending - restarting first avoids failed driver installs.' Yellow; $ok = $false }
        else { Write-Line '  [ OK ] No Windows restart pending' Green }
        $ok
    }

    # ================================================================ STATUS
    $script:state = $null
    function Get-State([switch]$Refresh) {
        if ($script:state -and -not $Refresh) { return $script:state }
        $sys   = Get-SystemProfile
        $tools = Get-InstalledTools
        $plat  = Get-VMwarePlatform $sys $tools
        $rec   = Get-Recommendation $sys $plat
        $inst  = $null
        if ($rec.Supported -or $plat.Kind -eq 'None') {
            try { $inst = Find-Installer $rec.Arch $rec.Below $null }
            catch { Write-Line ("  Couldn't read packages.vmware.com: {0}" -f $_.Exception.Message) Red }
        }
        $script:state = [pscustomobject]@{ Sys = $sys; Tools = $tools; Platform = $plat; Rec = $rec; Installer = $inst }
        $script:state
    }

    function Show-Status($s) {
        $sys = $s.Sys
        $win = $sys.Caption
        if ($sys.Release) { $win += " $($sys.Release)" }
        Write-Field 'Computer' $sys.ComputerName
        Write-Field 'Windows' ("{0}  (build {1}, {2})" -f $win, $sys.BuildText, $sys.Arch)
        $pc = switch ($s.Platform.Kind) { 'ESXi' { 'Cyan' } 'Workstation' { 'Cyan' } 'None' { 'Yellow' } default { 'White' } }
        $pt = $s.Platform.Name; if ($s.Platform.Source) { $pt += "  ($($s.Platform.Source))" }
        Write-Field 'Platform' $pt $pc
        if ($s.Tools) {
            $tb = $s.Tools.Build
            # Each release has one build number, so the same version as the installer has its build.
            if (-not $tb -and $s.Installer -and $s.Tools.Version -eq $s.Installer.Version) { $tb = $s.Installer.Build }
            $tt = "VMware Tools $($s.Tools.Version)"; if ($tb) { $tt += " build $tb" }
            Write-Field 'Installed' ("{0}  (service {1})" -f $tt, $s.Tools.Service)
        } else { Write-Field 'Installed' 'VMware Tools is not installed' Yellow }
        if ($s.Installer) {
            $lt = "VMware Tools $($s.Installer.Version) build $($s.Installer.Build)"
            if ($s.Rec.Line -ne 'latest') { $lt += "  (newest $($s.Rec.Line))" }
            Write-Field 'Recommended' $lt Green
            Write-Field 'Installer' $s.Installer.FileName DarkGray
        } elseif ($s.Rec.Supported) { Write-Field 'Recommended' "couldn't find a matching installer" Red }
        Write-Line
        Write-Wrapped $s.Rec.Reason '  ' '  ' $(if ($s.Rec.Supported) { 'Gray' } else { 'Yellow' })
        foreach ($n in $s.Rec.Notes) {
            # The vTPM advice is already met when 13.1.0 or later is recommended or installed.
            if ($n -match 'vTPM' -and (($s.Installer -and $s.Installer.Version -ge [version]'13.1.0') -or
                ($s.Tools -and $s.Tools.Version -and $s.Tools.Version -ge [version]'13.1.0'))) { continue }
            Write-Wrapped $n '  - ' '    ' DarkGray
        }
        Write-Line
        if ($s.Tools -and $s.Installer -and $s.Tools.Version) {
            if ($s.Tools.Version -lt $s.Installer.Version) { Write-Line ("  Update available: {0} -> {1}" -f $s.Tools.Version, $s.Installer.Version) Yellow }
            elseif ($s.Tools.Version -eq $s.Installer.Version) { Write-Line '  VMware Tools is up to date.' Green }
            else { Write-Line ("  Installed {0} is newer than the recommended {1} for this Windows." -f $s.Tools.Version, $s.Installer.Version) Yellow }
            Write-Line
        }
    }

    # ================================================================ INSTALL
    function Install-VMTools($s, $inst, [switch]$NoPrompt) {
        if (-not $inst) { Write-Line '  No installer to run.' Red; Write-Line; return }
        if (-not $s.Sys.IsVMware) { Write-Line '  This is not a VMware virtual machine - VMware Tools only installs inside one.' Red; Write-Line; return }
        $have = if ($s.Tools) { $s.Tools.Version } else { $null }
        if ($have -and $have -eq $inst.Version -and -not $Force) {
            Write-Line ("  VMware Tools {0} is already installed. Nothing to do (use -Force, or option 3, to reinstall)." -f $have) Green
            Write-Line; return
        }
        if ($have -and $have -gt $inst.Version) {
            Write-Line ("  Installed {0} is newer than {1}: VMware Tools setup doesn't downgrade - uninstall first (option 6)." -f $have, $inst.Version) Yellow
            Write-Line; return
        }
        $what = if ($have) { "Update VMware Tools $have -> $($inst.Version)" } else { "Install VMware Tools $($inst.Version)" }
        Write-Line ("  {0} (build {1}, {2})" -f $what, $inst.Build, $inst.Arch) White
        Write-Line '  The network adapter and display drivers are updated, so the network can drop for a' DarkGray
        Write-Line '  few seconds (RDP may reconnect). The install carries on regardless.' DarkGray
        Write-Line
        Write-Line '  Prerequisites:' White
        $null = Show-Prereqs $s.Sys $s.Rec
        Write-Line
        if (-not $NoPrompt -and -not (Read-YesNo 'Continue?')) { Write-Line '  Cancelled.' DarkGray; Write-Line; return }

        $work = Join-Path $env:TEMP 'vmtools'
        New-Item -ItemType Directory -Force $work | Out-Null
        $exe = Join-Path $work $inst.FileName
        # Two logs: the launcher's own (/l) and Windows Installer's verbose log. The MSI log path
        # goes inside /v"...", where nested quotes confuse VMware's launcher, so it must have no spaces.
        $logDir = Join-Path $env:ProgramData 'vmtools'
        New-Item -ItemType Directory -Force $logDir | Out-Null
        $setupLog = Join-Path $logDir 'vmtools-setup.log'
        $msiLog   = Join-Path $logDir 'vmtools-install.log'
        Remove-Item -LiteralPath $setupLog, $msiLog -Force -ErrorAction SilentlyContinue
        $msiLogArg = if ($msiLog -notmatch '\s') { " /l*v $msiLog" } else { '' }
        try {
            Write-Line ("  Downloading {0}" -f $inst.FileName) White
            Save-File $inst.Url $exe
            Test-VMwareSignature $exe
            Write-Line

            if (Test-MsiBusy) {
                $wsw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
                while ((Test-MsiBusy) -and $wsw.Elapsed.TotalMinutes -lt 10) {
                    Write-Status ("        {0}  waiting for another installation (e.g. Windows Update) to finish  {1}" -f $spin[$i++ % 4], (Format-Elapsed $wsw.Elapsed)) Yellow
                    Start-Sleep -Milliseconds 500
                }
                Write-Status ''; Write-Host "`r" -NoNewline
            }

            $sw = [Diagnostics.Stopwatch]::StartNew()
            # VMware's launcher: /s hides its own dialog, /v passes the rest to Windows Installer,
            # /l logs. REBOOT=R: never restart by itself; we ask afterwards.
            if ($Interactive) {
                Write-Line '  Starting VMware Tools setup - follow its wizard...' White
                $setupArgs = "/v`"REBOOT=R$msiLogArg`" /l `"$setupLog`""
            } elseif ($NoPrompt) {
                Write-Line ("  {0} silently..." -f $(if ($have) { 'Updating' } else { 'Installing' })) White
                $setupArgs = "/s /v`"/qn REBOOT=R$msiLogArg`" /l `"$setupLog`""
            } else {
                # /qb-! = Windows Installer's own progress bar, with no questions and no Cancel button.
                Write-Line ("  {0} - Windows Installer shows its progress bar, the current step is below..." -f $(if ($have) { 'Updating' } else { 'Installing' })) White
                $setupArgs = "/s /v`"/qb-! REBOOT=R$msiLogArg`" /l `"$setupLog`""
            }
            $p = Start-Process -FilePath $exe -ArgumentList $setupArgs -PassThru
            $null = $p.Handle
            $result = Wait-Setup $p @($msiLog, $setupLog) $sw
            $code = if ($null -ne $result) { $result } else { [int]$p.ExitCode }

            # Trust Windows' installed-apps list over exit codes: it says what is really there now.
            $now = Get-InstalledTools
            $nowVer = if ($now) { $now.Version } else { $null }
            $got = ($nowVer -and $nowVer -eq $inst.Version)
            $reboot = $false
            if ($code -eq 1641) {
                Write-Line ("  VMware Tools {0} installed - setup is restarting Windows." -f $inst.Version) Yellow
            } elseif ($code -in 0, 3010 -and $got) {
                Write-Line ("  VMware Tools {0} installed  ({1})" -f $nowVer, (Format-Elapsed $sw.Elapsed)) Green
                if ($have) { Write-Line ("        updated from {0}" -f $have) DarkGray }
                $reboot = ($code -eq 3010) -or (Test-PendingReboot -IncludeFileRenames)
            } elseif ($code -in 0, 3010) {
                $still = if ($nowVer) { "still lists VMware Tools $nowVer" } else { 'doesn''t list VMware Tools as installed' }
                Write-Line ("  Setup finished, but Windows {0} - it didn't install {1}." -f $still, $inst.Version) Red
                $code = -1
            } elseif ($code -eq 1602) { Write-Line '  Install cancelled.' Yellow }
            elseif ($code -eq 1618) { Write-Line '  Another installation is running. Wait for it to finish, then try again.' Yellow }
            else { Write-Line ("  Install FAILED: {0} (code {1})" -f (New-Object ComponentModel.Win32Exception $code).Message.TrimEnd('.'), $code) Red }

            if ($code -in 0, 3010, 1641, 1602) {
                Remove-Item -LiteralPath $setupLog, $msiLog -Force -ErrorAction SilentlyContinue
            } else {
                # Show the installer's own reason if a log has one.
                $why = $null
                foreach ($l in $msiLog, $setupLog) {
                    if ($why -or -not (Test-Path -LiteralPath $l)) { continue }
                    $t = Read-LogTail $l ([pscustomobject]@{ Pos = 0; Unicode = $null })
                    $m = [regex]::Match($t, '(?m)(Error \d{4}\.[^\r\n]*|Launch condition[^\r\n]*|Setup cannot[^\r\n]*|This program requires[^\r\n]*)')
                    if ($m.Success) { $why = $m.Value.Trim() }
                }
                if ($why) { Write-Line ("  Reason: {0}" -f (Limit-Text $why 300)) Yellow }
                foreach ($l in $msiLog, $setupLog) { if (Test-Path -LiteralPath $l) { Write-Line ("  Log: {0}" -f $l) DarkGray } }
            }
            $script:state = $null
            if ($reboot) {
                Write-Line
                Write-Line '  Windows needs a restart to finish: the new VMware drivers load after it.' Yellow
                if ($AutoReboot) {
                    Write-Line '  Restarting in 15 seconds (Ctrl+C to cancel)...' Yellow
                    Start-Sleep -Seconds 15; Restart-Computer -Force
                } elseif (-not $NoPrompt) {
                    if (Read-YesNo 'Restart now?' $true) { Write-Line '  Restarting...' Yellow; Restart-Computer -Force }
                    else { Write-Line '  Restart later: press r in the menu, or restart from Start.' DarkGray }
                } else { Write-Line '  Restart it when convenient (or use -AutoReboot).' DarkGray }
            }
        } catch {
            Write-Status ''; Write-Host "`r" -NoNewline
            Write-Line ("  FAILED: {0}" -f $_.Exception.Message) Red
        } finally {
            Remove-Item -LiteralPath $exe -Force -ErrorAction SilentlyContinue
        }
        Write-Line
    }

    # ================================================================ MENU PARTS
    function Invoke-InstallPart([switch]$NoPrompt) {
        Write-Heading 'Install or update VMware Tools'
        $s = Get-State -Refresh
        Show-Status $s
        if (-not $s.Rec.Supported) { return }
        Install-VMTools $s $s.Installer -NoPrompt:$NoPrompt
    }

    function Invoke-StatusPart {
        Write-Heading 'VMware Tools status and recommendation'
        Show-Status (Get-State -Refresh)
    }

    function Invoke-SpecificPart([string]$Want, [switch]$NoPrompt) {
        Write-Heading 'Install a specific version'
        $s = Get-State
        if (-not $Want) {
            $rel = @(Get-Releases | Where-Object { -not $s.Rec.Below -or $_ -lt $s.Rec.Below } | Select-Object -First 30)
            Write-Line ("  Releases on packages.vmware.com suitable for {0} {1} (newest first):" -f $s.Sys.Caption, $s.Sys.Arch) White
            $line = '  '
            foreach ($r in $rel) {
                if ($line.Length + 10 -gt (Get-ConsoleWidth) - 2) { Write-Line $line Gray; $line = '  ' }
                $line += ('{0,-10}' -f $r)
            }
            Write-Line $line Gray
            Write-Line
            $Want = ([string](Read-Host '  Version to install (e.g. 12.5.4, Enter to cancel)')).Trim()
            if (-not $Want) { Write-Line '  Cancelled.' DarkGray; Write-Line; return }
        }
        if ($Want -notmatch '^\d+\.\d+\.\d+$') { Write-Line '  Enter a version like 12.5.4.' Yellow; Write-Line; return }
        if ($s.Rec.Below -and [version]$Want -ge $s.Rec.Below) {
            Write-Line ("  Warning: {0} is newer than the {1} line recommended for this Windows - it may refuse to install." -f $Want, $s.Rec.Line) Yellow
        }
        $inst = Find-Installer $s.Sys.Arch $null $Want
        if (-not $inst) { Write-Line ("  {0} has no Windows {1} installer on packages.vmware.com." -f $Want, $s.Sys.Arch) Red; Write-Line; return }
        Install-VMTools $s $inst -NoPrompt:$NoPrompt
    }

    function Invoke-DownloadPart {
        Write-Heading 'Download installer or ISO only'
        $s = Get-State
        if (-not $s.Installer) { Write-Line "  Couldn't find an installer for this Windows." Red; Write-Line; return }
        $i = $s.Installer
        Write-Line ("  VMware Tools {0} build {1}" -f $i.Version, $i.Build) White
        Write-Line ("    e  Installer for this PC   {0}" -f $i.FileName) Gray
        if ($i.IsoUrl) { Write-Line ("    i  ISO image               {0}  (mount in the VM, or upload to an ESXi datastore)" -f (Split-Path $i.IsoUrl -Leaf)) Gray }
        Write-Line
        $c = ([string](Read-Host '  Download which? [e]')).Trim()
        $url = if ($c -match '^i' -and $i.IsoUrl) { $i.IsoUrl } elseif ($c -match '^(e|)$') { $i.Url } else { $null }
        if (-not $url) { Write-Line '  Cancelled.' DarkGray; Write-Line; return }
        $dl = try { (New-Object -ComObject Shell.Application).NameSpace('shell:Downloads').Self.Path } catch { $null }
        if (-not $dl) { $dl = Join-Path $env:USERPROFILE 'Downloads' }
        $dest = Join-Path $dl (Split-Path $url -Leaf)
        try {
            Save-File $url $dest
            if ($dest -like '*.exe') { Test-VMwareSignature $dest }
            Write-Line ("  Saved to {0}" -f $dest) Green
        } catch {
            Write-Status ''; Write-Host "`r" -NoNewline
            Write-Line ("  FAILED: {0}" -f $_.Exception.Message) Red
            Remove-Item -LiteralPath $dest -Force -ErrorAction SilentlyContinue
        }
        Write-Line
    }

    function Invoke-PrereqPart {
        Write-Heading 'Check prerequisites'
        $s = Get-State
        Write-Line ("  {0}" -f $s.Rec.Reason) Gray
        Write-Line
        if ($s.Rec.Supported) { $null = Show-Prereqs $s.Sys $s.Rec }
        Write-Line
    }

    function Invoke-UninstallPart {
        Write-Heading 'Uninstall VMware Tools'
        $t = Get-InstalledTools
        if (-not $t) { Write-Line '  VMware Tools is not installed.' Green; Write-Line; return }
        Write-Line ("  This removes VMware Tools {0}. The VM loses its VMware display, mouse and VMXNET3 network" -f $t.Version) Yellow
        Write-Line '  drivers until Tools is reinstalled - over RDP you may lose the connection.' Yellow
        Write-Line
        if (-not (Read-YesNo 'Uninstall now?' $false)) { Write-Line '  Not removed.' DarkGray; Write-Line; return }
        if ($t.ProductCode -notmatch '^\{[0-9A-Fa-f-]+\}$') { Write-Line "  Couldn't find VMware Tools' product code - remove it from Settings > Apps instead." Red; Write-Line; return }
        $log = Join-Path $env:TEMP 'vmtools-uninstall.log'
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $p = Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\msiexec.exe') -ArgumentList @('/x', $t.ProductCode, '/qn', 'REBOOT=R', '/l*v', "`"$log`"") -PassThru
        $null = $p.Handle
        $i = 0
        while (-not $p.WaitForExit(250)) { Write-Status ("        {0}  {1}" -f $spin[$i++ % 4], (Format-Elapsed $sw.Elapsed)) Cyan }
        Write-Status ''; Write-Host "`r" -NoNewline
        switch ([int]$p.ExitCode) {
            0       { Write-Line '  VMware Tools removed.' Green }
            3010    { Write-Line '  VMware Tools removed - restart Windows to finish.' Yellow }
            default { Write-Line ("  Uninstall FAILED: {0} (code {1}). Log: {2}" -f (New-Object ComponentModel.Win32Exception ([int]$p.ExitCode)).Message.TrimEnd('.'), $p.ExitCode, $log) Red }
        }
        $script:state = $null
        Write-Line
    }

    function Install-VMToolsCommand([string]$Documents = [Environment]::GetFolderPath('MyDocuments')) {
        Write-Heading "Add the 'vmtools' command"
        $begin = '# >>> vmtools command (added by vmtools option 7) >>>'
        $end   = '# <<< vmtools command <<<'
        $block = @(
            $begin
            'function vmtools { & ([scriptblock]::Create((Invoke-RestMethod -UseBasicParsing ''' + $vmUrl + '''))) @args }'
            $end
        ) -join "`r`n"
        $profiles = @(
            @{ Name = 'PowerShell 7';       Path = Join-Path $Documents 'PowerShell\Microsoft.PowerShell_profile.ps1' }
            @{ Name = 'Windows PowerShell'; Path = Join-Path $Documents 'WindowsPowerShell\Microsoft.PowerShell_profile.ps1' }
        )
        foreach ($p in $profiles) {
            try {
                $old = if (Test-Path -LiteralPath $p.Path) { [IO.File]::ReadAllText($p.Path) } else { '' }
                $pattern = '(?s)' + [regex]::Escape($begin) + '.*?' + [regex]::Escape($end)
                if ($old -match $pattern) {
                    if ($Matches[0] -eq $block) { Write-Line ("  {0,-20} already has it" -f $p.Name) Green; continue }
                    $new = [regex]::Replace($old, $pattern, { param($m) $block })
                } else {
                    $new = if ($old.Trim()) { $old.TrimEnd() + "`r`n`r`n" + $block + "`r`n" } else { $block + "`r`n" }
                }
                New-Item -ItemType Directory -Force (Split-Path $p.Path) | Out-Null
                if ($old) { Copy-Item -LiteralPath $p.Path ($p.Path + '.bak-' + (Get-Date -Format 'yyyyMMdd-HHmmss')) -Force }
                [IO.File]::WriteAllText($p.Path, $new, (New-Object Text.UTF8Encoding $true))
                Write-Line ("  {0,-20} added to {1}" -f $p.Name, $p.Path) Green
            } catch {
                Write-Line ("  {0,-20} couldn't update {1}: {2}" -f $p.Name, $p.Path, $_.Exception.Message) Red
            }
        }
        Set-Item -Path function:global:vmtools -Value ([scriptblock]::Create("& ([scriptblock]::Create((Invoke-RestMethod -UseBasicParsing '$vmUrl'))) @args"))
        Write-Line
        Write-Line '  Type  vmtools  in any new PowerShell window to open this menu. Options work too:' White
        Write-Line '  vmtools -ListOnly, vmtools -Install, vmtools -Install -AutoReboot' DarkGray
        $pol = try { Get-ExecutionPolicy } catch { 'Unknown' }
        if ("$pol" -in 'Restricted', 'AllSigned') {
            Write-Line ("  Note: the execution policy here is {0}, which stops profiles from running." -f $pol) Yellow
            Write-Line '  To allow your own profile: Set-ExecutionPolicy RemoteSigned -Scope CurrentUser' Yellow
        }
        Write-Line
    }

    # ================================================================ MENU
    Write-Line
    Write-Line '  VMware Tools Installer & Updater' Cyan
    Write-Line

    # Options given on the command line skip the menu.
    if ($ListOnly) { Invoke-StatusPart; return }
    if ($Install -and $Version) { Invoke-SpecificPart $Version -NoPrompt; return }
    if ($Install) { Invoke-InstallPart -NoPrompt; return }

    try { Show-Status (Get-State) } catch { Write-Line ("  Couldn't read this PC's details: {0}" -f $_.Exception.Message) Red; Write-Line }

    $menu = @(
        'Install or Update VMware Tools (recommended version)'
        'VMware Tools Status and Recommendation'
        'Install a Specific Version'
        'Download Installer or ISO Only'
        'Check Prerequisites'
        'Uninstall VMware Tools'
        "Add 'vmtools' Command"
    )
    while ($true) {
        $w = Get-ConsoleWidth
        Write-Line '  VMWARE TOOLS MENU' Green
        Write-Line ('  ' + ('-' * ($w - 4))) DarkGray
        for ($m = 0; $m -lt $menu.Count; $m++) {
            Write-Line ('  {0,3}  ' -f ($m + 1)) White -NoNewline
            Write-Line $menu[$m] Gray
        }
        Write-Line
        Write-Line ('  {0,3}  ' -f 'r') White -NoNewline
        Write-Line 'Reboot' Gray
        Write-Line ('  {0,3}  ' -f 'q') White -NoNewline
        Write-Line 'Quit' Gray
        Write-Line
        $choice = ([string](Read-Host '  Selection [1]')).Trim()
        Write-Line
        try {
            if ($choice -match '^(q|x|quit|exit)$') { return }
            elseif ($choice -match '^1?$') { Invoke-InstallPart }
            elseif ($choice -eq '2') { Invoke-StatusPart }
            elseif ($choice -eq '3') { Invoke-SpecificPart }
            elseif ($choice -eq '4') { Invoke-DownloadPart }
            elseif ($choice -eq '5') { Invoke-PrereqPart }
            elseif ($choice -eq '6') { Invoke-UninstallPart }
            elseif ($choice -eq '7') { Install-VMToolsCommand }
            elseif ($choice -match '^(r|reboot)$') {
                Write-Line '  REBOOT THIS COMPUTER' Green
                Write-Line '  This restarts Windows now. Anyone signed in is signed out and unsaved work is lost.' Yellow
                Write-Line
                $a = Read-Host '  Are you sure? (y/N)'
                if ($a -match '^\s*(y|yes)\s*$') { Write-Line '  Restarting...' Yellow; Restart-Computer -Force; return }
                Write-Line '  Not restarted.' DarkGray
                Write-Line
            }
            else { Write-Line '  Please enter a number from 1 to 7, r or q.' Yellow; Write-Line; continue }
        }
        catch [System.Management.Automation.PipelineStoppedException] { throw }
        catch { Write-Status ''; Write-Host "`r" -NoNewline; Write-Line ("  Stopped: {0}" -f $_.Exception.Message) Red; Write-Line }
        Write-Line ('  ' + ('=' * ((Get-ConsoleWidth) - 4))) DarkGray
        Write-Line
    }
}

Invoke-VMToolsCli @args
