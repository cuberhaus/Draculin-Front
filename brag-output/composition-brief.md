# Hyperframes Composition Brief: Draculin

## Objective
Create a short launch-style brag video for Draculin, the sexual and menstrual health app that pairs a chatbot with a blood-volume computer-vision tool.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080, 30 fps
- Duration: 22.5 s

## Source Material
- Project root: `/home/pol/cuberhaus/Draculin-Front`
- Primary files read: `dracu_app/lib/main.dart` (the whole app, all UI copy and theme), `README.md` (Spanish project description), `dracu_app/pubspec.yaml`, `dracu_app/web/index.html`, `AGENTS.md`
- Product name: Draculin
- Tagline / strongest claim: "Chatbot + computer vision for menstrual health" (README: a chatbot plus a computer-vision tool that analyses blood volume on tampons/pads)
- Key UI or visual moment to recreate: the phone session — DracuQuiz question and result, the DracuVision camera screen, the DracuStats "ML per Day" chart and Period Calendar — all with the real bottom nav (`DracuNews`, `DracuChat`, `DracuQuiz`, `DracuVision`, `DracuStats`; only the selected label shows, as in Flutter's shifting bottom bar).
- Copy that must appear verbatim:
  - `Type a message...` (chat hint)
  - `El teu sagnat menstrual és més freqüent que cada 21 dies?` (quiz question 1)
  - `Sí` / `No`
  - `Resultat del Test:` and `Impacte moderat, pot requerir una revisió mèdica.`
  - `DracuVision`, `DracuQuiz`, `DracuStats`, `DracuChat`
  - `ML per Day`, `Calendar with Period Days`, `Period Calendar`; bar values Mon 5, Tue 10, Wed 7, Thu 15, Fri 8, Sat 4, Sun 6; snackbar `15`; period dots on 2, 3, 4, 5, 28 (visible rows)
  - `BitsXLaMarató 2023 finalist`

## Creative Direction
- Tone preset: `polished`
- Creative direction: quiet gothic product film — vampire-dark, blood-pink, medically serious
- Interpretation: slow confident reveals, one idea per beat, blur swaps and one carried wordmark instead of cuts, restraint in sound. The only joke is the name, expressed typographically (a blood-drop dot on the "i").
- Angle: Everyone wonders "Is this normal?" and nobody asks. The video shows the real app answering it as a user would: type the question, take the quiz, photograph a pad, read the week.
- Hook: the DracuChat input at large scale — "Is this normal?" typed and sent, then the name arrives.
- Outro / punchline: "Draculin" at hero scale, the tagline, the finalist credit. No joke.
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign (use the app's own palette and nav)
  - Graphic or realistic blood imagery (the pad in DracuVision is a soft, abstract stand-in)
  - The backend URL or any personal data on screen

## Visual Identity
- Background: `#0F0F1A`
- Surface: `#1A1A2E`
- Text: `#FFFFFF`
- Accent: `#FF4081` (pinkAccent); soft `#F48FB1`; button pink `#E91E63`
- UI data colours: blue `#2196F3`, green `#4CAF50`, orange `#FF9800`, red `#F44336`
- Display font: Playfair Display (bundled) for the wordmark and left-column headlines
- Body font: Roboto (bundled) for all phone UI, kickers and the chat field
- Visual references from the project: the dark Material 3 theme, the pink bottom nav with 36 px icons, the pink "Sí" pill, the camera screen with its round FAB, the thin blue bars of the ML chart, the red dots on the calendar

## Storyboard
Use the storyboard in `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Hook — 4.39 s — DracuChat field, "Is this normal?" typed and sent; "Draculin" wordmark with a drop dot; the wordmark carries to a corner lockup.
2. DracuQuiz — 6.54 s — phone rises in; real Q1 held to read; tap "Sí"; fast flip; result lands at the 8.74 s cue; left column: "Six questions." then "Mild, moderate, or severe."
3. DracuVision — 5.45 s — camera screen; "Photograph a pad or tampon."; tap shutter at 13.11 s; scan; count-up estimate; "Get a blood volume estimate."
4. DracuStats — 3.28 s — "ML per Day" bars arrive on beats; tap Thursday (snackbar "15") at 17.47 s; Period Calendar visible; "Day by day."; phone leaves and the lockup returns to centre.
5. Outro — 2.84 s — wordmark lands at 19.66 s; tagline; finalist credit; long hold with music fade.

## Audio
- Audio role: sparse professional accents over a restrained bed
- Audio arc: music fades in under the typing, stays low through the demo, lets one bell ring at the wordmark landing, fades out under the final hold
- Music: `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3` (copy into `composition/assets/music/`)
- Music treatment: ~0.28 volume, fade-in ~0.8 s, fade-out over the last ~1.3 s
- Music cue guidance: bundled preset `/home/pol/.agents/skills/brag/assets/music/cues/happy-beats-business-moves-vol-12-by-ende-dot-app.music-cues.json` (109.96 BPM). Strong cues to lock 1-3 major moments: 8.74 s (quiz result), 13.11 s (shutter), 17.47 s (Thursday tap), 19.66 s (wordmark). Beat grid 16.38-19.66 for bar arrivals. Ignore cues where they would hurt readability.
- Audio-reactive treatment: subtle; bass/RMS from the music modulate the blood-pink glow behind the phone and wordmark. No waveform or equalizer visuals.
- Audio-coupled moments:
  - Hook — typing (key ticks per character), send tap, name landing
  - Quiz — tap on "Sí", result landing (soft impact at 8.74 s)
  - Vision — tab tap, shutter tap at 13.11 s
  - Stats — tab tap, Thursday tap at 17.47 s
  - Outro — wordmark bell at 19.66 s
- SFX selection guidance: low-HF-risk files only for repeated actions (`interface/click_002/003/005`), `impact/impactSoft_medium_*` for the verdict, `interface/bong_001` for the name, `impact/impactBell_heavy_000` for the outro, `keyboard/keypress-*.wav` (rotated, quiet) for typing.
- SFX analysis guidance: `/home/pol/.agents/skills/brag/assets/sfx/sfx-analysis.md`
- Exact SFX choice: Hyperframes chooses filenames, timestamps, density and volume from the implemented animation (SFX 0.35-0.5, bell ≤0.5).
- Audio files: copied into `brag-output/composition/assets/`

## Hyperframes Instructions
Follow the current `hyperframes`, `hyperframes-cli`, `hyperframes-registry` and `media-use` skills. /brag is its own workflow: no storyline step, no `SPEC.md`, no review file. `check` is the gate.

Requirements:
- Show real UI/copy from the source project (the phone session).
- Keep all text readable; UI text inside the phone is scaled up for video.
- Keep the video at 22.5 s.
- Include the planned music/SFX layer.
- Beat-lock the major moments marked above; grid-snap the stats bars.
- Run `hyperframes check` before render; keep everything local.
