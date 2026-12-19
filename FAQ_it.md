🇺🇸 [English](FAQ.md) | 🇩🇪 [Deutsch](FAQ_de.md) | 🇪🇸 [Español](FAQ_es.md) | 🇫🇷 [Français](FAQ_fr.md) | 🇮🇹 **Italiano** | 🇯🇵 [日本語](FAQ_ja.md) | 🇰🇷 [한국어](FAQ_ko.md) | 🇨🇳 [简体中文](FAQ_zh-Hans.md) | 🇹🇼 [繁體中文](FAQ_zh-Hant.md)

# FAQ di Trackless Links

**Domande frequenti e guida utente**

Benvenuto! Questa guida ti aiuterà a ottenere il massimo da Trackless Links e a trovare risposta alle domande più comuni.

---

## Contesto: perché gli URL puliti sono importanti

Quando Tim Berners-Lee inventò il World Wide Web nel 1989, gli URL furono progettati come semplici indirizzi: un modo per trovare un documento su un server. Un URL come `shop.com/shoes` ti diceva esattamente dove stavi andando.

Oggi gli URL sono diventati strumenti di sorveglianza.

### L'economia nascosta dei tuoi clic

Ogni volta che fai clic su un link in un'email, tocchi un post sui social media o segui un risultato di ricerca, all'URL viene aggiunto codice extra. Questi parametri di tracciamento trasformano un semplice indirizzo in un resoconto dettagliato su di te:

```
shop.com/shoes?utm_source=newsletter&utm_campaign=spring_sale&utm_medium=email&fbclid=IwAR3x...&mc_eid=abc123
```

Questo singolo URL comunica a più aziende:
- Che arrivi da una newsletter via email (e non direttamente dal sito)
- Che hai risposto alla campagna "spring sale"
- Che Facebook sa che hai fatto clic su questo link specifico
- Che la piattaforma di email marketing ha registrato il tuo ID iscritto univoco

Nulla di tutto ciò cambia la pagina che vedi. Cambia solo ciò che le aziende scoprono su di te.

### Come funzionano i parametri di tracciamento

Il punto interrogativo (?) in un URL separa l'indirizzo della pagina dai suoi parametri. Tutto ciò che segue il punto interrogativo è composto da metadati, e le aziende hanno standardizzato tutto questo in un vero sistema di sorveglianza:

| Parametro | Chi lo usa | Cosa rivela |
|-----------|------------|-------------|
| `utm_source` | Operatori di marketing ovunque | Quale sito o piattaforma ti ha indirizzato lì |
| `utm_campaign` | Operatori di marketing ovunque | Quale annuncio o email specifica hai cliccato |
| `fbclid` | Facebook/Meta | Il tuo ID utente Facebook e il tuo comportamento di clic |
| `gclid` | Google | Il tuo profilo pubblicitario Google |
| `mc_eid` | Mailchimp | La tua identità di iscritto via email |
| `ttclid` | TikTok | Il tuo profilo pubblicitario TikTok |
| `msclkid` | Microsoft/Bing | Il tuo profilo pubblicitario Microsoft |

Quando condividi un link con gli amici, spesso condividi anche questi parametri, permettendo alle aziende di tracciare non solo te, ma anche chiunque faccia clic sul link che hai inoltrato.

### Il costo per la privacy

Questo tracciamento avviene in modo invisibile, ma le conseguenze sono concrete:

**Profilazione tra siti**: aziende come Facebook e Google osservano la tua attività su milioni di siti web, costruendo profili dettagliati dei tuoi interessi, acquisti e abitudini.

**Discriminazione di prezzo**: alcuni rivenditori usano i dati di tracciamento per mostrare prezzi diversi a utenti diversi in base alla disponibilità a pagare percepita.

**Bolle di filtro**: le piattaforme pubblicitarie usano la tua cronologia dei clic per decidere quali contenuti mostrarti, limitando potenzialmente la tua esposizione a punti di vista diversi.

**Violazioni di dati**: ogni azienda che conserva i tuoi dati di tracciamento è un potenziale bersaglio di violazioni. Meno dati vengono raccolti, meno possono essere rubati.

### Cosa fa Trackless Links

Trackless Links intercetta gli URL prima che vengano caricati e rimuove i parametri di tracciamento. L'URL pulito ti porta comunque alla stessa pagina, ma senza diffondere la tua impronta digitale.

Prima: `amazon.com/dp/1119737281?tag=influencer-20&ref=pd_sl_abc&utm_source=instagram`

Dopo: `amazon.com/dp/1119737281`

Tutto questo avviene automaticamente per ogni link in Safari, riportando gli URL a ciò che dovevano essere: semplici indirizzi, niente di più.

---

## Per iniziare

### Quale versione mi serve?

**Trackless Links Pro** funziona su iPhone, iPad e Mac. Un solo acquisto copre tutti e tre.

**Trackless Links** funziona solo su iPhone e iPad. Per l’uso quotidiano basta una delle due app.

