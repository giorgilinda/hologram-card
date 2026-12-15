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
Sono i tondi ai lati dell'ologramma: si configurano in `CARD.links` (`icon`: linkedin, github o instagram; `side`: left o right). Escono dal centro del disco mentre l'ologramma sale. Loghi: Simple Icons (CC0), LinkedIn disegnato a mano.
