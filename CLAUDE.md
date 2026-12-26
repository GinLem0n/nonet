# Nonet — istruzioni per Claude Code

Gioco di dadi 1 contro 1 su griglia 3×3 con fusioni di colore, ideato da Gioele (graphic designer, sviluppa da autodidatta). Questa cartella contiene l'app web per telefono, in un **unico file HTML** (HTML + CSS + JS insieme, circa 600 KB). Esiste anche una versione fisica da tavolo con dadi veri: le regole dell'app devono restare giocabili anche dal vivo.

## Come lavorare con Gioele

- Rispondi in **italiano**, breve e diretto. Una domanda alla volta, quando serve chiarire.
- **Segnala subito ogni contraddizione** con decisioni prese in precedenza, prima di scrivere codice.
- Risultati di test e simulazioni sempre **onesti**, anche se negativi.
- Non mandare screenshot, video o file dopo ogni modifica: di' in poche righe **cosa è cambiato**.
- La **schermata di gioco** è il riferimento di stile per tutte le pagine: **non modificarla senza la sua conferma**.
- Le **icone approvate** si riusano identiche: niente ritocchi né deformazioni.
- Non aggiungere funzioni che non ha chiesto. Se un'idea ti sembra utile, proponila in una riga.

## File e pubblicazione

- `index.html` è l'app. Sito: https://ginlem0n.github.io/nonet (repository GitHub `GinLem0n/nonet`, GitHub Pages). L'indirizzo resta sempre lo stesso.
- Nella stessa cartella ci sono `manifest.webmanifest`, `icon-180.png`, `icon-192.png` e `icon-512.png`, che servono per installare l'app sulla schermata Home.
- Il `<head>` di `index.html` deve contenere i link al manifest e alle icone:
  ```html
  <link rel="manifest" href="manifest.webmanifest">
  <link rel="apple-touch-icon" href="icon-180.png">
  <link rel="icon" type="image/png" sizes="192x192" href="icon-192.png">
  ```
- Fai commit e push solo quando Gioele lo chiede. Prima di ogni push, fai i controlli descritti in "Come verificare".
- Gioele usa soprattutto l'**iPhone**, con l'app installata dalla schermata Home. L'app non è pensata per iPad. Una tester usa un telefono Huawei nel browser, quindi va controllato anche il browser Android.

## Regole del gioco (stato al 25/12/2026)

**Obiettivo.** Si fanno combinazioni di tre dadi in fila (in una riga o colonna della griglia, oppure con i tre dadi del proprio laboratorio). Vince chi arriva per primo al traguardo.

**Combinazioni** (stesso numero o sequenza):
- **Tris di primari:** rosso, giallo e blu con lo stesso numero.
- **Tris di secondari:** arancione, verde e viola con lo stesso numero.
- **Tris cromatico:** due primari e il secondario che formano insieme, con lo stesso numero.
- **Scala:** stesso colore, numeri in fila e **in ordine** lungo la fila (2-3-4 o 4-3-2; 3-2-4 non vale).
- **Punti:** ogni dado vale la sua cifra moltiplicata per il colore: primario ×1, secondario ×2, grigio ×3, oro ×10.

**Il turno: una mossa a scelta tra queste.**
- **Scorri:** una riga o colonna della griglia scorre di un posto, in cerchio.
- **Inserisci:** spingi un dado del laboratorio dentro la griglia da un bordo. Il dado che esce dall'altro lato prende il suo posto nel laboratorio.
- **Rilancia:** cambia il numero di un dado del laboratorio; il colore resta. Il dado salta e gira (`dieRoll`): Mescola usa la **stessa animazione** sui suoi dadi (`lineRoll`), anche quando la usa il Re.
- **Fondi:** due dadi del laboratorio con lo stesso numero diventano un dado nuovo.
- **Pesca:** con un posto libero, tocchi il +. Esce un dado a caso tra i colori che puoi tenere e va nell'ultimo posto, spingendo a sinistra solo quanto serve.
- **Elimina** (`clr`, `clrOk`, `S.gx`): tre dadi **identici** (stesso colore e stesso numero) in riga o colonna si tolgono con il pulsante, che diventa una **X del loro colore**. Un tocco su uno, o il dito passato sopra, li sceglie tutti e tre. Costa la mossa, **non dà punti**: serve quando c'è un ingorgo (idea di Gioele). Vale contro il Re (che può usarla) e in Versus, in tutte le modalità; non in Enneade. La insegna "Prime mosse" (in "Tutti i colori" era troppo nascosta); la partita guidata non la suggerisce.

**Laboratorio**
- Tiene tre dadi e si riordina quando vuoi, anche nel turno dell'avversario, senza che conti come mossa.
- **L'ordine non conta:** tris e scale nel laboratorio si riconoscono da soli in qualunque ordine (`labComb`), anche subito dopo uno Scambio. In griglia le scale restano in ordine.
- Una combinazione **completata durante il tuo turno** conta subito.
- Una combinazione **già pronta a inizio turno** si raccoglie da sola e costa la mossa.
- Dopo una combinazione nel laboratorio arrivano subito tre dadi nuovi, senza pescare.