Se hai già acquistato Trackless Links e vuoi passare a Pro per usare l’app anche sul Mac, apri il [bundle di aggiornamento](https://apps.apple.com/app-bundle/id1850924833) sull’App Store. Apple calcola il prezzo per te in base agli acquisti precedenti che soddisfano i requisiti. Controlla l’importo indicato prima di confermare l’acquisto.

Prima di eliminare Trackless Links dall’iPhone o dall’iPad, apri Pro sullo stesso dispositivo e controlla le impostazioni, compresi i servizi di archivio selezionati.

Se sono installate entrambe, **Apri app** nell'estensione Safari di ciascuna app apre quell'app.

### Come abilito l'estensione Safari?

Apri una volta l’app che hai installato. Ogni app ha la propria estensione per Safari. Se hai installato entrambe le app, attiva solo l’estensione di quella che vuoi usare.

- **iPhone o iPad:** Vai in **Impostazioni → App → Safari → Estensioni** e attiva **Trackless Links** o **Trackless Links Pro** in base all’app che usi. Su iOS o iPadOS 17 e versioni precedenti, vai in **Impostazioni → Safari → Estensioni**.
- **Mac:** In Safari, scegli **Safari → Impostazioni → Estensioni** e seleziona la casella accanto a **Trackless Links Pro**.

Consenti all’estensione di accedere al contenuto delle pagine sui siti in cui vuoi che pulisca i link.

### Perché l'estensione non funziona?

Verifica che l’estensione della tua app sia attiva e abbia il permesso di accedere a questo sito. Se hai appena modificato una di queste impostazioni, ricarica la pagina in Safari.

### Devo configurare qualcosa per iniziare a usarla?

No. Trackless Links funziona subito con impostazioni predefinite sensate:
- I parametri di tracciamento vengono rimossi automaticamente
- Oltre 20 redirect predefiniti sono pronti all'uso (puoi attivare quelli che desideri)
- Tutti i miglioramenti sono opzionali, così attivi solo ciò che ti serve

---

## Privacy e filtri di tracciamento

### Quali parametri di tracciamento rimuove?

Trackless Links rimuove i codici di tracciamento più comuni come:
- `utm_source`, `utm_medium`, `utm_campaign` (attribuzione marketing)
- `fbclid` (identificatore clic di Facebook)
- `gclid` (identificatore clic di Google)
- `msclkid` (identificatore clic di Microsoft/Bing)
- E decine di altri

Puoi consultare l'elenco completo nella scheda **Filtri** e aggiungere i tuoi parametri personalizzati.

### Come aggiungo un parametro di tracciamento personalizzato?

1. Apri l'app Trackless Links
2. Vai alla scheda **Filtri**
3. Tocca il pulsante **+**
4. Inserisci il nome del parametro (ad es. `my_tracker`)
5. Tocca **Salva**

La volta successiva in cui visiterai un URL con quel parametro, verrà rimosso automaticamente.

### Posso disattivare temporaneamente la rimozione dei tracker?

Sì. Nella scheda **Filtri** puoi attivare o disattivare i singoli filtri. Puoi anche disattivare tutta la rimozione del tracciamento spegnendo tutti i filtri.

Il modo più rapido per disattivare Trackless Links su un singolo sito è **Metti in pausa su questo sito** nel menu di Trackless Links in Safari. Vedi **Un sito web non funziona correttamente con Trackless Links**.

### Perché `si=` rimane nei link di YouTube?

Parametri come `si` (YouTube, Spotify), `igsh` (Instagram) oppure `s`, `t` e `a` (X) sono ID di condivisione: la piattaforma li aggiunge quando qualcuno condivide un link per capire da quale condivisione arriva un clic. Altri siti web usano gli stessi nomi brevi per scopi del tutto diversi, quindi Trackless Links non li rimuove ovunque. Nell'app, attiva **Miglioramenti** → **Privacy e pulizia** → **Rimuovi ID di condivisione** per rimuoverli su YouTube, Spotify, Instagram, TikTok e X.

---

## Redirect

### Cosa sono i redirect e perché dovrei usarli?

Molti siti popolari raccolgono enormi quantità di dati sui propri utenti. I redirect ti permettono di reindirizzarti automaticamente verso alternative rispettose della privacy che offrono gli stessi contenuti senza la sorveglianza.

**Frontend orientati alla privacy**: progetti come Nitter (per Twitter/X), Invidious (per YouTube) e Libreddit (per Reddit) mostrano contenuti delle principali piattaforme senza farti accedere né tracciare il tuo comportamento. Tu ottieni i contenuti, loro non ottengono i tuoi dati.

**Preferenze di interfaccia**: `old.reddit.com` offre l'interfaccia classica che molti utenti preferiscono. Alcuni siti di notizie hanno versioni mobile più pulite. I redirect ti fanno arrivare sempre sulla tua versione preferita.

**Instradamento regionale**: reindirizza automaticamente i domini internazionali alla tua versione locale, o viceversa.

### Come abilito un redirect predefinito?

1. Apri l'app e vai su **Redirect**
2. Sfoglia l'elenco delle regole predefinite
3. Attiva l'interruttore accanto a qualsiasi regola per abilitarla
4. Il redirect è attivo immediatamente, senza riavvio

### Come creo un redirect personalizzato?

1. Vai alla scheda **Redirect**
2. Tocca il pulsante **+**
3. Inserisci:
   - **Pattern**: l'URL DA cui vuoi reindirizzare (ad es. `reddit.com`)
   - **Sostituzione**: dove vuoi reindirizzare (ad es. `old.reddit.com`)
   - **Titolo** (facoltativo): un nome chiaro per questa regola
4. Tocca **Salva**

Puoi usare corrispondenze esatte o espressioni regolari (regex) per pattern avanzati.

### Posso usare gruppi di cattura regex e variabili?

Sì. Racchiudi tra parentesi `()` qualsiasi parte del pattern che vuoi conservare e richiamala nella sostituzione con `$1`, `$2`, ecc.

**Esempio: aprire i link di lavoro in Microsoft Edge**

- Pattern: `(https?://.*myworkdomain.*)`
- Sostituzione: `microsoft-edge:$1`

Questo cattura l'intero URL corrispondente nel gruppo 1 e lo incolla dopo `microsoft-edge:`, così il link si apre in Edge anziché in Safari.

**Esempio: forzare il dominio Amazon tedesco**

- Pattern: `https://www\.amazon\.com/(.*)`
- Sostituzione: `https://www.amazon.de/$1`

Puoi usare più gruppi di cattura nella stessa regola (`$1`, `$2`, ...). Questo permette a Trackless Links di funzionare come Velja per l'instradamento di browser e app per singolo dominio.

### Posso riordinare le mie regole di redirect?

Sì. L'ordine conta perché vince la prima regola corrispondente. Per riordinare:

1. Vai su **Redirect**
2. Tieni premuto e trascina le regole per riorganizzarle
3. La priorità viene salvata automaticamente

### Il mio redirect non funziona. Cosa c'è che non va?

Controlla questi problemi comuni:

- La regola è **abilitata**? (l'interruttore è attivo)
- Il pattern è corretto? (prova prima con una semplice corrispondenza esatta)
- Un'altra regola corrisponde prima? (controlla l'ordine delle regole)
- Stai facendo il test in Safari? (l'estensione funziona solo in Safari, non in altri browser)

---

## Miglioramenti

### Cosa sono i miglioramenti?

I siti web moderni spesso limitano ciò che puoi fare nel tuo stesso browser. Disabilitano la selezione del testo per impedire la copia, riproducono automaticamente i video per aumentare le metriche di coinvolgimento e mostrano popup invadenti per impedirti di uscire.

I miglioramenti ti restituiscono il controllo. Trackless Links include oltre 20 modifiche avanzate del browser organizzate in sei categorie.

Tutti i miglioramenti sono opzionali, così scegli tu quali abilitare.

### Elenco completo dei miglioramenti

#### Lettura e interazione

| Miglioramento | Cosa fa |
|---------------|---------|
| **Disattiva le finestre "Sei sicuro di voler lasciare la pagina?"** | Impedisce i fastidiosi avvisi "Sei sicuro di voler lasciare la pagina?" quando cambi pagina o chiudi una scheda. |
| **Disattiva le nuove schede forzate (target=_blank)** | Impedisce ai siti di forzare l'apertura dei link in nuove schede (target="_blank"). I link si aprono nella stessa scheda per impostazione predefinita. |
| **Ignora i frammenti #:~:text** | Rimuove i frammenti #:~:text= in stile Chrome dagli URL così le pagine non scorrono automaticamente verso il testo evidenziato. |

#### Blocco dei banner cookie e consenso

Consulta la sezione dedicata [Blocco dei banner cookie e consenso](#blocco-dei-banner-cookie-e-consenso) più sotto per tutti i dettagli su modalità, funzionamento e risoluzione dei problemi.

| Miglioramento | Cosa fa |
|---------------|---------|
| **Blocca gli avvisi di browser e app** | Nasconde i banner "Scarica Chrome", "Passa a Edge" e "Apri nell'app", inclusi i pulsanti "Apri nell'app" su Reddit, YouTube, Instagram, LinkedIn e Google. |

#### Controlli multimediali

| Miglioramento | Cosa fa |
|---------------|---------|
| **Mostra sempre i controlli riproduzione/pausa** | Forza i controlli nativi del browser sui player audio e video, anche quando i siti li nascondono. |
| **Blocca l'autoplay** | Ferma video e audio che partono senza la tua interazione, inclusi i player avviati tramite script. I contenuti avviati da te si riproducono normalmente. |
| **Applica velocità predefinita** | Imposta tutti i contenuti multimediali alla tua velocità di riproduzione preferita (da 0.5x a 3.0x). |
| **Mantieni la velocità durante la sessione** | Se il sito o il player cambia la velocità, Trackless Links la riporta al tuo valore predefinito. |
| **Metti in pausa tutti i media al caricamento** | Mette in pausa ogni elemento audio e video al caricamento della pagina. |
| **Abilita Picture-in-Picture** | Ripristina il PiP sui siti che cercano di disabilitarlo. Aggiunge un pulsante PiP diretto con un tocco nel player di YouTube e un'azione universale **Picture in Picture** nel popover di Trackless in Safari su qualsiasi pagina con video. Su YouTube restano disponibili anche lo scorrimento verso Home, il blocco schermo e la pressione prolungata. |

#### Privacy e pulizia

| Miglioramento | Cosa fa |
|---------------|---------|
| **Pulisci gli URL che copi** | Rimuove i parametri di tracciamento dai link presenti nel testo che selezioni e copi su una pagina web. La voce **Copia link** del menu contestuale di Safari non è coperta; per quella usa **Pulisci e copia** nel menu di condivisione. |
| **Bypassa i redirector comuni** | Risolve i link che contengono la destinazione dentro l'URL (Facebook, Reddit, Google, Outlook Safe Links, tracciamento clic AWS inclusi `/L0/` e `/CL0/`) e va direttamente lì - in Safari, nel menu di condivisione e in Comandi Rapidi. I servizi di abbreviazione opachi come t.co o bit.ly non vengono risolti automaticamente, perché richiederebbero di contattare lo shortener prima di te; nel menu di condivisione puoi risolverli con **Risolvi**. |
| **Rimuovi ID di condivisione** | Rimuove gli ID di condivisione che YouTube, Spotify, Instagram, TikTok e X aggiungono ai link quando li condividi, come `si` o `igsh`. Si applica solo a quei siti, perché gli stessi nomi brevi altrove hanno altri significati. Disattivato per impostazione predefinita. Si applica a Safari, menu di condivisione e Comandi Rapidi. |
| **Mantieni i link in Safari** | Forza l'apertura dei link dei domini configurati dentro Safari invece di passare all'app installata. Include un elenco per dominio con Instagram, X (Twitter), YouTube, TikTok, Reddit, LinkedIn, Pinterest e Spotify. Tutte le voci sono disattivate per impostazione predefinita. Puoi aggiungere anche domini personalizzati. |

#### Miglioramenti extra

| Miglioramento | Cosa fa |
|---------------|---------|
| **Disattiva i limiti di zoom della pagina** | Rimuove le restrizioni sullo zoom avanti e indietro nei siti poco adatti ai dispositivi mobili. |
| **Forza modalità scura** | Applica un'inversione intelligente dei colori per creare un tema scuro su qualsiasi sito. Preserva immagini e video mentre trasforma testo e sfondi. |
| **Disattiva le animazioni** | Riduce o rimuove animazioni e transizioni CSS. Utile per accessibilità e concentrazione. |

#### Avanzate (potrebbe compromettere alcuni siti)

Nell'app questa sezione è compressa. Quando almeno uno dei suoi interruttori è attivo, mostra quanti lo sono.

| Miglioramento | Cosa fa |
|---------------|---------|
| **Consenti selezione e copia del testo (aggira i blocchi dei siti)** | Riattiva selezione, copia, incolla e menu contestuale sui siti che cercano di bloccarli. Se i menu di una web app si comportano male con questa opzione attiva, metti in pausa Trackless Links su quel sito. |
| **Consenti trascinamento / drag & drop del testo** | Ripristina il trascinamento del testo e il comportamento drag-and-drop predefinito sui siti che lo bloccano. |
| **Forza barre di scorrimento visibili** | Rende le barre di scorrimento sempre visibili invece di nasconderle automaticamente. Può andare in conflitto con alcuni layout. |
| **Blocca window.close()** | Impedisce ai siti web di chiudere la tua scheda o finestra tramite JavaScript. |

### Come abilito i miglioramenti?

1. Vai alla scheda **Miglioramenti**
2. Sfoglia le opzioni disponibili
3. Attiva o disattiva qualsiasi miglioramento
4. Le modifiche si applicano immediatamente

Gli interruttori che possono compromettere alcuni siti si trovano nella sezione **Avanzate (potrebbe compromettere alcuni siti)** vicino alla fine. È compressa; toccala per espanderla. **Ripristina predefiniti** in fondo azzera tutti i miglioramenti (vedi **Come ripristino tutti i miglioramenti?**).

### Come ripristino tutti i miglioramenti?

In fondo alla scheda **Miglioramenti**, tocca **Ripristina predefiniti** e conferma. Ogni miglioramento viene disattivato, inclusa la gestione dei banner cookie, e la velocità predefinita torna a 1.0×. Ricerca archivio viene riattivata. Filtri, redirect, servizi di archivio e domini di Apri in Safari non vengono modificati.

### Perché un miglioramento non funziona su un sito specifico?

Alcuni siti web contrastano attivamente le modifiche. Se un miglioramento non funziona:

- Il sito potrebbe usare tecniche anti-modifica aggressive
- Prova a disattivare altre estensioni per escludere conflitti
- Se Trackless Links compromette il sito, mettila in pausa lì (vedi **Un sito web non funziona correttamente con Trackless Links** in Risoluzione dei problemi)
- Segnala il problema su GitHub. Miglioriamo costantemente la compatibilità.

### Qual è la differenza tra "Mostra sempre i controlli riproduzione/pausa" e "Blocca l'autoplay"?

- **Mostra sempre i controlli riproduzione/pausa**: mostra i controlli standard per video e audio anche se il sito li nasconde
- **Blocca l'autoplay**: ferma video e audio che partono senza la tua interazione

Puoi usarli insieme per il massimo controllo.

### Come uso Picture-in-Picture su YouTube e in Safari?

Con **Miglioramenti** → **Controlli multimediali** → **Abilita Picture-in-Picture** attivo (facoltativo, disattivato per impostazione predefinita), Trackless Links avvia Picture-in-Picture con un tocco su YouTube e su qualsiasi pagina video in Safari:

- **Pulsante diretto nel player di YouTube**: tocca il nuovo pulsante PiP direttamente nei controlli del player di YouTube su iPhone, iPad o Mac.
- **Pulsante universale nel popover di Safari**: su qualsiasi pagina web con un video, apri il popover di Trackless Links in Safari e tocca **Picture in Picture** (o **Esci da Picture in Picture**).

Su YouTube puoi anche scorrere verso la schermata Home o bloccare il dispositivo per avviare Picture-in-Picture automaticamente, oppure tenere premuto sul video per circa mezzo secondo.

---

## Credibilità delle fonti

### Cos'è la Credibilità delle fonti?

Credibilità delle fonti è un sistema di avviso facoltativo che ti aiuta a riconoscere i siti noti per disinformazione, notizie false o teorie del complotto prima di dedicarvi tempo.

Trackless Links utilizza **[CRED-1](https://github.com/aloth/cred-1)**, un dataset di ricerca aperto di domini segnalati proveniente da ricerche accademiche sulla disinformazione ([articolo](https://doi.org/10.2139/ssrn.6448466)). Quando è attivo, Safari può mostrare un banner di avviso prima o mentre visiti questi siti.

### La Credibilità delle fonti è attiva per impostazione predefinita?

No. La Credibilità delle fonti è **disattivata per impostazione predefinita**.

Puoi attivarla nella scheda **Credibilità** quando preferisci. Anche la funzione facoltativa **aggiornamento automatico CRED-1** è disattivata per impostazione predefinita e va abilitata separatamente.

### Come funzionano gli aggiornamenti automatici CRED-1?

Se attivi gli aggiornamenti automatici CRED-1, Trackless Links controllerà periodicamente l'ultima versione pubblicata di CRED-1 e aggiornerà il dataset sul dispositivo.

Dettagli importanti:
- Gli aggiornamenti automatici sono **opzionali**
- L'app include comunque un dataset CRED-1 integrato, così Credibilità delle fonti funziona senza un download iniziale
- Controlli e ricerche restano **sul dispositivo** durante la normale navigazione; Trackless Links non invia mai la tua cronologia di navigazione da nessuna parte
- Puoi disattivare di nuovo gli aggiornamenti automatici in qualsiasi momento nella scheda **Credibilità**

## Ricerca negli archivi

### Cos'è la Ricerca negli archivi?

Il web non è permanente. Le pagine vengono eliminate, gli articoli modificati e interi siti spariscono. La Wayback Machine di Internet Archive e servizi simili conservano istantanee del web, creando un archivio storico di ciò che esisteva in un determinato momento.

Ricerca negli archivi ti dà accesso immediato a queste versioni conservate:

- Trova contenuti eliminati o scopri com'era una pagina prima di una modifica
- Accedi alle pagine quando un sito è temporaneamente irraggiungibile
- Ricerca come sono cambiati nel tempo i siti web e le loro affermazioni
- Verifica citazioni e dichiarazioni che potrebbero essere state alterate

### Come cerco in un archivio?

**Da Safari:**
1. Apri il menu della pagina nella barra degli indirizzi di Safari. Sul Mac, usa la barra degli strumenti di Safari.
2. Seleziona **Trackless Links** o **Trackless Links Pro**.
3. Tocca il servizio di archivio desiderato (ad es. Wayback Machine)
4. La pagina corrente verrà cercata in quell'archivio

**Da qualsiasi app (menu di condivisione):**
1. Condividi un link da qualsiasi app
2. Tocca **Trackless Links**
3. Tocca **Apri in Wayback Machine** o un altro servizio di archivio che hai attivato

### Posso aggiungere altri servizi di archivio?

Sì. Puoi aggiungere servizi di archivio personalizzati:

1. Vai su **Miglioramenti**, poi **Ricerca archivio**, quindi **Configura servizi**
2. Tocca **+** per aggiungere un servizio
3. Inserisci il pattern URL del servizio di archivio
4. Il servizio è ora disponibile nel popup

### Dovrei abilitare "Rimuovi parametri di query"?

Consigliato: sì. Questa opzione rimuove i codici di tracciamento e altri parametri prima di cercare negli archivi, il che spesso produce risultati migliori. Disattivala solo se devi cercare un URL mantenendo parametri specifici.

---

## Comandi Rapidi di Siri e Tasto Azione

### Quali Comandi Rapidi di Siri sono disponibili?

Trackless Links include cinque azioni pronte all'uso per Comandi Rapidi:

| Azione | Cosa fa |
|--------|---------|
| **Pulisci URL** | Rimuove i parametri di tracciamento da un URL |
| **Verifica credibilità** | Controlla un dominio nel dataset CRED-1 |
| **Pulisci e verifica** | Pulisce l'URL e verifica la credibilità in un solo passaggio |
| **Pulisci tutti i link** | Pulisce più URL contemporaneamente |
| **Apri nell'archivio** | Cerca la pagina corrente in un servizio di archivio web |

Per automatizzare la pulizia dei link di un messaggio in Comandi Rapidi, usa **Pulisci tutti i link nel testo**. L’azione restituisce il testo modificato.

### Come posso accedere più rapidamente alla verifica dei link o allo scanner QR?

Sui dispositivi compatibili con iOS o iPadOS 18 o versioni successive, aggiungi **Verifica link** o **Scanner QR sicuro** al Centro di Controllo o alla schermata di blocco, oppure assegna uno dei due controlli al tasto Azione.

### Come configuro il Tasto Azione?

Per eseguire un comando rapido su un iPhone con il tasto Azione:

1. Apri **Impostazioni → Tasto Azione**
2. Scorri fino a **Comando Rapido**
3. Seleziona qualsiasi azione di Trackless Links (ad es. "Pulisci URL")
4. Premi il Tasto Azione per eseguirla all'istante

### Posso creare flussi personalizzati con Comandi Rapidi?

Sì. Tutte e cinque le azioni sono disponibili nell'app Comandi Rapidi di Apple. Puoi combinarle con altre app per creare automazioni - ad esempio, pulire un URL e poi inviarlo via Messaggi, oppure pulire in blocco gli appunti ogni mattina.

### I Comandi Rapidi funzionano senza aprire l'app?

Un comando rapido può pulire un URL in background. I controlli **Verifica link** e **Scanner QR sicuro** aprono l’app per consentirti di esaminare il risultato.

---

## Blocco dei banner cookie e consenso

### Come funziona il blocco dei banner cookie?

Trackless Links usa un approccio a doppio livello:

1. **Blocco contenuti nativo** - Safari nasconde i banner al livello di rendering prima ancora che la pagina termini il caricamento. Nessun sovraccarico JavaScript.
2. **Fallback JavaScript** - Per i banner che sfuggono al blocco contenuti, uno script leggero li individua e li rimuove dopo il caricamento della pagina.

Questa combinazione copre centinaia di banner cookie e consenso in tutto il web.

### Quali sono le tre modalità?

| Modalità | Comportamento |
|----------|---------------|
| **Disattivato** | Nessuna interferenza con i banner cookie |
| **Solo nascondi** | Nasconde visivamente i banner cookie senza cliccare nulla |
| **Rifiuta automaticamente** | Fa clic automaticamente su "Rifiuta tutto" o "Solo essenziali", poi nasconde gli eventuali banner residui |

### Rallenta il caricamento delle pagine?

No. Il blocco contenuti nativo lavora al livello di rendering di Safari - è più veloce delle soluzioni basate su JavaScript perché i banner vengono nascosti prima di comparire. Non c'è alcun impatto sulle prestazioni.

### Un banner cookie non viene bloccato. Cosa posso fare?

Alcuni banner usano implementazioni insolite. Puoi:

- Verificare che Gestione banner cookie sia **abilitata** (controlla la scheda Miglioramenti)
- Provare a passare alla modalità **Rifiuta automaticamente** se stai usando "Solo nascondi"
- Segnalare il sito su GitHub - aggiorniamo regolarmente le regole di blocco

### È lo stesso blocco cookie "Sperimentale" delle versioni precedenti?

Questa funzione era etichettata "Sperimentale" nelle versioni precedenti. Da allora è stata notevolmente migliorata con un motore nativo di blocco contenuti ed è ora una funzione stabile e pienamente supportata.

---

## Sicurezza dei link e codici QR sicuri

### Come posso verificare un link senza aprirlo?

Su iPhone o iPad, vai in **Panoramica** → **Verifica link**. Copia un indirizzo web, un messaggio con link o un’immagine con un codice QR e tocca **Incolla e verifica**. Controlla l’indirizzo prima di decidere se aprirlo.

La pulizia dei link e la ricerca di indizi di phishing avvengono sul dispositivo. Su iPhone e iPad, **Verifica link** legge gli appunti solo quando scegli di incollare qualcosa.

### Come posso mantenere un parametro per un solo link?

Su iPhone e iPad, confronta il link originale con quello pulito. Apri **Dettagli del link** per vedere quali parametri sono stati rimossi e quali sono rimasti, come il punto di inizio di un video. Tocca **Mantieni una volta** accanto a un parametro rimosso per ripristinarlo solo per quel link senza modificare i filtri.

### Posso pulire più link senza riscrivere il messaggio?

Sì. Su iPhone o iPad, incolla l’intero messaggio in **Verifica link**. Controlla ogni link separatamente e tocca **Copia testo**. Il resto del testo e le interruzioni di riga rimangono invariati.

### Come funziona il controllo di sicurezza dei link sul dispositivo?

Ogni volta che ispezioni un link nel menu di condivisione, scansioni un codice QR o testi un URL dentro Trackless Links (su iPhone, iPad o Mac), l'app analizza automaticamente la destinazione direttamente sul tuo dispositivo per individuare segnali comuni di phishing:

- **Imitazione di marchi** su domini non correlati
- **Domini ingannevoli / Punycode** (`xn--...`), distinguendo con precisione gli indirizzi web internazionali legittimi
- **URL con indirizzo IP diretto** al posto di normali nomi di dominio
- **Trucchi con prefisso di accesso** (`https://trusted.com@evil.example`)
- **Domini di primo livello sospetti** spesso usati in campagne di phishing
- **Connessioni HTTP non crittografate**

Un avviso segnala indizi di phishing. L’assenza di avvisi non garantisce che un link sia sicuro. Il controllo avviene sul dispositivo. Per un singolo link breve, **Risolvi** interroga il servizio di abbreviazione senza cookie. Questa richiesta non viene effettuata per i link brevi all’interno di un messaggio.

### Come scansiono un codice QR o uno screenshot in modo sicuro?

Per prevenire il phishing via QR ("quishing"), Trackless Links ti permette di ispezionare qualsiasi codice QR prima che Safari lo apra:

1. **Fotocamera (iPhone e iPad):** apri **Panoramica** e tocca **Scanner QR sicuro** per scansionare direttamente un codice QR
2. **Foto o screenshot (iPhone e iPad):** tocca **Condividi** su qualsiasi foto o screenshot contenente un codice QR e scegli **Trackless Links**
3. **Mac (Trackless Links Pro):** trascina o apri uno screenshot con QR direttamente da **Panoramica**

Trackless Links decodifica il codice QR sul dispositivo, mostra la destinazione reale, esegue il controllo di sicurezza del link, ti consente di risolvere i link brevi con un tocco e rimuove i parametri di tracciamento prima che tu scelga **Pulisci e copia** o **Pulisci e apri in Safari**.

### Come condivido un link come codice QR pulito?

Quando condividi un link da qualsiasi app su iPhone, iPad o Mac (Trackless Links Pro), apri il menu di condivisione, scegli **Trackless Links** e seleziona **Condividi come QR pulito**. Su Mac puoi anche creare codici QR puliti direttamente da **Panoramica**. Trackless Links genera localmente sul dispositivo un codice QR statico privo di tracker che puoi mostrare o copiare come immagine con un solo tocco.

---

## Integrazione con il menu di condivisione

### Come uso il menu di condivisione per pulire i link?

Quando condividi link da altre app, i parametri di tracciamento vengono portati dietro. L'estensione del menu di condivisione ti permette di pulire i link prima di condividerli:

1. In qualsiasi app (Safari, Reddit, X, ecc.), tocca il pulsante **Condividi**
2. Tocca **Trackless Links** (o **Trackless Links Pro**) nella riga delle app. Se non compare, tocca **Altro** e attivala
3. Tocca **Pulisci e copia** per mettere il link pulito negli appunti, oppure **Pulisci e apri in Safari** per aprirlo senza tracker

Sopra i pulsanti, una riga ti informa su ciò che Trackless Links ha trovato: i tracker che rimuove, se il link è già pulito o se un link breve come t.co o bit.ly nasconde la propria destinazione. Se il link contiene solo un ID di condivisione e **Rimuovi ID di condivisione** è disattivato, la riga lo segnala. Per i link brevi, vedi **Trackless Links può mostrare dove porta un link breve?**

Se condividi un testo con più link, come un messaggio o una nota, tocca **Pulisci e copia testo**. Ogni link viene pulito, mentre il testo resta esattamente com'era.

Ora puoi condividere un link pulito che non rivela dove l'hai trovato e non traccia chi ci clicca. Se **Rimuovi ID di condivisione** è attivo, vengono rimossi anche ID come `si` o `igsh`.

L'estensione del menu di condivisione è disponibile su iPhone, iPad e Mac (con Trackless Links Pro, direttamente da Mail, Messaggi, Note e altre app per Mac). Su Mac, abilitala se necessario in **Impostazioni di Sistema → Elementi login ed estensioni → Condivisione**.

### Trackless Links può mostrare dove porta un link breve?

Sì, nel menu di condivisione su iPhone, iPad e Mac, e su richiesta nell'Ispettore link su Mac (Trackless Links Pro). Condividi un link breve di t.co, bit.ly, TikTok (vm.tiktok.com) o Reddit con Trackless Links e tocca **Risolvi**. Trackless Links chiede una sola volta allo shortener dove porta il link, senza cookie, e mostra la destinazione con i tracker già rimossi. Il sito di destinazione non viene contattato finché non lo apri. **Pulisci e copia** e **Pulisci e apri in Safari** useranno poi quella destinazione.

Se non c'è connessione, il link breve resta così com'è e puoi toccare **Riprova**.

Dopo la prima volta, Trackless Links chiede se risolvere automaticamente i link brevi. Puoi cambiare scelta in seguito in **Miglioramenti** → **Privacy e pulizia** → **Link brevi**. Vale solo per il menu di condivisione e Comandi Rapidi.

L'estensione Safari non risolve mai i link brevi. Risolvere in anticipo ogni link breve di una pagina segnalerebbe allo shortener anche i link che non apri mai.

### Posso condividere verso gli archivi da altre app?

Sì. Usa lo stesso menu di condivisione:

1. Tocca **Condividi** su qualsiasi link
2. Tocca **Trackless Links**
3. Sotto **Oppure apri in**, tocca **Apri in Wayback Machine** o un altro servizio di archivio abilitato
4. Safari apre i risultati dell'archivio per quel link

---

## Sincronizzazione iCloud

### Come funziona la sincronizzazione iCloud?

Le tue impostazioni di privacy viaggiano con te. Quando abiliti la sincronizzazione iCloud, la configurazione si sincronizza automaticamente tra iPhone, iPad e Mac tramite il tuo account iCloud personale:

- **Filtri** (parametri di tracciamento)
- **Redirect** (regole personalizzate e stato attivo/disattivo)
- **Miglioramenti** (tutte le impostazioni)
- **Servizi di archivio** (i servizi configurati)

Le statistiche sulla privacy (come il conteggio dei tracker bloccati) restano specifiche del dispositivo e non si sincronizzano. Anche i siti in pausa restano sul dispositivo su cui li hai messi in pausa.

### Devo abilitare la sincronizzazione iCloud?

È facoltativa. La sincronizzazione iCloud è disattivata per impostazione predefinita. Per abilitarla:

1. Vai su **Impostazioni** nell'app
2. Trova **Sincronizzazione iCloud**
3. Attivala (**on**)

Le tue impostazioni si sincronizzeranno su tutti i dispositivi connessi allo stesso account iCloud.

### Le mie modifiche non si sincronizzano tra i dispositivi. Cosa c'è che non va?

Verifica questi punti:

- La sincronizzazione iCloud è **abilitata** su entrambi i dispositivi?
- Entrambi i dispositivi usano lo **stesso account iCloud**?
- iCloud Drive è attivo in **Impostazioni di Sistema** (Mac) o **Impostazioni** (iOS)?
- Entrambi i dispositivi sono connessi a Internet?
- Prova a forzare la chiusura e riaprire l'app

Se la sincronizzazione continua a non funzionare, prova a disattivare e riattivare la sincronizzazione iCloud.

### Posso usare Trackless Links senza iCloud?

Sì. La sincronizzazione iCloud è completamente facoltativa. L'app funziona perfettamente salvando tutte le impostazioni in locale su ciascun dispositivo.

---

## Consigli e trucchi

### Come posso vedere quali parametri di tracciamento sono stati rimossi?

Controlla le **Statistiche** nella schermata principale. Mostrano:
- Totale URL puliti
- Redirect applicati

Quando condividi un link con Trackless Links, la riga sopra i pulsanti elenca i tracker che vengono rimossi.

In Safari su iPhone o iPad, apri il menu di Trackless Links per vedere quanti parametri corrispondono ai filtri. Se il link è cambiato, tocca **Copia link pulito** per copiare il risultato.

### Posso esportare le mie impostazioni?

Le impostazioni rimangono sul dispositivo a meno che tu non attivi la sincronizzazione tramite il tuo account iCloud personale.

### Trackless Links rallenta la navigazione?

No. L'estensione è estremamente leggera ed elabora gli URL in millisecondi prima che le pagine completino il caricamento. Non noterai alcun calo di prestazioni.

### Posso usare Trackless Links con altre estensioni Safari?

Sì. Trackless Links è progettata per funzionare insieme ad altre estensioni. In caso di conflitti, prova a regolare l'ordine di esecuzione nelle impostazioni delle estensioni di Safari.

### Qual è la differenza tra Trackless Links e Trackless Links Pro?

| Funzionalità | Trackless Links | Trackless Links Pro |
|--------------|----------------|---------------------|
| iPhone e iPad | Sì | Sì |
| App Mac | No | Sì |
| Sincronizzazione iCloud | Sì | Sì |
| Prezzo | Acquisto una tantum (solo iOS) | Acquisto universale (tutte le piattaforme) |

Trackless Links Pro è un acquisto universale. Acquista una volta e usala su iPhone, iPad e Mac.

---

## Risoluzione dei problemi

### Non riesco a trovare l'estensione in Safari

Assicurati di aver:
- Installato l'app dall'App Store
- Aperto l'app almeno una volta
- Cercato l’estensione con il nome dell’app che hai installato: **Trackless Links** o **Trackless Links Pro**

### I link non vengono puliti

Controlla:
- L'estensione è **abilitata** in Safari?
- Hai concesso i permessi necessari?
- Ci sono filtri **abilitati** nella scheda Filtri?
- Trackless Links è in pausa su questo sito? In Safari apri Trackless Links e tocca **Riprendi su questo sito**, oppure nell'app vai su **Impostazioni** → **Siti in pausa** e tocca **Riprendi**

### Il mio redirect personalizzato non funziona

- Ricontrolla la sintassi del pattern (prova prima con una corrispondenza esatta)
- Assicurati che la regola sia **abilitata**
- Verifica che nessun'altra regola corrisponda prima (l'ordine delle regole conta)

### Un sito web non funziona correttamente con Trackless Links

Metti in pausa Trackless Links su quel sito:

1. Apri il sito in Safari
2. Apri il menu della pagina nella barra degli indirizzi di Safari. Sul Mac, usa la barra degli strumenti di Safari. Seleziona **Trackless Links** o **Trackless Links Pro**.
3. Tocca **Metti in pausa su questo sito**. La pagina si ricarica

Su un sito in pausa, Trackless Links non pulisce i link, non applica miglioramenti e non nasconde banner. La pausa copre anche i sottodomini del sito. Per annullarla, tocca **Riprendi su questo sito** nello stesso punto, oppure nell'app vai su **Impostazioni** → **Siti in pausa** e tocca **Riprendi**.

I siti in pausa vengono memorizzati sul singolo dispositivo e non si sincronizzano tramite iCloud. L'avviso di credibilità della fonte appare comunque sui siti in pausa, perché si limita ad avvisare e non modifica la pagina.

Se sai quale miglioramento causa il problema, puoi anche disattivare solo quel miglioramento nella scheda **Miglioramenti**.
