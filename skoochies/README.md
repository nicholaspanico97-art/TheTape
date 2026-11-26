# Skoochies

A first-person 3D horror game set in an abandoned Lagos motor park at 2am. Everything is in one HTML file. It uses Three.js r128 from cdnjs and has no other assets.

King Ferdinand, a notorious area boss, died with an unfinished cup of skoochies. All that's left of him is **his legs**, still in his sandals, still walking his old motor park. Find the 8 skoochies ingredients and bring them back to Mama Skoochies' bucket. **Don't look at the legs.** The longer you stare, the more static fills your screen and your fear rises. If you hear sandals going *flap, flap* behind you, he's close.

## Controls

| | Desktop | Phone |
|---|---|---|
| Move | WASD / arrow keys | Left joystick |
| Look | Mouse (click to lock the pointer) | Drag on the right half of the screen |
| Run | Shift | RUN button |
| Torch | F | TORCH button |
| Pick up / mix / continue | E, Space or click | E button |
| Shake off a reply guy | Arrow keys (or WASD) | Flick the joystick |

## How it plays

- Each run hides the 8 ingredients at a random 8 of the 15 landmarks: the danfo graveyard, container yard, mechanic shed, crusade tent, water tank, gen house, almond tree, football pitch, bus stop, tyre mountain, burnt car, public toilet, billboard, suya spot and beer parlour.
- The legs teleport closer and move faster with every ingredient you pick up. Once you have all 8, they hunt you all the way back to the joint.
- You lose if they reach you (you get a sandal to the face) or if your fear bar fills from staring.

## Reply guys

Every 45 to 75 seconds a crypto "reply guy" pops up in front of you, begging for USDT, shilling $SKOOCH, or asking for "just gas fee". You're frozen until you hit his arrow combo. On phone you flick the joystick in each direction. Wrong presses don't count but cost you time, and **the legs keep coming while you're stuck**. Reply guys only appear when the legs are at least 12m away.

| Difficulty | Arrows per reply guy |
|---|---|
| Easy | 2 |
| Normal | 4 |
| Hard | 6 |

Names, lines, exit lines and timing are in `CFG.replyGuys`. The combo length is the `qte` value in `CFG.difficulty`.

## Difficulty

Pick Easy, Normal or Hard on the title screen. The tuning is meant to be hard but fair, so everyone can reach the ending:

- The legs never glide faster than you walk. Even in the final hunt on Hard they're slightly slower, so a moving player can always get away. You get caught by stopping, getting cornered, or staring.
- They only teleport to close the distance. They never appear right beside you, and on Normal they come no closer than about 8m (7m in the final hunt).
- Right after you look away they can't vanish at once, and you hear the slipper flaps before they reach you.
- On Normal, staring from about 7m fills the fear bar in roughly 12 seconds. It drains when you look away.
- If you're caught, **Try again** keeps the ingredients you already found. **Start over** gives a fresh run.

All the numbers are in `CFG.ai` and `CFG.difficulty`.

## Editing

The `CFG` block at the top of the script holds the ingredient names and descriptions, Ferdinand's lines (one per pickup, and random taunts), and the difficulty tuning. Change them there.
