# Little Life RPG — Prototype 0.1

## What's included
- Pixel-art inspired responsive interface
- Dailies and special quests
- Custom daily reset time
- EXP and levels
- Basic hidden achievement unlocks
- Records: monthly/yearly daily completion counts and streaks
- Local browser save, JSON export/import
- One Obsidian URI shortcut field

## Try it
Open `index.html` in a modern browser. For installable PWA behavior, host the folder on an HTTPS static host (for example GitHub Pages) and open the hosted URL in Android Chrome, then choose **Add to Home screen / Install app**.

## Important prototype notes
- Data is stored in browser localStorage on that device/browser. It is not synced across devices.
- Export a JSON backup before clearing browser data or moving devices.
- Daily refresh time affects the RPG day boundary. This prototype does not send notifications.
- Special quest dates are labels only; no automatic reminders yet.
- Obsidian integration is a user-provided `obsidian://` deep link, not automatic vault scanning.
- The initial achievements are simple demo rules and will be refined in later versions.
