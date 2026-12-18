# Sprite assets

Every sprite the game loads is listed in `src/game/config/assets.ts`
(`ASSET_MANIFEST`). `PreloadScene` loads them all and logs an error for any file
that is missing — there are no procedural placeholders.

`manifest-integrity.test.ts` fails if a manifest entry has no PNG, if a PNG on
disk is not in the manifest, or if an animation needs more frames than its sheet
declares.

## Style

- **Outside** — a modern street: flat-vector illustration, soft daylight.
- **Library** — a 14th-century monastic scriptorium: hand-painted, warm
  candlelight, isometric 2:1. Wall pieces (`oak_door`, `tapestry`,
  `gothic_window`) are mapped onto the left/right iso wall planes; `masonry` is a
  2:1 floor diamond.
- Portraits (`public/assets/portraits`) and the book frames
  (`public/assets/book`) share the same two registers.

## Authoring size

Sprites are authored at **2× their on-screen size** (`ART_SCALE = 0.5`), so the
GPU's bilinear sample is an exact box-filter downscale. Phaser runs with
`antialias: true` (no `pixelArt`); display a sprite with `.setScale(ART_SCALE)`
or a per-sprite factor on top of it.

Sheets are horizontal strips with a fixed frame size (declared in the manifest):

| Sheet | Frames | Notes |
| --- | --- | --- |
| `player_side` | 3 | 0 = long stride, 1 = passing pose mid-walk, 2 = standing still with feet together (idle); faces left |
| `player_front` / `player_back` | 3 | 0 = standing, 1/2 = a foot lifted; walk plays 1,0,2,0 |
| `ped_a`, `ped_b`, `ped_c` | 8 | a full walk cycle in play order: contact, down, passing, up, then the same four with the legs swapped; `ped_a` and `ped_b` face left, `ped_c` faces right. Frames are 70×100, 66×97, 67×98 |
| `ped_suit` | 8 | a full walk cycle in play order: contact, down, passing, up, then the same four with the legs and arms swapped; faces right. Frame is 72×111 (the passing frames stand taller) |
| `ped_jogger` | 8 | a full run cycle in play order: contact, down, push-off, flight, then the same four with the legs and arms swapped; faces right. Frame is 90×105 (frames 3 and 7 are airborne) |
| `librarian_walk` | 2 | 0 = long stride, 1 = standing, feet together; faces left, flipped for rightward travel |
| `librarian_read` | 2 | 0 = quill raised to the inkwell, 1 = writing in the open manuscript (rest pose); drawn facing SW, flipped to face SE |
| `librarian_station` | 1 | the same working desk WITHOUT the monk, registered to `librarian_read` |

`ped_a`, `ped_b`, `ped_c`, `ped_suit` and `ped_jogger` were not drawn by the AI: it only ever returns one stride,
so the other phases (passing, and the other leg leading) could not be generated. They are rigs built from the
original stride frame, with the far limb drawn about 8% darker so the swap reads.

`ped_a` keeps her head, hair, red jacket and hand; her blue jeans and trouser seat are redrawn, and the original
brown boot is rotated onto each ankle. `ped_b` keeps his head, hoodie and hand; his grey trousers and seat are
redrawn, with the original black shoe on each ankle. `ped_c` keeps her head, ponytail, yellow coat, backpack and
hand; her black tights are redrawn, with the original white sneaker on each ankle. All three near arms swing
opposite the near leg, with the original hand rotating at the wrist.

`ped_suit` keeps the original head and jacket pixels (the jacket's back tail sways slightly), and the
briefcase with its hand and cuff, which hangs from a sleeve that swings a few degrees. The seat, both
trouser legs and the far arm are redrawn as shaped limbs, and the original front shoe is rotated onto each
ankle.

`ped_jogger` goes further: only her head, hood, drawstrings, fist and sneaker are original pixels. The torso,
pelvis, both legs and both arms are redrawn as shaped limbs on a skeleton calibrated against the original
stride frame, so the arms swing opposite the legs and the ponytail bounces.

Cars are single images, 400px wide (`car_white`, `car_red`, `car_yellow`, `car_blue`,
`car_van`, `car_pickup`, `car_coupe`, `car_police`); `wheel_<name>.png` is a disc cut from
that car's own wheel, drawn over the baked wheel and rotated as it drives (geometry in
`CAR_WHEELS`). Each lane picks a random car from `CAR_TYPES` and re-rolls it every time it
wraps, so a new car needs a `car_<name>` + `wheel_<name>` image, a `CAR_WHEELS` entry, a
`CAR_TYPES` entry (native facing, plus `size`/`fill` if it needs them) and manifest entries;
`config/__tests__/carTypes.test.ts` fails if any piece is missing. The bookcase sprite
includes its gallery and spiral stair.

The pavement works the same way: each of the five movers picks a random type from
`PED_TYPES` and re-rolls it on every wrap, with a speed rolled from the type's range.
`skater_a`, `skater_b`, `cyclist_a` and `cyclist_b` are single images (art authored at 2×,
about 90–105px tall like the walkers); a skateboarder hops now and then and a cyclist bobs
(`helpers/moverBob.ts`). The bike wheels do not spin: they are mostly see-through, so a disc
drawn over the baked wheel would show two spoke patterns.
`config/__tests__/pedTypes.test.ts` fails if a type is missing its image, sheet or animation.

Birds (`bird_a` a pigeon, `bird_b` a seagull) are one wings-spread pose each, both facing left.
The AI would not draw a wings-down pose, whether from an edit or a fresh prompt, and squashing
the sprite to fake a wingbeat looked wrong, so the birds soar: the sprite is never scaled
non-uniformly, `helpers/glide.ts` gives a slow rise and fall and turns the bird to point along
its path. Four birds cross the sky above the roofline and re-roll species, height, speed and
size (uniformly) on every wrap; `config/__tests__/birdTypes.test.ts` fails if a species is
missing its image. If a real two-pose wing sheet ever turns up, add a sheet and a flap animation
like the walkers have.

Flames are separate sprites (`flame_a`, `flame_b`) swapped on a shared timer in
`LibraryScene`, so candles, braziers and sconces are static bodies.

## How the art is made

Generated and cut out in **Affinity** through the `affinity-scripting` skill
(Canva AI `generateImage`, `removeBackground`, `generativeEditImage`), one master
document per scene (`outside.afdesign`, `library.afdesign`) with each sprite as a
named layer. Export transparent PNGs from there, trim any baked ground shadow,
and resize to 2× display size. There is no seed, so a generation cannot be
reproduced — treat the PNGs and the Affinity masters as the source of truth, and
edit the layer rather than regenerating when a sprite needs a touch-up.
