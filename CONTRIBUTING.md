# Contributing

The editor of the game does the work for you: build something, press **Share ...** and then **Send to GitHub**. You can also open a pull request by hand; one folder in `packs/` is one pack.

## Rules

- **Only files that you may share.** Models and pictures have to be made by you, or have one of the licences CC0, CC BY or CC BY-SA 4.0. "Found on the internet" is not a licence. Nothing from other games, from street views or from map services.
- **No real advertising, brands or logos**, also not those of railways and shops. Invent something.
- **No recognisable people and no readable number plates** in pictures.
- **Nothing forbidden or hateful**, for example forbidden symbols, also not as graffiti.
- **Only what can be seen from public places.** Nothing about the inside of buildings or who lives there.
- One pack for one place, such as a station. That way several people can work on a line at the same time.
- Everything around the packs is in English. The names of places and the texts on signs are in the language of the place.

It does not have to be perfect. A better version can follow at any time, also from somebody else.

## Sizes

| | At most |
| --- | --- |
| One file | 10 MB |
| One model | 150 000 triangles |
| One picture | 4096 x 4096 pixels |
| One pack | 40 MB, 60 km across |

Smaller is better: everybody who drives past has to download it.

## Checking a pack yourself

With a copy of [weltgleis](https://github.com/LetsPlaySimi/weltgleis) and the .NET 10 SDK:

```bash
dotnet run --project ../weltgleis/tools/Weltgleis.Packs -- check packs/my-pack
```

## Who gets named

The people in `authors` of `pack.json`, in the list of scenery in the game. If you improve the pack of somebody else, add yourself and leave the others.

## For maintainers

- Look at the pictures and models in a pull request before merging. The check knows formats and sizes, not contents.
- Merging publishes. To take a pack back, delete its folder; it then also disappears from the computers of the players.
- The workflows use a fixed version of the main repository. When the format of packs changes, change `TOOL` in both of them.
- A release holds at most 1000 files. Before there are about 450 packs, they have to be spread over several releases.
