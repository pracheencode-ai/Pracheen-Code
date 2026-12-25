# Blocky Kit

> Working in a Claude Code session? Claude reads `CLAUDE.md` first: it has the channel, the
> series, the rules and the commands in one page. Series bible: `stories/rpg/SERIES.md`.
>
> **Version 2 (Dec 25):** taller detailed characters (HD eyes, lashes for girls, layered anime
> hair, blazers, armour, patterns), 6 base bodies that each story dresses (`"cast"` in the story
> file), RPG sets (`rpg_town`, `forest`, `bedroom`, `void`), slimes, `spawn`/`power`/`level_up`
> effects, "System" pop-up windows, and `--lang both` for Hindi + English from one render.

A reusable kit for making 45–60 second "In this town, everyone ... except me!" Shorts with your
**own** blocky characters, in Hindi and English. You write (or have Claude write) a story file;
one command turns it into a finished vertical MP4 with voices, sound effects, music and captions.

Everything here is original: the characters, sets, sound effects and music were made from
scratch for you, so there is nothing of Roblox's in it. The caption font (Baloo 2) is free
under the SIL Open Font License (see `assets/fonts/OFL-Baloo2.txt`).

```
story file (JSON) ──► pipeline/voice.py ──► kit/build_story.py ──► pipeline/finish.py ──► out/<id>_<lang>.mp4
                       voices + timing        Blender scene + frames   mix, captions, MP4
```

## What's in the folder

| Path | What it is |
|---|---|
| `make_video.py` | One command from story file to MP4 |
| `kit/blocky/characters.py` | The cast: 7 rigged blocky characters, swappable faces, random townspeople |
| `kit/blocky/poses.py` | 28 poses (wave, facepalm, shrug, fly...) |
| `kit/blocky/sets.py` | 4 sets: `town_street`, `home`, `school`, `park` |
| `kit/blocky/story.py` | Turns a story into animation: placement, poses, faces, blinking, lip movement, actions, camera |
| `kit/blocky/camera.py`, `props.py`, `render.py` | Shot framing, hand props, render presets |
| `kit/build_story.py` | Builds the Blender scene (saved as a `.blend` you can open) and renders it |
| `pipeline/voice.py` | Voice lines → cartoon voice (faster, higher), shot timing, word timing, mouth timing |
| `pipeline/sfx.py` | Makes the sound effects and music loops in `assets/` |
| `pipeline/captions.py`, `finish.py` | Big pop-in captions and the final mix and encode |
| `config/voices.json` | Which ElevenLabs voice each character uses, and how fast/high it is |
| `stories/` | `fly_town.json` (the test story), `TEMPLATE.json`, and `STORY_PROMPT.md` for writing new ones with Claude |
| `previews/` | Series cast sheet, episode 1 contact sheet, set sheet, and the first 7.5-second Hindi test clip (made with the version 1 characters) |
| `blocky_kit.zip` | This whole folder (without renders) in one file, to download to your Mac |

## Setting it up on your Mac (one time)

