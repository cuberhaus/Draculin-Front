# Brag Plan: Draculin

## What is this app?
Draculin is a Flutter app for sexual and menstrual health that pairs a chatbot with a computer-vision tool that estimates blood volume from a photo of a pad or tampon. It was a BitsXLaMarató 2023 finalist, and its name is the only joke: a vampire's name on a very serious health tool.

## The angle
The question everyone has and nobody asks out loud: **"Is this normal?"** The video answers it with the real app, the way a user would: type the question, take the quiz, photograph a pad, watch the week add up. The Dracula pun is carried by the look (the app's own near-black navy and blood-pink, a gothic serif wordmark with a blood-drop dot on the i) and never by a gag. Tone stays calm and medically serious, because the product is.

## Hook (first 2-3 seconds)
The DracuChat message field at full-screen scale. The hint reads "Type a message...". "Is this normal?" is typed letter by letter with soft key ticks, then sent. The field clears (the app does `_messageController.clear()`) and the hint comes back for a beat. Then the name lands: **Draculin**, with a drop for the dot on the i.

## Key moments (the middle)
- **DracuQuiz.** The real first question, "El teu sagnat menstrual és més freqüent que cada 21 dies?", a tap on "Sí", and the quiz sprints through the rest. It lands on the real result: "Resultat del Test: Impacte moderat, pot requerir una revisió mèdica."
- **DracuVision.** The camera screen with a pad in frame. The shutter button is tapped, a scan sweeps the pad, and a blood-volume estimate counts up under the viewfinder.
- **DracuStats.** The "ML per Day" bars (Mon-Sun from the app's own sample data) grow in. The Thursday bar is tapped and the app's real snackbar says "15". The "Period Calendar" with its red dots sits underneath.

## Outro / punchline
The wordmark returns to centre scale: **Draculin**, with the tagline "Chatbot + computer vision for menstrual health." and the quiet credit "BitsXLaMarató 2023 finalist". No joke at the end; the name already did it.

## User flow worth showing
1. **Entry:** type a question in DracuChat. The question is a stand-in, since the app has no scripted chat.
2. **Key action:** answer the DracuQuiz questions, then photograph a pad in DracuVision.
3. **Result:** a quiz verdict (lleu / moderat / sever), a blood-volume estimate, and a week of ML per day.

The centrepiece is a single phone session with the bottom nav switching tabs: DracuQuiz, then DracuVision, then DracuStats.

## Tone
- Preset: `polished`
- Creative direction: quiet gothic product film (vampire-dark, blood-pink, medically serious)
- Interpretation: slow confident reveals, one idea per beat, no jokes beyond the name. Transitions are blur swaps and one carried wordmark, not cuts. Sound is soft taps and a single bell.

## Format: landscape — 1920x1080
## Duration: 22.5 s

## Visual identity (from the project)
Taken from `dracu_app/lib/main.dart` (`darkTheme`, `Colors.*`):
- Background: `#0F0F1A` (`scaffoldBackgroundColor`)
- Surface (app bar, nav, cards): `#1A1A2E`
- Accent: `#FF4081` (`Colors.pinkAccent`, selected nav); soft pink `#F48FB1` (`Colors.pink[200]`, unselected nav); "Sí" button `#E91E63` (`Colors.pink`)
- Text: `#FFFFFF`
- Data/status colours used in the UI: bars and quiz result `#2196F3` (`Colors.blue`); lleu `#4CAF50`, moderat `#FF9800`, sever `#F44336`; period dots `#F44336`
- Display font: Playfair Display (video-only wordmark and headlines; the app has no custom display face)
- Body/UI font: Roboto (Flutter Material default, used for all phone UI)
- Strongest visual element: the bottom nav (DracuNews, DracuChat, DracuQuiz, DracuVision, DracuStats) and the pink camera screen

**Stand-ins (not real data):** the typed hook question, the DracuVision result ("7 ml", chosen to match Wednesday's 7 in the app's own sample chart), and the pad image (abstract and non-graphic). The backend URL and any personal data are never shown.

## Share copy (draft)
Introducing Draculin: a chatbot plus a computer-vision tool that estimates blood volume from a photo, built in Flutter for BitsXLaMarató 2023.

## Audio direction
- Role: sparse professional accents over a restrained bed
- Music: `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3` (steady and clean, 110 BPM), low volume with a slow fade-in and a fade-out under the final hold
- Music treatment: starts at 0 s at a low bed level (~0.28), fades in over ~0.8 s, fades out over the last ~1.3 s
- Music cue guidance: bundled preset read (`cues/...vol-12....music-cues.md`). Tempo 109.96 BPM. Strong cues used:
  - 8.74 s: quiz result lands
  - 13.11 s: shutter / scan starts
  - 17.47 s: Thursday bar tap
  - 19.66 s: wordmark returns (strong cue, 0.96)
  - Beat-grid windows: bars grow in on consecutive beats from 16.38 s; navigation taps at 10.93 s and 16.38 s.
- Audio-reactive treatment: subtle; music RMS/bass makes the blood-pink glow behind the phone/wordmark breathe. No waveform or equalizer visuals.
- SFX posture: sparse, motion-matched, low-HF-risk picks (soft clicks, one soft impact, one bong, one bell)
- Audio-coupled moments: letter-by-letter typing, send tap, quiz tap, tab taps, shutter tap, bar tap, wordmark landing
- Restraint rule: nothing sharp or repeated; no whooshes on every cut; the final bell is the only "big" sound

## Storyboard

### Scene 1 — Hook: "Is this normal?" — 4.39 s (0.00-4.39)
DracuChat message field at large scale. Kicker "DracuChat" over a thin underline with the hint "Type a message..." and the real send icon on the right. "Is this normal?" is typed (about 0.3-1.1 s, 15 characters), held complete for about 1.2 s, then sent at 2.19 s. The text lifts away, the field clears and the hint returns for a moment. At 2.73 s the field blurs out and "Draculin" arrives letter by letter, with a pink drop for the dot on the i. From about 3.85 s the wordmark glides up-left and shrinks into the corner lockup, ending exactly where Scene 2's lockup sits.
Sequential/interaction: yes — typing, then a simulated tap on send.
Audio intent: intimate and quiet; the viewer leans in.
Audio-coupled idea: soft key ticks per typed character; one click on send; a soft bong as the name lands.
Music: bed fades in from silence.
Transition mood: soft → Scene 2 (the wordmark carries across; the phone rises in at 4.39 s).

### Scene 2 — DracuQuiz — 6.54 s (4.39-10.93)
Phone rises in at the right; the left column carries the kicker "DracuQuiz" and "Six questions." The app shows the real first question (held about 2.6 s so it can be read), then a touch dot taps "Sí" at 7.64 s. The next questions flip past fast (a deliberate speed-up), and the result lands on the strong cue at 8.74 s: "Resultat del Test:" / "Impacte moderat, pot requerir una revisió mèdica." The left column swaps to "Mild, moderate, or severe." (held about 2 s). Then a touch dot taps the DracuVision tab.
Sequential/interaction: yes — simulated tap on "Sí", question flip-through, tap on the nav.
Audio intent: gentle, procedural; the result lands with a soft impact.
Audio-coupled idea: click on the tap, a soft impact when the result appears (beat-locked 8.74 s).
Music: bed settled and steady.
Transition mood: soft → Scene 3 (a blur swap on the same phone, cut on the tap's rebound at 10.93 s).

### Scene 3 — DracuVision — 5.45 s (10.93-16.38)
Same phone, camera screen. Left: "DracuVision" kicker, then "Photograph a pad or tampon." (held about 2 s). A touch dot taps the shutter at 13.11 s (strong cue) and the viewfinder flashes softly. A scan sweeps the pad, then the estimate counts up under the viewfinder. Left swaps to "Get a blood volume estimate." (held about 2.5 s).
Sequential/interaction: yes — tap on the shutter, scan sweep, number count-up.
Audio intent: the centrepiece; quiet precision.
Audio-coupled idea: click on the shutter (beat-locked 13.11 s); the count-up is silent so the music carries it.
Music: bed steady.
Transition mood: soft → Scene 4 (tap on the DracuStats tab, cut at 16.38 s).

### Scene 4 — DracuStats — 3.28 s (16.38-19.66)
Same phone, stats screen. Left: "DracuStats" kicker, "Day by day." "ML per Day" bars grow in Mon-Sun, a beat apart at most (non-text accents, so they may hit consecutive beats). A tap on Thursday at 17.47 s (strong cue) raises the real snackbar "15". The "Period Calendar" (red dots on 2, 3, 4, 5 and 28) is visible below the chart. From about 18.9 s the phone slides away and the wordmark lockup grows back to centre.
Sequential/interaction: yes — bars arriving one by one; tap on the Thursday bar.
Audio intent: quiet satisfaction.
Audio-coupled idea: a click on the bar tap (beat-locked 17.47 s).
Music: bed steady, starting to open for the outro.
Transition mood: soft → Scene 5 (wordmark carried to centre, landing at 19.66 s).

### Scene 5 — Outro — 2.84 s (19.66-22.50)
"Draculin" at hero scale in the middle, dead still once landed. Tagline "Chatbot + computer vision for menstrual health." then the credit "BitsXLaMarató 2023 finalist". Long hold (about 2 s) on the full set while the music fades.
Sequential/interaction: none — wordmark, then two lines.
Audio intent: resolution; the one bigger sound in the film.
Audio-coupled idea: a bell as the wordmark lands (beat-locked 19.66 s), left to ring over the fading music.
Music: bed fades out over the last ~1.3 s.
Transition mood: ends on hold.

**Music mood for this video:** steady, clean, low (polished)
**Audio summary:** a quiet bed under soft taps and typing; one soft impact for the quiz verdict; one bell for the name at the end.
