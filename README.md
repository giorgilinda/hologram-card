# Hologram card

Biglietto da visita digitale: io, fatta di punti menta, che saluta e si salva nei contatti.
Progetto gratuito, versione 1. Un solo `index.html`, JS vanilla, niente build.

## File
- `index.html`: pagina, effetto ologramma e bottoni
- `linda-giorgi.vcf`: contatto che si salva col bottone giallo
- `assets/me.mp4`: loop 10 s, 1080x1920, camera ferma, sfondo grigio
- `assets/me.png`: foto di riserva
- `assets/hello.m4a`: la mia voce (DA AGGIUNGERE; finche' manca il bottone dice "Voce in arrivo")

## Come funziona l'effetto
video nascosto -> canvas piccolo (legge i pixel) -> canvas grande (disegna i punti).
1. Un pixel fa parte della figura se e' abbastanza diverso dallo sfondo.
2. Ogni pixel della figura diventa un punto, in una delle 10 tonalita' della scala di colori in base alla luminosita' del video: pelle chiara, ombre, vestiti scuri. I dettagli netti (occhiali, occhi, labbra) sono schiariti, il contorno e' sempre luminoso.
3. Intorno: disco con anelli e fascio di luce (CSS), scan line, flicker, glitch, polvere.

Le manopole sono in cima allo `<script>` (`CARD` e le costanti):
`W`/`H`/`SCALE`/`DOT` (risoluzione e dimensione dei punti), `LUM_DARK`/`LUM_LIGHT` (contrasto del viso), `EDGE_BOOST_T`/`EDGE_BOOST`, `LEVELS`, `DARK_COLOR`/`MID_COLOR`/`LIGHT_COLOR`/`OUTLINE_COLOR`, `THRESHOLD`/`CHROMA_WEIGHT` (riconoscimento della figura), `DUST_COUNT`, `FPS`.
Se rallenta su un telefono vecchio: abbassa `W`/`H` (es. 144x256 con `SCALE` 3).

## Da fare
- [ ] Registrare `assets/hello.m4a` (10 s, mezzo secondo di silenzio a inizio e fine)
- [ ] Aggiungere telefono/email in `linda-giorgi.vcf` (righe `TEL;TYPE=CELL:` e `EMAIL:`), se vuoi
- [ ] Icone social che salgono dal proiettore (KIRUPAicons)
- [ ] QR code e scheda NFC
- [ ] AR "Mettimi ovunque"
- [ ] Loop: il sorriso finale non coincide col primo fotogramma (ora c'e' un breve calo di luce al giro)

## Test locale
```powershell
npx.cmd serve .
```
Aprire l'indirizzo `http://localhost:...` (non il file dal disco: il canvas non puo' leggere il video da `file://`).

## Animazione di avvio
In cima allo `<script>`: `DISC_MS` (il disco si allarga da puntino a cerchio) e `RISE_MS` (l'ologramma sale dal centro del disco). La polvere si regola con `DUST_COUNT` e, nell'oggetto `dust`, con `vy` (salita), `vx` (deriva) e `amp`/`freq` (ondeggiamento).

## Link social
Sono i tondi ai lati dell'ologramma: si configurano in `CARD.links` (`icon`: linkedin, github, instagram o cv; `side`: left o right). Escono dal centro del disco mentre l'ologramma sale. Loghi: Simple Icons (CC0), LinkedIn disegnato a mano.

## Sottotitoli
Sotto l'ologramma compare il testo di cio' che dico: mentre parla l'audio, oppure, se l'audio manca o non si puo' ascoltare, per il tempo di leggerlo (circa 150 parole al minuto). I testi sono in `index.html`, in `CARD.greeting.text` e in `text` di ogni domanda: se cambi un audio, cambia anche il testo. La "x" nel riquadro chiude solo il sottotitolo attuale (il successivo ricompare). Il pulsante "CC" in alto a destra accende e spegne i sottotitoli (anche mentre l'audio parla); se manca l'audio il testo si vede comunque, perche' allora e' l'unica risposta.

## Domande veloci: audio da registrare
Ogni bottone riproduce un file in `assets/`. Finche' un file manca, la risposta compare solo come testo (sottotitolo). I testi sono in inglese, circa 10-15 secondi l'uno (mezzo secondo di silenzio all'inizio e alla fine).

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

## Saluto e "tocca il bottone per restare in contatto"
- `assets/hello.m4a` - il saluto (circa 12 secondi). Testo:
  "Hi, I'm Linda! I love creating, whether it's in code, on paper or with watercolors. Thanks for stopping by. Tap the yellow button below to save my contact, and let's stay in touch."
- `assets/point.mp4` - clip (circa 5 secondi, senza audio) in cui guardi in camera e indichi verso il basso. Stessa inquadratura e stesso sfondo del video principale. E' facoltativo: se manca, si illumina solo il bottone "Save contact".
- In `CARD.greeting`, `ctaAt` e' il secondo dell'audio in cui inizia "Tap the yellow button below". Da quel momento l'ologramma indica il bottone e "Save contact" pulsa per 5 secondi. Con `null` succede alla fine dell'audio.

## Video della card (tutti opzionali)

Il loop di base `assets/me.mp4` gira sempre. In piu' puoi aggiungere tre clip, **stessa inquadratura, stesso sfondo, senza audio**, 9:16 come `me.mp4`:

| File | Quando parte | Come finisce |
| --- | --- | --- |
| `assets/greeting.mp4` | tocchi "Tap to hear me": il saluto | quando finisce la clip (o l'audio) si torna al loop di base |
| `assets/point.mp4` | a `CARD.greeting.ctaAt` (secondi dell'audio): mi abbasso e indico "Save contact" | finisce da sola, poi si torna al loop |
| `assets/talk.mp4` | scegli una domanda in "Ask me": parlo | si ripete finche' dura l'audio della risposta |

- Se un file non c'e', quel momento resta sul loop di base: puoi crearli uno alla volta.
- I nomi e i percorsi sono in `CARD.videos` in `index.html`. Una domanda puo' avere un video suo: aggiungi una voce a `CARD.videos` (per esempio `q2: 'assets/q2.mp4'`) e `clip: 'q2'` nella domanda.
- Conviene che la clip finisca nella stessa posa in cui inizia il loop di base, cosi' il passaggio non si nota.
- Le clip vengono caricate all'apertura della pagina: tienile corte (qualche secondo) e leggere.
