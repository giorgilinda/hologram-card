# Hologram card

**A business card that talks.** My digital business card shows me as a hologram made of mint-coloured dots, standing on a projector disc. Tap the hologram (or "Tap to hear me") and I say hello; then ask me five quick questions, answered in my own voice, and save my contact to your phone.

**Live: https://hologram-card-chi.vercel.app/**

<p align="center">
  <img src="docs/demo.gif" alt="The card: the hologram rises from the disc, social links fly out, then the greeting plays" width="270">
  &nbsp;&nbsp;
  <img src="docs/screenshot.png" alt="Screenshot of the card while the greeting plays" width="270">
</p>

## What this project is really about

I built this to show that I can direct an AI to make something finished, not to show code I typed. **The code was written by an AI assistant (Claude). I did not write it by hand.** What I did:

- picked the idea, the constraints (everything free, one file, no build) and the look;
- gave the feedback that shaped it, step by step, often comparing against the original and asking for what was missing;
- made the video and recorded the voice, wrote the texts from my own CV and from real interview questions;
- looked at every result on screen, reported what was wrong (my face changing in generated videos, a layout that did not match, texts in the wrong language) and decided what stays;
- ran several code reviews in separate sessions and had the findings fixed.

The story, with the prompts and the mistakes, is in **[docs/making-of.md](docs/making-of.md)** and **[docs/prompts.md](docs/prompts.md)**.

## What it does

- **Hologram:** a video of me is turned into dots on a canvas, in ten tones of mint, with a bright outline, scan lines, flicker and dust. It rises from a projector disc.
- **Voice and subtitles:** "Tap to hear me" plays a greeting; "Ask me" opens five quick questions with spoken answers. Everything has subtitles that appear word by word as I speak, and a **CC** button turns them off.
- **"Stay in touch":** while I say it, the yellow **Save contact** button pulses. It saves a vCard with my phone number, links and photo.
- **Links:** LinkedIn, GitHub and my online CV float beside the hologram as round buttons.
- **Share:** when the link is pasted in WhatsApp, LinkedIn or a social post, it shows a title and a preview image instead of a bare address; plus a QR code for the address.

## How it works, briefly

One `index.html`, plain JavaScript and canvas, no build step and no dependencies.

```
hidden video  ->  small canvas (read the pixels)  ->  big canvas (draw the dots)
   me.mp4          is this pixel the figure?          10 tones, outline, dust
```

- **Light on purpose:** the loop video is 285 KB (360x640); the canvas only reads a 180x320 grid at 30 fps.
- **Accessible:** subtitles with an off switch, screen-reader text when there is no audio, `prefers-reduced-motion` respected, keyboard focus kept in place.
- **Robust:** one voice at a time, a fallback if the video cannot load, optional clips that are simply skipped when a file is missing.

Settings, files and the optional video clips are explained in **[docs/guide.md](docs/guide.md)**.

## Run it locally

There is nothing to install or build. Serve the folder with any static server and open the address it prints (opening `index.html` straight from disk does not work: the canvas cannot read the video from `file://`).

```bash
git clone https://github.com/giorgilinda/hologram-card.git
cd hologram-card
npx serve .          # Node.js; on Windows PowerShell use: npx.cmd serve .
```

Then open the `http://localhost:...` address shown in the terminal (usually `http://localhost:3000`). Without Node.js, Python works too: `python -m http.server 8000` and open `http://localhost:8000`.

## Credits

The idea comes from **Tristen O'Brien's hologram business card**:

- the card: https://tristenobrien.ai/card
- his video about it: https://www.youtube.com/watch?v=RG8zh7PFlyc

This is an independent, free re-creation: own code, own video and own voice, with no assets from the original. I kept the ideas of the dot-matrix hologram on a projector disc, the "tap to hear me" voice, the quick questions, the social links floating around the figure, the "tap the button to stay in touch" moment and saving the contact as a vCard.

Logos: [Simple Icons](https://simpleicons.org) (CC0). The LinkedIn and CV icons are drawn by hand.

## Licence

- Code: [MIT](LICENSE).
- My video, photos, voice, QR code and contact card: **all rights reserved**, see [LICENSE-ASSETS.md](LICENSE-ASSETS.md). If you fork this, replace them with your own.
