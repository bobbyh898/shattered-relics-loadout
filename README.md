# Shattered Relics Fragment Loadout Builder

A static, dependency-free website. Open `index.html` locally or publish the folder with GitHub Pages.

## Features
- Eight fragment slots by default, with selectable 4–8 slot limits
- Search and set filtering
- Live set-bonus activation and matching-fragment highlighting
- Save named loadouts in this browser using localStorage
- Share a loadout through a URL hash; no account or server required

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under build/deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site; copy the URL shown in Pages settings.

The website is static and has no backend. Saved presets remain in each visitor's own browser; share links encode only the selected fragment names.

## Data source
Set thresholds, effects and fragment membership are based on:
https://wiki.modeps.com/index.php?title=Shattered_Relics/Fragments
