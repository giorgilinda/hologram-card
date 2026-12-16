# Making of

How this card was built, told honestly. **The code was written by Claude, an AI assistant. I directed the work.** This page is about the directing: what I asked for, what came back, what I corrected and what I decided.

Some of the quotes below are translated from Italian, which is the language I used to talk to the assistant. The prompts themselves are in [prompts.md](prompts.md).

## The brief

I saw Tristen O'Brien's hologram business card (see the [README](../README.md)) and wanted my own. I set the rules at the start:

- **Totally free:** no paid tools and no subscriptions.
- **Simple to host:** one static page on Vercel, repository on my GitHub.
- **Mine:** my face, my voice, my texts, my links.

Rules like these did a lot of work later. They ruled out paid video tools, so the video came from a free tool (Canva) and the effect had to be made in the browser from an ordinary video.

## Stage by stage

### 1. The hologram

**The idea.** Do not make a 3D model. Take a plain video of me against a plain background, read it pixel by pixel on a canvas and redraw it as small dots.

**What the assistant built.** A hidden video feeds a small canvas that reads the pixels; a big canvas draws one dot per pixel of the figure, in a ramp from dark teal to ice white, with a bright outline.

**My feedback made it look right.** The first versions were not good enough on the face. I sent reference screenshots and feedback on the face and on the colour scale. That turned into settings that can be named and tuned (how bright the face is, extra brightness for sharp details such as glasses, eyes and lips, how many tones the ramp has). I judged by looking at the result each time.

### 2. The entrance

I asked for two things in one message: the particles should move a bit more, and the hologram should **appear from the bottom up, from the centre of the disc, while the disc starts as a dot and widens.** That became a small timeline: the disc opens, then the figure rises.

### 3. The links

My request was visual: the links should be **round buttons beside the hologram, flying out of the disc centre at the feet**, then **floating gently up/down and left/right**. I tuned their position myself in the code afterwards, and the assistant took my version as the new baseline.

### 4. Checking against the original

I told the assistant to look at the real card and adjust. It compared the original's layout with mine and found real differences, for example that the original is one full screen with no scrolling. When the assistant later mentioned a "full-screen layout", I said I did not see that in the original. It made a side-by-side comparison and offered options, and I **chose option 1**: one full-screen layout, with the questions behind a single "Ask me" button. I also noticed that the original has a short moment where the person points at the contact button; that became the "stay in touch" cue.

### 5. My own content

- **Title.** I checked it against my CV: "Senior Frontend Engineer & Frontend Architect".
- **Language.** The assistant had left a note in Italian on the card. I pointed out that I normally speak English with recruiters, so every visible text became English.
- **Quick questions.** I asked for suggestions based on common interview questions and on my online CV. I approved the five and changed one: instead of a specific date for my availability, "as soon as possible", so the card does not go out of date.
- **Voice.** I recorded the greeting and the five answers myself; the assistant trimmed, levelled and converted them.

### 6. Contact, photo and QR

The yellow button saves a vCard with my phone number, my links and my photo. I asked for a better photo; I did not like the version with the background removed, so we kept the other. I do not have an NFC tag, so the **QR code** is what points to the card.

I know the phone number in the card is public. That is a choice I made.

### 7. Subtitles

I asked for somewhere to show the text of what I say until the audio is there, and for people who cannot listen. That became subtitles. Then, one at a time: a button to close the current subtitle, then a **CC** switch. When I found that subtitles still appeared with CC off, I reported it and it was fixed.

### 8. Reviews

I had the code reviewed several times by separate sessions. They found real problems, such as a video far bigger than needed (6.4 MB for a 180x320 canvas), two voices playing together after a quick double tap, animations that ignored "reduced motion", and missing text for screen readers. I asked for them to be fixed, and later reviews checked the fixes.

## Where the AI got it wrong, and what I did

| What went wrong | What I did |
| --- | --- |
| The generated "pointing at the button" videos changed my face, hair and necklace, and zoomed in or cropped my head | Rejected them. The card works without that clip (the button just pulses); I will record the clip myself |
| A background-removed photo came out looking wrong to me | Said so, kept the original |
| Text in the wrong language on the card | Noticed it and asked for English |
| The title overlapped the hologram's hair in the full-screen layout | Reported and fixed by reserving space for the title |
| An unclosed comment in the CSS broke the CC button's style (the assistant's own mistake, while fixing the review findings) | Caught by the assistant's own test run before delivery |
| A misunderstanding: I asked where the WhatsApp link was, but the assistant had only mentioned WhatsApp as a place where link previews appear | Clarified, nothing added |

## What I learned about directing an AI

- **Say the constraints first.** "Free" and "one file" saved a lot of time.
- **Ask for one thing at a time, and look at the result.** Most good changes were small and visual.
- **Compare with the real thing.** Asking the assistant to look at the original found differences I would not have listed.
- **Do not accept what does not look like me or does not feel right.** The generated videos failed there, and so did the photo.
- **The assistant tests; I decide.** It ran the page in a browser and sent screenshots; the choices were mine.
- **Review the work with fresh eyes.** The second session found what the first did not.

## Status

- [x] Card online, with greeting, five answers, subtitles, contact and QR
- [x] Several code reviews done and fixed
- [x] Checked on real phones (layout, buttons, the saved contact and its photo)
- [x] `ctaAt` checked by ear
- [ ] Clips for "pointing at the button" and "talking", recorded by me
- [ ] Optional: "put me on your desk" in augmented reality
