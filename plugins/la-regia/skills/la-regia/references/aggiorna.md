# Aggiornare La Regia

Quello che ha scritto sta fuori dalla pagina: cambiando la pagina i dati restano. Cancellandola, no.

L'indirizzo di base, lo stesso del controllo del mattino, è
`https://raw.githubusercontent.com/martina85mv-glitch/la-regia/main/plugins/la-regia/`.

1. **Trova la sua pagina** fra i suoi artefatti. Se non c'è, è una prima installazione: `installa.md`.
2. **Confronta le versioni.** Nella pagina pubblicata leggi `<meta name="versione-regia" content="…">`; online leggi
   `"version"` in `<base>.claude-plugin/plugin.json`. Se sono uguali dille che ha già l'ultima, e fermati. Se online non
   si apre, l'ultima che conosci è quella di questo plugin, 0.1.6.
3. **Prendi il file nuovo.**
   - Se online c'è la stessa versione di questo plugin, 0.1.6, il file è `assets/pagina.html`, qui.
   - Se online è più nuova, scarica `<base>skills/la-regia/assets/pagina.html` **in un file, con un comando** (per esempio
     `curl -fsSL`), non leggendolo come pagina web: chi legge le pagine web le riassume, e la pagina si romperebbe. Scarica
     anche `<base>skills/la-regia/assets/pagina.sha256` e controlla che l'impronta SHA-256 del file sia quella, e che il file
     dica la versione online nel suo `versione-regia`.
   - Se non riesci a scaricarlo, o uno dei due controlli non torna, **non pubblicare niente**. Dille: «La versione nuova
     te la porta il plugin, e il plugin si aggiorna da Claude Code: da Cowork quel tasto non c'è. Apri l'app di Claude sul
     computer e passa alla scheda **Code**. Lì, in **Personalizza → Plugin**, apri la fonte di Martina e premi **Controlla
     aggiornamenti**. Poi apri una chat nuova e scrivimi "aggiorna La Regia".» Con il plugin nuovo il file è qui dentro.
4. **Falle mettere da parte una copia.** «In fondo alla pagina tocca **Salva o riapri una copia**, poi copia il testo e
   incollalo in una nota.» Aspetta che l'abbia fatto.
5. **Ripubblica sopra la stessa pagina**, dal file del punto 3 com'è e con gli stessi permessi. Stesso indirizzo. Mai una
   pagina nuova, mai cancellare la vecchia.
6. **Falle controllare** che il suo nome e i suoi passi ci siano ancora. Se manca qualcosa, la copia del punto 4 si
   incolla nello stesso posto, e torna tutto.