**Fusioni e grigio**
- Due primari danno un secondario.
- Un secondario più il primario che non contiene dà il **grigio**: fa da jolly per qualsiasi colore, vale ×3 e non si fonde. Non c'è un limite di grigi per partita.

**Secondari e Super**
- Fondendo un secondario sblocchi quel colore: da quel momento puoi anche pescarlo.
- Finché non ne sblocchi uno, le file con secondari **non valgono per te**, a meno che contengano un **jolly** (grigio o oro): con un jolly la fila vale sempre, per tutti e in tutte le modalità, ma non sblocca niente (scelta di Gioele). Le altre restano in griglia e la cronaca lo segnala ("serve almeno un secondario sbloccato").
- Solo in Strategica, contro il Re e in Versus (`powOn()`), chi chiude un **dado energia** usa **subito la Super** del suo colore, in aggiunta alla mossa e prima che il turno passi. Non si tiene da parte e non si carica con le fusioni (scelta di Gioele: prima le Super stavano in una seconda pagina del laboratorio, tolta):
  - **Mescola (arancione):** rilancia i numeri di una riga o colonna della griglia; i colori restano.
  - **Scambio (verde):** scambi un tuo dado con uno del laboratorio avversario. Non puoi dare un secondario a chi non l'ha sbloccato.
  - **Tinta (viola):** scegli un dado della griglia, primario o secondario (non grigio né oro); lui e tutti i dadi dello stesso colore che si toccano (di lato o in verticale, non in diagonale) cambiano colore a giro nella stessa famiglia: primari tra primari, secondari tra secondari (`tintFam`). I numeri restano. Se si formano combinazioni, i punti sono di chi l'ha usata. Ha sostituito Blocca (salta turno), tolta perché bloccava l'avversario.
- Durante la Super le altre mosse sono ferme. Il pulsante del laboratorio conferma; con una scelta a metà la toglie; senza scelta **salta** la Super. Scambio impossibile: si salta da solo con un avviso. In Strategica parte un minuto nuovo; in Versus continua il tempo di chi la usa.
- La selezione dei dadi per Mescola si fa passandoci sopra col pollice; si conferma solo con tutti e tre i dadi della fila selezionati.
- Un dado scelto si vede **sceso a filo del vetro**: un po' più piccolo, senza ombra né luce sul bordo, con attorno la conca della casella che spunta come una **cornicetta leggerissima** (voluta da Gioele, uguale a Enneade in tutte le modalità: `#gslot` in griglia, `.lslot` nei laboratori). Il gesto è quello di un tasto: va giù e torna un poco in fuori. Non ha aloni. Vale in laboratorio, in griglia e per il Re (`pressMark()` anima solo il dado appena scelto o lasciato).
- Per Tinta si tocca un dado: la macchia si vede già nel colore nuovo; ogni altro tocco passa al colore successivo; poi si conferma con il pulsante del laboratorio.