1. Install **Blender** (free) from blender.org. Version 4.2 or newer works; the kit was tested on 5.3.
2. Install **ffmpeg** and Python's **numpy**: in Terminal, `brew install ffmpeg python` then `pip3 install numpy`
   (Homebrew is at brew.sh if you don't have it).
3. Copy this `blocky` folder to your Mac.

Instead of the Blender app you can also `pip3 install bpy` and run the scripts with plain Python;
that is how the cloud test clip was made.

## Making a video

```bash
cd blocky
# 1. check the shots first: one still per shot, a contact sheet in a minute or two
python3 make_video.py stories/fly_town.json --lang hi --contact --blender /Applications/Blender.app/Contents/MacOS/Blender
# 2. full video at 1080x1920 on the Mac's graphics chip
python3 make_video.py stories/fly_town.json --lang hi --preset mac --blender /Applications/Blender.app/Contents/MacOS/Blender
# 3. the English version reuses the same story file
python3 make_video.py stories/fly_town.json --lang en --preset mac --blender /Applications/Blender.app/Contents/MacOS/Blender
```

The video lands in `out/<id>_<lang>.mp4`. The Blender scene is saved next to the frames as
`out/<id>_<lang>/<id>_<lang>.blend` if you want to open it and fix a shot by hand. A long render
can be stopped and started again; finished frames are kept.

Render presets (`--preset`): `draft` (tiny, any computer), `preview` (540×960, CPU; what the test
clip used), `mac` (1080×1920 EEVEE on the Mac's GPU), `final` (1080×1920 EEVEE, more samples, for a
rented GPU), `final_cycles`.

**Speed.** The cloud computer took about 2.7 s a frame at 540×960 on CPU, so a 50-second Short
(1,200 frames) is about 55 minutes there. EEVEE on a MacBook Air should be much faster per frame, but the
Air has no fan, so test a short range first (`--frames 1-48` on `kit/build_story.py`). A rented
RTX 4090 renders about 1 frame a second (15–20 minutes per Short).

## Voices

`pipeline/voice.py` finds each line's voice in this order:

1. **A file you drop in**: `stories/<id>/voice/<lang>/03.mp3` is shot 3's line. Make it in the
   ElevenLabs website with the voice named in `config/voices.json`. Optionally add `03.words.json`
   (word timings) for exact captions; without it, word timing is estimated from the audio.
2. **ElevenLabs automatically**, if you set an API key: `export ELEVENLABS_API_KEY=...`. Results
   are cached in `cache/elevenlabs/`, so re-running never pays twice for the same line.
3. **Nothing**: a silent placeholder timed from the word count, so you can still check the animation.

Then it makes the channel's cartoon voice: the narrator (Chotu) is raised 1.45× in pitch and played
1.5× faster, the recipe the big channels use. Each character has its own pitch/speed in
`config/voices.json`.

Cost: ElevenLabs charges about 1 credit per character. A 50-second Short is about 400–600
characters per language. The free plan (10,000 credits a month) has **no commercial licence**, so
for a monetised channel use Starter ($6/month) or higher.

## The story file

See `stories/TEMPLATE.json` (every field) and `stories/fly_town.json` (a working example).
Each shot has:

- `set`: `town_street`, `home`, `school`, `park`
- `chars`: who is in the shot. For each one:
  - `spot`: `center`, `left`, `right`, `far_left`, `far_right`, `back`, `back_left`, `back_right`,
    `front`, `front_left`, `front_right`, `off_left`, `off_right`; plus `sofa` (home),
    `teacher`, `board`, `desk_left`, `desk_right` (school), `bench`, `swing` (park).
    `offset: [x, y]` nudges in metres; `z` lifts them (flying).
  - `pose`: idle, stand, wave, point, point_side, point_up, shrug, facepalm, celebrate, cross_arms,
    think, sad, shocked, angry, hands_hips, talk, explain, hold, hold_one, fly (body goes flat),
    float, scared, sit, kneel_cry, lie, dance, salute, phone
  - `expr`: neutral, happy, laugh, shocked, angry, sad, smug, scared, deadpan
  - `face`: `cam` (default), `left`, `right`, `away`, a number of degrees, or another character's name
  - `prop`: briefcase, phone, book, chai, bat, laddoo_plate, schoolbag
  - `then`: changes inside the shot, e.g. `[{"t": 0.6, "pose": "facepalm", "expr": "deadpan"}]` (`t` is 0–1 through the shot)
- `actions`: `walk_in`, `run_in`, `walk_out`, `run_out`, `walk_to`, `run_across`, `jump`, `fly_up`,
  `float`, `bounce`, `shake`, `tremble`, `spin`, `fall`, `nod`, `wave`, `slide`.
  E.g. `{"who": "papa", "do": "walk_in", "from": "left", "t": 0, "t1": 0.5}`
- `camera`: `type` = wide, full, medium, close, xclose, low, high, two; `on` = who to frame;
  `angle` (degrees around them), `push` (slow push-in, default 0.07), `punch` (quick zoom at 0–1
  through the shot, with a pop sound), `shake`, `zoom`, `aim_z`, `pan`, `follow_z`
- `line`: `who` speaks, `hi` and `en` text. Wrap one key word in `*stars*` for a yellow caption.
  If the speaker is in the shot their mouth moves with the voice.
- `sfx`: extra sounds: whoosh, pop, boing, ding, bonk, rise, fall, sparkle, scratch, dun_dun (or any
  `.wav` you add to `assets/sfx/`). A whoosh plays on every cut and actions add their own sounds.
- `min`, `hold`: minimum shot length and extra seconds after the line.

Story-level: `cast`, `extras` (number of random townspeople, named extra1, extra2...), `music`
(`quirky`, `mystery`, a file path, or `null`), `music_gain`, `whoosh_on_cuts`.

To write a new story with Claude, paste `stories/STORY_PROMPT.md` with your idea.

## The cast

| Key | Who | Look |
|---|---|---|
| `chotu` | Narrator and hero, about 12 | Orange hoodie, spiky hair |
| `pinky` | Elder sister / best friend | Pink top, ponytail, earrings |
| `papa` | Dad | Blue shirt with pen pocket, moustache, balding |
| `mummy` | Mum | Green kurta, yellow dupatta, bun, bindi |
| `sharma_sir` | Teacher | Sweater vest and tie, grey hair, glasses |
| `bunty` | The bully | Red tank top, backwards cap, bulky |
| `dadi` | Grandma | Purple, white bun, glasses, bindi |

Change colours, hair, extras or size in `CAST` in `kit/blocky/characters.py`; every video picks
it up. Add a new character by adding an entry there and a voice in `config/voices.json`.

## Before you post

- Keep "Roblox" and "Blox" out of the channel name, and add "not affiliated with Roblox" if you use #roblox.
- Every episode needs a genuinely different story: YouTube refuses monetisation for the same
  situation and outcome over and over.
- Watch the whole video once: characters walking through furniture or a face hidden by a prop
  are the usual problems. Fix the shot's `spot`, `offset` or camera `angle` and re-render.
- Set "made for kids" honestly in YouTube Studio.

## Known limits

- Lip movement opens and closes with the voice's loudness; it is not real lip-sync.
- Walking feet can slide a little; keep walks short or off-screen.
- EEVEE cannot render on the cloud computer (no graphics card), so the cloud test clip used Cycles
  at low resolution. The look is the same, just smaller and a little softer.
