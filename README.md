# Little Life RPG — Prototype 0.2 with Navigation Icon Preview

This package is based on the existing Prototype 0.2 and preserves its current functionality and local data model.

Changes in this preview:
- Replaced text/Unicode navigation symbols with the approved pixel-art PNG icons.
- Added icons for the five currently implemented navigation destinations: Home, Quests, Inventory (Bag), Records, Settings.
- Kept Achievements inside the existing Inventory/Bag page and Events as an icon asset only; no non-functional navigation destinations were added.
- Added a compact fixed bottom navigation layout suitable for mobile.

Icon files are in `assets/nav/`. This is a provisional integration preview, not the full planned Home redesign.


Navigation refinement: removed individual button frames and gradients. Icons now sit directly on the shared bottom navigation surface, labels remain below, and the selected page uses a soft gold glow plus a small underline. Service-worker cache version updated to v04.
