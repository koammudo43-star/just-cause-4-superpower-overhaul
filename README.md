# Just Cause 4 Superpower Overhaul

Rico becomes a caped hero. He flies, stops time and turns it back, shoots heat from his eyes, calls down lightning, swings a tank by its barrel and flies straight through buildings. A villain with the same powers can come after him. The sea gets caves, corals and fish. Made by Claude and 9tailssusanno98.

**This is a work in progress.** New in 1.2: a villain, flying through buildings, a power wheel, a camera button, and lasers and water that stay in place. See the [changelog](CHANGELOG.md).

**[Download](../../releases/latest)**: one zip for Windows, Linux and Steam Deck.

![Hero](docs/hero.jpg)

## What is in it

* **Flying** in three styles, from exact to loose, with sonic booms and shock waves. Fly up far enough and you reach space, with planets and stars.
* **Super speed** on land and water, super jumps, a ground slam and a ground punch.
* **Powers on LT and RT**: heat vision, lightning hands that bring a storm, wind breath, Crush, and fighting in three styles.
* **Flying super kick** into a soldier, a car or a helicopter, with a shock wave.
* **Straight through buildings.** In fast flight he goes in at the front and out at the back, and leaves burning holes. Only he can pass: cars, people and bullets still meet a wall.
* **Evil Rico**, a villain with your powers. Call him from the menu, in three strengths. He flies, shoots a violet beam, blocks lightning and breaks out of your Crush.
* **Turn back time.** People stand up again and broken things become whole.
* **Hands on everything.** Grab people, cars, boats and helicopters, throw them, swing a helicopter by its tail, or land on a jet and rip a wing off.
* **Tanks by the barrel.** Take a tank by its gun in flight, spin it round, slam it into the ground right and left, and throw it.
* **Tornadoes**, one or two at a time. The second one goes its own way.
* **The sea**: 24 big cave systems with rooms, shafts, ruins and a room with air, about 750 small caves, corals, kelp and sea grass, and bigger fish near you. The hero breathes under water. **On land**: more animals and birds.
* **Effects in the light of the game**: dust, smoke and spray take the sun, the sky and the haze of the place they are in.
* **Your camera**: farther back at the press of a button, or moved sideways, up and down.
* **A menu in the game** with a switch for almost everything: hold LB + RB, or press F8.

![Heat vision on a satellite dish, lifting a car, a karate kick, Jupiter from space](docs/powers.jpg)

## What you need

* Just Cause 4 on Steam, build 4110618 (the current one). On any other version the powers stay off.
* [ReShade](https://reshade.me) 6.8 or newer, the download **with full add-on support**. It draws the suit, the effects and the menu.
* The **Just Cause 3 outfit** in the game, if you want to see the suit. The powers work in any clothes.
* A controller is best. Mouse and keyboard work too.

## Install

1. Install ReShade: choose `JustCause4.exe`, then **DirectX 10/11/12**. You don't need any of its effects.
2. Open the zip and drag everything in it into your game folder, where `JustCause4.exe` is. In Steam: right-click the game, *Manage*, *Browse local files*.
3. In the game folder, open `Just Cause 4 ModManager and Loader` and start the program with the same name. It finds the sea and animal mods by itself and builds them from your game files. The first time this takes a few minutes. Close it when it says it is done.
4. Start the game and put on the Just Cause 3 outfit.

**Linux and Steam Deck:** in step 3, run `./install.sh` in that folder, then start the manager from your menu. In Steam, set these launch options for the game:

```
WINEDLLOVERRIDES="xinput9_1_0=n,b;dxgi=n,b" %command%
```

ReShade itself needs a few more steps under Proton.

The programs are not signed, so Windows may warn you the first time: choose *More info*, then *Run anyway*.

## Buttons

| | Controller | Keyboard |
|---|---|---|
| Menu | hold LB + RB | F8 |
| Hero or normal Rico | click both sticks | F6 |
| Fly on and off | click the right stick | F7 |
| Faster / up / down | RT / A / LB | Shift / R / C |
| Stop in the air | B | Q |
| Dive and ground slam | hold B in the air | Ctrl |
| Super speed | click the left stick | Caps Lock |
| Super jump | hold A | hold Space |
| Choose a power | tap D-pad left or right, or hold it for the wheel and point with the right stick | |
| Use it | LT or RT | right mouse button |
| Turn back time | hold D-pad down | hold H |
| Camera farther back | tap D-pad up (three steps, then normal) | |
| Move the camera | hold D-pad up + right stick | |
| Grab, then throw | X | G |
| Flying kick | A in fast flight | Space in fast flight |
| Dash | Y | Z |
| Karate kick | B on foot | Q |
| Ground punch | hold B on foot | Ctrl |
| Tornado | hold RB while flying | T |
| On a jet | tap X: rip a wing off, hold X: take the jet | G |
| A tank, in flight | X: take it by the barrel, X again: throw it, hold X: let go | G |
| With a tank | hold B: spin, RB near the ground: slam | hold Q: spin, Ctrl near the ground: slam |

Every line in the menu says how its power works. Your settings are in `hero.ini`.

## Good to know

* **Blood.** Arms can be torn off and people can burn to the bone. Turn it off in the menu: *Powers one by one*, *Blood and bones*.
* **Single player only.** Turn the mod off before you play anything online.
* **The sea and animal mods have their own switches** in the manager.
* **Enemies and regions** in the menu can make freed regions hostile again. This is not saved.

## If something goes wrong

* **No suit, no menu:** ReShade is missing, or it is the version without add-on support.
* **The menu says the suit needs the outfit:** put on the Just Cause 3 outfit.
* **The game crashes near the coast:** switch off *Underwater caves* in the manager. The caves are the newest part and have been tested the least.
* **Report a problem:** open an issue and add `hero.log` from the game folder and `hero.log` from `SuperpowerOverhaul/hero`.

## Update from 1.1 or 1.0

Close the game, drag everything in the new zip into the game folder and replace the files. Coming from 1.0, start the manager once as well, so it builds the big caves. To keep your own settings, don't replace `hero.ini`.

## Uninstall

Switch the mods off in the manager. Then delete `xinput9_1_0.dll`, `JC4Hero.addon64`, `JC4Space.addon64`, `JC4Animals.addon64`, `JC4Caves.addon64`, `hero.ini`, `animals.log`, `caves.log`, every `hero*.log` and the folders `SuperpowerOverhaul`, `jc4mods` and `Just Cause 4 ModManager and Loader` from the game folder. No original file was changed.

## What was tested

* Played on a Steam Deck with the Steam version of the game, in the version this one was made from. That covers flying, the lasers, two tornadoes, flying through buildings, tanks by the barrel, the flying kick, turning back time and the big caves. Evil Rico was fought in the game, but the way he flies has been changed since.
* **Only tested outside the game so far:** Evil Rico's new flying, the camera button, the power wheel, cutting a wing off with the lasers, the fix for the blimp crash, and the corrected corals, kelp and sea grass.
* This download keeps its files in the game folder instead of on our Deck. That was tested outside the game. **It has not been tried on a real Windows PC yet.** If you do, please open an issue and tell us how it went.

## Credits

See [CREDITS.md](CREDITS.md). The mod manager is also a [project of its own](https://github.com/koammudo43-star/just-cause-4-modmanager-and-loader).

MIT licence for our own work. Just Cause is a trademark of its owner. This project is not connected to Avalanche Studios or Square Enix.
