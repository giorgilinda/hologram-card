# Guide: files, settings and how it works

This is the manual for the card. For what the project is and how it was made, see the [README](../README.md) and the [making of](making-of.md).

Paths below are relative to the root of the repository.

## Files

- `index.html`: the page, the hologram effect and the buttons
- `linda-giorgi.vcf`: the contact saved by the yellow button (name, title, phone, links and photo)
- `assets/me.mp4`: base loop, 10 s, 360x640 (the canvas only reads 180x320), fixed camera, grey background, no audio track
- `assets/me.png`: spare photo, not used by the page (can be deleted)
- the QR code for the card's address (a PNG/SVG kept in `assets/`; the page does not use it, it is for printing or sharing)
- `assets/og.png`: preview image for link sharing (1200x630)
- `assets/hello.m4a`, `assets/q1.m4a` ... `assets/q5.m4a`: my voice (greeting and the five quick answers, mono AAC, trimmed with about half a second of silence at each end)
- `assets/greeting.mp4`, `assets/point.mp4`, `assets/talk.mp4`: optional video clips (see "Videos")

## How the effect works

Hidden video -> small canvas (reads the pixels) -> large canvas (draws the dots).

1. A pixel belongs to the figure if it is different enough from the background.
2. Every pixel of the figure becomes a dot, in one of 10 tones of the colour ramp depending on the video's brightness: light skin, shadows, dark clothes. Sharp details (glasses, eyes, lips) are brightened and the outline is always bright.
3. Around it: a disc with rings and a beam of light (CSS), scan lines, flicker, glitch and dust.

The knobs are at the top of the `<script>` (`CARD` and the constants):
`W`/`H`/`SCALE`/`DOT` (resolution and dot size), `LUM_DARK`/`LUM_LIGHT` (face contrast), `EDGE_BOOST_T`/`EDGE_BOOST`, `LEVELS`, `DARK_COLOR`/`MID_COLOR`/`LIGHT_COLOR`/`OUTLINE_COLOR`, `THRESHOLD`/`CHROMA_WEIGHT` (figure detection), `DUST_COUNT`, `FPS`.
If it runs slowly on an old phone, lower `W`/`H` (for example 144x256 with `SCALE` 3).

## Intro animation

At the top of the `<script>`: `DISC_MS` (the disc widens from a dot to a full circle) and `RISE_MS` (the hologram rises from the centre of the disc). Dust is tuned with `DUST_COUNT` and, in the `dust` object, `vy` (rise), `vx` (drift) and `amp`/`freq` (sway).

## Social links

The round orbs beside the hologram, set in `CARD.links` (`icon`: linkedin, github, instagram or cv; `side`: left or right). They fly out of the disc centre while the hologram rises. Logos: Simple Icons (CC0); LinkedIn is hand-drawn.

## Layout

The card fills the screen with no scrolling: the title on top, the hologram in the middle, the subtitles and a row of three buttons ("Tap to hear me", "Save contact", "Ask me") at the bottom. On wide screens everything stays in a central column.

## Subtitles

The text of what I say shows below the hologram: word by word while the audio plays, at the moment each word is spoken (`times` in each item: the start second of every word, measured from the recording with a forced aligner; if you re-record, delete `times` and the words are spread over the speech by length instead, or ask for the times to be measured again) or, if the audio is missing, over the time it takes to read it (about 150 words per minute). With `prefers-reduced-motion` the whole line appears at once. The texts are in `index.html`, in `CARD.greeting.text` and in the `text` of each question: if you change an audio file, change the text too.

- The "x" in the subtitle box closes only the current subtitle (the next one appears again).
- The "CC" button at the top turns subtitles on and off, even while the audio is playing. With CC off no subtitle is shown, even when the audio is missing. CC is on every time the page opens.

Tapping the hologram does the same as "Tap to hear me" (only when nobody is speaking). The button stays the way in for keyboard and screen readers.

## Quick questions: audio to record

Every button plays a file in `assets/`. While a file is missing, the answer only appears as text (subtitle). Texts are in English, between about 9 and 17 seconds each. If you change a sentence in an audio file, change the matching `text` in `CARD.questions` too, so the subtitle and the voice agree.

