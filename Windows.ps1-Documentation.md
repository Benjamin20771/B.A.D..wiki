<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Windows Onboard — <code>Windows.ps1</code></h1>
<p><strong>Language:</strong> PowerShell<br>
<strong>Requires:</strong> Administrator<br>
<strong>Supported OS:</strong> Windows 10, Windows Server 2019 (Core and Desktop Experience)<br>
<strong>Log Output:</strong> <code>C:\Windows.log</code></p>
<hr>
<h2>Overview</h2>
<p><code>Windows.ps1</code> is an interactive script that fully configures a fresh Windows machine for use in a domain environment. It walks through every configuration step with prompts, validates all input, and provides color-coded status output throughout. It is designed to be run immediately after a clean Windows install, before <code>ad-setup.ps1</code>.</p>
<hr>
<h2>How to Run</h2>
<pre><code class="language-powershell"># From an elevated PowerShell prompt:
.\Windows.ps1
</code></pre>
<p>Or fetch directly from GitHub and run:</p>
<pre><code class="language-powershell"> git clone "https://github.com/Benjamin20771/Scripts/Windows.ps1"
 cd Scripts
.\Windows.ps1
</code></pre>
<blockquote>
<p>⚠️ If you get an execution policy error:</p>
<pre><code class="language-powershell">Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
</code></pre>
</blockquote>
<hr>
<h2>Section Breakdown</h2>
<h3><code>#Requires -RunAsAdministrator</code></h3>
<p>The very first line of the script. This is a PowerShell requirement directive. It tells PowerShell to refuse to run the script at all unless the current session has Administrator privileges. If you try to run it without elevation, PowerShell throws an error before a single line of code executes. This protects against silently failing on steps like changing network settings, renaming the computer, or creating users, which all require admin rights.</p>
<hr>
<h3>Color Output Functions</h3>
<pre><code class="language-powershell">function Write-Info    { Write-Host "[INFO] $Message"    -ForegroundColor Cyan   }
function Write-Success { Write-Host "[SUCCESS] $Message" -ForegroundColor Green  }
function Write-Err     { Write-Host "[ERROR] $Message"   -ForegroundColor Red    }
function Write-Warn    { Write-Host "[WARNING] $Message" -ForegroundColor Yellow }
</code></pre>
<p>Four helper functions that wrap <code>Write-Host</code> with consistent colored prefixes. Rather than scattering color parameters across the whole script, every status message goes through one of these four functions. Each one also calls <code>Write-Log</code> internally so that everything printed to the screen is simultaneously written to the log file.</p>
<ul>
<li><strong><code>Write-Info</code> (Cyan)</strong> — General status updates telling you what the script is currently doing.</li>
<li><strong><code>Write-Success</code> (Green)</strong> — Confirms a step completed without errors.</li>
<li><strong><code>Write-Err</code> (Red)</strong> — Something went wrong. Usually followed by a <code>return</code> or <code>exit</code>.</li>
<li><strong><code>Write-Warn</code> (Yellow)</strong> — Not a failure, but worth noticing (e.g., a user already exists, a reboot is needed).</li>
</ul>
<hr>
<h3>Logging — <code>$LogFile</code> and <code>Write-Log</code></h3>
<pre><code class="language-powershell">$LogFile = "C:\Windows.log"

