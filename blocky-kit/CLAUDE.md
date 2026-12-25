# Context for Claude: the Blocky Kit (read this first)

You are helping Dhruv make short vertical animated story videos (YouTube Shorts + Instagram Reels)
with this kit, on his MacBook Air, inside a Claude Code session. Work from this folder.

## The channel
- Genre: blocky 3D game-world story Shorts, 40–60 s, a new shot every 1.2–2 s, fast high-pitched
  AI voice, one-word captions, sound effect on every cut. Reference he likes: detailed blocky
  characters (layered anime hair, blazer/armour-level clothing detail), realistic medieval town sets.
- Current series: **Reborn as Nova**, an ordinary AI reborn into a blocky RPG world, multi-part.
  Bible and outline: `stories/rpg/SERIES.md`. Part 1: `stories/rpg/ep01.json`.
- Two languages for every episode: **Hindi and English**, posted to **4 accounts**
  (Hindi YouTube + Hindi Instagram, English YouTube + English Instagram). He uploads through Buffer.
  Make both with ONE render: `--lang both`.
- Older format also supported: "In this town everyone does X except me" (`stories/fly_town.json`).

## Hard rules
- Never use "Roblox" or "Blox" in channel names, titles or on-screen text. Keep our own character
  look (rounded heads with ears, our faces). Don't download Roblox catalog clothes/hair or rigs.
- Characters are fair-skinned by default; darker skin only where the story calls for it.
- Glowing eyes/sparkles (`power` action) only when the script has a power moment.
- Don't spend money, create accounts or post anything without Dhruv saying yes in his own words.
- ElevenLabs: the account is on the **free plan** (about 175 credits left on Dec 25 2026; resets
  around Jan 21 2027; 1 credit ≈ 1 character). A full episode needs roughly 400–600 credits per
  language, so voice only what he approves, and say how many credits a run will use first.
  The free plan has no commercial licence; a monetised channel needs Starter ($6/month).

## How the kit thinks: bases, then each script dresses the cast
- `kit/blocky/characters.py` has **base bodies** (`BASES`: boy, girl, man, woman, old_man,
  old_woman) and named presets (`CAST` town cast, `kit/blocky/cast_rpg.py` series cast).
- **Each story file builds its own cast** in `"cast"`: start from a base or preset and change
  only what the script needs, e.g.
  `"cast": {"nova": {}, "nova_tiny": {"from": "nova_app", "scale": 0.22},
            "guard": {"base": "man", "top": {"type": "armor", "color": "#555", "color2": "#999"}, "add_extras": ["cape"]}}`
  So when a script needs a new outfit, hairstyle or character, edit the story's `cast`, not the kit.
  Spec fields are documented at the top of `characters.py` (hair styles, top/bottom types,
  patterns, extras, build, scale, glow colour).
- New sets, props, poses or effects are code: `kit/blocky/sets.py`, `props.py`, `poses.py`, `fx.py`.

## Writing an episode
1. Write `stories/rpg/epNN.json` (copy `ep01.json`; full field list in `README.md` and
   `stories/TEMPLATE.json`). Each shot: `set`, `chars` (spot, pose, expr, face, prop, then),
   `actions`, `objects` (e.g. slimes), `camera`, `line` (who + `hi` + `en`; `*star*` one key word),
   `system` (RPG pop-up window text, `hi` + `en`), `sfx`, `min`, `hold`.
2. Check the framing first: `python3 make_video.py stories/rpg/epNN.json --lang both --preset draft --contact`
   then look at `out/<id>_both/contact_sheet.jpg` and fix spots/cameras.
3. Voice: put files at `stories/rpg/<id>/voice/<lang>/NN.mp3` (NN = shot number) or set
   `ELEVENLABS_API_KEY` to fetch automatically (cached; never pays twice). Without voice, lines get
   silent placeholders so the animation can still be checked.
4. Full render, both languages: `python3 make_video.py stories/rpg/epNN.json --lang both --preset mac --blender /Applications/Blender.app/Contents/MacOS/Blender`
   → `out/<id>_hi.mp4` and `out/<id>_en.mp4`.

Sets: `town_street home school park` (town stories), `rpg_town forest bedroom void` (series).
Actions: walk_in/out, walk_to, run_in/out/across, jump, fly_up, float, bounce, shake, spin, fall,
nod, wave, slide, **spawn** (appear from pixels), **power** (glow eyes + sparkles), **level_up**.
Props: briefcase phone book chai bat laddoo_plate schoolbag sword staff shield potion.

## Mac setup (one time)
Blender from blender.org in Applications; `brew install ffmpeg python numpy`. Test with
`python3 make_video.py stories/fly_town.json --lang hi --preset mac --blender /Applications/Blender.app/Contents/MacOS/Blender`
(its Hindi voice is included, so it uses no credits). The Air has no fan: try a short range first
(`python3 kit/build_story.py <story> --lang both --preset mac --frames 1-48`). EEVEE (`mac`/`final`
presets) needs the GPU; `preview`/`draft` use Cycles on CPU. A rented GPU is optional and costs
money: only with his yes.

## Folder map
`make_video.py` one command · `kit/` Blender side (`build_story.py`, `blocky/*.py`) ·
`pipeline/` voice, sfx/music generator, captions, final mix · `config/voices.json` ElevenLabs voice
per character + pitch/speed · `assets/` font (Baloo 2, Hindi+English), sound effects, music ·
`stories/` story files · `previews/` cast/set sheets and the first test clip · `out/` renders.

## Known gotchas
- Caption letter spacing must stay 0, or Hindi vowel signs break apart.
- With `--lang both`, mouths move with whichever language is louder (one shared render).
- Pose arm angles flip sign once an arm is raised above the shoulder (see `poses.py` header).
