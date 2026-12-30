# Just Cause 4 Superpower Overhaul

Rico becomes a caped hero. He flies, stops time and turns it back, shoots heat from his eyes, calls down lightning, swings a tank by its barrel and flies straight through buildings. A villain with the same powers can come after him. The sea gets caves, corals and fish. Made by Claude and 9tailssusanno98.

**This is a work in progress.** New in 1.3: people really react when you hit them, a new fighting style, a slow lift-off, a better super jump, a hard stop from super speed, and keys and buttons you can change. See the [changelog](CHANGELOG.md).

**[Download](../../releases/latest)**: one zip for Windows, Linux and Steam Deck.

> [!IMPORTANT]
> **Start the mod manager once after you install or update.** Without it, people don't react to your hits the new way, and the sea and animal mods are missing.
>
> 1. Close the game and drag everything in the zip into your game folder.
> 2. In the game folder, open `Just Cause 4 ModManager and Loader` and start the program with the same name. On Linux and Steam Deck, run `./install.sh` there first.
> 3. Wait until it says it is done, close it, and start the game.
>
> The manager is already in the zip. It also has its own page: **[Just Cause 4 ModManager and Loader](https://github.com/koammudo43-star/just-cause-4-modmanager-and-loader)** ([download](https://github.com/koammudo43-star/just-cause-4-modmanager-and-loader/releases/latest)).

![Hero](docs/hero.jpg)

## What is in it

* **Flying** in three styles, from exact to loose, with sonic booms and shock waves. Fly up far enough and you reach space, with planets and stars.
* **Lift off slowly** in a ring of dust, or shoot straight up into the sky.
* **Super speed** on land and water, super jumps, a ground slam and a ground punch. He stops hard, with his heels in the ground.
* **Powers on LT and RT**: heat vision, lightning hands that bring a storm, wind breath and Crush.
* **Fighting in four styles**: Kickboxing, Fast hands, Karate and Flow. Soldiers and townspeople take every blow with their whole body: the head snaps back, they fold over, stagger, and go down at the end of a row.
* **Flying super kick** into a soldier, a car or a helicopter, with a shock wave.
* **Straight through buildings.** In fast flight he goes in at the front and out at the back, and leaves burning holes. Only he can pass: cars, people and bullets still meet a wall.
* **Evil Rico**, a villain with your powers. Call him from the menu, in three strengths. He flies, shoots a violet beam, blocks lightning and breaks out of your Crush.
* **Turn back time.** People stand up again and broken things become whole.
* **Hands on everything.** Grab people, cars, boats and helicopters, throw them or put them down gently, swing a helicopter by its tail, or land on a jet and rip a wing off.
* **Tanks by the barrel.** Take a tank by its gun in flight, spin it round, slam it into the ground right and left, and throw it.
* **Tornadoes**, one or two at a time. The second one goes its own way.
* **The sea**: 24 big cave systems with rooms, shafts, ruins and a room with air, about 750 small caves, corals, kelp and sea grass, and bigger fish near you. The hero breathes under water. **On land**: more animals and birds.
* **Effects in the light of the game**: dust, smoke and spray take the sun, the sky and the haze of the place they are in.
* **Your camera**: farther back at the press of a button, or moved sideways, up and down.
* **A menu in the game** with a switch for almost everything: hold LB + RB, or press F8. Every key and every controller button can be changed there.

![Heat vision on a satellite dish, lifting a car, a karate kick, Jupiter from space](docs/powers.jpg)

## What you need

* Just Cause 4 on Steam, build 4110618 (the current one). On any other version the powers stay off.
* [ReShade](https://reshade.me) 6.8 or newer, the download **with full add-on support**. It draws the suit, the effects and the menu.
* The **Just Cause 3 outfit** in the game, if you want to see the suit. The powers work in any clothes.
* A controller, or mouse and keyboard. A controller is best.

## Install

1. Install ReShade: choose `JustCause4.exe`, then **DirectX 10/11/12**. You don't need any of its effects.
2. Open the zip and drag everything in it into your game folder, where `JustCause4.exe` is. In Steam: right-click the game, *Manage*, *Browse local files*.
3. In the game folder, open `Just Cause 4 ModManager and Loader` and start the program with the same name. It finds the sea, animal and hit reaction mods by itself and builds them from your game files. The first time this takes a few minutes. Close it when it says it is done.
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
| Lift off slowly | hold A on the ground | hold Space on the ground |
| Shoot straight up | hold RT + A, stick still | hold Shift + Space |
| Stop in the air | B | Q |
| Dive and ground slam | hold B in the air | Ctrl |
| Super speed | click the left stick | Caps Lock |
| Hard stop from super speed | B | Q |
| Super jump | tap A | tap Space |
| Choose a power | hold D-pad right for the wheel, point with the right stick | V: the next one, hold V: the wheel goes round, 4 to 9: one power at once |
| Use it | LT or RT | right mouse button |
| Fighting (choose it on the wheel) | X and B: two rows of blows, Y: dash to an enemy | G and Q, Z: dash to an enemy |
| Next fighting style | RB while the wheel is open | N |
| Turn back time | hold D-pad down | hold H |
| Camera farther back | tap D-pad up (three steps, then normal) | Y |
| Move the camera | hold D-pad up + right stick | hold Y + arrow keys |
| Grab, then throw | X (while Fighting is chosen: hold X) | G |
| Put it down gently | hold B (in the air it drops) | hold Q |
| Flying kick | A in fast flight | Space in fast flight |
| Dash | Y | Z |
| Karate kick | B on foot | Q |
| Ground punch | hold B on foot | Ctrl |
| Tornado | hold RB while flying | T |
| On a jet | tap X: rip a wing off, hold X: take the jet | G |
| A tank, in flight | X: take it by the barrel, X again: throw it, hold X: let go | G |
| With a tank | hold B: spin, RB near the ground: slam | hold Q: spin, Ctrl near the ground: slam |

To change them, open the menu: *Keyboard* or *Controller buttons*, choose a line and press the new key or button. Every line in the menu says how its power works. Your settings are in `hero.ini`.

## Good to know

* **Blood.** Arms can be torn off and people can burn to the bone. Turn it off in the menu: *Powers one by one*, *Blood and bones*.
* **Single player only.** Turn the mod off before you play anything online.
* **The sea and animal mods have their own switches** in the manager.
* **Enemies and regions** in the menu can make freed regions hostile again. This is not saved.

## If something goes wrong

* **No suit, no menu:** ReShade is missing, or it is the version without add-on support.
* **The menu says the suit needs the outfit:** put on the Just Cause 3 outfit.
* **People don't react to blows the new way:** start the manager once. `hero.log` in the game folder must say `how people take blows: 70 recordings`. Until then people move the way the game does it.
* **The game crashes near the coast:** switch off *Underwater caves* in the manager. The caves are the newest part and have been tested the least.
* **Report a problem:** open an issue and add `hero.log` from the game folder and `hero.log` from `SuperpowerOverhaul/hero`.

## Update from an older version

Close the game, drag everything in the new zip into the game folder and replace the files. **Then start the [manager](https://github.com/koammudo43-star/just-cause-4-modmanager-and-loader) once.** It adds *Hit reactions*, which the new fighting needs. To keep your own settings, don't replace `hero.ini`. Everything new then starts with its normal value.

## Uninstall

Switch the mods off in the manager. Then delete `xinput9_1_0.dll`, `JC4Hero.addon64`, `JC4Space.addon64`, `JC4Animals.addon64`, `JC4Caves.addon64`, `hero.ini`, `animals.log`, `caves.log`, every `hero*.log` and the folders `SuperpowerOverhaul`, `jc4mods` and `Just Cause 4 ModManager and Loader` from the game folder. No original file was changed.

## What was tested

* Played on a Steam Deck with the Steam version of the game, in the version this one was made from. That covers flying, the lasers, two tornadoes, flying through buildings, tanks by the barrel, the flying kick, turning back time, the big caves, the camera button, the fighting with the new reactions, lifting off, the super jump and the hard stop.
* **Only tested outside the game so far:** that the main menu keeps all its buttons, changing keys and buttons, cutting a wing off with the lasers, the fix for the blimp crash, and the corrected corals, kelp and sea grass.
* This download keeps its files in the game folder instead of on our Deck, and makes the hit reactions from your own game. That was tested outside the game. **It has not been tried on a real Windows PC by us.** If you do, please open an issue and tell us how it went.

## Credits

See [CREDITS.md](CREDITS.md). The mod manager is also a [project of its own](https://github.com/koammudo43-star/just-cause-4-modmanager-and-loader).

MIT licence for our own work. Just Cause is a trademark of its owner. This project is not connected to Avalanche Studios or Square Enix.
