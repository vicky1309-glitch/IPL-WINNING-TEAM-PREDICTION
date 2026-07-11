# IPL Win Predictor — Setup & Run Guide (VS Code)

A React web app that predicts live IPL winning probability using a Random Forest
model trained on real historical IPL data. The model runs fully in the browser —
no backend or API needed.

## Prerequisites

- **Node.js** (v18 or later) — download from [nodejs.org](https://nodejs.org) if you don't have it.
  Check your version:
  ```powershell
  node -v
  npm -v
  ```
- **VS Code** with the terminal set to PowerShell (default on Windows).

## Setup (first time only)

**1. Create a React project with Vite**
```powershell
npm create vite@latest ipl-webapp -- --template react
cd ipl-webapp
npm install
```

**2. Install the icon library the app uses**
```powershell
npm install lucide-react
```

**3. Open the project in VS Code**
```powershell
code .
```

**4. Copy `ipl_win_predictor.jsx` into the project**

Download the file from the chat first (check your Downloads folder), then run:
```powershell
Copy-Item "C:\Users\HP\Downloads\ipl_win_predictor.jsx" -Destination "src\App.jsx" -Force
```
(Adjust the source path if the file downloaded somewhere other than `Downloads`.)

## Run the app

From inside the `ipl-webapp` folder:
```powershell
npm run dev
```

You'll see output like:
```
➜  Local:   http://localhost:5173/
```

Open that URL in your browser (or `Ctrl+click` it directly in the VS Code terminal).

## Stopping the app

Press `Ctrl + C` in the terminal where `npm run dev` is running.

## Running it again later

You don't need to repeat the whole setup — just:
```powershell
cd C:\Users\HP\ipl-webapp
npm run dev
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `npm error Missing script: "dev"` | You're not inside the `ipl-webapp` folder. Run `cd C:\Users\HP\ipl-webapp` first — check your prompt ends with `ipl-webapp>`. |
| `Copy-Item : Could not find a part of the path` | You ran the copy command from the wrong folder, or the source file path is wrong. Confirm the file exists with `Get-ChildItem C:\Users\HP\Downloads\ipl_win_predictor.jsx`. |
| Red error overlay mentioning `lucide-react` | Run `npm install lucide-react` again, then restart with `npm run dev`. |
| Blank page in browser | Check the VS Code terminal for a red error message — copy/paste it back for help. |
| Port 5173 already in use | Close any other `npm run dev` terminal that's still running, or just open the URL Vite prints (it'll auto-pick a free port like 5174). |

## What's in the app

- Fill in the match situation (teams, city, target, current score, overs, wickets).
- Click **Predict Winning Probability** — this runs a real Random Forest (18 trees,
  trained on 40,000+ real IPL chase situations, ~84% test accuracy) directly in
  your browser.
- Results include an animated probability gauge, team comparison, and feature
  importance breakdown.
