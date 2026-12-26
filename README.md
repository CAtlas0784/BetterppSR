# Better ppSR

An upgrade for ppSR, for Honkai: Star Rail 4.8.51. It sits between the game and `ppsr.exe`, lets ppSR do what it can, and answers the rest itself.

It is one file, `betterppSR.exe`. It does not change `ppsr.exe` or the game's files. You still need ppSR, get it from its own Discord.

## What it adds

- **Fights on the map.** Hit a monster and the fight starts, with your team, light cones, relics and ppSR's buffs. You can fight that monster's own enemies, or the ones you set up in srtool.
- **Battle background.** Choose where fights take place, from 95 backgrounds, without going to that map.
- **More maps.** Teleport by map name, also to maps that make ppSR crash or that it does not have.
- **Systems ppSR lacks**, such as Warp, Mail, Shop, endgame modes and Currency Wars.
- **Free camera and time control.** Freeze or slow down time, with or without the camera. You can keep walking while the camera is on.
- **Cosmetics.** Trailblazer outfits, head frames, phone themes, chat bubbles, cards and icons.
- **Crash protection.** If ppSR stops working, the add-on keeps your game running.
- **OMG WATERMARK.** You will know it when you see it.

## Setup

You need Windows, [Cultivation](https://github.com/Grasscutters/Cultivation), ppSR, and the 4.8.51 client.

1. Start `ppsr.exe`.
2. Start `betterppSR.exe` and press **Start**. If it does not find ppSR, open **Folder** at the bottom of the window and enter ppSR's `misc` folder.
3. In Cultivation, set the server address to `127.0.0.1` and the port to `21001`, not 21000.
4. Start the game from Cultivation.

The window shows **Connected** when the game is in. Keep it open while you play.

Windows may warn about an unknown publisher, because the file is not signed.

## Keys

| Key | What it does |
|---|---|
| `F8` | Free camera on or off |
| Arrow keys | Move the camera |
| `Page Up` / `Page Down` | Camera up or down |
| Right mouse button | Look around |
| `=` / `-` | Camera faster or slower |
| `F9` | Slow motion |
| `F10` | Freeze time |
| `F11` | Normal time |
| `\` | Hide the game's UI |

You can change all of them in the window, except the right mouse button and `\`. Time goes back to normal when the scene changes or a fight starts.

## Your own enemies and backgrounds

- Set up the enemies in srtool as usual, then turn on **Use my own enemies**. Any monster on the map now starts that fight.
- Choose a **Battle background** in the window. `stage_id` does not change the background, it only sets the enemies, waves and rules.
- To choose the background in srtool instead, set its server address to `http://localhost:21001` and leave the window on **The map I am on**.

## Known limits

- It is made for client 4.8.51. Other versions **may** not work.
- Many backgrounds have not been tried yet, above all the ones that belong to a map, such as Herta Space Station, Jarilo-VI and the Luofu. Choosing the background in srtool has not been tried in the game either.
- Light cones and relics you change in the game go back to ppSR's after the next login. Change them in `freesr-data.json` to keep them.
- Many event minigames do not work.
- Some monsters do not start a fight, because the map data does not say which one. **Use my own enemies** may help there.

## Problems

- **The game shows another server, or the add-on does nothing.** Close every other local server. Several of them use ports 21000 and 23301, as ppSR does.
- **Error 1001_1 at login.** Restart `ppsr.exe`, then `betterppSR.exe`.
- **Something else.** Open **Log** in the window and add it to your report, together with a screenshot and the map name. The files are in `%APPDATA%\Better ppSR`.

## Credits

- ppSR by AFN. This is a separate fan project, not made or supported by the ppSR team.
- Code from or based on GaCy GO by CAtlas0784, Currency-War-SR by xevviedev, and ppSR-Freecam by Agyt (original source).
- Data and layouts from FreeSR, minatoSR, LunarCore, AstralOS, Dimbreath's TurnBasedGameData and Prydwen.gg.

## License

Better ppSR contains code under the GNU Affero General Public License v3.0. The full text is in the window under **Credits and license**.

It is free. If you paid for it, ask for your money back.

Honkai: Star Rail and its data belong to their owner. This is a fan project with no connection to HoYoverse.