- `q1.m4a` - What do you do?
"I'm a senior frontend engineer and architect based in Munich. I've spent over fifteen years building large e-commerce frontends with React, TypeScript, Next.js and Shopify. I care about how things work, and how they look and feel."
- `q2.m4a` - What have you built?
"At Rebike I merged three codebases into one Nx monorepo, with four apps and seven shared libraries. Before that, I owned the product page at Zooplus, in 30 countries."
- `q3.m4a` - How do you work with a team?
"I've been a team lead and a Scrum Master, and I've mentored juniors at Zooplus and Rebike. I like writing decisions down, so the team doesn't have to guess why something was built a certain way."
- `q4.m4a` - What about AI?
"I'm moving toward AI engineering, and I use coding agents every day. I use them to go faster, and I still review everything myself."
- `q5.m4a` - Are you available?
"I can start as soon as possible. You can save my contact below, or find my CV and my LinkedIn right here on the card."

## Greeting and "tap the button to stay in touch"

- `assets/hello.m4a` - the greeting (about 14 seconds). Text:
"Hi, I'm Linda! I love creating, whether it's in code, on paper or with watercolors. Thanks for stopping by. Tap the yellow button below to save my contact, and let's stay in touch."
- In `CARD.greeting`, `ctaAt` is the second of the audio where "Tap the yellow button below" starts. From that moment "Save contact" pulses for 6 seconds and, if `assets/point.mp4` exists, the hologram leans down and points at the button. With `null` it happens at the end of the audio.

## Videos (all optional)

The base loop `assets/me.mp4` always runs. You can add three more clips, **same framing, same background, no audio**, 9:16 like `me.mp4`:

| File | When it starts | How it ends |
| --- | --- | --- |
| `assets/greeting.mp4` | you tap "Tap to hear me": the hello | when the clip (or the audio) ends, back to the base loop |
| `assets/point.mp4` | at `CARD.greeting.ctaAt` (seconds of the audio): I lean down and point at "Save contact" | ends by itself, then back to the loop |
| `assets/talk.mp4` | you pick a question in "Ask me": I talk | repeats for as long as the answer's audio lasts |

- If a file is missing, that moment stays on the base loop, so you can create them one at a time.
- Names and paths are in `CARD.videos` in `index.html`. A question can have its own video: add an entry to `CARD.videos` (for example `q2: 'assets/q2.mp4'`) and `clip: 'q2'` in the question.
- Each clip should end in the same pose where the base loop starts, so the switch is not noticeable.
- The clips load when the page opens: keep them short (a few seconds) and light.

## Accessibility and robustness

- `prefers-reduced-motion`: no intro animation, flicker, glitch, dust or orb flight.
- Subtitles are not a live region, so a screen reader does not read them over the voice. When there is no audio (missing or blocked) the text is announced to screen readers through a hidden status element instead, because then it is the only answer. The CC button is a toggle (`aria-pressed`) with a fixed label.
- The canvas has a text alternative; keyboard focus returns to "Ask me" after picking a question or pressing Esc.
- If the video fails to load the disc and the orbs still appear (immediately on an error, or after 10 seconds without a frame). That fallback does not use up the intro: if the video arrives late, the hologram still rises. Orbs are hidden from keyboard and screen readers, and cannot be tapped, until they launch.
- A second tap while a voice is starting stops the first one: only one voice plays at a time.
- Short landscape screens (phones turned sideways) get a tighter title and button row, and the orbs sit beside the stage, spaced in pixels so they do not overlap. The hologram is still small there (about 100-150 px wide): the card is designed for portrait.

## Local test

```powershell
npx.cmd serve .
```

Open the `http://localhost:...` address (not the file from disk: the canvas cannot read the video from `file://`).

## To do

- [x] Check by ear that `ctaAt` (10 s) matches where "Tap the yellow button" is said in `assets/hello.m4a`
- [ ] Create `assets/point.mp4` and `assets/talk.mp4` (and, if wanted, a new `assets/greeting.mp4`)
- [x] Email added to `linda-giorgi.vcf`
- [ ] AR "Put me on your desk"
- [ ] Loop: the final smile does not match the first frame (there is a short dip in light at the loop point)
