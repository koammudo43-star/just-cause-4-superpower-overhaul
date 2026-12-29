# Changelog

## 1.2 (2026-12-29)
Hero mod 23.2.

**New**
* Flying through buildings: in fast flight he goes through walls and leaves burning holes, with chunks, smoke and dust. The holes are only to be seen: cars, bullets and people still meet a wall. Turning back time closes them. Switch: *Powers one by one*, or `p_smash` in `hero.ini`.
* Evil Rico, a villain with your powers. Menu page *Villain*: call him, send him away, easy, normal or hard. All your powers work on him. He sometimes blocks lightning, and he holds his hand against your Crush. The bullets of the game's own weapons do not hurt him. The way he flies was changed after he was last seen in the game.
* Power wheel: hold D-pad left or right and point with the right stick. A tap is the next power, as before. Only tested outside the game so far.
* Camera: tap D-pad up for a step farther back (three steps, then normal). Hold it and use the right stick to move the camera sideways, up or down. Menu page *Camera*. Only tested outside the game so far.

**Fixed**
* Lasers, burnt lines, splashes, wake, dust and tornadoes could jump away from their place for a moment, by up to 200 pixels. They are now drawn with the camera of the very picture they are in. In a real session of 39,000 pictures they stayed exact.
* The laser ends where the picture shows the hit, not where it was two pictures ago.
* The second tornado: a way, a curve and a wind of its own. Its top no longer jumps, things circle it instead of flying straight out, and its wind stops when the game is paused.

**Known**
* At very high speed, effects that hang on Rico himself can still be a little off for a moment.

## 1.1 (2026-12-29)
Hero mod 21.4.

**New**
* Tanks by the barrel: take one by its gun in flight, spin it, slam it down right and left, throw it. Reach, spin speed, slam force, shock wave and how much the tank can take are in the menu under *Strength*.
* Heat vision held on a wing cuts it off. Only tested outside the game so far. If the beam is on the body, the plane burns and blows up as before.
* Flying super kick: A in fast flight.
* 24 big cave systems with rooms, shafts, ruins and a room with air. Light, darkness and bubbles inside them come from the new file `JC4Caves.addon64`.
* The hero breathes under water. Bubbles and a wake show how he swims.
* Dust, smoke, steam and spray take the light and haze of the game. One bounce of light and small contact shadows were added. New menu page *Light*.
* Swoop: in the flight style Free, diving gives him speed.

**Fixed**
* Lasers: things that explode in the game explode again, with their own fire, sound and pieces. People die from heat vision.
* Turning back time: thrown cars no longer hang in the air and slam back, nothing explodes on the way back, and it no longer switches itself off.
* Crash after shooting down a blimp and turning back time. Only tested outside the game so far.
* Crushed helicopters, planes and airships go silent and fall.
* Corals, kelp and sea grass were in the wrong layer and did not grow. Corrected, but not seen in the game yet.

**Changed**
* X is only for planes, wings and grabbing, at every speed.
* The logs of the last five sessions are kept (`hero_1.log` to `hero_5.log`).

## 1.0 (2026-12-28)
First release. Hero mod 20.6, space, animals, living sea, underwater caves, better sea, and the mod manager 1.1.

Known then: the lasers (heat vision) still needed work.