**Dado energia**
- Un secondario normale fatto di **vetro come i dadi in home**, con lo stesso bordo sottile e discreto e solo un velo di tinta negli angoli (niente contorno colorato pieno), e dentro un **barlume** un po' più piccolo del dado (negli angoli si deve vedere il vetro), vaga piano e pulsa appena, del colore della Super che contiene (`d.e`, colori in `ENC`, disegno in `enDraw`). Si ferma quando il gioco non si vede. Scartati da Gioele: gradiente pieno e sabbia. Niente simboli sopra: Gioele ha scartato i fulmini, infantili e didascalici. Chi lo chiude in una combinazione usa subito la Super di quel colore. **Non può uscire dalla griglia**, come l'oro: si prende solo con una combinazione. In home non si vede mai: lì è un secondario normale.
- Appare dopo un rinnovo della griglia: al massimo **due insieme**, di colore diverso, anche con l'oro in griglia. Probabilità, turni minimi tra uno e l'altro e tetto a partita stanno in `ENRT`, in `hard` (`two` vale solo per le vecchie partite Versus a 200 punti). Taratura fatta con partite simulate Re contro Re: si usano circa 5,6 Super per Strategica (Gioele le ha volute un po' più frequenti: prima 4,6).
- C'è dove ci sono le Super: Strategica, contro il Re e in Versus.

**Dado d'oro**
- Appare da solo in griglia dopo un rinnovo, al massimo **due per partita**: il primo tra il 6° e il 13° turno, il secondo 24–35 turni dopo.
- Fa da jolly **solo come secondario** e vale ×10.
- Resta in griglia: non esce dai bordi e non entra in laboratorio. È di chi lo chiude in una combinazione.
- C'è in **Classica e Strategica** (`goldOn()`).

**Grigio in Zen** (`W`, `jolOn()`)
- In Zen il grigio **si trova, non si crea**: esce **a caso quando la griglia si riempie**, ogni dado nuovo ha probabilità `JOLP`, al massimo `JOLM` insieme. Non crea mai una combinazione già pronta. Serve a non restare bloccati a rilanciare.
- **Il grigio è di vetro trasparente in tutte le modalità** (`.die.kk`, senza barlume; restano pieni logo e Leghe): scelta di Gioele, coerente col ruolo di jolly.
- **Anche il dado d'oro è di vetro, in versione dorata** (`.die.au`, `--aub`): stesso ruolo di jolly, vale di più. **Senza alone attorno**: a Gioele confondeva.
- **Stesso aspetto e stesse regole del grigio classico** (×3, qualsiasi colore, può entrare nel laboratorio, non si fonde): scelta di Gioele, così in Classica si impara solo come crearlo.
- Provati e tolti: grigio pieno; un dado che perdeva il colore dopo alcune mosse senza punti.

**Secondari sbloccati**: tre dadini (`.ulk`: arancione, verde, viola) in orizzontale **accanto al nome** nei box dei punti, da 16 px e **appoggiati sulla linea di base del nome** (Gioele: devono vedersi bene, è un'informazione importante; più piccoli sugli schermi stretti, e se lo spazio manca si stringono loro, mai il nome), grigi appena visibili finché il colore non è sbloccato (provati e scartati da Gioele: in colonna, sotto il nome). Nel box l'avversario si chiama **CPU**; la modalità si chiama "Sfida la CPU".

**Tempo per la mossa** (`#mtm`): nella **Cronaca**, tutto a **destra** (provato a sinistra, scartato da Gioele), non più nei box dei punti. Niente pallino. Gerarchia: a sinistra la mossa e poi i dettagli più leggeri, a destra tempo o punti. Rosso quando sta per finire; nel turno del Re resta al suo posto, velato. Quando si fanno punti, il **+punti** prende il suo posto per circa due secondi (`CRPT`), poi il tempo torna (idea di Gioele); in Zen, senza tempo, gli ultimi punti fatti restano lì e cambiano quando qualcuno segna di nuovo.

## Modalità

**Home:** carosello in questo ordine (scelta di Gioele, 26/12/2026): **Versus**, Enneade, **Sfida la CPU** (prima “Re dei dadi”), **Lezioni e Regolamento** (prima “Impara”). Si riapre sull'ultima scheda usata, salvata per nome in `nonet.home`; la prima volta su Versus. L'avversario si chiama **CPU** (prima “Re”; nel codice e in queste note “Re” può ancora comparire). Ogni modalità ha la sua griglia dimostrativa. Per il Re e per Versus la griglia racconta il ritmo (`nhShow`): **Zen** solo dadi di vetro, **Classica** sempre un grigio e un oro, **Strategica** sempre grigio, oro e un dado energia, anche con una partita in sospeso. Le prime due righe hanno la stessa griglia: box largo a sinistra, box da 96 px a destra (moltiplicatore di Versus `×N` sopra, con il **fulmine di Versus giallo come la coppa**, scelta di Gioele; coppe sotto; cifre allineate fino a 99 coppe, poi icona e numero **centrati insieme** nel box).

**Sfida la CPU** (contro il Re dei dadi, `hHero`):
Tre modalità in progressione, ognuna aggiunge qualcosa alla precedente (scelta di Gioele dopo un playtest; regole in `DRULE`):
- **Zen**, propedeutica: 100 punti, **solo primari e secondari** (`S.noK`: il grigio non si crea) più qualche **grigio** che esce a caso, niente oro, niente Super, Re medio, **senza tempo**, nessuna coppa in gioco. È la scelta iniziale.
- **Classica** (prima si chiamava Lampo; la chiave resta `normal`): 200 punti, più **grigio** e al massimo due dadi d'oro, Re medio, 30 secondi a mossa, +1 coppa se si vince.
- **Strategica:** come la Classica, più **dadi energia e Super**, Re più forte, 300 punti, 1 minuto a mossa, +2 coppe se si vince.
- Le vecchie partite salvate riprendono con il loro traguardo (`S.tgt`) e senza oro (`S.noD`).
- È allenamento (scelta di Gioele): non si perdono mai coppe, nemmeno ritirandosi, e i grigi non ne danno.

**Versus:** due giocatori sullo stesso telefono, con le **stesse tre modalità del Re** (stessi dadi, `DRULE`), scelte a parte in home (`VDIFF`, `setVDiff`; `DF()` dà la modalità giusta per `MODE`). Vittoria decisa da Gioele: **Zen** senza tempo, vince chi arriva per primo a 100; negli altri il traguardo è lo stesso del Re (200 e 300); **Classica 5 minuti a testa, Strategica 7** (`clkMax`, `S.clk`), come negli scacchi **chi finisce il tempo perde**, qualunque sia il punteggio (`S.tp` 2, `S.out`). Il tempo scorre solo nel proprio turno e si ferma durante le animazioni. Le partite iniziate con le regole di prima (`S.tp` 1: nessun traguardo, vinceva chi aveva più punti; senza `S.tp`: 8 o 12 minuti) finiscono con quelle. Il tempo di chi muove sta nella Cronaca, quello di chi aspetta sopra il suo box; rosso nell’ultimo minuto. Regola pensata anche per il futuro online. Lo schermo si gira verso chi muove. I giocatori si chiamano "Giocatore 1" e "Giocatore 2".

**Versus online** (`FB`, `NT`, funzioni `n…` in fondo allo script): due telefoni, un **codice di cinque lettere** (scelta di Gioele: su iPhone un link si apre in Safari, non nell'app sulla home). Servizio: Firebase Realtime Database, piano gratuito, accesso anonimo, solo richieste web. Con `FB` vuoto l'online è spento e Versus è quello di sempre.
- Su ogni telefono chi gioca è il giocatore 0 e l'altra persona sta al posto del Re (`MODE` 'cpu' con `S.net`, `ONL()`). Traguardi e tempi sono quelli di Versus. Storico e statistiche contano anche queste partite (`addHistNet`, `stNet`, `T.net`): una volta sola per partita (`T.nk`) e per turno (`T.nt`).
- **Coppe (scelte da Gioele, `VSC`, `vsSettle`):** è la modalità principale. Vince +1 Zen, +3 Classica, +5 Strategica, per il moltiplicatore: la prima vittoria ×1, poi uno in più per ogni vittoria di fila, fino a ×5. Chi perde o abbandona non lascia coppe ma riparte da ×1. In home si vede il moltiplicatore della prossima vittoria. Nessun limite tra amici: Gioele si fida. Dati in `nonet.vs` {n, k, r}: `k` è l'ultima partita contata, così una partita riaperta non vale due volte. Sullo stesso telefono niente coppe.
- La stanza tiene **un messaggio solo**, l'ultimo: l'azione e la partita com'era un attimo prima (`nSnap`, `nMirror` la gira, `nClean` la ricontrolla). Chi rientra riparte da lì.
- Il caso delle regole passa da `GR` dentro `luck()`: online è una sequenza da `S.rs`, uguale sui due telefoni. **Una regola nuova che usa il caso deve usare `rnd`, `roll` o `GR`, mai `Math.random`, e il suo stato va aggiunto a `NF`**, altrimenti i due telefoni si separano.
- L'orologio va avanti anche ad app chiusa. Se l'altro telefono sparisce, a tempo finito si aspettano 15 secondi (`NGRACE`), poi vince chi è rimasto.
- **Home (scelta di Gioele):** **Nuova** (o Gioca, se non c'è niente in sospeso) apre la scheda `netov` e chiede se giocare su questo telefono o con un codice. **Riprendi** continua subito la partita che c'è: quella online in sospeso (`nPend()`, "Riprendi online"), altrimenti quella salvata su questo telefono.
- **Velocità:** la mossa parte subito, prima dell'animazione; chi la riceve vede solo un cenno (`cpuShow`, 160-200 ms invece dei 650-700 del Re). Le scritture sono POST con `x-http-method-override=PUT`, senza content-type JSON, per evitare la richiesta di permesso del browser.
- **Tastiera:** mentre si scrive in un riquadro (`netov`, `nmov`) i `resize` vengono fermati (primo blocco dello script), altrimenti plancia e riquadri si stringono. L'impaginazione si rifà quando la tastiera è chiusa.
- **Coppe nella testata:** ogni messaggio porta `c` = [coppe di chi scrive, coppe dell'altro], accanto a `w` e fuori da `s`; le versioni vecchie lo ignorano. Chi crea la partita vede le coppe dell'altra persona dalla sua prima mossa.
- **Rivincita:** dal riepilogo, nella stessa stanza e nella stessa modalità. Uno la chiede (`re`), l'altro accetta e manda la partita nuova (`start`); chi esce lo dice (`bye`). Le **vittorie** della serie stanno in `NT.w` e viaggiano in ogni messaggio (`w`); con un codice nuovo si riparte da 0 a 0.
- Le regole del database stanno in `firebase-regole.json`: vanno incollate nella console di Firebase. Se cambia il formato dei messaggi, aumentare `NVER`.

**Enneade:**
- Un rompicapo al giorno, uguale per tutti: griglia 3×3 senza laboratorio, si muove solo scorrendo.
- È risolto quando ogni dado fa parte di un tris di primari, un tris di secondari o una scala ordinata. Il **tris cromatico qui non vale**, e le regole lo spiegano prima di giocare.
- Stelle in base alle mosse: 3 con il minimo, 2 con una in più, 1 con due in più. Mosse massime: minimo + 2.
- **Premi (scelti con Gioele, `DYP`):** +5 coppe a schema, come una vittoria Strategica in Versus; ogni 7 giorni di fila +20; alla quarta settimana di fila +50 (invece di 20). Erano 1, 10 e 30: troppo poche per una sfida così impegnativa. Contano i giorni di fila da quando si comincia, non il calendario. Rifare lo schema non dà coppe.
- **Salvaserie:** costa 15 stelle (al massimo due), si usa da solo se si salta un giorno (`dySync`, solo dalla home e all'inizio): la serie resta ferma e il giorno saltato non conta tra i sette. Senza, la serie riparte da capo; coppe e stelle restano.
- **Sempre in vista, niente banner:** sotto la griglia (`#dyCal`) serie, stelle, salvaserie e la strada dei sette giorni con il premio in fondo (`dyPath`); la stessa strada torna nel riepilogo. Un tocco apre "Serie e premi" (`#dypov`). In home: "Oggi +1" / "Fatto, domani +1" e quanto manca al premio.
- Dati in `complementary.daily`: `days`, `streak`, `last`, `sp` (stelle spese), `sv` (salvaserie), `best`, `msg`.
- Le regole si aprono da sole la prima volta e si riaprono dalla pillola "Regole".

**Leghe e coppe** (soglie 0/100/300/700/1500/3000/6000, ognuna circa il doppio della precedente; dal 26/12/2026 le coppe vecchie si convertono una volta in proporzione, `lgConv`, chiave `nonet.lgv`): Novizio, Apprendista, Esperto, Alchimista, Maestro, Gran Maestro, Completista. Una lega raggiunta non si perde: le coppe non scendono sotto la sua soglia.

**Come si guadagnano le coppe** (in fondo alle Leghe, `lgPane`): una scheda per modalità, semplice ma completa (Gioele: chi gioca deve potersi programmare gli avanzamenti). Versus con la tabella dei moltiplicatori e la riga della prossima vittoria accesa; Enneade con i premi e la strada dei sette giorni; CPU con le due vittorie che valgono.

**Lezioni e Regolamento** (nel codice e qui sotto “Impara”; pagina `#impov`, `openImpara()`): sette tappe facoltative in quattro pacchetti, uno per modalità: ogni pacchetto insegna solo quello che quella modalità contiene. Senza tempo e senza coppe, più Combinazioni, Consigli e Regolamento. È la prima esperienza di chi apre il gioco: deve divertire e vendere il gioco. **Si impara facendo, non leggendo.**
- *Zen* · **Prime mosse** (`startTutGame('L')`): nove mosse, una piccola corsa a 100 punti: insegna **tutte le mosse** (scorri, inserisci, rilancia, fondi, elimina, pesca). Al primo avvio parte subito sotto il logo, senza home e senza benvenuto. Alla fine "Gioca" apre direttamente una Zen.
- *Zen* · **Tutti i colori** (`'Z'`): verde, tris cromatico, viola, tris di secondari, grigio.
- *Zen* · **Partita guidata** (`startGuided()`, stato `S.im`): partita vera a 100 punti, con le regole della Zen, contro un Re gentile, con "Mostrami la mossa".
- *Classica* · **Grigio e oro** (`'C'`): si apre anche da sola alla prima Classica.
- *Classica* · **Sfide** (`'E'`): cinque situazioni, una con l'oro; si dà solo l'obiettivo, vale ogni mossa che lo raggiunge (`min` punti, oppure `def`: il Re non deve poter fare quei punti).
- *Strategica* · **Super** (`'S'`): si apre anche da sola alla prima Strategica.
- *Enneade* · **Il metodo** (`'N'`, `ENL_()`, `enAfter`): tre passi senza laboratorio né punti. Si toccano i tre gruppi (c'è una scala trappola: vale, ma lascia solo un dado), si allineano gli intrusi e si spostano con una mossa sola, poi si risolve da soli uno schema intero da 4 mosse. L'aiuto dà prima i gruppi, poi una mossa per volta, da qualunque posizione. Alla fine apre l'Enneade di oggi. Il metodo vale sempre: la soluzione è fatta di tre righe o tre colonne complete, e quasi ogni schema ha un solo modo di dividere i dadi in gruppi.
- **Regole dei passi** (`TL`): un titolo e **una frase sola**, su una riga anche a 360 px. Una cosa nuova per volta. Niente passi di solo testo: ogni passo è una mossa. Con `cont` i dadi che cadono sono già quelli del passo dopo, quindi la griglia non si azzera.
- **Guida:** i dadi inutili si velano, un contorno segna dove arriva il dado (`tgLight`, `tgNeed`). La mano parte **dal dado che serve** (`tgUse`): subito se il gesto è nuovo, dopo qualche secondo se è già noto (`h`).
- **Errore:** nessun suono e nessuna scossa. La griglia resta com'era, i dadi giusti fanno un battito, poi torna la mano. Nei passi da trovare da soli l'aiuto arriva dopo sei secondi (`tgHelp`).
- **Mossa giusta:** la scheda chiama la combinazione per nome, sotto la griglia compare il conto con i dadi, poi si va avanti da soli. Un tocco anticipa.
- I dadi che non servono restano **velati per tutto il passo**, anche mentre si tocca (`.tgdim`): prima il velo spariva a ogni tocco e dava fastidio.
- Nelle lezioni **il laboratorio non si riordina** (mano, luce e mossa indicano un posto preciso); nella partita guidata sì, e il consiglio si aggiorna.
- **Salvataggio a metà mossa** (`S.mv`): la mossa si salva appena fatta; se si esce durante l'animazione, alla ripresa il turno si chiude da lì. Con `BUSY` nessun altro salvataggio.
- **Super attiva:** la Cronaca dice cosa fa, in una frase sola con il verbo in grassetto (`SUPC`, testi di Gioele): "**Scambia** un dado con l'avversario", "**Ruota** i colori dei dadi", "**Rilancia** una fila o colonna". I nomi restano Scambio, Tinta e Mescola; regolamento, lezioni e consigli usano gli stessi verbi. Pulsante spento del laboratorio: toccandolo un avviso dice perché.
- **Parole:** "tris primario / secondario / cromatico", "dado energia" (mai "dado di vetro": lo sono anche grigio e oro), "combinazione" anche in Enneade.
- **Avvisi contro il Re:** niente balloon sulla griglia. `toastQ` e `chBadge` passano dalla Cronaca (`cronNote`, `#crn`): la frase sale e si mette a fuoco, resta 2 s, esce verso l'alto. Frasi corte. In Versus e fuori partita resta il balloon.
- **Testi grigi** (`--mute`) nel tema chiaro: contrasto almeno 4,5.
- **Festa di fine partita** (`celebrate`): lastra di vetro, protagonisti i tre dadi della combinazione che ha chiuso la partita (`lastTake`, dal registro) e il punteggio che sale; la loro luce si diffonde nel vetro. Niente icona di coppa, maiuscoletto, pillole o bagliori. Primo tocco = stato finale, secondo = chiude; da sola dopo circa 4 s. Chi perde: nessuna festa, due note morbide.
- **Riepilogo** (`#end`): punteggi; coppe **una volta sola** con la barra dal dado della lega attuale a quello della prossima (`renderRewards`, `rewGo`); durata e turni in una riga; consiglio senza riquadro. Coppe perse in colore testo, mai rosse.
- **Super del Re** (`cpuSuper`): lente e in tre tempi, cosa sceglie, cosa succede, risultato fermo (circa 5 s). Nello Scambio i due dadi si incrociano davvero (`swapFly`). Finché agisce la Cronaca dice "Re usa …" (`CSUP`); poi "Inserito X e ottenuto Y", con "Re" davanti se l'ha usata il Re (mai la parola "Scambio" nel risultato).
- **Niente zoom del browser** in tutto il gioco (`viewport`, `touch-action`, `zoomed()`): su iPhone un doppio tocco ingrandiva la pagina, il layout si rimpiccioliva e non si tornava più indietro.
- **Ferma il Re** (`th`): i dadi del Re stanno accanto al titolo (`.tgre`) e la minaccia usa davvero uno di loro. L'aiuto accende il suo dado e la fila che gli serve, non la mossa del giocatore.
- Frecce ‹ › per ripassare o saltare; "Salta" al primo avvio, "Esci" da Impara. Alla fine nessuna finestra: saluta la scheda.
- La scheda (`#tgl`) sta al posto dei punteggi, la barra (`#tgf`) al posto della telecronaca: griglia e laboratorio stanno dove stanno in partita e non si spostano mai (`tgMeasure`). Testi della partita guidata più lunghi degli altri vanno aggiunti a `IMS`.
- **Impaginazione della scheda:** margine 12, raggio 24, pulsanti raggio 12 (concentrici). Titolo 20/24, testo 14/20. Niente puntini come separatori.

**Altro**
- **Profilo:** si può cambiare il nome.
- **Consigli di fine partita:** un doppio tocco mette il like, e i consigli con il like escono circa il doppio delle volte.

## Stile dell'interfaccia

- Stile vetro in stile iOS per box e griglia, con punti luce sui bordi. Niente ombre tranne sui dadi.
- Sullo sfondo, bagliori di colore discreti che fluttuano.
- Quando si attiva una Super, lo sfondo prende il colore del dado.
- Testi informativi in una pillola di vetro su una riga, che entra dal basso ed esce verso l'alto.
- Tutti i box rispettano la stessa larghezza massima.
- Le etichette non cliccabili hanno un fondo tenue; il fondo pieno è solo per i controlli.
- Le transizioni tra le schermate sono curate: i colori se ne vanno e poi ritornano.
- Responsive: lo sfondo è più ampio dello schermo. Il layout si centra e, sugli schermi alti, allarga un poco gli spazi tra i blocchi. I margini laterali sono proporzionati alla larghezza.
- Tema chiaro e scuro.

## Come è fatto il codice (punti utili)

**Stato della partita**
- `S` è la partita in corso: `grid` di 9 celle, `lab[0/1]`, `pts`, `cur`, `sup`, `diff`, `noD`, `tgt`.
- `MODE` vale `'cpu'`, `'two'` o `'chal'` (Enneade). `DIFF` vale `'easy'` (Zen), `'normal'` (Classica) o `'hard'` (Strategica).
- Colori dei dadi: `R`, `Y`, `B` (primari), `O`, `G`, `V` (secondari), `K` (grigio), `D` (oro).

**Regole e turni**
- `DRULE`: traguardo, grigio e oro per difficoltà. `mtMax()`: tempo per mossa.
- `combo()` e `trisOk()`: validità delle combinazioni. `hasU(s,p)`: il giocatore ha almeno un secondario sbloccato.
- `finishTurn()`: chiusura del turno e avviso sul secondario mancante.
- Super: `collect` mette in `S.sq` quelle guadagnate; `finishTurn` chiama `supNext`, che fa partire `supStart` (persona, stato `S.sup`) o `cpuSuper` (Re, scelta in `supPick`); `supEnd` richiude il turno. `oPickGo`: Mescola e Tinta (`S.oPick.k`). `tintGroup`: la macchia. `doSwap`: Scambio. `S.sup` si salva: chi esce a metà la ritrova.

**Layout e home**
- `centerGame()` calcola tutto il layout della partita: dimensione dei dadi, margini `PG` e `PGV`, spazi `G`, altezza della scheda delle lezioni `TUTC` (da `tgMeasure`). Il risultato si salva in localStorage con la chiave `nonet.layout6`.
- `NH.ids`, `nhFill`, `nhMode`: carosello della home. `KM`: collegamenti di ogni modalità ai suoi pulsanti. `MINTRO`: introduzioni alle modalità.

**Lezioni e testi**
- `TL`: tutte le lezioni, un passo per riga (griglia, mossa, testi, spiegazione). I dadi nei testi si scrivono `R6`, i colori `R`. `tgPhase`: a che gesto si è. `tgHint`: dove punta la mano. `tgCard`/`tgShow`/`tgSync`/`tgWin`: la scheda.
- `LES()`: siamo in una lezione o nella partita guidata (niente avvisi, tempo, salvataggi, statistiche). `imPlan`: mossa suggerita. `tgSure`: punti certi di una mossa.
- `TIPC`: elenco dei consigli. `endTip`/`tpick`: scelta del consiglio di fine partita.
- Il regolamento è nell'HTML dentro `#rules`; le regole dell'Enneade sono in `#dyrov`.

**Musica** (`MTH`, generata): `home`, `game` (Classica, Strategica, Versus, lezioni), `chal` (riserva di Enneade). **Zen** ed **Enneade** usano i brani scelti da Gioele (`TRK`), in `audio/zen-0…7.mp3` e `audio/enneade-0…7.mp3`: otto parti tagliate senza ricomprimere, unite da `zenPlay`/`zenStart` con una dissolvenza tra fine e inizio. Senza rete parte quella generata (`MTH.zen`, `MTH.chal`). `musGame()` sceglie la musica della partita.

**Icone:** una libreria sola, `#ico` in cima alla pagina, richiamata con `PH('nome')` (o `<use href="#i-nome">`). Stesso scopo = stesso nome, mai un secondo disegno. Due famiglie:
- **disegnate per Nonet**, tela 24: cpu (dado da due con due piedini per angolo, al posto della corona dal 26/12/2026), fulmine, coppa, leghe, enneade, lezioni, stella, fiamma, scudo, dado, le Super (rilancia, scambio, goccia) e fondi. Le forme non si toccano (Gioele, 26/12/2026);
- **generiche** (navigazione, opzioni, audio, libro…): Phosphor Icons, piene per gli oggetti e "bold" per i segni, con un contorno di 7/256 che le arrotonda come le nostre; l'ingranaggio è di Ionicons. Entrambi i set sono MIT. Gli SF Symbols di Apple non si possono usare in un gioco web.
- **Peso ottico:** nelle tessere il simbolo sta in un riquadro del 60% e il suo `viewBox` (`P2VB`, `.kmode`, `#nhRank`) lo ritaglia in modo che tutti pesino uguale a occhio. Un simbolo nuovo va misurato con la stessa regola, senza toccarne la forma.
- **Storico partite:** la tessera ha il simbolo della modalità (CPU o Versus), verde se vinta e rossa se persa. Contiene le partite contro la CPU e quelle online (`addHistNet`, `mode:'net'`, una sola volta per partita, con il nome dell'altro giocatore). Il Versus sullo stesso telefono non si registra e le vecchie voci non si mostrano.
- Il colore viene dal testo (`currentColor`); il CSS non mette mai `stroke` sulle icone.

**Pannelli: mai due sovrapposti** (Gioele, 26/12/2026). Ci pensa `openOv` (`ovOne`): aprirne uno nasconde quello che c'era e, chiudendolo (`ovShut`: freccia, ✕, tocco fuori, Annulla), si torna lì. Vale anche per le domande (`ask`). Le pagine intere non contano.

**Gesto indietro:** su pagine e pannelli si trascina verso destra e la schermata segue il dito (modulo "gesto indietro" vicino a `NH`). Mai sulla griglia di gioco né sul carosello della home.

**Barlume:** una sola sfumatura a campana, `--bell` (con `--c` colore e `--k` forza), per home, gioco, pagine, luce vagante e festeggiamenti. Niente aloni aggiunti sopra.

**Nome:** finché è "Giocatore" e non è mai stato salvato (`nonet.named`), in home c'è una matita accanto al nome che apre il cambio.

**Pausa:** un pannello solo con tre gruppi: da consultare (Combinazioni, Mosse, Regolamento), audio e vibrazione, azioni (Home, Nuova partita, Riprendi). I comandi audio (`#audR`) esistono una volta sola e passano da Pausa a Opzioni, che si apre dal Profilo e da Enneade. Lezioni e consigli stanno in Lezioni e Regolamento, dalla Home.

**Esperti** in `.claude/agents/`: `tipografo` (testi e impaginazione), `ux` (percorsi e gesti), `gamedesign` (regole, ritmo, tutorial). Da consultare prima di chiudere una schermata o un percorso nuovo.

**Salvataggi in localStorage**
- Prefissi `complementary.*` e `nonet.*`.
- Partite: `complementary.save.cpu` e `complementary.save.two`. Tempo della mossa: `nonet.mt`.
- Lezioni viste: `complementary.tutdone`, `complementary.tut.c`, `complementary.tut.d` (`TKS`). Tappe di Impara completate: `nonet.impara`. Like ai consigli: `nonet.tiplike`. Prima apertura delle regole dell'Enneade: `nonet.dyrules1`.
- Contro il Re c'è una partita salvata **per ogni ritmo** (`complementary.save.cpu.easy/normal/hard`), e lo stesso per Versus (`complementary.save.two.*`; la vecchia partita unica passa a Strategica con i suoi 200 punti). In home il pulsante dice sempre quale partita apre ("Riprendi Strategica", "Gioca Zen"), la scheda mostra il punteggio in corso e un puntino segna i ritmi con una partita a metà.
- **Testata della partita** (`#sbx`, `hudFit`): una barra gemella della Cronaca (`#hb`: modalità, tempo di chi aspetta `#hbC`, un solo menu `#bMenu2` che apre `#menu`) e due riquadri `.tsc.me`/`.tsc.op` con le stesse linee: a sinistra nome sopra e coppe/secondari sotto, a destra il punteggio centrato su tutte e due le righe (colonna fissa di tre cifre), poi la fascia bassa. I due punteggi hanno la stessa misura. Se un nome non ci sta (`nameFit`): prima si rimpicciolisce, poi il mio diventa "Tu", "Giocatore 1" diventa G1, quello dell'altra persona finisce con i puntini. Toccando un riquadro con le coppe la Cronaca dice nome, lega e coppe per 2,2 s (`hudTip`). Il riquadro largo contiene i dadi dell'avversario (`#lab1` sale nella fascia con un margine negativo); quello stretto i miei secondari, "su 300" e la barra verso il traguardo. In Versus sullo stesso telefono i ruoli si scambiano con `pv1`.
- La lega è solo un dadino accanto al nome, mai il colore del nome. CPU e Versus sullo stesso telefono: niente lega né coppe per chi non ha un profilo. Il mio nome nella testata viene dal profilo (`hudName`), ma `NAME(0)` resta "Tu" perché regge i verbi.
- Sotto i 290 px di griglia la testata è compatta (`.hudc`), sotto i 240 ancora di più (`.hudx`). In Enneade, nelle lezioni e in Home non c'è.
- Non rompere mai i salvataggi esistenti: se cambia una regola, converti i dati vecchi al caricamento.

## Come verificare prima di consegnare

- Prova con Playwright (Chromium) simulando un telefono:
  - 393×852 con l'app installata, cioè `navigator.standalone=true` e `--sat:59px; --sab:34px`;
  - e anche nel browser: 375×667 (iPhone SE), 360×800 e 412×915 (Android).
- Controlla che non ci siano errori JavaScript. L'unico errore in console accettabile è il caricamento dei font da Google bloccato dalla rete.
- Fai giocare da capo a fondo **tutte le lezioni** seguendo `tgHint` (anche con mosse sbagliate) e almeno una **partita guidata**: scheda e griglia non devono spostarsi e nessun testo deve uscire.
- Gioca almeno una partita CPU contro CPU in Zen, una in Classica e una in Strategica fino alla fine.
- Controlla la navigazione tra home, partita e pannelli, i salvataggi e la ripresa delle partite, e che non ci sia scorrimento orizzontale.
- Per localStorage tra un ricaricamento e l'altro usa un server locale (`python3 -m http.server`), non `file://`.

## Decisioni aperte

- **Versione per amici e parenti (22/12/2026):** questa. Tolti The Time, Sensei, monete, codice giocatore, classifiche online ed esportazione dei dati. I dati vecchi salvati sul telefono non vengono cancellati.
- **Rimandati:** gioco online, modalità per daltonici (va provata con una persona daltonica), dadi Bomba ed Elettrico, Versus su due telefoni vicini (Wi-Fi con codice QR).

## Testi: parole e impaginazione
- **Parole fisse:** fila = una riga o una colonna; numero (mai "cifra"); combinazione (mai "combo" o "composto" nelle frasi); numeri consecutivi (mai "in fila"); dadi identici; macchia; dado energia; Cronaca e registro delle mosse (mai "telecronaca"); "le coppe restano tue, il moltiplicatore torna a ×1". Testi neutri, senza genere.
- **Regole da non dimenticare nei testi:** in griglia la scala vuole i numeri in ordine, nel laboratorio no; di due combinazioni con un dado in comune vale solo quella con più punti; la partita finisce appena qualcuno arriva al traguardo.
- **Niente parole sole a capo:** `noSola` (chiamata da `openOv`) lega le ultime due parole con uno spazio indivisibile; in CSS `text-wrap:pretty`.
- I like ai consigli si riconoscono dai primi 18 caratteri (`tkey`): se si ritocca un consiglio, lasciare uguale l'inizio.
- Musica: in partita e nelle lezioni suona sempre il brano di Zen (`musGame`), in Enneade il suo, la musica ritmata solo in home. Un tocco su un dado energia in griglia dice nella Cronaca, per due secondi, quale Super dà (`supTip`), senza sceglierlo.
- Messaggio di sfida (`netH`): "Gioca a Nonet! / *Sfida Versus* - Modalità X. / Codice d'accesso: *CODICE*", con gli asterischi del grassetto di WhatsApp e senza link.
