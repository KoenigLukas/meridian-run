# Meridian Run

A 3D space shooter for the browser: fly into the screen, dodge rocks, shoot ships, collect coins and beat the boss at the end
of each sector.

![The Halyard fires her laser at three raiders above a blue planet](showcase/hero.jpg)

## [Play in the browser](https://koeniglukas.github.io/meridian-run/)

You need a desktop browser, a mouse and a keyboard. There is nothing to install.

## The game

**Flight.** You see your ship from behind. With the mouse you place a circle, and the ship flies to it. Your shots go where the
small gunsight points. Hold a direction key and the ship steps aside while your aim stays on the target. Space has no side walls.
You can boost, brake, roll out of the way and route power to weapons, shields or engines.

![The Halyard banks into a turn above the planet, towards the circle ahead of her](showcase/flight.jpg)

**Cards.** After every wave you choose one of three cards: a new weapon, an upgrade, a perk or a curse. There are 8 weapons,
26 perks and 11 curses. A curse makes something worse for the rest of the run and pays for it.

![Three cards after a wave, the middle one is the curse Fragile Chain](showcase/cards.jpg)

**Weapons.** You carry up to three at once. The Arc Caster's lightning jumps from foe to foe, the Flak Cannon's shells burst next
to foes, and two Drones fly beside you and fire. The others are Arc Pulse, Laser and Missiles, and from the second sector on
Railgun and Plasma.

![Lightning from the Arc Caster hits an enemy ship, two others explode](showcase/arc-caster.jpg)

**Six sectors.** A run goes through the six in this order. The Outer Rim has 4 waves, every other sector 5. In every
sector you fight a warship with an ally at your side, and from the second sector on a mini-boss too.

1. **Outer Rim.** Pirates on the frontier. The boss is the Kestrel Gunship.
2. **Asteroid Belt.** Rocks, an asteroid storm and laser gates. In the warship Nest Rock, shoot off the four turrets, then hit
   the open reactor. The boss is the Broodmother: shoot the eggs on her back before they hatch.
3. **Ion Nebula.** Crystal ships in charged gas, with ion storms and a gravity well. The boss is the Seraph Engine.
4. **Dead Fleet.** Old wrecks, and the machines still cutting them up. The boss is the Foundry.
5. **The Deep.** Below the last stars, with currents and spore pods. The boss is the Drowned Crown.
6. **Last Light.** Every star ahead has gone out, and sun flares cross your way. The last boss is Eventide, and the run has an
   ending.

![The Kestrel Gunship breaks up in explosions in front of the Halyard](showcase/boss-gunship.jpg)

![The Halyard between large rocks in the asteroid storm](showcase/asteroid-storm.jpg)

![The Halyard heads for the opening of a laser gate, a green net of light](showcase/laser-gate.jpg)

![The Broodmother with glowing eggs on her back, her beam passes the Halyard](showcase/boss-broodmother.jpg)

![The Halyard in front of the Seraph Engine, a machine with six wings of violet crystal](showcase/boss-seraph.jpg)

![The Halyard fires at the Foundry among the wrecks of the Dead Fleet](showcase/boss-foundry.jpg)

![The Halyard fires into the eye of the Drowned Crown, rings of shots fly past](showcase/boss-crown.jpg)

![The Halyard faces Eventide, a dark clockwork with glowing orange edges](showcase/boss-eventide.jpg)

**Encounters.** Once in each sector, between two waves, somebody calls or something drifts by, and you choose one of two or three
answers. There are 8 of these encounters.

![An encounter: the Burning Hauler asks for help, with three answers to choose from](showcase/encounter.jpg)

**Star chart.** After each boss but the last you choose the way to the next sector. There are 6 routes, and three are offered. The Main
Lane is always one of them and repairs 2 hull. Every other route has a gain and a risk, for example 45 % more coins and about a
quarter more enemies.

![The star chart with the Main Lane, the Smugglers' Way and the Dust Veil](showcase/star-chart.jpg)

**Continue a run.** The game keeps your run at the last star chart. "Continue run" on the title screen takes you back to
it. If your ship is destroyed, the run is over.

**Starbase.** Runs pay credits. You spend them on 8 permanent upgrades and on new ships. Credits, upgrades, ships and your best
score are saved in your browser.

![The starbase with its list of upgrades and prices](showcase/starbase.jpg)

**Threat levels.** Beat the boss of the fifth sector, and you can choose a harder run at the ship select. There are 5
levels. Each one adds to those below it and pays another 20 % credits. Beating that boss at your highest level opens the
next.

**Five ships.** The Halyard and the Corposant are free. The Bulwark (300 credits), the Squall (400) and the Aerie (600) are
bought once, with the credits you earn by playing. The Bulwark is slow and tough, the Squall fast with a shield that comes back
quickly, and the Aerie fights with drones.

![Ship select on the Aerie, not yet bought, price 600 credits](showcase/ships.jpg)

The ship select on the Aerie, before it is bought.

**Sound.** Lightning, flak, drones, the Broodmother's beam and her hatching eggs each have their own new sound.

## Controls

| Action | Keys |
|---|---|
| Fly and aim | Mouse: place the circle, the ship flies to it |
| Step aside | W A S D or the arrow keys: the ship dodges while you hold the key, your aim stays; let go and it glides back |
| Fire | Left mouse button or Space |
| Autofire on/off | F (on at the start; fires only when an enemy is in view) |
| Boost | Shift |
| Brake | C |
| Barrel roll | Q / E |
| Route power | 1 weapons, 2 shields, 3 engines (the same key again: even split) |
| Bomb | Right mouse button, R or B |
| Pause | P or Esc (Esc also frees the mouse) |
| New cards, when choosing a card | R |
| Confirm / back | Enter / Backspace |

These are the default controls, "Point and sidestep". You can also fly with the keys alone: until you move the mouse, they
place the circle. If you fly with the keys alone, choose Point and fly in the settings. Settings offers four other ways to fly:

- **Point and fly:** mouse and keys both move the circle.
- **Target hold:** like Point and fly, but the guns stay on the enemy you pointed at.
- **Keys fly, mouse aims:** the keys fly the ship, the mouse only moves the gunsight.
- **Classic:** the mouse moves the crosshair, the ship stays under it, and a double tap left or right rolls too.

Click into the game to capture the mouse. Fullscreen is in the game's settings.

## Known roughness

- This is an early test version. The game is tested in Microsoft Edge on Windows only, not in Chrome, Firefox or Safari.
- Loading takes a while on a laptop with integrated graphics, and longest on the first visit.
- On such a laptop the flight may stay below 60 frames per second.
- Closing the tab during a run loses what you did since the last star chart. Before the first star chart that is the whole
  run, with its credits. Quitting from the pause menu keeps them.
- The game runs in one tab at a time. Close every old tab of the game before you open this version: an old tab can
  overwrite your saved progress.
- The last two sectors are new. Their difficulty has so far only been judged by automatic test flights.
- There is no touch or gamepad control.

## Licences

Made with [Godot Engine](https://godotengine.org). The licence texts for the engine, its third-party components and the fonts are
in [`licenses/`](licenses/).
