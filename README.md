# RepoReaper • Dirt Town Mods

[**Download the launcher for Windows**](https://github.com/M0T0FAM93/dirttown-mods/releases/latest/download/RepoReaper.exe)  ·  [All downloads](https://github.com/M0T0FAM93/dirttown-mods/releases/latest)

I wanted one place to grab my mods, see what’s on my PC and get back to digging. Run Dirt Town through Steam once, close it, then open RepoReaper.exe. No GitHub account needed.

![Mod library](art/launcher.png)

## What’s in here

- [**Beams, Slabs & Ramp**](https://steamcommunity.com/sharedfiles/filedetails/?id=3864476362) — Four beams from 6 to 12 m, three slabs and a 4 × 4 m ramp.
- [**Pipes & Bridge Decks**](https://steamcommunity.com/sharedfiles/filedetails/?id=3864476681) — 16 pipe sections from 0.9 to 3.6 m in diameter, plus 16 decks. Pick dirt or gravel for each size below.
- [**Attachment Limit Increaser**](https://github.com/M0T0FAM93/dirttown-mods/releases/latest/download/Attachment-Limit-Increaser.zip) — Changes `parked_each` from 2 to 100. **Leaving a ton of attachments on site can tank your FPS.** Send the extras back before removing it.

| Deck width | Lengths |
| --- | --- |
| 4 m | 4, 8, 12 m |
| 6 m | 4, 8, 12 m |
| 8 m | 4, 8 m |

## Already used my old installer?

1. Close the game and open **Installed**. Search for **Parked Tools**.
2. Pick **Switch to launcher** to back up the old copy and install the current one. Pick **Uninstall** to go back to the normal limit on the next launch.
3. The old Crossings installer also changed water pipe sizes and enabled Extended Luau. You can remove **Larger water pipes** and turn off **Extended Luau** separately. Other scripts might rely on it.
4. For a Workshop item, **Unsubscribe on Steam** opens its own page. Click **Unsubscribe** there, wait for Steam to sync and rescan. If the game still has a cached copy, start it once through Steam and exit.

## A few things to know

- Back up your saves before changing mods. Match your friends’ mods for multiplayer.
- Use Steam or the launcher for each concrete pack. Avoid installing the same pack twice. Look in the Forward Station under Attachments.
- The two concrete packs work without a loader. The optional pipe alignment script needs Extended Luau. Only enable it for scripts and hosts you trust.
- The attachment mod needs [Dirt Town Mod Loader](https://github.com/veilednet/DirtTownModLoader/releases). The launcher offers 4.1.5 on the tested Steam build 27535554. The separate ZIP needs a compatible loader installed first. Removing a mod keeps the shared loader in place.
- **Installed** scans the selected profile, game mods folder and locally downloaded Workshop content. It shows local copies, including other creators’ mods. Steam handles subscriptions. The launcher leaves Workshop files and author copies alone.
- **Backups** opens the backup folders. To undo a removal, close the game and move the saved copy into the original mods folder under its original name. Keep just one copy.
- **Updates** checks my GitHub catalog for launcher-managed mods. You choose when to install. **Settings → Show beta mods** adds unfinished versions when I post them. They can break saves.
- Windows x64, .NET Framework 4.8 and Steam. The EXE is unsigned. This is an unofficial launcher.

Thanks to [Dandily for Dans Concretes](https://steamcommunity.com/sharedfiles/filedetails/?id=3856834040) for the inspiration and [veilednet](https://github.com/veilednet/DirtTownModLoader) for the loader. Loader and Dear ImGui licenses are included with the loader.
