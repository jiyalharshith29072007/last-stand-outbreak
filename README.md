# Last Stand: Outbreak

A small, browser based, third person zombie survival game set in Greybridge. Play as Mara, follow Eli's emergency beacon through the ruined town, and survive the infected on the way to the radio tower.

## Play

The game uses Three.js from jsDelivr, so you need an internet connection. Run a local web server from this folder:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

### Controls

- **WASD** move
- **Mouse** turn and aim
- **Left click** fire
- **R** reload
- **Shift** sprint
- **Esc** release the mouse

## GitHub Pages

This repository includes a GitHub Actions workflow in `.github/workflows/pages.yml`. Create a GitHub repository, push these files to its `main` branch, then open **Settings → Pages** and set the build source to **GitHub Actions**. The workflow will publish the game at the repository's Pages address.

## Tech

- Single page HTML/CSS/JavaScript project
- Three.js 0.187.0 loaded from jsDelivr via an import map
- No build step or external game assets

The town, characters, rifle, and zombies are procedural low poly meshes created in the game code.
