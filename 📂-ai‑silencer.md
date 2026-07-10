Windows Debloat & Privacy Scripts

The **`reduce-telemetry.ps1`** script now disables a *bounty* of scheduled telemetry tasks (the usual suspects plus a handful of hidden culprits).

> **⚠️** Run every file **as Administrator** (right-click PowerShell → *Run as administrator*).  
> Logs land in the sibling **`logs/`** folder.

### 1️⃣ `disable-cortana.ps1` - Cortana, gone-to-the-back-of-the-stage 🎭  

```powershell
<#
.SYNOPSIS
    Gives Cortana the silent treatment: stops its task, disables the service,
    and hides the tile so it never dares to whisper again. 🦗
#>
```

### 2️⃣ `disable-copilot.ps1` - Boot the Copilot from the cockpit ✈️  
```powershell
<#
.SYNOPSIS
    Removes Windows Copilot from the cockpit: stops its daemon, erases the UI
    and smashes the registry flag. The AI side-kick never sees the sky again. 🌥️
#>
```

### 3️⃣ `disable-chat-service.ps1` - Silence the built-in Windows Chat 🤐  

```powershell
<#
.SYNOPSIS
    Turns the “Chat” service off, optionally purges the Store app, and
    leaves a tidy log for future bragging rights. 📜
#>
```

### 4️⃣ `reduce-telemetry.ps1` - Telemetry **shrink-ray** (now with a whole fleet of tasks) 📡🛠️  

```powershell
<#
.SYNOPSIS
    Slashes Windows telemetry to the bone, disables the DiagTrack service,
    forces the “Basic” telemetry level, and wipes out a *barrage* of scheduled
    data-collection tasks. Think of it as a privacy-nuke with a smile. 😎
#>
```

### 📦 Quick usage

```powershell
# Open an elevated PowerShell window
cd C:\Path\To\ai-silencer
.\disable-cortana.ps1
.\disable-copilot.ps1
.\disable-chat-service.ps1
.\reduce-telemetry.ps1
```