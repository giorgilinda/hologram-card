# Hologram card

Biglietto da visita digitale: io, fatta di punti menta, che saluta e si salva nei contatti.
Progetto gratuito, versione 1.

## Stack
- `index.html` unico, JS vanilla, niente framework
- Hosting: Vercel (piano free) o GitHub Pages, serve HTTPS
- Video: `assets/me.mp4` (loop 10 s, 1080x1920, camera ferma, sfondo grigio)
- Foto di riserva: `assets/me.png`
- Voce: `assets/hello.m4a` (registrazione mia, da aggiungere)

## Stage
- [ ] 1. Effetto ologramma: video -> canvas -> punti menta (soglia sullo sfondo, flicker, scan line)
- [ ] 2. Bottone "Tocca per ascoltarmi" (audio + loop video)
- [ ] 3. "Salva contatto" (file `.vcf`)
- [ ] 4. Icone social che salgono dal proiettore
- [ ] 5. Deploy, QR code, scheda NFC
- [ ] 6. AR "Mettimi ovunque" (camera + HTTPS)

## Note
- Sfondo con leggera sfumatura (angoli ~193-209 su 255): campionare piu punti.
- Il fotogramma finale non coincide del tutto con il primo (sorriso): provare crossfade di 0,5 s.
- Testo del saluto: versione A o B, da scegliere.

## Test locale
```bash
npx serve .
```
