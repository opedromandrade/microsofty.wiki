## 📂 `winget‑helpers/` – Suggested Scripts  

| 🗂️ Script | 🎯 Goal | ✨ What It Does |
|----------|----------|----------------|
| **install‑batch.ps1** | Bulk‑install a list of apps | Reads a `packages.txt` (one package ID per line) and runs `winget install –silent –accept‑source‑agreements`. |
| **update‑all.ps1** | Keep everything fresh | Calls `winget upgrade –all –silent` and logs the results to `update‑log.txt`. |
| **uninstall‑bloat.ps1** | Remove unwanted pre‑installed software | Uses a predefined array of known bloatware IDs (e.g., *Microsoft.3DBuilder*, *Microsoft.XboxApp*) and runs `winget uninstall` quietly. |
| **cleanup‑winget.ps1** | Clear caches & temp files | Deletes `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_*\LocalCache` and runs `winget clean` to free space. |
| **audit‑installed.ps1** | Generate an inventory report | Dumps `winget list --source winget` to `installed‑inventory.csv` with version numbers, useful for compliance or tracking. |

### Quick Tips for All Scripts  
- **Add `-ErrorAction Stop`** and wrap calls in `try / catch` blocks for clean error handling.  
- **Log everything** to a timestamped file (`$log = "logs\$(Get-Date -Format 'yyyyMMdd_HHmmss').log"`).  
- **Run as admin** – most winget operations need elevated privileges.  
- **Make them modular** – export functions (`function Install‑Package { … }`) so you can dot‑source them in other scripts.  

Feel free to cherry‑pick, combine, or expand these ideas to suit your workflow. Happy wing‑winging! 🚀

