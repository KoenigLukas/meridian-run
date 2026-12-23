# Meridian Run

A 3D space shooter for the browser: fly into the screen, dodge rocks, shoot ships, collect coins and beat the boss at the end
of each sector.

![The Halyard fires her laser at a squad of raiders above a blue planet](showcase/hero.jpg)

## [Play in the browser](https://koeniglukas.github.io/meridian-run/)

You need a desktop browser, a mouse and a keyboard. There is nothing to install.

## The game

**Flight.** You see your ship from behind and steer it with the mouse or the keys. Space has no side walls. You can boost,
brake, roll out of the way and route power to weapons, shields or engines.

![The Halyard banks into a turn above the planet, a row of coins ahead](showcase/flight.jpg)

**Cards.** After every wave you choose one of three cards: a new weapon, an upgrade, a perk or a curse. There are 5 weapons,
26 perks and 11 curses. A curse makes something worse for the rest of the run and pays for it.

![Three cards after a wave, the middle one is the curse Fragile Chain](showcase/cards.jpg)

**Two sectors.** The Outer Rim has 3 waves and ends with the Kestrel Gunship. The Asteroid Belt has 5 waves, an asteroid storm
and laser gates, and ends with the Broodmother. She carries twelve eggs on her back: shoot them before they hatch.

![The Kestrel Gunship next to the Halyard](showcase/boss-gunship.jpg)

![The Halyard between large rocks in the asteroid storm](showcase/asteroid-storm.jpg)

![The Halyard in front of a laser gate: a green net between four emitters, with one opening](showcase/laser-gate.jpg)

![The Broodmother with glowing eggs on her back, her beam passes the Halyard](showcase/boss-broodmother.jpg)

**Starbase.** Runs pay credits. You spend them on 8 permanent upgrades. Credits, upgrades and your best score are saved in your
browser.

![The starbase with its list of upgrades and prices](showcase/starbase.jpg)

**Two ships.** The Halyard has more hull and repairs herself a little. The Corposant has less hull and one more bomb, and all
her weapons do 30 % more damage.

![Ship select with the Corposant](showcase/ships.jpg)

## Controls

| Action | Keys |
|---|---|
| Aim | Mouse (the ship follows the reticle) |
| Fly | W A S D or the arrow keys |
| Fire | Left mouse button or Space |
| Autofire on/off | F (on at the start; fires only when an enemy is in view) |
| Boost | Shift |
| Brake | C |
| Roll | Q / E, or double-tap left or right |
| Route power | 1 weapons, 2 shields, 3 engines (the same key again: even split) |
| Bomb | Right mouse button, R or B |
| Pause | P or Esc (Esc also frees the mouse) |
| New cards, when choosing a card | R |
| Confirm / back | Enter / Backspace |

Click into the game to capture the mouse. Fullscreen is in the game's settings.

## Known roughness

- This is an early test version. The game is tested in Microsoft Edge on Windows only, not in Chrome, Firefox or Safari.
- On a laptop with integrated graphics (Intel UHD 620) the first visit takes about 17 to 20 seconds to load, later visits about
  10 to 14 seconds.
- On the same laptop the flight runs at about 45 to 48 frames per second.
- Closing the tab during a run loses that run's credits. Quitting from the pause menu keeps them.
- If the game is open in two tabs, the last one to save wins.
- There is no touch or gamepad control.

## Licences

Made with [Godot Engine](https://godotengine.org). The licence texts for the engine, its third-party components and the fonts are
in [`licenses/`](licenses/).
