# Atom AI - Local Setup Guide

## How to run on your computer (VS Code)

1.  **Install Node.js**: Make sure you have [Node.js](https://nodejs.org/) installed.
2.  **Open Terminal**: Press `Ctrl + ~` in VS Code.
3.  **Install Tools**: Run this command:
    ```bash
    npm install
    ```
4.  **Start App**: Run this command:
    ```bash
    npm run dev
    ```
5.  **Open App**: Ctrl+Click the link shown (usually `http://localhost:5173`).

---

## ⚠️ Troubleshooting

### Windows: "npm cannot be loaded because running scripts is disabled"
If you see a red security error in VS Code, it is because Windows blocks scripts by default.

**Fix 1:** Run this command in the terminal to allow npm:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Fix 2:** Switch your terminal to **Command Prompt (cmd)** instead of PowerShell.

### "API Key Missing"
1. Create a file named `.env` in this folder.
2. Add your key inside it like this:
   ```
   API_KEY=AIzaSy...
   ```
3. Restart the terminal (`npm run dev`).
