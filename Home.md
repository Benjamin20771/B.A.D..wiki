<html>
<body>
<!--StartFragment--><html><head></head><body><h1>B.A.D. Wiki — Home</h1>
<p>Welcome to the documentation wiki for <strong>B.A.D.</strong> A personal repository of sysadmin scripts and tooling built for real Proxmox lab environments.</p>
<hr>
<h2>Pages</h2>
<h3>Scripts</h3>

Wiki Page | Script | Language | Description
-- | -- | -- | --
Windows Onboard | windows-onboard.ps1 | PowerShell | Interactive Windows system setup
Linux Onboard | linux-onboard.sh | Bash | Interactive Linux system setup
AD Setup | ad-setup.ps1 | PowerShell | Active Directory DC promotion & user creation

<h2>Repo Structure</h2>
<pre><code>B.A.D./
├── Scripts/
│   ├── windows-onboard.ps1
│   ├── linux-onboard.sh
│   └── ad-setup.ps1
└── Projects/
    └── Scriptinator/
</code></pre>
<hr>

## Pages

### Scripts
| Wiki Page | Script | Language | Description |
|-----------|--------|----------|-------------|
| [[Windows Onboard](LINK)] | `windows-onboard.ps1` | PowerShell | Interactive Windows system setup |
| [[Linux Onboard](LINK)] | `linux-onboard.sh` | Bash | Interactive Linux system setup |
| [[AD Setup](LINK)] | `ad-setup.ps1` | PowerShell | Active Directory DC promotion & user creation |

### Projects
| Wiki Page | Project | Stack | Status |
|-----------|---------|-------|--------|
| [[Scriptinator](LINK)] | Scriptinator | C# .NET 10 / Python 3.13 | In Progress |
| [[Scriptinator Roadmap](LINK)] | Scriptinator | — | Planned features & known issues |

---

## Script Run Order

For setting up a new Windows domain environment, scripts should be run in this order:

```
1. windows-onboard.ps1   →   on each Windows machine (sets up networking, users, RDP, WinRM)
2. ad-setup.ps1          →   on DC1 first (promotes to primary DC, creates forest)
3. ad-setup.ps1          →   on DC2 (auto-detects DC1, promotes as additional DC)
```

Linux machines can be onboarded independently with `linux-onboard.sh` at any point.

---
