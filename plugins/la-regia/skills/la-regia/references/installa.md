# Installare La Regia

## 1 · Guarda se c'è già
Cerca fra i suoi artefatti una pagina con lo stesso titolo del file. Se c'è, non farne un'altra: dalle il link, e se la
versione è più vecchia passa a `aggiorna.md`.

## 2 · Crea la pagina
Pubblica `assets/pagina.html` come artefatto **privato**, dal file, senza toccarlo. Titolo: quello scritto nel file.
Icona: calendario.

La pagina ha bisogno di quattro permessi. Dichiarali così:

```json
{"db": {}, "user": {}, "sample": {}, "mcp": {"servers": [
  {"server": "Google Calendar", "tools": ["list_events", "create_event"]},
  {"server": "Gmail", "tools": ["search_threads"]}]}}
```

- `db` e `user`: salvano quello che scrive, solo per lei.
- `sample`: i pulsanti che chiedono una mano a Claude.
- `mcp`: il calendario e le email, che sono facoltativi. Se il permesso viene rifiutato perchè non sono collegati,
  pubblica con i primi tre e diglielo: si aggiungono quando vuole.

Se lo strumento che hai non sa pubblicare un file già pronto, o non ha questi permessi, non ripiegare su una pagina
rifatta da te: vai a `problemi.md`, «Claude non riesce a creare la pagina».

## 3 · Falla provare
Dalle il link e chiedile tre cose, una alla volta:

1. «Apri la pagina e tocca **Apri il mio anno**. Ti chiede il codice: è questo, copialo e premi **Apri La Regia**.» Dalle il
   codice che comincia con REGIA, se te l'ha scritto nel messaggio; se non c'è, è nella mail di Martina. Poi: «Scrivi il
   tuo nome.»
2. «Guarda in fondo alla pagina: c'è scritto **Salvato nel tuo Claude**?»
3. «Chiudi la pagina, riaprila dal link. Il nome c'è ancora?»

Solo col terzo sì dille che è pronta. Se al secondo legge «Salvato in questo browser» vai a `problemi.md`, «Non salva».

## 4 · Il primo avvio
Dille: «Da qui ti guida la pagina. Sono sei domande, e mentre rispondi la vedi montarsi. Quelle che salti non si
perdono: te le ripropone lei.»

## 5 · Il controllo del mattino
Spiegaglielo in una riga: «Martina ogni tanto aggiunge qualcosa. Vuoi che ogni mattina controlli io se c'è una versione
nuova? Te lo dico, e la metti solo se vuoi.» Solo col sì crea un'attività programmata:

- **Nome:** La Regia, ogni mattina
- **Quando:** ogni giorno, alle 8
- **Cosa fa:** «Usa la skill La Regia e fai il controllo del mattino. Se non c'è una versione nuova, scrivi solo che è
  aggiornata.»

Scegli quella che gira anche a computer spento, senza cartelle. Se qui non puoi crearla, falle aprire
claude.ai/scheduled-task e dettale questi tre campi. Guarda anche che nei plugin, accanto alla fonte di Martina, sia accesa
la sincronizzazione automatica (*Sync automatically*). Anche accesa può non scattare, e non importa: il controllo del
mattino guarda la versione nuova online e la porta lui, col suo sì.

## 6 · Prima di salutarla
Due cose, e fermati:
- **Come ritrovarla:** salvare il link tra i preferiti, oppure scrivere a Claude «apri La Regia».
- **Calendario ed email:** si collegano dopo, dai pulsanti dentro la pagina, e si può anche non farlo mai.
