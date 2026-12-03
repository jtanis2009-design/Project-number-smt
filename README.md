# FAL125 Clash

A 1v1 fighting game that uses fighters from the FAL125 game
(<https://github.com/jtanis2009-design/Fal-125-Project-game>). The characters,
names, move names and sprites all come from the FAL125 Character Book.

Open `index.html` in a browser. It needs the `img/` folder next to it.

## Version 5
- 36 fighters (final roster, 3 rows of 12): Hole (Devil Form), Ghost (Save File), Demure (Four Seasons)
  and Ano (Metal Bending) joined.
- Earlier: 32 fighters. Maw replaced Parda; Reflux joined (Time Stop). Reflux, Eyianix and Lycion's Rage Form
  use the new FAL125 V309/V310 sprites.
- Earlier: 31 fighters in 3 rows of 11. Clown.x25 has a short health bar and splits into his two mini
  forms (the armour and the doll) on his first knockout each round. Also: Rainbow Ripper, Gloom, Dollion, Vein Ripper, Stitchheart, Glitch, Hush,
  Serpentine, Sunburst and Walker joined (Furnace and The Painter were swapped out; their code is
  in the git history). Flick was reworked from the author's sheet (Flipside stores and transfers
  damage, Look Inside stuns) and uses its new FAL125 sprites (V307).
- Each fighter has one mechanic only they have (for example parry, freeze, copy, rage form,
  gasoline pools, random gags, swallowing shots, reversed controls, eye drones, demon spawn,
  grabs, and a Red X cannon).
- Skins come from FAL125: every fighter has its two named FAL125 recolours (for example Radiant's
  Hazard Yellow and Fallout Pink). Fuja, Radiant, Eyianix, Bearer and Renku also have their drawn
  FAL125 art skins (Horror Drawing, Scribble Original, Classic) in `img/skin_*.webp`.
- 14 stages: one for each FAL125 world (The Broadcast is Freedom at a Price), plus Hide and Bleed,
  Skinwalker's Paradise and Hot Touch from the elimination games. Every stage has its own music
  (synthesised in the browser) and its own hazard (turn hazards on or off with H on the select screen).
  The first 11: Containment Hall B, The Showroom (Experimental Ringer),
  Sewer Network, The Perimeter Fence (Beyond the Facility), The Safe Haven, Something Isn't Right,
  The Altar (The Cult), The Tape (The Climax), The Big Top (Clown's Massacre) and The Casino Floor.
  Pick one on the select screen (Q / E or the arrows), or leave it on Random.
- Select screen in a FAL125 containment-terminal style: subject cells, ID numbers, hazard tape,
  a CLEARED stamp and a facility log. Keyboard: move the cursor, press confirm to pick, choose a colour left/right, confirm again
  to lock in. In 2 Players both players pick at the same time.
- Fuja, Flick, Eyianix and Bearer only have a standing sprite so far. The game leans them forward
  when they attack and flattens them when knocked out. To give them real poses, save
  `img/<key>_atk.webp` and `img/<key>_ko.webp` (keys: fuja, flick, eyianix, bearer); the game
  uses them automatically.

- Pause (Esc or P) shows both fighters' move lists and the stage hazard.
- The fight screen uses the same containment-terminal look as the select screen.

- Block poses: save `img/<key>_block.webp` and the fighter uses it while blocking (so far: Uquna,
  Chaser, Hemo, Glitch). Colour skins recolour it too.

- Main menu: Arcade, Versus COM, 2 Players, How to play, with a rotating featured subject.
- Arcade: pick a fighter, then 8 fights with rising difficulty on different stages; the last is your
  own fighter's Alternate on The Tape. Continues retry the same fight. Best clear is remembered.
- Pose sizes are measured when the game loads, so attack, knockout, block and drawn-skin pictures
  match the size of the standing sprite automatically.

- Training: pick your fighter and a dummy. The dummy never moves or attacks; it can be set to Stand,
  Block or Jump (key 1). Infinite super (key 2), reset (key 3), no timer, no hazards, health refills,
  and a panel shows last hit, combo damage and best combo.

## Controls
| | Player 1 | Player 2 |
|---|---|---|
| Move | A / D | Left / Right arrow |
| Jump | W | Up arrow |
| Block (hold) | S | Down arrow |
| Light | J | , or Num 1 |
| Heavy | K | . or Num 2 |
| Special | L | / or Num 3 |
| Super | I | Right Shift or Num 0 |

Esc or P pauses. M turns the sound on and off.

## Adding a fighter
Copy `<key>.webp`, `<key>_atk.webp` and `<key>_ko.webp` from the FAL125 `img/` folder
into `img/`, then add an entry to `ROSTER` in `index.html`.
