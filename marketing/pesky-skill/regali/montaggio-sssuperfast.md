# Montaggio ssSuperfast: preset per Claude Code

Per montare i reel parlati in verticale (9:16, in italiano) con Claude Code.

**Come si usa:** dai a Claude Code questo file insieme al girato e scrivi «Monta questo video seguendo il preset».

**Il principio:** i primi 3 secondi decidono se il video viene guardato, quindi il grosso del lavoro va sul gancio. Testi e foto stanno solo al centro: in alto e in basso li copre l'interfaccia dei social.

---

## Le 8 mosse

**1. Niente effetti automatici.** Il ritmo viene dai tagli e dai cambi di inquadratura fatti in ripresa.

**2. Taglia i silenzi, sempre.**
- Le pause morte si stringono a circa 0,18 s.
- Le pause volute, per emozione o tensione, restano tra 0,40 e 0,60 s.
- Via intercalari (mmh, eee), balbettii e false partenze.
- Restano le vocali allungate che fanno parte della parola, come «diii» per «di».

**3. Il gancio scritto, nei primi 3 secondi.**
- È un testo fisso, già pieno dal primo fotogramma: niente dissolvenza in entrata, niente zoom lento, niente apertura al nero.
- Nomina chi deve guardare, con la parola chiave che quella persona cercherebbe.
- Va sul petto, mai sul viso. Si controlla su tutta la durata del gancio, nel fotogramma in cui il viso è più grande e più in basso.

**4. Sottotitoli, mai insieme al gancio.**
- Finché c'è il gancio scritto (circa i primi 4-5 secondi) i sottotitoli non compaiono. Poi partono.
- Si generano dopo il taglio dei silenzi, in italiano. Le parole trascritte male si correggono.
- Ne compaiono 3-4 parole per volta, con maiuscole e minuscole normali, in un carattere bastone grassetto con un contorno scuro, così si leggono su qualsiasi sfondo.
- Stanno nella parte alta della zona sicura, sopra quella coperta da Instagram.

**5. Testi a schermo.** Brevi, fissi, al centro. Niente testo ai bordi, niente animazioni lente.

**6. Foto di supporto.** Piccole, sotto il mento, una dopo l'altra a scaletta, con lo stesso tempo tra una e l'altra. Mai grandi sopra il viso.

**7. Audio.**
- La voce viene prima di tutto.
- Volume normalizzato a -14 LUFS.
- Una dissolvenza audio di 30 ms a ogni taglio, così non si sentono click.
- La musica, se c'è, sta al minimo e mai sopra la voce.

**8. Una sola chiamata all'azione.** Azione più beneficio, fissa, poco prima della fine. Mai due.

---

## Note tecniche

- **Dissolvenze video:** solo quando il discorso cambia parte. Durano 0,5 s, video e audio insieme, e cadono su una pausa di almeno 1 s, mai sul parlato.
- **Sottotitoli senza libass:** se ffmpeg non ha il filtro `subtitles`, sottotitoli e gancio si disegnano come PNG trasparenti con Pillow e si sovrappongono con il filtro `overlay`.
- **Colore:** il preset non tocca colori, filtri o grafica. Quelli li scegli tu.

## Prima di pubblicare

- **Il gancio** contiene la parola chiave vera.
- **La descrizione** usa le parole che cercherebbe chi ti segue.
- **Gli hashtag** sono 2 o 3: uno ampio e uno di nicchia.
- **Le promesse** sono solo quelle che puoi mantenere.
