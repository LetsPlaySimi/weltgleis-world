# weltgleis-world

Stations and landscape for [Weltgleis](https://github.com/LetsPlaySimi/weltgleis), the open source train simulator, built by hand by the people who play it.

## I want to drive

You do not need anything from this page. When you open a route, the game looks here, downloads the packs along it and shows them. "Scenery" in the main menu lists them all.

## I want to build

1. In the main menu, press **Edit** beside a route, or **Edit the surroundings** in the menu while you drive.
2. Build: buildings, platforms, signs, trees, signals, the shape of the ground, own models and pictures.
3. Press **Share ...** and **Send to GitHub**. The game opens a pull request here in your name.
4. A check looks at the files, then a person does. Once the pull request is merged, everybody gets your pack within a few minutes.

[CONTRIBUTING.md](CONTRIBUTING.md) says what is welcome and what is not.

Wrong or missing tracks belong into [OpenStreetMap](https://www.openstreetmap.org), where the game takes them from.

## How it works

Every folder in `packs/` is one pack:

| File | Content |
| --- | --- |
| `pack.json` | Name, authors, licence, area, and where each model and picture is from |
| `changes.json` | What stands where, how the ground is shaped, what the map got wrong |
| `models/`, `pictures/` | Own files, if there are any |

The format is described [in the main repository](https://github.com/LetsPlaySimi/weltgleis/blob/main/docs/pack-format.md).

After every change on `main`, a GitHub Action puts each pack into an archive and uploads them with an index to the release [`packs`](https://github.com/LetsPlaySimi/weltgleis-world/releases/tag/packs). The game reads the index, compares it with your line on your own computer and downloads what fits. There is no other server.

Do not edit the release by hand: the next change replaces it.

## Licences

See [LICENSE.md](LICENSE.md). In short: every pack has a free licence, which is in its `pack.json`.