function Write-Log {
    param([string]$Message)
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content -Path $LogFile -Value "[$Timestamp] $Message" -ErrorAction SilentlyContinue
}
</code></pre>
<p><code>$LogFile</code> is a script-level variable that holds the log file path. It's hardcoded to <code>C:\Windows.log</code> so there's always a predictable place to check after a run.</p>
<p><code>Write-Log</code> prepends a formatted timestamp to every message using <code>Get-Date</code> and appends it to the file with <code>Add-Content</code>. The <code>-ErrorAction SilentlyContinue</code> on <code>Add-Content</code> means if writing the log fails for any reason (permissions, disk full, path doesn't exist yet), the script silently moves on instead of crashing. Logging is helpful, but not critical enough for my level to abort the whole configuration.</p>
<hr>
<h3>Input Helper Functions</h3>
<h4><code>Get-Input</code></h4>
<pre><code class="language-powershell">function Get-Input {
    param([string]$Prompt, [string]$Default = "")
    while ($true) { ... }
}
</code></pre>
<p>A looping text input function. If a <code>$Default</code> value is provided, it shows it in the prompt and returns it if the user just presses Enter. If no default is given, it keeps re-prompting until the user types something non-empty. This prevents the script from continuing with blank values for things like IP address or hostname.</p>
<h4><code>Get-SecureInput</code></h4>
<pre><code class="language-powershell">function Get-SecureInput {
    param([string]$Prompt)
    while ($true) { ... }
}
</code></pre>
<p>Used for passwords that need to be confirmed (e.g., when creating a new user). Prompts twice using <code>Read-Host -AsSecureString</code>, which displays asterisks instead of the typed characters. Both entries are temporarily converted to plain text using <code>Marshal</code> methods purely for comparison, so if they match and are non-empty, the <code>SecureString</code> object is returned. If they don't match or are blank, it loops and asks again. The plain text version is never stored or logged. EDIT. I want to make this so if the computer doesn't accept it, then it denies the password to remove the denied user error that happens sometimes.</p>
<h4><code>Get-YesNo</code></h4>
<pre><code class="language-powershell">function Get-YesNo {
    param([string]$Prompt, [string]$Default = "y")
    ...
}
</code></pre>
<p>Prompts for a yes/no answer and returns <code>$true</code> or <code>$false</code>. The default is shown in uppercase in the prompt — <code>(Y/n)</code> means yes is the default and just pressing Enter returns <code>$true</code>, while <code>(y/N)</code> means no is the default. Used throughout the script for every optional configuration step. This is for basic setup (note: might change, might not) STOPPED HERE FOR EDIT</p>
<hr>
<h3>Validation Functions</h3>
<h4><code>Test-ValidIP</code></h4>
<pre><code class="language-powershell">function Test-ValidIP {
    param([string]$IP)
    ...
}
</code></pre>
<p>Validates that a string is a properly formatted IPv4 address. It runs two checks: first, a regex to confirm the format is four dot-separated groups of 1–3 digits, then it splits by <code>.</code> and checks that every octet is 255 or less. Both checks are necessary — the regex alone would accept invalid addresses like <code>999.999.999.999</code>.</p>
<h4><code>Test-ValidHostname</code></h4>
<pre><code class="language-powershell">function Test-ValidHostname {
    param([string]$Hostname)
    ...
}
</code></pre>
<p>Validates a hostname against DNS naming rules using a regex. The name must start and end with a letter or number, can contain hyphens in the middle, and must be 63 characters or fewer. Rejects names with spaces, underscores, dots, or special characters that would break DNS lookups or Active Directory.</p>
<h4><code>Convert-MaskToCIDR</code></h4>
<pre><code class="language-powershell">function Convert-MaskToCIDR {
    param([string]$Mask)
    switch ($Mask) {
        "255.255.255.0"   { return 24 }
        "255.255.0.0"     { return 16 }
        ...
    }
}
</code></pre>
<p>Converts a dotted-decimal subnet mask to its CIDR prefix length number. A <code>switch</code> statement maps the most common masks to their CIDR values. If the user types a plain integer like <code>24</code> it's returned as-is. Anything unrecognized falls back to <code>/24</code> with a warning. This means users can enter either format — <code>255.255.255.0</code> or <code>24</code> — and the script handles it correctly either way.</p>
<hr>
<h3>OS Detection — <code>Get-OSInfo</code></h3>
<pre><code class="language-powershell">function Get-OSInfo {
    $os = Get-WmiObject -Class Win32_OperatingSystem
    $caption = $os.Caption
    $productType = $os.ProductType
    ...
}
</code></pre>
<p>Calls <code>Get-WmiObject</code> to query OS information from WMI (Windows Management Instrumentation). Two fields drive the logic:</p>
<ul>
<li><strong><code>Caption</code></strong> — the human-readable OS name, e.g. <code>"Windows Server 2019 Datacenter"</code>. Used in log output and the summary display.</li>
<li><strong><code>ProductType</code></strong> — a numeric value: <code>1</code> = Workstation, <code>2</code> = Domain Controller, <code>3</code> = Member Server. Anything <code>&gt;= 2</code> is treated as a server.</li>
</ul>
<p>It also checks whether <code>explorer.exe</code> is currently running using <code>Get-Process</code>. On a Server Core install there is no GUI shell, so Explorer never runs. If the product type indicates a server but Explorer isn't running, the machine is classified as <code>ServerCore</code>. This distinction matters because RSAT tools are only offered on full Server GUI machines — there's no point installing graphical management tools on a headless server.</p>
<p>The function returns a hashtable with <code>Caption</code>, <code>Type</code>, <code>IsCore</code>, <code>IsServer</code>, and <code>IsWorkstation</code> so the rest of the script can reference OS details without querying WMI again.</p>
<hr>
<h3>Network — <code>Get-ActiveAdapter</code></h3>
<pre><code class="language-powershell">function Get-ActiveAdapter {
    $adapter = Get-NetAdapter | Where-Object { $_.Status -eq "Up" } | Select-Object -First 1
    return $adapter
}
</code></pre>
<p>Uses <code>Get-NetAdapter</code> to list all network adapters on the machine, filters to only those with <code>Status -eq "Up"</code> (meaning the cable is plugged in and the link is active), and returns the first one found. This gives a sensible default adapter so the user doesn't have to know their adapter's name — they can just confirm the one the script detected. If no adapter is found, the user is prompted to enter the name manually.</p>
<hr>
<h3>Network Configuration — <code>Set-NetworkConfig</code></h3>
<pre><code class="language-powershell">function Set-NetworkConfig {
    param([string]$AdapterName, [bool]$UseDHCP, [string]$IPAddress,
          [nullable[int]]$PrefixLength, [string]$Gateway,
          [string]$DNSPrimary, [string]$DNSSecondary, [string]$Domain)
    ...
}
</code></pre>
<p>The main network configuration function. It behaves differently depending on whether DHCP or static IP was chosen.</p>
<p><strong>DHCP path:</strong>
Calls <code>Set-NetIPInterface -Dhcp Enabled</code> to turn DHCP on for the adapter. Calls <code>Set-DnsClientServerAddress -ResetServerAddresses</code> to clear any previous static DNS. Even on DHCP, the DNS servers you specified are then re-applied manually — this is important in domain environments where you need DNS pointing at a domain controller, not at whatever address DHCP hands out.</p>
<p><strong>Static IP path:</strong>
Before setting the new address, it clears the existing one. <code>Get-NetIPAddress</code> finds any current IPv4 address on the adapter, and <code>Remove-NetIPAddress</code> removes it. <code>Get-NetRoute</code> finds the existing default gateway (<code>0.0.0.0/0</code>) and <code>Remove-NetRoute</code> removes it. This cleanup prevents conflicts when applying the new static config. Then <code>New-NetIPAddress</code> is called with the IP, prefix length, and gateway.</p>
<p><strong>Both paths:</strong>
After IP config, <code>Set-DnsClientServerAddress</code> applies the DNS servers you provided. If a secondary DNS was given, both are passed as an array. <code>Set-DnsClient</code> sets the DNS connection-specific suffix (e.g. <code>grp1.local</code>) so that short hostnames resolve within the domain without typing the full FQDN.</p>
<hr>
<h3>Hostname Configuration — <code>Set-SystemHostname</code></h3>
<pre><code class="language-powershell">function Set-SystemHostname {
    param([string]$NewHostname)
    $current = $env:COMPUTERNAME
    if ($current -eq $NewHostname) { ... return $false }
    Rename-Computer -NewName $NewHostname -Force
    return $true
}
</code></pre>
<p>Compares the desired hostname against the current one stored in <code>$env:COMPUTERNAME</code>. If they're already the same, it warns you and returns <code>$false</code> — no change needed. If different, it calls <code>Rename-Computer -NewName $NewHostname -Force</code>, which stages the rename. The rename doesn't take effect immediately — it's applied on the next reboot. The function returns <code>$true</code> when a rename is staged, which signals back to <code>Main</code> to set the <code>RebootNeeded</code> flag so you're prompted to restart at the end.</p>
<hr>
<h3>Local User Creation — <code>New-LocalSystemUser</code></h3>
<pre><code class="language-powershell">function New-LocalSystemUser {
    param([string]$Username, [System.Security.SecureString]$Password, [bool]$IsAdmin)
    ...
}
</code></pre>
<p>First checks if the user already exists with <code>Get-LocalUser -Name $Username</code>. If they do, their password is updated with <code>Set-LocalUser</code> rather than throwing an error or skipping — useful if you re-run the script on the same machine. If the user doesn't exist, <code>New-LocalUser</code> creates them with <code>PasswordNeverExpires</code> set to <code>$true</code> (appropriate for lab environments) and a description that identifies the script as the creator for traceability.</p>
<p>After creation or update, the user is added to a local group. If <code>$IsAdmin</code> is <code>$true</code> they're added to the <code>Administrators</code> group; otherwise they go into <code>Users</code>. Both use <code>Add-LocalGroupMember -ErrorAction SilentlyContinue</code> so that if the user is already in the group, it doesn't throw an error.</p>
<hr>
<h3>Domain Join — <code>Join-ADDomain</code></h3>
<pre><code class="language-powershell">function Join-ADDomain {
    param([string]$DomainName, [string]$DomainUser,
          [System.Security.SecureString]$DomainPassword, [string]$OUPath = "")
    ...
}
</code></pre>
<p>Constructs a <code>PSCredential</code> object from the domain admin username and password. The username is formatted as <code>DOMAIN\username</code> so Active Directory knows which domain to authenticate against when there could be multiple domains on the network.</p>
<p>Calls <code>Add-Computer</code> with the credential and domain name. All parameters are splatted from a hashtable (<code>$params</code>) so the optional <code>OUPath</code> can be cleanly added only when it was provided — if you specified a custom OU, the computer account lands there instead of the default <code>Computers</code> container in AD. The function returns <code>$true</code> to signal that a reboot is required, since domain membership doesn't take effect until the machine restarts.</p>
<hr>
<h3>Firewall Configuration — <code>Set-FirewallConfig</code></h3>
<pre><code class="language-powershell">function Set-FirewallConfig {
    Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
    ...
}
</code></pre>
<p>First enables Windows Firewall on all three profiles (Domain, Public, and Private) using <code>Set-NetFirewallProfile</code>. Then creates or enables specific inbound allow rules:</p>
<p><strong>Remote Desktop (TCP 3389):</strong>
Checks if an RDP rule already exists with <code>Get-NetFirewallRule -DisplayName "Remote Desktop*"</code>. If it does, <code>Enable-NetFirewallRule</code> turns it on. If it doesn't exist yet, <code>New-NetFirewallRule</code> creates it. This prevents duplicate rules on machines where RDP was partially configured before.</p>
<p><strong>WinRM HTTP (TCP 5985):</strong>
Creates an inbound rule allowing WinRM traffic. Required for PowerShell remoting and Ansible to connect to this machine. Uses <code>-ErrorAction SilentlyContinue</code> so it doesn't fail if the rule already exists.</p>
<p><strong>ICMPv4 Echo (ping):</strong>
Creates an inbound rule allowing ICMP type 8 (echo request). Without this, the machine won't respond to pings even if the network is otherwise fine — which makes troubleshooting connectivity much harder. Also uses <code>-ErrorAction SilentlyContinue</code> for idempotency.</p>
<hr>
<h3>WinRM — <code>Enable-WinRMAccess</code></h3>
<pre><code class="language-powershell">function Enable-WinRMAccess {
    Enable-PSRemoting -Force
    Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force
    Set-Service -Name WinRM -StartupType Automatic
    Start-Service -Name WinRM
    ...
}
</code></pre>
<p><code>Enable-PSRemoting -Force</code> is the main call — it starts the WinRM service, configures the listeners on port 5985, and sets up the firewall rules for remoting. The <code>-Force</code> flag suppresses confirmation prompts and handles network profile edge cases that would otherwise block it from running.</p>
<p><code>Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*"</code> sets TrustedHosts to wildcard, meaning this machine will accept WinRM connections from any host. In a production environment you'd restrict this to specific IPs, but for a lab it keeps things simple.</p>
<p><code>Set-Service -Name WinRM -StartupType Automatic</code> ensures WinRM starts automatically every time the machine boots, so you don't lose remote access after a reboot.</p>
<hr>
<h3>RDP — <code>Enable-RDPAccess</code></h3>
<pre><code class="language-powershell">function Enable-RDPAccess {
    Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' `
        -Name "fDenyTSConnections" -Value 0
}
</code></pre>
<p>Enables Remote Desktop by writing directly to the Windows registry. The registry key <code>HKLM:\System\CurrentControlSet\Control\Terminal Server</code> and the value <code>fDenyTSConnections</code> control whether RDP connections are accepted. Setting it to <code>0</code> enables RDP; <code>1</code> disables it. This is exactly what happens under the hood when you tick the "Allow remote connections to this computer" checkbox in System Properties — the script just does it directly.</p>
<hr>
<h3>RSAT Installation — <code>Install-RSATTools</code></h3>
<pre><code class="language-powershell">function Install-RSATTools {
    $features = @("RSAT-AD-Tools", "RSAT-AD-PowerShell", "RSAT-DNS-Server", ...)
    foreach ($feature in $features) {
        ...
        Install-WindowsFeature -Name $feature -IncludeManagementTools
    }
}
</code></pre>
<p>Only shown as an option on Server GUI machines. Loops through a defined list of Windows features and for each one: checks if it's already installed, skips it with a warning if so, installs it with <code>Install-WindowsFeature</code> if not, and warns gracefully if the feature isn't available on that OS version. <code>-IncludeManagementTools</code> ensures the GUI snap-ins are installed alongside the underlying tools.</p>

Feature Name | What Gets Installed
-- | --
RSAT-AD-Tools | Active Directory Users and Computers, AD Domains and Trusts
RSAT-AD-PowerShell | The ActiveDirectory PowerShell module
RSAT-DNS-Server | DNS Manager snap-in
RSAT-DHCP | DHCP Manager snap-in
RSAT-File-Services | DFS Management
RSAT-Role-Tools | General server role management tools
GPMC | Group Policy Management Console

</body></html><!--EndFragment-->
</body>
</html># 🪟 Windows Onboard — `Windows.ps1`

**Language:** PowerShell  
**Requires:** Administrator  
**Supported OS:** Windows 10, Windows Server 2019 (Core and Desktop Experience)  
**Log Output:** `C:\Windows.log`

---

## Overview

`Windows.ps1` is an interactive script that fully configures a fresh Windows machine for use in a domain environment. It walks through every configuration step with prompts, validates all input, and provides color-coded status output throughout. It is designed to be run immediately after a clean Windows install, before `ad-setup.ps1`.

---

## How to Run

```powershell
# From an elevated PowerShell prompt:
.\Windows.ps1
```

Or fetch directly from GitHub and run:

```powershell
$url = "https://raw.githubusercontent.com/Benjamin20771/Scripts/main/Scripts/Windows.ps1"
Invoke-WebRequest -Uri $url -OutFile "Windows.ps1"
.\Windows.ps1
```

> ⚠️ If you get an execution policy error:
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```

---

## Section Breakdown

### `#Requires -RunAsAdministrator`

The very first line of the script. This is a PowerShell requirement directive — it tells PowerShell to refuse to run the script at all unless the current session has Administrator privileges. If you try to run it without elevation, PowerShell throws an error before a single line of code executes. This protects against silently failing on steps like changing network settings, renaming the computer, or creating users — all of which require admin rights.

---

### Color Output Functions

```powershell
function Write-Info    { Write-Host "[INFO] $Message"    -ForegroundColor Cyan   }
function Write-Success { Write-Host "[SUCCESS] $Message" -ForegroundColor Green  }
function Write-Err     { Write-Host "[ERROR] $Message"   -ForegroundColor Red    }
function Write-Warn    { Write-Host "[WARNING] $Message" -ForegroundColor Yellow }
```

Four helper functions that wrap `Write-Host` with consistent colored prefixes. Rather than scattering color parameters across the whole script, every status message goes through one of these four functions. Each one also calls `Write-Log` internally so that everything printed to the screen is simultaneously written to the log file — you never have to worry about them getting out of sync.

- **`Write-Info` (Cyan)** — General status updates telling you what the script is currently doing.
- **`Write-Success` (Green)** — Confirms a step completed without errors.
- **`Write-Err` (Red)** — Something went wrong. Usually followed by a `return` or `exit`.
- **`Write-Warn` (Yellow)** — Not a failure, but worth noticing (e.g. a user already exists, a reboot is needed).

---

### Logging — `$LogFile` and `Write-Log`

```powershell
$LogFile = "C:\Windows.log"

function Write-Log {
    param([string]$Message)
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content -Path $LogFile -Value "[$Timestamp] $Message" -ErrorAction SilentlyContinue
}
```

`$LogFile` is a script-level variable that holds the log file path. It's hardcoded to `C:\Windows.log` so there's always a predictable place to check after a run.

`Write-Log` prepends a formatted timestamp to every message using `Get-Date` and appends it to the file with `Add-Content`. The `-ErrorAction SilentlyContinue` on `Add-Content` means if writing the log fails for any reason (permissions, disk full, path doesn't exist yet), the script silently moves on instead of crashing — logging is helpful but not critical enough to abort the whole configuration.

---

### Input Helper Functions

#### `Get-Input`
```powershell
function Get-Input {
    param([string]$Prompt, [string]$Default = "")
    while ($true) { ... }
}
```
A looping text input function. If a `$Default` value is provided, it shows it in the prompt and returns it if the user just presses Enter. If no default is given, it keeps re-prompting until the user types something non-empty. This prevents the script from continuing with blank values for things like IP address or hostname — empty input is never accepted silently.

#### `Get-SecureInput`
```powershell
function Get-SecureInput {
    param([string]$Prompt)
    while ($true) { ... }
}
```
Used for passwords that need to be confirmed (e.g. when creating a new user). Prompts twice using `Read-Host -AsSecureString`, which displays asterisks instead of the typed characters. Both entries are temporarily converted to plain text using `Marshal` methods purely for comparison — if they match and are non-empty, the `SecureString` object is returned. If they don't match or are blank, it loops and asks again. The plain text version is never stored or logged.

#### `Get-YesNo`
```powershell
function Get-YesNo {
    param([string]$Prompt, [string]$Default = "y")
    ...
}
```
Prompts for a yes/no answer and returns `$true` or `$false`. The default is shown in uppercase in the prompt — `(Y/n)` means yes is the default and just pressing Enter returns `$true`, while `(y/N)` means no is the default. Used throughout the script for every optional configuration step.

---

### Validation Functions

#### `Test-ValidIP`
```powershell
function Test-ValidIP {
    param([string]$IP)
    ...
}
```
Validates that a string is a properly formatted IPv4 address. It runs two checks: first a regex to confirm the format is four dot-separated groups of 1–3 digits, then it splits by `.` and checks that every octet is 255 or less. Both checks are necessary — the regex alone would accept invalid addresses like `999.999.999.999`.

#### `Test-ValidHostname`
```powershell
function Test-ValidHostname {
    param([string]$Hostname)
    ...
}
```
Validates a hostname against DNS naming rules using a regex. The name must start and end with a letter or number, can contain hyphens in the middle, and must be 63 characters or fewer. Rejects names with spaces, underscores, dots, or special characters that would break DNS lookups or Active Directory.

#### `Convert-MaskToCIDR`
```powershell
function Convert-MaskToCIDR {
    param([string]$Mask)
    switch ($Mask) {
        "255.255.255.0"   { return 24 }
        "255.255.0.0"     { return 16 }
        ...
    }
}
```
Converts a dotted-decimal subnet mask to its CIDR prefix length number. A `switch` statement maps the most common masks to their CIDR values. If the user types a plain integer like `24` it's returned as-is. Anything unrecognized falls back to `/24` with a warning. This means users can enter either format — `255.255.255.0` or `24` — and the script handles it correctly either way.

---

### OS Detection — `Get-OSInfo`

```powershell
function Get-OSInfo {
    $os = Get-WmiObject -Class Win32_OperatingSystem
    $caption = $os.Caption
    $productType = $os.ProductType
    ...
}
```

Calls `Get-WmiObject` to query OS information from WMI (Windows Management Instrumentation). Two fields drive the logic:

- **`Caption`** — the human-readable OS name, e.g. `"Windows Server 2019 Datacenter"`. Used in log output and the summary display.
- **`ProductType`** — a numeric value: `1` = Workstation, `2` = Domain Controller, `3` = Member Server. Anything `>= 2` is treated as a server.

It also checks whether `explorer.exe` is currently running using `Get-Process`. On a Server Core install there is no GUI shell, so Explorer never runs. If the product type indicates a server but Explorer isn't running, the machine is classified as `ServerCore`. This distinction matters because RSAT tools are only offered on full Server GUI machines — there's no point installing graphical management tools on a headless server.

The function returns a hashtable with `Caption`, `Type`, `IsCore`, `IsServer`, and `IsWorkstation` so the rest of the script can reference OS details without querying WMI again.

---

### Network — `Get-ActiveAdapter`

```powershell
function Get-ActiveAdapter {
    $adapter = Get-NetAdapter | Where-Object { $_.Status -eq "Up" } | Select-Object -First 1
    return $adapter
}
```

Uses `Get-NetAdapter` to list all network adapters on the machine, filters to only those with `Status -eq "Up"` (meaning the cable is plugged in and the link is active), and returns the first one found. This gives a sensible default adapter so the user doesn't have to know their adapter's name — they can just confirm the one the script detected. If no adapter is found, the user is prompted to enter the name manually.

---

### Network Configuration — `Set-NetworkConfig`

```powershell
function Set-NetworkConfig {
    param([string]$AdapterName, [bool]$UseDHCP, [string]$IPAddress,
          [nullable[int]]$PrefixLength, [string]$Gateway,
          [string]$DNSPrimary, [string]$DNSSecondary, [string]$Domain)
    ...
}
```

The main network configuration function. It behaves differently depending on whether DHCP or static IP was chosen.

**DHCP path:**
Calls `Set-NetIPInterface -Dhcp Enabled` to turn DHCP on for the adapter. Calls `Set-DnsClientServerAddress -ResetServerAddresses` to clear any previous static DNS. Even on DHCP, the DNS servers you specified are then re-applied manually — this is important in domain environments where you need DNS pointing at a domain controller, not at whatever address DHCP hands out.

**Static IP path:**
Before setting the new address, it clears the existing one. `Get-NetIPAddress` finds any current IPv4 address on the adapter, and `Remove-NetIPAddress` removes it. `Get-NetRoute` finds the existing default gateway (`0.0.0.0/0`) and `Remove-NetRoute` removes it. This cleanup prevents conflicts when applying the new static config. Then `New-NetIPAddress` is called with the IP, prefix length, and gateway.

**Both paths:**
After IP config, `Set-DnsClientServerAddress` applies the DNS servers you provided. If a secondary DNS was given, both are passed as an array. `Set-DnsClient` sets the DNS connection-specific suffix (e.g. `grp1.local`) so that short hostnames resolve within the domain without typing the full FQDN.

---

### Hostname Configuration — `Set-SystemHostname`

```powershell
function Set-SystemHostname {
    param([string]$NewHostname)
    $current = $env:COMPUTERNAME
    if ($current -eq $NewHostname) { ... return $false }
    Rename-Computer -NewName $NewHostname -Force
    return $true
}
```

Compares the desired hostname against the current one stored in `$env:COMPUTERNAME`. If they're already the same, it warns you and returns `$false` — no change needed. If different, it calls `Rename-Computer -NewName $NewHostname -Force`, which stages the rename. The rename doesn't take effect immediately — it's applied on the next reboot. The function returns `$true` when a rename is staged, which signals back to `Main` to set the `RebootNeeded` flag so you're prompted to restart at the end.

---

### Local User Creation — `New-LocalSystemUser`

```powershell
function New-LocalSystemUser {
    param([string]$Username, [System.Security.SecureString]$Password, [bool]$IsAdmin)
    ...
}
```

First checks if the user already exists with `Get-LocalUser -Name $Username`. If they do, their password is updated with `Set-LocalUser` rather than throwing an error or skipping — useful if you re-run the script on the same machine. If the user doesn't exist, `New-LocalUser` creates them with `PasswordNeverExpires` set to `$true` (appropriate for lab environments) and a description that identifies the script as the creator for traceability.

After creation or update, the user is added to a local group. If `$IsAdmin` is `$true` they're added to the `Administrators` group; otherwise they go into `Users`. Both use `Add-LocalGroupMember -ErrorAction SilentlyContinue` so that if the user is already in the group, it doesn't throw an error.

---

### Domain Join — `Join-ADDomain`

```powershell
function Join-ADDomain {
    param([string]$DomainName, [string]$DomainUser,
          [System.Security.SecureString]$DomainPassword, [string]$OUPath = "")
    ...
}
```

Constructs a `PSCredential` object from the domain admin username and password. The username is formatted as `DOMAIN\username` so Active Directory knows which domain to authenticate against when there could be multiple domains on the network.

Calls `Add-Computer` with the credential and domain name. All parameters are splatted from a hashtable (`$params`) so the optional `OUPath` can be cleanly added only when it was provided — if you specified a custom OU, the computer account lands there instead of the default `Computers` container in AD. The function returns `$true` to signal that a reboot is required, since domain membership doesn't take effect until the machine restarts.

---

### Firewall Configuration — `Set-FirewallConfig`

```powershell
function Set-FirewallConfig {
    Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
    ...
}
```

First enables Windows Firewall on all three profiles (Domain, Public, and Private) using `Set-NetFirewallProfile`. Then creates or enables specific inbound allow rules:

**Remote Desktop (TCP 3389):**
Checks if an RDP rule already exists with `Get-NetFirewallRule -DisplayName "Remote Desktop*"`. If it does, `Enable-NetFirewallRule` turns it on. If it doesn't exist yet, `New-NetFirewallRule` creates it. This prevents duplicate rules on machines where RDP was partially configured before.

**WinRM HTTP (TCP 5985):**
Creates an inbound rule allowing WinRM traffic. Required for PowerShell remoting and Ansible to connect to this machine. Uses `-ErrorAction SilentlyContinue` so it doesn't fail if the rule already exists.

**ICMPv4 Echo (ping):**
Creates an inbound rule allowing ICMP type 8 (echo request). Without this, the machine won't respond to pings even if the network is otherwise fine — which makes troubleshooting connectivity much harder. Also uses `-ErrorAction SilentlyContinue` for idempotency.

---

### WinRM — `Enable-WinRMAccess`

```powershell
function Enable-WinRMAccess {
    Enable-PSRemoting -Force
    Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force
    Set-Service -Name WinRM -StartupType Automatic
    Start-Service -Name WinRM
    ...
}
```

`Enable-PSRemoting -Force` is the main call — it starts the WinRM service, configures the listeners on port 5985, and sets up the firewall rules for remoting. The `-Force` flag suppresses confirmation prompts and handles network profile edge cases that would otherwise block it from running.

`Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*"` sets TrustedHosts to wildcard, meaning this machine will accept WinRM connections from any host. In a production environment you'd restrict this to specific IPs, but for a lab it keeps things simple.

`Set-Service -Name WinRM -StartupType Automatic` ensures WinRM starts automatically every time the machine boots, so you don't lose remote access after a reboot.

---

### RDP — `Enable-RDPAccess`

```powershell
function Enable-RDPAccess {
    Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' `
        -Name "fDenyTSConnections" -Value 0
}
```

Enables Remote Desktop by writing directly to the Windows registry. The registry key `HKLM:\System\CurrentControlSet\Control\Terminal Server` and the value `fDenyTSConnections` control whether RDP connections are accepted. Setting it to `0` enables RDP; `1` disables it. This is exactly what happens under the hood when you tick the "Allow remote connections to this computer" checkbox in System Properties — the script just does it directly.

---

### RSAT Installation — `Install-RSATTools`

```powershell
function Install-RSATTools {
    $features = @("RSAT-AD-Tools", "RSAT-AD-PowerShell", "RSAT-DNS-Server", ...)
    foreach ($feature in $features) {
        ...
        Install-WindowsFeature -Name $feature -IncludeManagementTools
    }
}
```

Only shown as an option on Server GUI machines. Loops through a defined list of Windows features and for each one: checks if it's already installed, skips it with a warning if so, installs it with `Install-WindowsFeature` if not, and warns gracefully if the feature isn't available on that OS version. `-IncludeManagementTools` ensures the GUI snap-ins are installed alongside the underlying tools.

| Feature Name | What Gets Installed |
|-------------|-------------------|
| `RSAT-AD-Tools` | Active Directory Users and Computers, AD Domains and Trusts |
| `RSAT-AD-PowerShell` | The `ActiveDirectory` PowerShell module |
| `RSAT-DNS-Server` | DNS Manager snap-in |
| `RSAT-DHCP` | DHCP Manager snap-in |
| `RSAT-File-Services` | DFS Management |
| `RSAT-Role-Tools` | General server role management tools |
| `GPMC` | Group Policy Management Console |

---

### Connectivity Test — `Test-Connectivity`

```powershell
function Test-Connectivity {
    param([string]$Gateway, [string]$DNSPrimary, [string]$Domain)
    ...
}
```

Runs four checks after configuration is applied to verify the network is working:

1. **Gateway ping** — `Test-Connection` to your gateway IP with 2 packets. Confirms the interface is up and the route to your default gateway is working.
2. **DNS ping** — `Test-Connection` to your primary DNS server. Confirms DNS is reachable at the IP level.
3. **External ping** — `Test-Connection` to `8.8.8.8` (Google's DNS). Confirms the machine can route traffic outside the local subnet.
4. **DNS name resolution** — `Resolve-DnsName "google.com"`. Confirms DNS is actually resolving names, not just reachable. This catches situations where DNS is up but misconfigured.

All four checks print a success or warning. None of them stop the script — the machine may be isolated by design, or DNS might need a domain controller to come online first.

---

### Summary Display — `Show-Summary`

```powershell
function Show-Summary {
    param([hashtable]$Config)
    ...
}
```

Prints a formatted block showing everything in `$Config` — hostname, OS type, IP configuration, DNS servers, domain, users being created, and which optional services will be enabled. It's called twice: once before you confirm to show what's about to happen, and once at the end to confirm what was done. Reading from a single hashtable means both calls show consistent information.

---

### Main Function — `Main`

The entry point that orchestrates everything. Here is the complete execution flow:

1. **Clear screen and print header**
2. **Detect OS** via `Get-OSInfo` — stores type, server/workstation, core/GUI
3. **Detect network adapter** via `Get-ActiveAdapter` — prompts to confirm or override
4. **DHCP or static** — branches into two input flows; static collects IP, mask, gateway
5. **DNS servers** — collected for both DHCP and static
6. **Domain suffix** — e.g. `grp1.local`
7. **Hostname** — prompted, validated with `Test-ValidHostname`, confirmed
8. **Local users** — first user collected, then a `while` loop for additional users
9. **Domain join** — optional; collects domain name, admin credentials, optional OU path
10. **Services** — `Get-YesNo` prompts for firewall, WinRM, RDP, and RSAT (RSAT only on Server GUI)
11. **Summary + confirm** — `Show-Summary` displayed, user must confirm before anything changes
12. **Apply network config** — `Set-NetworkConfig` called in a `try/catch`
13. **Apply hostname** — `Set-SystemHostname` called; sets `RebootNeeded` flag if renamed
14. **Create users** — `New-LocalSystemUser` called for each user in the list
15. **Domain join** — `Join-ADDomain` called if selected; sets `RebootNeeded` flag
16. **Firewall** — `Set-FirewallConfig` called if selected
17. **WinRM** — `Enable-WinRMAccess` called if selected
18. **RDP** — `Enable-RDPAccess` called if selected
19. **RSAT** — `Install-RSATTools` called if selected and on Server GUI
20. **Connectivity test** — runs if static IP was used
21. **Final summary** — `Show-Summary` called again
22. **Reboot prompt** — if `RebootNeeded` is `$true`, prompts to restart now or later

Every setter function in steps 12–19 is wrapped in its own `try/catch` block. This means if one step fails (e.g. domain join fails because DNS isn't pointing at a DC yet), the rest of the configuration still applies — you don't lose your network config or users just because one optional step had an error.

The last line of the file — `Main` — is the actual entry point that kicks everything off.

---

## Log File Example

```
[2026-04-01 10:22:01] INFO: Detected OS: Windows Server 2019 Datacenter
[2026-04-01 10:22:03] INFO: System type: Windows Server (Desktop Experience)
[2026-04-01 10:22:05] SUCCESS: Static IP set: 192.168.4.50/24 via 192.168.4.1
[2026-04-01 10:22:06] SUCCESS: DNS configured: 192.168.4.5, 192.168.4.6
[2026-04-01 10:22:09] SUCCESS: Hostname set to: WS01 (will apply after reboot)
[2026-04-01 10:22:12] SUCCESS: User 'ben' created.
[2026-04-01 10:22:12] SUCCESS: Added 'ben' to local Administrators group.
[2026-04-01 10:22:20] SUCCESS: Successfully joined domain: grp1.local (will apply after reboot)
[2026-04-01 10:22:21] SUCCESS: Firewall enabled on all profiles.
[2026-04-01 10:22:22] SUCCESS: RDP (3389) allowed through firewall.
[2026-04-01 10:22:23] SUCCESS: WinRM enabled and configured.
[2026-04-01 10:22:24] SUCCESS: Remote Desktop enabled.
```

---

## Related Scripts

| Script | When to use it |
|--------|---------------|
| [`[ad-setup.ps1](https://claude.ai/chat/AD-Setup)`](./AD-Setup) | Run after this script to promote the machine to a domain controller |
| [`[linux-onboard.sh](https://claude.ai/chat/Linux-Onboard)`](./Linux-Onboard) | Equivalent onboarding script for Ubuntu/Rocky machines |