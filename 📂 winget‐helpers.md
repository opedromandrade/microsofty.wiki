| 🗂️ Script | 🎯 Goal | ✨ What It Does |
|----------|----------|----------------|
| **install‑batch.ps1** | Bulk‑install a list of apps | Reads a `packages.txt` (one package ID per line) and runs `winget install –silent –accept‑source‑agreements`. |
| **update‑all.ps1** | Keep everything fresh | Calls `winget upgrade –all –silent` and logs the results to `update‑log.txt`. |
| **uninstall‑bloat.ps1** | Remove unwanted pre‑installed software | Uses a predefined array of known bloatware IDs (e.g., *Microsoft.3DBuilder*, *Microsoft.XboxApp*) and runs `winget uninstall` quietly. |
| **cleanup‑winget.ps1** | Clear caches & temp files | Deletes `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_*\LocalCache` and runs `winget clean` to free space. |
| **audit‑installed.ps1** | Generate an inventory report | Dumps `winget list --source winget` to `installed‑inventory.csv` with version numbers, useful for compliance or tracking. |

To run each script just type on your terminal ou PowerShell with elevated Admin priveliges <br>`$ powershell.exe -ExecutionPolicy Bypass -File .\the_file_you_choose.ps1 `

Feel free to cherry‑pick, combine, or expand these ideas to suit your workflow. Happy wing‑winging! 🚀

