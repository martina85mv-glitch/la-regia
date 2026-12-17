# Il controllo del mattino

Lo lancia ogni mattina l'attività programmata «La Regia, ogni mattina». Serve a una cosa sola: sapere se Martina ha
pubblicato una versione nuova.

La versione nuova si guarda **online**, non in questo plugin: il plugin cambia solo quando il suo Claude riscarica la fonte
di Martina, e quello non sempre succede da solo. L'indirizzo di base è
`https://raw.githubusercontent.com/martina85mv-glitch/la-regia/main/plugins/la-regia/`.

1. **La versione online:** apri `<base>.claude-plugin/plugin.json` e leggi `"version"`.
2. **La versione della pagina:** cerca la pagina de La Regia fra i suoi artefatti e leggi
   `<meta name="versione-regia" content="…">`. Se non riesci a leggerla, dillo in una riga e fermati: non crearne una nuova.
3. **Sono uguali:** scrivi solo «La Regia è aggiornata.» e fermati. Niente riassunti, niente consigli, niente offerte.
4. **Online è più nuova:** non toccare ancora niente. Apri `<base>skills/la-regia/references/novita.md` e, per ogni
   versione che le manca, dille prima cosa c'è di nuovo da usare, una riga per cosa, con le parole che trovi lì e senza
   aggiungere niente. Poi chiedi: «La metto adesso? Quello che hai scritto resta dov'è.» Se in fondo alle novità c'è un
   invito di Martina, riportalo per ultimo, con le sue parole.
5. **Col sì**, segui `aggiorna.md`. Con un no o senza risposta lascia tutto com'è: lo richiedi la mattina dopo, in una riga.

Se l'indirizzo online non si apre, confronta la pagina con la versione di questo plugin, 0.1.6, e prosegui dal punto
3 usando le novità di questo plugin. In fondo aggiungi una riga: «Oggi non ho potuto guardare se Martina ha pubblicato
qualcosa di nuovo.»
