# Se qualcosa non va

Parti da cosa vede lei sullo schermo. Se non lo sa dire, chiedile uno screenshot, ricordandole di coprire quello che
non vuole far vedere.

## Claude non riesce a creare la pagina
In ordine, e fermati al primo che risolve:
1. **Il piano.** Serve Claude Pro o superiore: col piano gratuito il salvataggio e il calendario non sono garantiti. Si
   vede in **Impostazioni → Fatturazione**.
2. **La creazione dei file è spenta.** In **Impostazioni → Funzionalità** (Capabilities) va accesa la voce per creare e
   modificare file. Poi una chat nuova.
3. **È dal telefono.** La prima volta si fa dal computer, con l'app di Claude o da claude.ai.
4. **La chat non sa pubblicare un file.** Falle aprire l'app di Claude per computer e riprovare da lì.

## Il plugin non si carica
- Non trova la voce: nell'app è **Plugin**, oppure **Personalizza → Plugin**. Dal browser: claude.ai/customize/plugins. Poi
  **Aggiungi → Aggiungi marketplace → Aggiungi da una repository**. In inglese: *Customize, Plugins, Add, Add marketplace*.
  La sincronizzazione automatica la chiede subito dopo aver incollato l'indirizzo (provato da un altro account il 15/12/2026).
- L'indirizzo non viene accettato: va copiato intero, senza spazi prima o dopo. Non serve un account GitHub.
- La fonte c'è e il plugin no: dentro la fonte va premuto anche **Installa** su La Regia (a volte il tasto è un **+**).
- Ha ricevuto un file invece dell'indirizzo: **Aggiungi → Carica plugin** (*Upload plugin*). Il file non va aperto nè
  scompattato, e con il file gli aggiornamenti non arrivano da soli.
- L'ha caricato e Claude non lo conosce: serve una **chat nuova**.
- L'account è di un'azienda: può essere l'azienda a non permettere i plugin. Si usa un account personale.

## Il codice non va
- Comincia con REGIA e ha tre gruppi di quattro caratteri. Maiuscole, spazi e trattini non contano; non contiene mai lo zero,
  la O, l'uno e la I.
- È nella mail di Martina. Se non lo trova, o è giusto e non passa, si prepara la mail per Martina, in fondo. Non inventare
  codici, non cercarli nella pagina e non toglierne il controllo.

## Non salva, o «Salvato in questo browser»
La pagina è aperta senza il suo account, o senza permesso di salvare.
1. Deve entrare in Claude **con lo stesso account** con cui l'ha creata, e aprire la pagina dal suo link.
2. Controlla che la pagina abbia i permessi `db` e `user` di `installa.md`. Se mancano, dichiarali sulla stessa pagina.
3. Prima di tutto il resto falle salvare una copia, dal fondo della pagina: quello che ha scritto nel browser è solo lì.

## Non trovo più quello che avevo scritto
1. In alto c'è scritto «anno di esempio»? Basta toccare **Apri il mio anno**.
2. È l'account giusto? Con un altro account la pagina è vuota.
3. Ci sono due pagine? Cerca fra i suoi artefatti: i dati stanno in quella usata di più. Non cancellare l'altra finchè
   non ha controllato.

## I pulsanti di Claude non ci sono, o non rispondono
- La prima volta la pagina chiede il permesso: va accettato.
- «Claude per ora ha finito le risposte»: ha raggiunto il limite del suo piano. Si aspetta. Il resto della pagina funziona.

## Il controllo del mattino non arriva
- Si guarda in claude.ai/scheduled-task: deve esserci «La Regia, ogni mattina», accesa. Se manca, la ricrei con
  `installa.md`, punto 5.
- Arriva, e dice «aggiornata» anche se Martina ha annunciato una versione nuova: il plugin è più vecchio della 0.1.5, che
  è la prima a guardare online. **Si aggiorna da Claude Code, non da Cowork**, dove il tasto non c'è (lo ha visto
  Giacomo il 17/12/2026): nell'app per computer si passa alla scheda **Code**, poi **Personalizza → Plugin**, si apre la
  fonte di Martina e si preme **Controlla aggiornamenti**. Poi chat nuova. Basta una volta. Se chiede la versione, guarda in **Personalizza → Plugin**, sulla scheda
  de La Regia: quello è il numero del plugin, e la pagina ha il suo, in cima al file.

## Calendario ed email
- Si collegano in **Impostazioni → Connettori**, poi si ricarica la pagina e si preme **Collega calendario** o **Collega
  email**.
- La pagina legge gli impegni di oggi e scrive in calendario solo quando preme il pulsante. Le email le legge e basta.
- Non vuole collegarli? La pagina funziona lo stesso.

## Dal telefono
Si apre dal link, con lo stesso account. Se qualcosa non si vede o non salva, lì guarda e basta, e scrive dal computer.

## Quando due tentativi non bastano: la mail per Martina
Non insistere e non lasciarla a metà. Dille: «Questa la guarda Martina. Ti preparo la mail, tu devi solo mandarla.»

L'indirizzo è **info@martinavitale.com**. Falle allegare uno screenshot, se riesce.

Scrivi tu il testo, pronto da copiare, con dentro:

    Oggetto: La Regia, mi sono fermata a: <il punto>

    Ciao Martina!
    Cosa stavo facendo: <installare, aprire, aggiornare…>
    Cosa vedo: <il messaggio, parola per parola>
    Cosa abbiamo già provato: <i passi, uno per riga>
    Dove sono: <app o browser, Windows, Mac o telefono>
    Il mio piano Claude: <…>
    Versione de La Regia: 0.1.6

Nella mail non vanno password, codici, nè quello che ha scritto nella pagina. Se chi scrive è un uomo, adatta le parole.
La mail la manda la persona: tu non la spedisci, e non dire che è partita.
