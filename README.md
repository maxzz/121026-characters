# 121026-characters

A test ground for game characters generated with the **`gpt-image-26-sprite-sheet`** skill
(GPT Image 2.6 sprite sheets, sliced into game-ready atlases). Each character gets a
reference image, one prompt/sheet per action, and the sliced frames, GIF and atlas
produced by the skill's `dist/slice.js`.

<p align="center">
  <img src="assets/cathedral-female-1/idle-sharp-regrip/sprites/idle_sharp.gif" alt="Sharp idle animation: the cathedral female warrior twitches abruptly and re-grips her sword twice" width="360">
</p>

<p align="center"><em>Current test: <b>cathedral-female-1</b> — sharp nervous idle with two sword re-grips (animated preview above, full sheet below).</em></p>

<p align="center">
  <img src="assets/cathedral-female-1/idle-sharp-regrip/sprites/idle_sharp_atlas.png" alt="idle_sharp atlas: 16 frames of the cathedral female warrior in a 4x4 grid on a transparent background" width="720">
</p>

## Character: cathedral-female-1

<img src="assets/cathedral-female-1/hf_20261209_030352_6ee2ada1-343a-4e16-b3b2-b85ebd6e0913.png" alt="Reference image of the cathedral female: long blonde hair, purple and gold armor, cream cloth skirt, wavy sword held point-down" width="280" align="right">

A blonde warrior woman with long wavy hair, stern face, purple plate armor with gold
trim, a cream-and-gold cloth hanging from the waist to the knees, purple greaves with
gold knee armor, and a wavy (flame-blade) silver sword with a gold crossguard, held
point-down at her side.

The reference image (`assets/cathedral-female-1/hf_20261209_….png`) is the character
source every sheet is generated from, so the design, palette and proportions stay
consistent between animations.

## Animations

| Animation | Action | Frames | Output |
|---|---|---|---|
| `idle-sharp-regrip` | Sharp nervous idle at rest: frozen holds snapped into abrupt head/shoulder twitches, hair and cloth jumps, and **two quick sword re-grips** (hand leaves the pommel on frames 5 and 11). Feet planted, sword never raised. | 16 (4×4), 512×512 @ 10 fps | `assets/cathedral-female-1/idle-sharp-regrip/sprites/` |

Idle beats, in time order:

1. **Frames 1–3** — reference resting pose, almost frozen.
2. **Frame 4** — sharp snap: head jerks aside, shoulders twitch, hair jumps.
3. **Frames 5–7** — first re-grip: hand lifts off the pommel, wrist flicks, grabs lower and tighter.
4. **Frames 8–10** — freeze, then a sharp tick: chin dips, free-hand fingers curl, hair/cloth snap back.
5. **Frames 11–13** — second re-grip: hand releases, shakes once, re-grabs the pommel from above.
6. **Frames 14–16** — settle into the frame-1 pose for a seamless loop.

### Files per animation

```
assets/<character>/<animation>/
├── prompt-*.txt          # exact sheet prompt used for generation
├── <name>_sheet_*.png    # raw generated 4×4 sheet (2048×2048)
├── preview_on_dark.png   # atlas flattened on dark background, for eyeballing
└── sprites/
    ├── frames/<name>_00.png … <name>_15.png
    ├── <name>.gif        # looping preview
    ├── <name>_atlas.png  # processed frames in the same 4×4 grid
    └── <name>.json       # TexturePacker JSON Hash (+ meta.grid, meta.frameRate)
```

## How it was made

1. **Sheet** — `gpt_image_2_6`, 1:1, 2048×2048, `quality: high`, character reference in
   `image_references`, using the skill's 4×4 spec (equal cells, fixed scale and ground
   line, everything inside its cell) plus a per-action beat list.
   The exact prompt is kept in `idle-sharp-regrip/prompt-v3-green.txt`.
2. **Background deviation** — the skill's white/transparent backgrounds did not work for
   this character: transparent came out with a dirty semi-transparent halo, and keying
   white ate the near-white highlights on the silver blade and blonde hair. The final
   sheet was therefore generated on a flat pure-green chroma background (`#00FF00`;
   the character's palette contains no green) and keyed by colour.
3. **Slicing** — with the skill's slicer (`dist/slice.js`, needs Node.js 20+;
   run `npm install` in the skill folder first):

   ```bash
   node dist/slice.js idle_sharp_sheet_green.png 4 4 \
     --key "#09f611" --fuzz 28 --align --center --fps 10 \
     --name idle_sharp --out idle-sharp-regrip/sprites
   ```

   `--align` puts every frame on the median ground line and `--center` on the median
   horizontal centre, so the feet stay planted through the twitches.

## Use in an engine

**Phaser 3** (the JSON is TexturePacker's "JSON Hash" format):

```js
// preload()
this.load.atlas('idle_sharp', 'idle_sharp_atlas.png', 'idle_sharp.json');
// create()
this.anims.create({
  key: 'idle',
  frames: this.anims.generateFrameNames('idle_sharp', {
    prefix: 'idle_sharp_', start: 0, end: 15, zeroPad: 2
  }),
  frameRate: 10,
  repeat: -1
});
this.add.sprite(400, 300, 'idle_sharp').play('idle');
```

**Godot 4** — the JSON is not read by Godot; use the grid in `meta.grid`: add the atlas
to an `AnimatedSprite2D` ("Add frames from sprite sheet", Horizontal/Vertical = 4/4,
speed 10 FPS, loop on), or a `Sprite2D` with `Hframes`/`Vframes` = 4 animated 0→15.

## Adding a new character or animation

1. Put the character reference image in `assets/<character>/`.
2. Create `assets/<character>/<animation>/` and write the sheet prompt there
   (skill 4×4 spec + beat list for the action; one action per sheet).
3. Generate the 2048×2048 sheet with `gpt_image_2_6` and the reference attached.
4. Slice it with `dist/slice.js` (`--align` for idle/walk/attack, `--key` for the
   sheet's flat background colour) and check the GIF/atlas before keeping it.

## Notes

- GPT Image redraws the character in every cell, so fast transitions show a slight
  "line boil". For this idle it doubles as the intended jerky, nervous movement;
  the held poses (frames 1–3 and 14–16) are comparatively stable.
- This repo is a character/animation test bed — no game engine project yet.
  `package.json` is a placeholder; the only tooling dependency is Node.js 20+
  for the skill's slicer.
