# Realm of Legends — Хроники Эльдории

Browser RPG prototype in Russian. No build step or dependencies: open `index.html` or deploy it as a GitHub Pages static site.

## Features
- Character creation: Warrior, Mage, Archer.
- Class-based attributes, health, experience and leveling.
- Procedurally decorated fantasy world map with selectable regions.
- Auto-combat farming with monster drops, gold and XP.
- Equipment slots, inventory, equipping/unequipping and a town merchant.
- Local progress persistence with localStorage.

## Run locally
Open `index.html` in a modern browser.

## Deploy
The included GitHub Actions workflow publishes the repository root to GitHub Pages on pushes to `main`. In repository Settings → Pages, choose **GitHub Actions** as the build and deployment source if it is not already selected.

## Prototype notes
This is a front-end game prototype. Progress is stored in the current browser only; there is no account system, server-side persistence or multiplayer yet.
