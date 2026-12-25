# Little Life RPG — Prototype 0.2

A cozy, local-first personal life RPG PWA prototype.

## Deploy / update with GitHub Pages

Upload the contents of this folder to the root of your existing GitHub repository and commit the changes. Keep `index.html`, `manifest.json`, and `sw.js` at the repository root, and keep the two PNG icons inside the `icons/` folder. GitHub Pages will publish the update automatically.

After deployment, open the site in Chrome. If the old version remains visible, close the app completely and reopen it; the service worker cache has been bumped to v02.

## Current features

- Daily quests and repeatable daily completion tracking.
- Special quests with one-time rewards. Unchecking and rechecking a completed special quest does not award XP or inventory items again.
- Inventory and hidden achievement placeholders.
- Records for daily completions and streaks.
- JSON export and restore from Settings.
- One Obsidian URI shortcut in Settings. Paste a URI copied from Obsidian and tap Save & open. The app opens Obsidian but does not read or sync the vault.
- Local browser storage; no cloud sync or account system.

## Backup

In Settings, tap **Export backup (.json)** to download `little-life-rpg-backup.json`. To restore, choose that JSON file under **Restore from a backup file**. Restoring replaces the current save, so export a backup first if needed.

## Limitations

- No Calendar integration or notifications yet.
- Data is stored locally in the browser on this device. Export backups regularly.
- Obsidian is a link-out only; it does not scan or sync vault contents.
- This is a prototype, not a production app.
