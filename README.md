# Mm2ValueBADAK

A small, responsive, static website for an unofficial MM2 community weapon-value catalog.

## Run locally
Open `index.html` in a modern browser. No installation or server is required.

## Add your real weapon data
Open `index.html` in a text editor and find:
`const weapons = [`

Replace the sample records with your verified records. Each record uses:
- `id`: unique number
- `name`: weapon name
- `category`: e.g. Knife, Gun, Pet
- `rarity`: Unique, Ancient, Chroma, Godly, Vintage
- `value`: numeric value
- `change`: `up`, `down`, or `same`
- `changed`: date as `YYYY-MM-DD`
- `image`: image path or direct image URL (leave empty for placeholder)
- `description`: detail text

Example:
{
  id: 9,
  name: "Your Weapon",
  category: "Knife",
  rarity: "Godly",
  value: 125,
  change: "up",
  changed: "2026-12-13",
  image: "images/your-weapon.png",
  description: "Your notes here."
}

For local images, create an `images` folder beside `index.html` and use paths like `images/your-weapon.png`.

## Publish free with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a new public repository named `mm2valuebadak`.
3. Upload `index.html`, `README.md`, and the `images` folder if you use local images.
4. Open repository Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select `main` and `/ (root)`, then Save.
7. Wait for deployment. GitHub will show the public website URL in the Pages section.

## Important
This starter includes clearly labeled sample entries only. Replace them with verified current game data before sharing as a real price guide. This is an unofficial fan project and is not affiliated with Roblox or the creators of Murder Mystery 2.
