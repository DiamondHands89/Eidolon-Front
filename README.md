# Eidolon Front

A mobile-first gacha adventure RPG prototype. You create a Caller, walk a ten-chapter world map, collect heroes from myth and history, and fight real-time battles against Kronos and his Hollow armies.

The whole game is a single self-contained file, `index.html`. Open it in a browser and play. There is no build step and nothing to install.

## Features

- **Character creator** for the player avatar (the Caller), who also acts as the battle commander.
- **Story:** a prologue plus 10 chapters, with branching dialogue choices that grow bond.
- **World map:** each chapter is a winding path, and the avatar walks it stop by stop.
- **Real-time battles:**
  - six classes (Guardian, Warrior, Assassin, Marksman, Mage, Priest)
  - 3×3 formations of up to 6 heroes
  - energy-based Overdrives, Auto mode and ×2 speed
- **Progression:**
  - Resonance: your top 5 heroes set the level for the rest of the roster
  - stars from duplicates, four gear slots per hero, and class ranks
  - commander upgrades and faction synergies (era + oath)
  - a 12-hour idle camp
- **Summons:**
  - Age of Legends (R–SSR, including male and beast units) with a daily featured SSR and 50-pull pity
  - Divine Rite (UR/LR goddesses only) with 10-rite pity
  - a full drop-rate list in-game
- **Dates and memories:** dates at 4 locations, and replayable memory scenes unlocked at Bond Lv 2, 5 and 8.
- **Shops:** for Aether, Rank Seals, Forge Ore, Valor Crests, and packs/pass.

## Notes

- Progress saves to the browser's `localStorage`.
- **Real-money store buttons are test purchases only.** They grant items and charge nothing. A release build must route them through App Store / Google Play in-app purchases or a web checkout.
- Character art is drawn in code as placeholders until final illustrations exist.

## Deploy

To serve it with GitHub Pages: Settings → Pages → deploy from branch → `main` / root.
