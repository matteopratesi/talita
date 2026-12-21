# Decisioni

Registro delle decisioni di progetto, dalla più vecchia alla più recente. Il lavoro da fare sta
su Jira (progetto TALITA); qui resta il perché delle scelte, versionato con il codice.

Le prime voci sono ereditate da Koinè, l'applicazione da cui Talità nasce: riportano la data e
l'origine (registro delle decisioni di Koinè, commit `23ea63d`). I rimandi «KOINE-N» sono ai
ticket di Koinè.

## 2026-10-19: design system (KOINE-11)

Origine: registro delle decisioni di Koinè, voce «design system (KOINE-11)». Guida completa in
`docs/design/README.md`, mockup di origine in `docs/design/KOINE-11/`.

- **Font Inter 4.1** (OFL 1.1), servito dall'app in due sottoinsiemi woff2 (latino circa 48 KB,
  latino esteso solo quando serve): aspetto da app, ottima leggibilità a schermo, cifre tabulari,
  copre i nomi stranieri. Variante `cv08` accesa per distinguere I da l. Scartati Atkinson
  Hyperlegible Next (aspetto istituzionale) e i font di sistema.
- **Icone Lucide** (ISC), SVG inline nei template: nessun file in più da scaricare.
- **Colori come token semantici** con la palette di Tailwind spenta: blu profondo per le azioni,
  neutri caldi, contrasti verificati (testo principale oltre AAA).
- **Due layout**: telefono con navigazione in basso, desktop da 1024 px con navigazione a sinistra.
  Testo base a 17 px, bottoni alti 48 px.
- **Navigazione**: in Koinè quattro voci approvate il 19/10/2026; in Talità le voci sono quelle di
  TALITA-2 (sopra).

## 2026-10-19: spike JTE (KOINE-11), si resta su JTE

Origine: registro delle decisioni di Koinè, voce «spike JTE (KOINE-11)». Esito con Spring Boot
4.1.1, Gradle 9.8.1, JDK 25 (toolchain) e Kotlin 2.3.21: **JTE 3.2.4 funziona, senza workaround**.
Thymeleaf non serve.

- **Versioni**: plugin `gg.jte.gradle` 3.2.4 e `gg.jte:jte-spring-boot-starter-4` 3.2.4 (stessa
  versione, richiesto da JTE). Lo starter è compilato contro Boot 4.0.2 ma gira su 4.1.1 senza
  toccare l'autoconfigurazione.
- **`generate()` al posto di `precompile()`**: il plugin scrive sorgenti Java in
  `build/generated-sources/jte` e li compila `compileJava` come tutto il resto, quindi le classi dei
  template finiscono nel `bootJar` (casid/jte#438 non si presenta). Lo verifica
  `scripts/smoke-test-jar.sh`: il jar avviato da una cartella fuori dal repo, senza profili,
  risponde 200 su `/` con la pagina del template. Lo stesso script gira in CI.
- **Template Java, modelli Kotlin**: i template sono `.jte` (non `.kte`, che fissa il compilatore
  Kotlin a 2.2.20) e leggono i modelli Kotlin dai getter (`page.getTitle()`). Una proprietà
  inesistente fa fallire `compileJava`.
- **Profili**: senza profili i template sono quelli precompilati; il profilo `dev`, impostato da
  `bootRun`, accende la modalità sviluppo e ricarica i `.jte` da `src/main/jte` a ogni richiesta.
  Le due modalità non convivono.
- **Pacchetto `ui`**: layout, navigazione, pagine di errore e supporto htmx. In Koinè era un modulo
  condiviso di Modulith; in Talità è un pacchetto (`talita.ui`) senza regole di confine.

## 2026-10-19: asset, e2e e guscio (KOINE-11)

Origine: registro delle decisioni di Koinè, voce «asset, e2e e guscio (KOINE-11)». Scelte fatte
sviluppando il guscio, oltre a quelle del design.

- **Tailwind 4.3.3 standalone, senza Node**: il binario si scarica una volta nella cache di Gradle,
  fuori da `build/`. Versione e SHA-256 stanno solo in `build.gradle.kts` (mai scaricati insieme al
  binario) e si verificano prima di ogni uso: se non corrispondono, la build si ferma senza
  eseguirlo. Solo `linux-x64` per ora.
- **htmx 2.0.11 vendorizzato**, con licenza (0BSD) e fonte accanto; `AssetTests` ne confronta
  l'hash con l'SRI pubblicato da htmx.org. Il WebJar è scartato: il suo `latest` è la 4.
- **Font Inter 4.1** in due sottoinsiemi woff2 prodotti con fonttools (comandi e hash in
  `static/fonts/README.txt`). La catena delle risorse di Spring calcola l'impronta del CSS *prima*
  di riscrivere gli indirizzi dei font: nel CSS c'è una riga `/*! fonts: … */` con l'inizio degli
  hash, e un test fallisce se non è aggiornata.
- **Cache di un anno** sui file con l'impronta (`max-age=31536000, public`).
- **Icone Lucide 1.59.0** in un solo template (`components/icon.jte`) scelto con un enum: ogni
  tracciato è scritto una volta, un test controlla che nessuna icona dell'enum manchi.
- **Playwright Java 1.63.0 + axe-core 4.14.0** (stessa versione, richiesta dal pacchetto). Ciclo di
  vita gestito in un'estensione JUnit propria (`@E2eTest` gira in telefono e desktop, traccia e
  screenshot su fallimento). Solo Chromium; il task `playwrightInstall` lo scarica e Playwright non
  ne scarica altri.
- **«Vale l'ultimo tocco» solo fra i cambi di pagina**, in `app.js`: un `hx-sync` sul `body`
  legherebbe fra loro tutte le richieste della pagina. Anche la richiesta di un indietro o di un
  avanti è un cambio di pagina.
- **Indietro**: se il ripristino dal server risponde 404 o 500, `app.js` ricarica la pagina; senza
  rete la pagina resta com'è, compare il messaggio e l'indirizzo torna a quello della pagina che si
  vede.
- **Barra di caricamento senza lampeggio** e **etichette della navigazione a 320 px**: margine
  laterale della navigazione `px-1` e nessun margine nell'etichetta, così le voci sono larghe 78 px
  e l'etichetta si legge intera.
- **htmx scrive in `sessionStorage`** il percorso corrente anche con `historyCacheSize: 0`: `app.js`
  toglie quella chiave dopo ogni cambio di pagina. Le copie delle pagine non vengono salvate.
- **Pagine di errore**: un `ErrorController` nostro sostituisce quello di Spring Boot. 5xx mostra
  «Qualcosa non ha funzionato», ogni altro errore del client «Pagina non trovata». «Riprova» c'è
  solo per una lettura (GET) e solo verso un indirizzo di quest'app (mai `//host`).
- **Errori htmx** in `app.js`: 404 e 500 di un cambio di pagina si mostrano come pagine; altri
  errori, rete assente e tempo scaduto (20 s) lasciano la pagina com'è e mostrano un messaggio.

## 2026-10-19: un solo ticket, sviluppo subito (KOINE-11)

Origine: registro delle decisioni di Koinè. Per il guscio Matteo ha deciso un solo ticket, con un
branch e una PR e le parti come passi in ordine, perché le parti servono solo insieme (il guscio si
verifica solo con gli e2e) e il QA controlla tutti i criteri in una volta. Per TALITA-2 vale la
stessa scelta.

## 2026-10-21: nascita di Talità (KOINE-29)

Esito dell'intervista a Matteo sulla convivenza dei bambini, approvato da lui il 21/10/2026.
La organizzano i maestri dei bambini di due parrocchie, una volta l'anno, a settembre, per
30-35 persone fra bambini e maestri.

- **App separata da Koinè**, con repo, database e deploy suoi. Il titolare dei dati è Matteo.
- **Perché**:
  - il titolare è diverso: in Koinè il Centro custodirebbe dati sanitari di minori di
    un'attività che non organizza;
  - i tempi sono diversi: serve per giugno 2027, mentre Koinè aspetta la call con il Centro, la
    nomina e la migrazione;
  - il modello è diverso: i bambini non entrano nell'anagrafe delle comunità, il ruolo di
    maestro in Koinè non c'è, comunità e appartenenze non servono.
- **Il problema vero è il giorno dell'evento**: sapere chi ha consegnato la manleva e compilare
  registro arrivi e scheda per la struttura.
- **Ruoli**: il maestro gestisce tutta la convivenza, e gli altri maestri li invita un maestro; il
  genitore entra con il magic link, iscrive i suoi figli e vede solo i suoi. Nessun amministratore
  a parte.
- **Hosting**: Oracle Cloud Always Free in una regione UE, senza Pay As You Go, quindi nessun
  costo possibile. Backup cifrati fuori sede. Stack portabile (immagine del container più dump
  del database) per passare più avanti a una macchina pagata dalla comunità. Dominio gratuito
  eu.org (poi un sottodominio del dominio di una delle due parrocchie, 2026-12-21) e invio delle
  email con Mailjet (piano gratuito). Dettagli e fornitori in `docs/03-privacy.md`.
- **Primo rilascio** (pronto per giugno 2027): login con magic link; convivenza con date, luogo,
  quote e maestri affidatari; pagina informativa al posto della lettera ai genitori; iscrizione,
  che è anche la manleva; iscrizione dal cartaceo inserita da un maestro; check-in dal telefono;
  stampe (registro arrivi ed elenco dei presenti per la struttura); conservazione e
  cancellazioni; informativa breve e consenso.
- **Fuori dal primo rilascio**: camere, cucina e menù, solleciti via email, rendiconto e raccolte,
  funzionamento senza rete, firma con valore legale, sesso, luogo di nascita, dati dei maestri per
  la struttura, caricamento di documenti.
- **Dopo il repo**: login e maestri (TALITA-3), convivenza e pagina informativa (TALITA-4),
  iscrizione (TALITA-5), check-in e stampe (TALITA-6), cancellazioni (TALITA-7), deploy, Dockerfile
  e backup (TALITA-8), account e dominio (TALITA-9).

Origine: commento di chiusura di KOINE-29 e voce del 21/10/2026 del registro delle decisioni di
Koinè.

## 2026-10-21: lo stack di Koinè, senza ciò che qui non serve (TALITA-2)

Lo stack è quello di Koinè, confermato il 19/10/2026 (voce «stack» di Koinè). Il codice è generato
dall'IA: gli errori devono emergere in build o nei test, non in produzione. Versioni in
`CLAUDE.md`.

**Resta**: Kotlin e Spring Boot (null-safety e controllo in compilazione), jOOQ al posto di JPA
(il codice è generato dallo schema, una query su una colonna che non c'è non compila), JTE al
posto di Thymeleaf (template compilati), htmx e Tailwind senza Node né npm, Postgres con Flyway,
Spring Security con il magic link (TALITA-3), Testcontainers su Postgres vero, Docker Compose,
Playwright per gli e2e.

**Si toglie, e perché**:

| Cosa | Perché non serve a Talità |
|---|---|
| Spring Modulith | I confini fra moduli servono a tenere ordinato un monolite che cresce. Qui l'app è piccola e ha un solo titolare: un pacchetto per area sotto `talita`, e l'ordine lo tiene la review. Se un giorno servirà, si deciderà allora. |
| Multi-centro e `centro_id` | C'è un solo titolare e una sola convivenza all'anno: niente multi-tenant, niente colonna su ogni tabella. |
| Row-level security | Serviva a impedire che una query dimenticata mostrasse dati di un altro Centro. Qui l'isolamento che conta è quello fra genitori (ognuno vede solo i suoi figli): lo fa l'applicazione, con i suoi test, in TALITA-3 e TALITA-5. |
| `btree_gist` | Serviva ai vincoli `EXCLUDE` sui periodi (`daterange`) delle appartenenze, che in Talità non esistono. |
| `pg_trgm` | Con 35 nomi basta una ricerca per sottostringa su `unaccent(lower(…))`. Se TALITA-6 vuole tollerare anche gli errori di battitura, si aggiunge con una migrazione nuova. |
| `jooq-postgres-extensions` e il tipo `daterange` | Senza periodi non servono. |

**Si aggiunge**: Oracle A1 (ARM) come destinazione del deploy. Il binario di Tailwind ha il
checksum solo per `linux-x64`: una build fatta sulla macchina ARM fallirebbe. Si decide in
TALITA-8 se compilare il jar in CI o aggiungere il checksum `linux-arm64`.

## 2026-10-21: scelte di TALITA-2

Il ticket crea il repo, copia lo scheletro di Koinè, adatta il guscio, scrive il flusso agentico e
i documenti. Una sola PR, con le tre parti come passi in ordine (decisione di Matteo: un ticket
unico invece dei tre proposti dall'analisi).

- **Repo pubblico, licenza AGPL-3.0.** Perché pubblico: la review completa di CodeRabbit e le
  Actions senza limiti. Perché AGPL-3.0: Matteo vuole tenersi aperta una doppia licenza, AGPL per
  tutti e una licenza commerciale per chi vuole tenere chiuse le modifiche. Le licenze di Inter,
  Lucide e htmx restano accanto ai loro file.
- **Un repo pubblico non ha dati né nomi veri.** Nel codice e nei documenti niente nomi di
  parrocchie o della struttura, persone vere, date reali della convivenza, indirizzi email (si
  scrive «due parrocchie», «una casa per ritiri», esempi con nomi sintetici). Nei commit l'autore e
  il committer hanno l'indirizzo noreply dell'account GitHub di Matteo (`git config` locale del
  repo, da controllare prima di ogni commit). Rete di sicurezza: la build fallisce se fra i file
  tracciati c'è un PDF, un documento Office o OpenDocument, o un'immagine fuori da
  `src/main/resources/static/` e `docs/design/` (`RepositoryRulesTests`); su GitHub sono attivi
  secret scanning e push protection.
- **Storia di `main`**: un primo commit con licenza, `.gitignore`, `.gitattributes` e un README di
  una riga, poi lo squash della PR. Il repo non ha la storia di Koinè: i file si sono presi con
  `git archive` dal commit `23ea63d`, mai copiando cartelle, così non passa niente che non fosse
  tracciato. I mockup di `docs/design/KOINE-11/` sono copiati com'erano, salvo due nomi di
  parrocchia di esempio e un indirizzo email di esempio, sostituiti con «Parrocchia di esempio» e
  `nome@example.org` per la regola precedente.
- **Porte di sviluppo**: Postgres di compose su `127.0.0.1:5433` e app con il profilo `dev` su
  8081, così Koinè e Talità girano insieme sullo stesso PC. Database, utente e password di
  sviluppo sono `talita` (solo dati sintetici). Il volume di compose è comunque diverso, perché il
  nome del progetto compose è quello della cartella.
- **Voci di navigazione**: Home, Convivenza, Iscrizioni, Arrivi (indirizzi `/`, `/convivenza`,
  `/iscrizioni`, `/arrivi`), nella vista del maestro; quelle del genitore le decide TALITA-3.
  L'ordine segue il lavoro dei maestri: si prepara la convivenza, si raccolgono le iscrizioni,
  nei giorni dell'evento si segnano gli arrivi. Quattro voci perché sono sotto il limite di cinque
  della guida e corrispondono, una a una, alle sezioni dei test e2e ereditati; «Convivenza» al
  singolare perché ce n'è una all'anno; «Arrivi» e non «Presenze» perché i «giorni di presenza»
  sono già un dato dell'iscrizione ed «Arrivi» è il nome del registro di carta che l'app
  sostituisce. A 320 px la più lunga, «Convivenza», misura 74 px su 78 disponibili.
- **Marchio**: quadrato blu con una T bianca, sullo stesso schema della K di Koinè (`favicon.svg` e
  intestazione). Palette, font e componenti restano quelli del design system di Koinè.
- **Cache di Tailwind**: `~/.gradle/caches/talita-tools/`, separata da quella di Koinè, con la
  stessa versione (4.3.3) e lo stesso SHA-256. La prima build su un PC che ha già Koinè scarica
  di nuovo il binario (circa 110 MB).
- **Solo `unaccent`**: la migrazione `V1__extensions.sql` installa solo questa estensione, per la
  ricerca per nome al check-in (TALITA-6): chi scrive dal telefono senza accenti trova lo stesso
  «Nicolò». Un test verifica che sia l'unica migrazione e che siano installate solo quelle
  previste.
- **Nessuna tabella** in TALITA-2: lo schema comincia con TALITA-3.
- **Test del repo**: oltre ai test ereditati, `NoLeftoversTests` controlla che il codice non porti
  parole di Koinè o delle funzioni tolte (l'unica ammessa è `KOINE-11` nei commenti che dicono da
  dove viene un test o una scelta), e un test del guscio controlla che nessuna pagina né messaggio
  a comparsa nomini Koinè, il Centro, le comunità o i fratelli.
- **Osservazione D7 di KOINE-11** (un indietro lento, un tocco e la rete che cade nello stesso
  momento): si porta così com'è, con il test disabilitato e la sua spiegazione. Se serve, diventa
  un ticket di Talità.
- **Test ereditati**: gli stessi e2e di Koinè (guscio, layout, responsive, cronologia, caricamento,
  messaggi, errori, accessibilità con axe), su telefono e desktop; cambiano etichette, percorsi e
  testi attesi.

## 2026-10-22: scelte di TALITA-14

Rifiniture dopo TALITA-2, nate dai commenti della QA. Il ticket non tocca l'app: cambia il flusso
agentico, la build, la CI e due test. Una PR sola.

- **Review di CodeRabbit a mano.** Sul repo pubblico, finché ha meno di 10 stelle, CodeRabbit non
  rivede da solo: la skill `/avanza` mette la PR pronta dopo il QA e chiede subito la review con un
  commento `@coderabbitai review`, e lo stesso per un secondo giro dopo le correzioni (rivede solo i
  commit nuovi). Mai un terzo giro senza Matteo. L'esito si legge dalla **descrizione** dello status
  `CodeRabbit` sul commit di testa («Review completed»), non dallo stato: anche «Review skipped…» ha
  stato `success` e `gh pr checks` lo mostra come `pass`. Lo status è per commit, quindi dopo un
  push la review va chiesta di nuovo. Rate limit: si aspetta e si richiede. Nessun esito in 30
  minuti: lo si dice a Matteo invece di chiedergli l'ok al merge. `CLAUDE.md`, developer e QA non
  dicono più che la review è una e automatica.
- **Prova di `/avanza` senza chiave: già fatta.** Da una sessione in `~/dev/talita` ha preso il
  primo ticket in To Do di TALITA e non quelli di Koinè né di altri progetti (commento 10849 del
  ticket). Il ticket di prova è TALITA-14 stesso.
- **Download di Tailwind fermo a metà.** I timeout del client HTTP coprono la connessione e l'attesa
  delle intestazioni, non un server che manda una parte del corpo e poi tace. Il task
  `downloadTailwind` ha un limite di 15 minuti (solo lui: `tailwindWatch` gira finché lo si ferma) e
  il job di CI ha `timeout-minutes: 30` per qualunque altro passo appeso. Il limite è sul tempo
  totale, non sull'inattività: un controllo «nessun byte da N secondi» vuol dire più codice nello
  script di build per un caso raro; se 15 minuti si rivelano stretti (110 MB sotto circa 1 Mbit/s
  non ci stanno), si apre un ticket, e intanto il file si copia a mano nella cache
  (`docs/04-ambiente.md`). Il file `.part` si toglie in un `finally` e prima di scaricare;
  l'interruzione del limite non si cattura, perché il task deve fallire; il client non si chiude,
  perché `close()` aspetta scambi che non finiscono.
- **Bot di GitHub ammessi nel controllo degli indirizzi** (decisione di Matteo, 22/10/2026).
  `scripts/check-commit-emails.sh` accetta anche `<id>+<login>[bot]@users.noreply.github.com`, solo
  in questa forma: con l'id, `[bot]` subito prima della `@`, dominio esatto. Il controllo serve a
  non far finire nella storia pubblica la mail personale o quella di lavoro (regola 2 di
  `CLAUDE.md`); l'indirizzo di un bot è pubblico e non è di nessuna persona, e rifiutarlo farebbe
  fallire la CI il giorno in cui un bot aggiunge un commit a una PR. Chi può scrivere sul branch lo
  decidono i permessi di GitHub. I fork non cambiano: un indirizzo che non sia un noreply si
  rifiuta, perché lo script non può distinguere la mail di Matteo da un'altra senza scriverla nel
  repo. Un test esegue lo script vero su repo temporanei.
- **Regola sul nome del ticket di origine** (`NoLeftoversTests`). Il caso di `Disabled(` con il nome
  in un'altra stringa della riga si chiude: l'eccezione vale solo dentro la stringa del motivo. Il
  caso di una stringa con `//` prima del nome resta aperto: chiuderlo bene vuol dire riconoscere le
  stringhe di Kotlin (anche raw e con template), YAML, shell, JTE, JS, CSS e SQL in una regola che
  lavora per righe, e contare le virgolette ne chiuderebbe solo una parte, con errori suoi. Sta
  scritto nel KDoc come limite noto e un test lo fissa, così chi un giorno lo chiude lo aggiorna
  sapendolo. La regola protegge da un residuo copiato per sbaglio, non da chi lo nasconde apposta:
  per quello c'è la review.
- **Registro in ordine di data.** Le quattro voci del 19/10 passano prima di quelle del 21/10, come
  dice la prima riga del registro, e un test controlla che le date delle intestazioni non scendano
  mai.

## 2026-10-22: scelte di TALITA-3

Login con magic link, ruoli e maestri. Analisi e design approvati da Matteo il 22/10/2026 con tutte le
raccomandazioni delle domande aperte. **Il ticket non si spezza**: un branch e una PR, con le parti
A (posta), B (accesso con il link), C (ruoli e primo maestro) e D (maestri e inviti) fatte come commit
in quest'ordine, ognuno con la build verde.

**Valori approvati**

- Il link vale **15 minuti** e si usa una volta sola (i 5 di Spring sono pochi per chi passa
  dall'app di posta con poco campo).
- La sessione sta **in memoria** e finisce dopo **2 ore** di inattività; si perde al riavvio. Se ai
  maestri non basta, si apre un ticket per tenerli dentro qualche giorno sul loro telefono.
- Limiti, in configurazione e contati in memoria: **3 link ogni 15 minuti per indirizzo** e **150 mail
  ogni 24 ore** in tutto (link e inviti; Mailjet gratuito ne manda 200). Per indirizzo e non per IP: alla
  convivenza i maestri escono dallo stesso Wi-Fi.
- **Il genitore entra sempre**, anche senza una convivenza aperta: è ogni account, e dal suo account
  esercita i diritti (`docs/03-privacy.md`). TALITA-3 non dipende da TALITA-4.
- La conservazione di account, inviti scaduti e link resta a TALITA-7.

**A. Posta**

- **Un solo punto di uscita, `Mailer`**, sincrono: chi chiede un link sa subito se la mail non è partita.
  Solo testo, mittente «Talità», intestazioni `X-Mailjet-TrackOpen: 0` e `X-Mailjet-TrackClick: 0`,
  timeout SMTP di 10 secondi (prima dei 20 di htmx), STARTTLS obbligatorio (lo spengono solo `dev` e i
  test). L'app parte anche senza `spring.mail.host` e lo dice nel log; la posta non fa parte di
  `/actuator/health`. Il log non ha mai indirizzo, testo o link di una mail: un errore si scrive con il tipo
  dell'eccezione, perché il messaggio di JavaMail nomina spesso il destinatario.
- **Mailpit** con tag esatto (`v1.31.4`, uscito il 3/10/2026, oltre le due settimane), su `127.0.0.1` con
  le porte 1026 e 8026 (1025 e 8025 restano all'altro progetto, come 5433 e 8081). Due variabili che
  servono davvero: `MP_DISABLE_VERSION_CHECK` (non chiama GitHub a ogni avvio) e `MP_SMTP_DISABLE_RDNS`:
  senza, Mailpit cerca nel DNS il nome di chi manda e, dove la rete non risponde per l'indirizzo del bridge
  di Docker, **ogni mail aspetta 5 secondi** (misurato: 5 secondi senza, 17 millisecondi con). Nei test
  gira un solo Mailpit di Testcontainers per tutta l'esecuzione (`MailpitContainer`); ogni test usa i suoi
  indirizzi (`Addresses`), quindi se ne condivide uno.
- **Le proprietà della posta nei test arrivano da un `ContextCustomizer`**, non da un bean
  (`DynamicPropertyRegistrar`): Spring Boot crea il sender solo se `spring.mail.host` esiste mentre si
  leggono le classi di configurazione, prima di qualunque bean. I test possono sostituire una proprietà con
  `@SpringBootTest(properties = ...)` per provare una mail che non parte.
- **Un solo orologio** (`Clock`), che i test spostano in avanti per far scadere un link o contare le 24 ore
  senza aspettare. Va solo avanti e non si rimette a posto: è condiviso da tutti i test del contesto, e
  quello che hanno scritto (una mail contata, un link) è datato da lui.
- **Indirizzi dei test**: nei file tracciati l'unico indirizzo ammesso è `nome@example.org`
  (`t2 c37`), quindi gli altri si costruiscono a pezzi in `Addresses`.

**B. Accesso con il link**

- **Aprire il link non fa entrare**: la pagina chiede un tocco su «Entra» (un `POST` con codice CSRF).
  I programmi di posta e le anteprime aprono i link per guardarli, e con un `GET` che consuma il link
  la persona lo troverebbe già usato.
- **Stessa risposta per ogni indirizzo valido**, con o senza account: 303 verso «Controlla la posta», che
  ripete l'indirizzo appena scritto (dalla sessione, letto una volta sola, mai nell'URL). L'account nasce
  al primo accesso riuscito, quando Spring ha già consumato il link: un link mai usato non crea niente.
- **I link nascono in un solo punto, `LoginLinks`** (validazione, limite per indirizzo, token, mail, e se
  la mail non parte il token si butta e la richiesta non conta). L'indirizzo predefinito di Spring
  (`/ott/generate`) è spento con un resolver che non risolve mai niente: non genera né manda. L'indirizzo
  del link viene da `talita.public-url` e mai da `Host` o `X-Forwarded-Host`.
- **Tabella dei link riscritta** (`V2__accounts.sql`): lo script di Spring usa `varchar_ignorecase`, che
  Postgres non ha, e un `username` da 50 caratteri. Qui 254, così gli indirizzi lunghi entrano. La pulizia
  dei link scaduti è quella di Spring, ogni ora; un link usato esce subito.
- **La sessione tiene solo id e indirizzo**; a ogni richiesta `CurrentAccountFilter` legge l'account dal
  database e costruisce l'autenticazione di quella richiesta (non si salva in sessione). Così un ruolo che
  cambia vale al tocco dopo, e un account cancellato esce. È l'unico modo per avere l'account corrente:
  `CurrentAccount` come parametro di un metodo del controller, o `CurrentAccounts` per il guscio.
- **Elenco unico degli indirizzi pubblici** (`PublicPaths`) e un test che lo controlla: `/accedi/**`,
  `/actuator/health`, la pagina d'errore e i file statici (con la cache di sempre). Chiunque apra un altro
  indirizzo, anche uno che non esiste, va a `/accedi`. Una richiesta di htmx senza accesso riceve
  `HX-Redirect`, non un 302 né un 401: la pagina di accesso non finisce dentro un pezzo di pagina.
- **Dopo l'accesso**: alla pagina chiesta prima, se il link si apre nello stesso browser (solo percorso e
  query, mai un indirizzo esterno, e non un pezzo di pagina che htmx chiede); altrimenti alla home. Niente
  `?continue` nell'URL.
- **CSRF scaduto**: un form delle pagine di accesso con il codice scaduto torna come la stessa pagina, con il
  campo compilato, un codice nuovo e «La pagina era aperta da troppo tempo. Riprova.»; mai la pagina «Non puoi
  vedere questa pagina». Per un form di chi non è più dentro: la pagina di accesso. Si fa con un **redirect**
  (l'avviso e quello che era nel campo restano nella sessione, in memoria, e si leggono una volta) e non con un
  `forward`: un forward rientra nei filtri di sicurezza con il controllo del CSRF già segnato come fatto, e il
  tocco su «Entra» con un codice scaduto avrebbe fatto entrare lo stesso (lo ha mostrato un test e2e).
- **Il tasto indietro dopo l'uscita**: htmx non legge `HX-Redirect` nella richiesta che rimette una pagina della
  cronologia. Lì la risposta è un 401 vuoto: htmx rinuncia (`historyCacheMissLoadError`), `app.js` ricarica
  l'indirizzo come pagina intera e la richiesta dopo va a `/accedi`.
- **Form rimandati con errori**: 422, o 429 per i limiti; `app.js` li mette al posto della pagina o del
  pezzo, il fuoco va al primo campo sbagliato o all'avviso, e non lasciano una seconda voce nella
  cronologia. Le conferme dopo un'azione sono avvisi nella pagina e non messaggi a comparsa (regola nuova
  di 4.7 della guida).
- **Content-Security-Policy** su ogni risposta, senza `unsafe-inline` né `unsafe-eval`; un test e2e fallisce
  se la console del browser segnala una violazione. Il cookie di sessione è `HttpOnly` e `SameSite=Lax`,
  `Secure` quando la richiesta arriva in HTTPS (dietro un proxy lo deciderà TALITA-8: un test lo prova con
  `X-Forwarded-Proto` e le due proprietà di Tomcat che serviranno), e la sessione non passa mai da un
  `;jsessionid=` nell'indirizzo.
- **Test che entrano con il flusso vero** (`MockSignIn`, `E2e.signIn`): token dal servizio, pagina di
  conferma, tocco su «Entra». Nessuna scorciatoia nel codice di produzione. Per non aspettare due ore, un
  endpoint solo dei test accorcia la sessione a un secondo: Tomcat la tratta come dopo le due ore vere.

**C. Ruoli e primo maestro**

- **Genitore è ogni account; maestro è un account con una riga in `teacher`** (`V3__teachers.sql`). I ruoli non
  si escludono: un maestro che è anche genitore ha un account solo, la navigazione del maestro, e l'account
  corrente è quello a cui TALITA-5 legherà le sue iscrizioni.
- **Il nome del maestro lo scrive lui** quando accetta l'invito, anche il primo (obbligatori, al massimo 100
  caratteri, accenti e apostrofi ammessi, nessun pattern: un nome che una regola non si aspetta è comunque un
  nome). L'invito ha solo l'indirizzo: il dato viene dalla persona e la strada è una per tutti. TALITA-4 lo
  legge, non lo chiede.
- **Inviti senza token**: la mail porta a `/accedi`, chi entra con quell'indirizzo trova l'invito. Un invito
  ritirato dopo l'invio non apre niente, uno scaduto nemmeno: chi entra vale come genitore, e `/invito` aperto a
  mano porta alla home senza messaggio. Se l'invito scade o viene ritirato mentre la pagina è aperta, il tocco su
  «Accetta l'invito» porta alla home con un avviso (non è nei criteri, ma l'ha proposto il design).
- **Dopo l'accesso, in quest'ordine**: «Accetta l'invito» se l'indirizzo ne ha uno valido (`PostLoginDestination`,
  in `talita.account`, realizzato da `talita.teacher`: l'accesso non conosce i maestri), poi la pagina chiesta
  prima, poi la home.
- **Primo maestro** da `TALITA_BOOTSTRAP_TEACHER`, all'avvio e solo se non c'è nessun maestro: un invito per
  quell'indirizzo, senza mail, valido 7 giorni e rinnovato a ogni avvio finché non c'è nessun maestro. Non
  scrive mai l'indirizzo nel log; senza variabile e senza maestri l'app parte e il log avvisa.
- **Un solo elenco degli indirizzi dei maestri** (`TeacherPaths`: `/convivenza`, `/arrivi`, `/maestri` e quello
  che c'è sotto), letto dalla configurazione di sicurezza, con un test che prova un genitore su ognuno. Per un
  genitore rispondono 403: pagina «Non puoi vedere questa pagina» per un link, messaggio «Accesso negato» per
  ogni altra richiesta (un form, un pezzo di pagina), mai «Riprova». `/iscrizioni` è di ogni account: il filtro
  «il genitore vede solo i suoi» è di TALITA-5.
- **Navigazione per ruolo** (`Section.visibleToParents`): il genitore ha Home e Iscrizioni, il maestro le
  quattro voci; la tabella della guida dice chi vede ogni voce e un test la confronta con `Section`.

**D. Maestri e inviti**

- **«Maestri»** (`/maestri`) sta sotto la Convivenza (voce corrente «Convivenza», non è una voce): ci si arriva da
  una sezione «Maestri» della pagina Convivenza (il design diceva «link dalla pagina Convivenza»; la pagina è
  ancora il segnaposto «in preparazione» e TALITA-4 la riempie, lasciando la sezione). Maestri per nome e
  cognome, mai per indirizzo; inviti per indirizzo, con scadenza o «Scaduto».
- **Un invito si salva solo se la mail parte** (`InviteTeacher`): invito e mail stanno in una transazione, e se la
  mail non parte (server giù, limite del giorno, niente `talita.public-url`) la transazione torna indietro, la
  scadenza di un invito che c'era non cambia e la pagina lo dice. Così «Invito mandato.» è vero, e nessuno ha un
  invito di cui nessuno gli ha detto niente. Per il limite del giorno il design non aveva un testo: si usa quello
  della pagina di accesso. L'indirizzo invitato non va mai nel log.
- **Togliere un maestro** (`Teachers.remove`) è una transazione che prima blocca tutte le righe di `teacher`
  (`SELECT … ORDER BY account_id FOR UPDATE`), poi conta, poi cancella. Due maestri che si tolgono a vicenda nello
  stesso istante sono in coda: il secondo trova un solo maestro e riceve «Serve almeno un maestro». Il test lo prova
  con due transazioni vere per 25 giri, e provato senza il blocco fallisce. **TALITA-4 aggiunge qui, nella stessa
  transazione e sotto lo stesso blocco, il controllo che il maestro non sia affidatario di una convivenza non
  finita** (e il testo del dialogo che lo dice). Chi si toglie da solo arriva alla home da genitore con l'avviso
  «Non sei più tra i maestri.» (`HX-Redirect`: cambia la navigazione, quindi si ricarica la pagina).
- **Nessun nome, id o indirizzo in un URL**: ogni azione è un `POST` con i dati nel corpo (`maestro` = id
  dell'account, `email`). I dialoghi hanno id `togli-0`, `ritira-0`. Un `GET` all'indirizzo di un'azione (un form senza
  JavaScript che è tornato con un errore, e la persona lo riapre) porta a `/maestri` invece di un 405.
- **Un blocco che ogni azione sostituisce** (`#maestri-contenuto`, `hx-swap="outerHTML"`): avviso, scheda, liste e
  dialoghi. La pagina non si muove e il fuoco va all'avviso o al campo sbagliato; senza JavaScript la stessa azione
  è un 303 verso la pagina con l'avviso in sessione (una volta sola) o, con errori, la pagina intera.
- **Dialoghi nativi** (`<dialog>` aperto da `app.js` con `showModal()`, un bottone con `data-apri`), con le pagine di
  conferma al posto loro senza JavaScript (`/maestri/togli/conferma`, `/maestri/inviti/ritira/conferma`: stesso titolo,
  testo e verbo). **Se una richiesta fallisce con un dialogo aperto, `app.js` lo chiude prima di mostrare il
  messaggio**: un dialogo aperto sta nel livello più alto della pagina e il messaggio, sotto lo sfondo, non si
  vedrebbe (c'è un test e2e con la rete spenta).
- **Il nome si corregge dal profilo** (`POST /profilo/nome`, scheda «Il tuo nome», solo maestri): stesse regole
  dell'invito. L'indirizzo è nell'elenco unico di `TeacherPaths` (un indirizzo esatto, non un ramo), e il test che
  prova un genitore su ogni indirizzo dei maestri lo include. Con htmx un form rimandato con errori tiene
  l'indirizzo `/profilo` (`HX-Replace-Url`).
- **Nessuna dipendenza nuova** in questa parte. Per i test: un `Person`/`MaestriSupport` che prepara i maestri
  (ogni test comincia con quelli che gli servono, senza inviti, perché il database è condiviso) e tre contesti
  piccoli con le proprietà della posta cambiate (server giù, nessun indirizzo pubblico, un solo invio al giorno).
- **Cose che i test e2e hanno insegnato**: Playwright scrolla un elemento solo se non si vede per niente, e un
  bottone che mostra la cima sopra la barra in basso del telefono è «in vista» ma coperto (negli e2e si centra
  prima, come fa chi scrolla); axe non gira in una pagina senza JavaScript e resta appeso, quindi le pagine di conferma
  si controllano con JavaScript acceso, inviando a mano il form del bottone.

**Dopo la QA di D (tre difetti di layout sul telefono)**

- **Il testo di una riga con azioni parte da 11 rem** (`min-w-0 flex-[1_1_11rem]`, come il mockup): con `flex-1` e basta,
  a 360 px un indirizzo da 34 caratteri restava largo 17 px (una lettera per riga) e i bottoni restavano a destra
  invece che sotto. Nella guida (4.3).
- **Indirizzi e nomi vanno a capo ovunque** (`wrap-anywhere`) nei dialoghi, nella pagina di conferma, negli avvisi e nel
  titolo di ogni pagina (`pageHead`): un nome di 100 lettere senza spazi faceva scorrere di lato il dialogo e tagliava
  proprio quello che si chiede di confermare. `wrap-break-word` non basta dentro un flex: non abbassa la larghezza minima.
- **`scroll-padding-top` e `scroll-padding-bottom` su `html`** (alti come intestazione e navigazione fisse, con la safe
  area; zero da `lg`): l'avviso «Invito mandato.» prendeva il fuoco sotto l'intestazione. Chiude anche il dubbio sul
  fuoco coperto dalla barra in basso (WCAG 2.2, 2.4.11), per tutte le pagine; nella guida (2.4 e 3.1).
- I test e2e di questi casi (`MaestriLayoutE2eTest`) li ha scritti la QA e riproducevano i difetti prima della correzione.
- **Anche il nome nella riga di un maestro** ha `wrap-anywhere` (la QA lo ha trovato dopo gli altri): con `wrap-break-word` una
  parola di 24 lettere passava sotto «Togli» sul telefono e una di 100 usciva dalla riga. Controllati gli altri nomi e
  indirizzi delle pagine «Maestri», profilo e «Controlla la posta»: avevano già `wrap-anywhere`.

## 2026-10-23: scelte di TALITA-4

Convivenza e pagina informativa. Analisi e design approvati da Matteo il 22/10/2026 con tutte le raccomandazioni delle
domande aperte. **Il ticket non si spezza**: un branch e una PR, con le parti A (convivenza per i maestri) e B (pagina
informativa) fatte come commit in quest'ordine, ognuna con la build verde.

**Valori approvati**

- **Indirizzo pubblico `/info/{codice}`** con un codice casuale per ogni convivenza: 16 caratteri base64url da 12 byte di
  `SecureRandom` (96 bit), che non cambia con le modifiche. Il repo è pubblico e i domini finiscono nei registri dei certificati:
  con un indirizzo fisso, luogo e date di un evento con bambini sarebbero leggibili da chiunque; col codice il link vale quanto la
  lettera su WhatsApp.
- **Al massimo una convivenza in bozza o aperta**, per volta. Lo garantiscono un indice unico parziale (`gathering_only_one_not_closed`)
  e un controllo nella transazione che crea o riapre, così due maestri che toccano insieme non ne fanno due.
- **Tre quote facoltative**, in centesimi: vuoto = non prevista, 0 = «Gratuita» (mai «0 €»), da 0 a 1.000 € con al massimo due decimali.
  L'intera serve per aprire. «Solo pranzo» è un importo per pranzo, in qualunque giorno. Niente sconti per più figli.
- **Giorni di presenza**: tutti quelli fra inizio e fine, al massimo 7, senza un campo per sceglierli.
- **Stati**: bozza → iscrizioni aperte → iscrizioni chiuse; da chiuse si riapre finché la fine non è passata, qualunque maestro; mai di
  nuovo in bozza. «Finita» non è uno stato: è una convivenza non in bozza con l'ultimo giorno passato, nel giorno di Roma (un solo
  `Clock`, `Europe/Rome`). Dopo la fine le date non cambiano.
- **Il recapito del titolare** non sta sulla pagina informativa (regola 5) ma nell'informativa di TALITA-5: `docs/03-privacy.md` non lo assegna più a
  TALITA-4.
- **Controllo su email, telefoni e IBAN** nei testi che vanno sulla pagina pubblica (titolo, luogo, informazioni, cosa portare).

**A. Convivenza per i maestri**

- **Pacchetto `talita.gathering`** (identificatori in inglese). `talita.teacher` dipende da lui (il controllo di «Togli»), lui non
  dipende da `talita.teacher`: i nomi dei maestri si leggono dalla tabella `teacher`.
- **Schema `V4__gathering.sql`**: enum `gathering_status`, tabella `gathering` con i controlli (titolo 1-100, date in ordine e al massimo
  7 giorni, importi 0-100000 centesimi, testi con il massimo, luogo e quota intera obbligatori fuori dalla bozza) e
  `gathering_custodian`. Le due chiavi di `gathering_custodian` sono `on delete cascade`: toccano solo le convivenze finite, perché per
  le altre «Togli» si ferma prima, e «finita» dipende da oggi, che un vincolo non può sapere.
- **«Non finita», per «Togli»**, è una bozza oppure una convivenza con l'ultimo giorno non passato. Una convivenza aperta con la fine
  passata è finita (come dice la sua pagina), quindi i suoi affidatari si possono togliere e il loro legame si cancella con il nome.
- **Il controllo su «Togli» sta in `Teachers.remove`**, nella stessa transazione e sotto lo stesso lock sulle righe di `teacher`
  (`FOR UPDATE`). Chi sceglie gli affidatari (`Gatherings.saveCustodians`) blocca prima la riga della convivenza (`FOR UPDATE`) e poi i
  maestri scelti (`FOR SHARE`): un maestro tolto nello stesso istante o è già sparito (non si salva) o aspetta e trova l'affidamento
  (viene rifiutato). Un test lo prova con due transazioni vere per 25 giri.
- **Ogni passo dello stato** (`Gatherings.change`) è una transazione che blocca la riga della convivenza: il secondo di due tocchi
  insieme trova lo stato già cambiato e riceve la stessa conferma del primo, mai un errore (`AlreadyDone`). Il campo `from` del form dice
  da che stato parte la persona. L'apertura controlla luogo, quota intera, almeno un affidatario e la fine non passata; la riapertura la
  fine non passata e nessun'altra convivenza in bozza o aperta (l'indice unico fa da rete).
- **Un modulo per parte, ognuno nella sua pagina** (`/date`, `/quote`, `/affidatari`, `/informazioni`), con il suo indirizzo: form corti,
  il tasto indietro del telefono, e i collegamenti di «Prima di aprire le iscrizioni» (`#luogo`, `#quota-intera`) arrivano al campo
  giusto anche senza JavaScript. `app.js` dà il fuoco all'elemento del frammento dopo un cambio di pagina.
- **Il bottone primario cambia con la situazione** (scostamento dall'analisi, approvato): «Apri le iscrizioni» in bozza; con le iscrizioni
  aperte o chiuse è «Copia il link» e l'azione di stato è secondaria; con la fine passata e le iscrizioni ancora aperte torna «Chiudi
  le iscrizioni».
- **Dialoghi dei passi dello stato**: un link con `data-apri` verso la pagina di conferma (`/convivenza/{id}/apri`...), che senza
  JavaScript è la pagina con gli stessi testi; il form del dialogo è un normale form della pagina (boosted), non un blocco che si
  sostituisce. Per una bozza non completa non c'è dialogo: il bottone manda il form e la risposta (422) elenca cosa manca, con un
  collegamento a ogni parte, e il bottone resta attivo.
- **`app.js`**: il listener dei dialoghi sta nella fase di cattura, perché un link con `data-apri` è anche un link che htmx fa
  navigare (htmx ascolta sul link stesso e partirebbe prima); **409 è una risposta**, come 422 e 429 (una richiesta che lo stato delle cose
  rifiuta sostituisce la pagina, non diventa «Qualcosa non ha funzionato»).
- **Importi e date con `Locale.ITALIAN`** in un solo formattatore (`GatheringFormat`): `17–19 settembre 2027`, `Venerdì 17, sabato 18 e
  domenica 19 settembre 2027`, `12,50 €`, `1.000 €`, «Gratuita».
- **Controlli dei campi** in un solo posto (`GatheringChecks`): un errore per campo, il primo che vale; le lunghezze si contano come le conta
  il database (un punto di codice, un'emoji vale uno). Il testo si salva com'è scritto (a capo conservati, spazi ai bordi tolti); più righe
  vuote valgono uno stacco quando si mostra.
- **Aggiunte al design, per un buco che il database aprirebbe**: fuori dalla bozza il luogo e la quota intera non si possono
  svuotare (lo vieta uno dei vincoli della tabella), quindi i moduli hanno due errori in più: «Scrivi il luogo: la pagina per i genitori lo
  mostra.» e «Scrivi la quota intera. Se è gratuita, scrivi 0.». Lo stesso per l'IBAN, che la domanda 7 approvata voleva bloccare insieme a
  email e telefoni: «Qui c’è un IBAN. Toglilo: la pagina la legge chiunque abbia il link.»
- **Test con date relative al giorno del `Clock` di prova**: con date fisse del 2027 i test cadrebbero il giorno in cui passano. Le frasi
  che chiedono date precise (giorni della settimana, intervalli) si provano con date fisse nei test del formattatore, che non guardano
  il calendario. Ogni test che tocca le convivenze comincia da `GatheringSupport.reset()`, perché il database è condiviso e ce ne può
  essere una sola non chiusa.

**B. Pagina informativa**

- **Una pagina senza script e senza cookie** (`layout/public.jte`): niente htmx, niente `app.js`, niente codice CSRF (leggerlo farebbe
  nascere la sessione e il cookie). La risposta non ha `Set-Cookie`, il browser non scarica nient'altro che CSS, font e icona dell'app,
  la prima visita pesa circa 85 KB. La Content-Security-Policy è quella di sempre.
- **Il template riceve `PublicInfo`, non la convivenza**: titolo, date, giorni, luogo, quote, testi e l'indirizzo. I nomi degli
  affidatari e i numeri sulle iscrizioni non possono arrivarci per distrazione, e un test fissa l'elenco dei campi.
- **Stessa risposta per una bozza e per un codice che non esiste** (anche per una sola maiuscola, anche per un maestro): 404 con lo
  stesso HTML e le stesse intestazioni, scritta dal controller e non dalla pagina d'errore, così non si capisce se una bozza esiste.
  Senza accesso la pagina sta nel guscio pubblico e porta all'accesso; con l'accesso nel guscio dell'app.
- **`X-Robots-Tag: noindex, nofollow`** e `<meta name="robots">` sulla pagina, sul 404 e sull'anteprima; `Cache-Control` è quello di
  Spring Security (`no-cache, no-store`), mai una pagina conservata.
- **L'anteprima del link** (`og:*`) ha titolo, date e luogo su una riga, mai un'immagine né un indirizzo esterno; quando la convivenza è
  finita dice solo che è finita. La query che le app aggiungono (`?fbclid=…`) non cambia niente.
- **`/info/*` è nell'elenco unico degli indirizzi pubblici** (con il suo test); `/info/{codice}/iscrizione` no: chiede un account e
  porta alla pagina chiesta dopo l'accesso, nello stesso browser (negli altri alla home, accettato). Finché TALITA-5 non c'è risponde
  «In preparazione»; con le iscrizioni chiuse o la convivenza finita torna alla pagina informativa con un 303.
- **L'indirizzo che si mostra e si stampa viene da `talita.public-url`**, mai dall'`Host` della richiesta. Se manca, la scheda lo dice
  invece di mostrare un indirizzo sbagliato.
- **Copia e condividi** sono bottoni nascosti nell'HTML che `app.js` mostra solo se il browser sa fare `navigator.clipboard` e
  `navigator.share`, e rifà dopo ogni cambio di pagina; la conferma sta nel bottone per 3 secondi e in una regione `role="status"`. Senza
  JavaScript restano l'indirizzo, selezionabile, e il collegamento all'anteprima.
- **Anteprima per i maestri**: lo stesso componente della pagina pubblica (`gathering/infoContent.jte`, con il livello dei titoli come
  parametro), il bottone «Iscrivi i tuoi figli» è un bottone che non fa niente e non porta mai all'iscrizione. In bozza non c'è «Stampa
  la pagina» né il blocco dell'indirizzo (non è ancora vero).
- **Stampa**: il CSS di `@media print` sta in `app.css` fuori da ogni `@layer`, quindi vince sulle utility senza `!important`. Nero su
  bianco, A4 verticale, l'indirizzo al posto del bottone, gli avvisi con il bordo nero (il significato non dipende da uno sfondo). I
  test e2e la provano con l'emulazione della stampa e con un PDF di Chromium (una pagina A4 con testi normali); nessun PDF nel repo.
  **Testi al massimo** (5.000 e 2.000 caratteri): la QA ha visto 5 fogli con buchi bianchi, perché le schede «Informazioni» e «Cosa portare» non
  si potevano spezzare fra le pagine. Ora si spezzano (le schede brevi restano intere), il titolo resta attaccato al testo, un paragrafo non lascia
  meno di tre righe da solo e una voce dell'elenco non si taglia: 4 fogli, pieni. Il design diceva «due fogli», ma a 11 pt quel contenuto è alto
  3,9 fogli anche con ogni foglio pieno (misurato), quindi due non si possono avere senza cambiare la grandezza del testo; la guida (4.12) ora dice
  quattro. Il test e2e controlla che i fogli non siano più di quelli che il contenuto riempie (il PDF sta in una cartella temporanea, mai nel repo).
- **Il recapito del titolare** non sta sulla pagina: `docs/03-privacy.md` lo assegna all'informativa di TALITA-5 (domanda 6 approvata).

## 2026-10-23: il repo resta pubblico (TALITA-5)

Talità resta un repo pubblico, con licenza AGPL-3.0, come deciso in TALITA-2. Matteo l'ha confermato dopo essersi chiesto se lo scheletro in comune con Koinè fosse un rischio: con Koinè Talità condivide solo lo scheletro tecnico (lo stack, il guscio e il design system), mentre le funzioni sono diverse. Le regole di un repo pubblico (dati sintetici, niente nomi veri né indirizzi, controlli di build sui file) restano quelle di `CLAUDE.md`.

## 2026-10-23: scelte di TALITA-5

Iscrizione dei figli, che è anche la manleva. Analisi e design approvati da Matteo il 22/10/2026 con le raccomandazioni delle domande aperte.
**Il ticket non si spezza**: un branch e una PR, con cinque passi fatti come commit in quest'ordine: schema e regole, iscrizione dal genitore,
iscrizioni del genitore, maestri, regole di TALITA-4 e chiusura.

**Valori approvati**

- **Testo dell'affidamento**: viene dal modulo cartaceo di oggi (dato da Matteo come modello vuoto) ma è **generico, senza luoghi né parrocchie**: il
  modulo non va nel repo. Versione `affidamento-1`; l'ultimo paragrafo è la dichiarazione sull'altro genitore («oppure di esercitare da solo/a la
  responsabilità genitoriale»), che prima del rilascio conferma una persona competente insieme al resto (`docs/03-privacy.md`). Il modulo di carta
  chiede ancora il luogo di nascita e non ha una casella di consenso per le segnalazioni: Matteo valuta se allinearlo all'app.
- **Registro delle letture** tenuto un anno; **niente mail di conferma** (la conferma è la pagina «Iscrizioni», e a Mailjet non arrivano nomi di
  bambini); **un solo recapito**; **due genitori con account diversi**: ognuno vede solo quello che ha iscritto lui, i maestri vedono il possibile doppione e
  ne ritirano una; **data di nascita confermata**; la **cartacea reclamata** non si collega all'account; la home non mostra la convivenza a chi non ha
  iscrizioni; **niente nome del genitore** (chi accetta è l'account, con l'indirizzo); la **casella sulle convinzioni deducibili** resta, da verificare con la DPIA.
- **Segnalazioni mai su un foglio stampato**, e la parrocchia del bambino non si raccoglie.
- **Un solo ticket e una PR** (il limite di CodeRabbit sono 100 file: i mockup di `docs/design/TALITA-5/` non contano, sono esclusi da `.coderabbit.yaml`).

**A. Iscrizione dal genitore**

- **Pacchetto `talita.registration`**, template in `src/main/jte/registration/`, modello del testo in `src/main/resources/registration/`. La migrazione
  `V5__registration.sql` ha figli, iscrizioni, giorni, segnalazioni e registro, con i vincoli provati sul database (accettazione tutta o niente, il cartaceo
  senza accettazione e con il maestro che l'ha inserito, i giorni solo per un'iscrizione «alcuni giorni» con una chiave composta, una sola iscrizione per
  bambino e convivenza). Nessuna cascata verso `child` e `account`: le cancellazioni sono di TALITA-7.
- **Due passi senza bozza sul server**: il passo 2 è la risposta al POST del passo 1 (200, non un redirect, `HX-Push-Url: false`), i dati viaggiano nei
  campi nascosti, e «Accetta e iscrivi» rifà tutto sul server (controlli, quota, testo, impronta): mai ci si fida dei campi nascosti. Salvare una bozza
  avrebbe tenuto nomi di bambini e segnalazioni fuori dalle loro tabelle. Il tasto indietro del telefono esce dall'iscrizione, e la pagina lo dice.
- **Impronta del testo mostrato** (SHA-256, nel campo `textHash`): se cambiano affidatari, titolo, date, luogo o il bambino, la conferma risponde 409 con il testo
  nuovo, le caselle da spuntare di nuovo e l'avviso. Si conserva il testo risultante, intero, non il modello; un test fissa l'impronta di ogni versione.
- **Chiusura e conferma insieme**: la conferma legge la convivenza con `select … for share` e la chiusura la prende `for update`, quindi o l'iscrizione esiste
  prima della chiusura o non esiste (due transazioni vere in un test, nei due versi). Le iscrizioni di un account si fanno una alla volta (`for update` sulla
  riga dell'account): il doppio tocco, anche nello stesso istante, fa un'iscrizione per figlio e la seconda risposta è la stessa conferma.
- **La quota dovuta non si salva** e la calcola una funzione sola (`Quota`, regola R5): tutti i giorni è la quota intera, alcuni giorni la giornaliera o la
  quota del pranzo per giorno, e i tre giorni «giornata» scelti uno per uno valgono tutti i giorni. Una quota non prevista non compare fra le scelte e il server la
  rifiuta. Con JavaScript si aggiorna con htmx (`hx-swap="none"` e pezzi fuori banda). La richiesta porta solo i campi della presenza (con `hx-params` e l'elenco esatto, perché htmx 2 aggiunge a ogni POST tutti
  i campi del form): non la data di nascita, il telefono né le segnalazioni, e il nome del bambino solo con due bambini o più, per le righe della card «Quota»; senza JavaScript si
  vede al passo 2.
- **Telefono** con `type="tel"` e senza `inputmode="numeric"` (la tastiera numerica di iOS non ha il «+»). Si salva con uno spazio per ogni separatore (solo le cifre e un «+»
  iniziale se non stanno in 20 caratteri).
- **Segnalazioni in un blocco che si apre** (`<details>`) dentro il blocco di ogni bambino, con il consenso lì accanto, e in una pagina a parte per cambiarle; presenza a
  segmenti, senza `select`; niente scelta preselezionata tranne «Confermata».
- **Informativa a strati**: breve al passo 2, completa a `/informativa` (nell'elenco unico delle pagine pubbliche, senza script né cookie, `noindex`).
  Titolare e recapito da `talita.privacy.controller-name` e `.contact` (`docs/04-ambiente.md`), **senza default: senza, l'app non parte**, così in produzione non escono i
  segnaposto (nel profilo `dev` e nei test sì). I testi sono quelli del design.
- **Test del rilascio** (`./gradlew build -Prelease`): fallisce finché un testo porta un segnaposto (`Informativa.markers`: la cornice «testo di prova», il termine
  ancora aperto di TALITA-7). Senza `-Prelease` il test dice che aspetta; i testi veri li legge prima una persona competente.

**B. Le iscrizioni del genitore**

- **Il genitore non ha una pagina di dettaglio**: la scheda nell'elenco è il dettaglio, e ogni azione ha la sua pagina o il suo dialogo; ogni azione finisce con un 303
  verso `/iscrizioni` e un avviso. «Ritirare» (si può rimediare: bottone primario) e «togliere le segnalazioni» (cancella: bottone di pericolo) sono due verbi e due dialoghi.
- **Il filtro «solo le sue»** è un componente solo, `OwnRegistrations`, per ogni indirizzo con un id (lettura, modifica, ritiro, segnalazioni; GET e POST): per un altro
  genitore e per un maestro che non è il titolare l'id è «inesistente» (404) e non cambia niente. Un test prova ogni indirizzo con il titolare, un altro genitore, un maestro e
  senza accesso, e un altro controlla che ogni indirizzo passi dal filtro. L'unica eccezione è il ritiro (`/iscrizioni/{id}/ritira`), che un maestro fa su qualunque iscrizione.
- **`/iscrizioni` è dei due ruoli**: per un maestro è l'elenco (C), per un genitore le sue schede. Gli indirizzi dei soli maestri sono nell'elenco unico di
  `TeacherPaths` (con una regola sul numero dell'id, `{id:[0-9]+}`), con il suo test; quelli del genitore con un id no, perché li usa il genitore.
- **Regole R1 in un posto solo** (`Rules`): bozza nessuna iscrizione; aperte e fine non passata, il genitore iscrive, modifica e ritira; chiuse, vede e cambia solo le
  segnalazioni (fino all'ultimo giorno); finita, vede e può solo togliere le segnalazioni; i maestri inseriscono e correggono in ogni stato tranne la bozza. «Finita» è
  il giorno di Roma, dal `Clock`. Una modifica chiesta a mano quando non si può risponde 409 con la stessa pagina e un avviso, e non cambia niente.
- **Il ritiro non toglie la scheda**: resta «Ritirata», con la quota non dovuta e i giorni che non contano più (R3); le segnalazioni si cancellano subito. «Rimetti l'iscrizione»
  la riporta «Confermata» o «In forse» con l'accettazione di allora; le segnalazioni si riscrivono.
- **Il recapito è uno per convivenza**: cambiarlo dalla modifica lo cambia per tutte le iscrizioni di quel genitore a quella convivenza.

**C. Maestri**

- **L'elenco è fatto per scorrere**: una riga per bambino con stato, manleva, doppione e quota, per cognome e nome, i conteggi in cima, e niente sulla salute, nemmeno «ha
  segnalazioni». **Nel dettaglio le segnalazioni vengono prima della manleva** (scostamento dall'analisi: in un'emergenza si cerca il telefono e le segnalazioni).
- **«Mostra le segnalazioni» è un POST** che scrive la lettura e poi risponde, nella stessa transazione: se non riesce a scriverla non si vede niente (500, mai il contenuto;
  un test lo prova con un vincolo che fa fallire la scrittura). Con htmx la risposta è la scheda e, fuori banda, la scheda delle letture; senza JavaScript la pagina
  intera. Il telefono è un link `tel:`. Un maestro che non è più tra i maestri compare come «un maestro che non è più tra i maestri».
- **Una classe sola** (`HealthNotes`) usa le tabelle delle segnalazioni e del registro, e un test fallisce se un'altra le usa (TALITA-6 passerà di lì).
- **Inserire e correggere sono due moduli**: il cartaceo ha «Manleva cartacea ricevuta» e il consenso «sul modulo cartaceo»; la correzione non tocca mai l'accettazione
  online né le segnalazioni delle iscrizioni online. Le segnalazioni di una cartacea si correggono da una pagina a parte che le mostra (e quindi scrive una lettura;
  salvare ne scrive un'altra). Per «Aggiungere» a una cartacea senza segnalazioni la pagina è vuota e non legge niente.
- **Possibile doppione**: stesso nome, cognome (`unaccent`, minuscole, senza spazi ai bordi) e data di nascita fra due iscrizioni non ritirate; è un aiuto, non un blocco, e i
  gemelli con nomi diversi no.
- **Un maestro che è anche genitore** iscrive i suoi figli dal modulo del genitore (account suo, accettazione online); li ritrova nell'elenco dei maestri, e le letture delle loro
  segnalazioni si registrano dalle pagine dei maestri, non da quella del genitore.

**D. Regole di TALITA-4 con le iscrizioni**

- **R2, quote**: il modulo delle quote dice quante iscrizioni non ritirate ricalcola; una quota usata (giornaliera, solo pranzo) non si svuota, e l'errore dice quante la usano e
  di scrivere 0. **R3, giorni**: aggiungere giorni si può (chi viene «tutti i giorni» viene anche quello); togliere un giorno scelto da un'iscrizione non ritirata, o compreso in
  «tutti i giorni», si rifiuta con una frase per giorno sotto il campo che lo perde. **R4, affidatari**: il testo accettato resta quello conservato, e il modulo lo dice. Il conteggio
  sta in `talita.registration` e lo chiede `talita.gathering` attraverso un'interfaccia (`RegistrationUsage`), senza dipendenze circolari; i conteggi si fanno nella transazione che
  cambia, sotto il lock della convivenza.
- **Scheda «Iscrizioni» nel dettaglio della convivenza**: solo conteggi, mai nomi, con il collegamento all'elenco (anche delle convivenze più vecchie); in bozza una frase che dice
  che non ce ne sono, nemmeno da carta.

**Scelte dove il design non diceva niente**

- **Le due regole d'accordo del testo** (`{b:suo|loro}` per i bambini, `{a:lo/la|li}` per gli affidatari) sono mie, per il modello di Matteo: «li/lo/la autorizzo» è riferito ai
  maestri, «loro/suo bene» ai bambini; il sesso non si chiede, quindi al singolare «lo/la» e «nato/a». I bambini sono elencati con `;` e «e» davanti all'ultimo. Per una convivenza
  di un giorno il testo dice «dal 18 settembre 2027 al 18 settembre 2027» (il modello non cambia).
- **La dichiarazione sull'altro genitore è l'ultimo paragrafo del modello**: nella pagina è la seconda casella (con le parole di Matteo) e nel testo conservato è l'ultima riga.
- **`childId` nascosto** nei blocchi che vengono da «I tuoi figli», così correggere un nome o una data non fa un altro bambino.
- **Presenza `lunch`** per una convivenza di un giorno («Solo pranzo»): è un'iscrizione «alcuni giorni» con quel giorno a pranzo. Con la sola quota intera non c'è niente da scegliere e il
  valore va in un campo nascosto.
- **I bottoni dei blocchi mandano il loro `name="azione"` e il valore** (htmx lo include da solo): niente `hx-vals`. Gli importi di queste pagine hanno lo spazio non separabile
  prima di «€» (il formattatore di TALITA-4 usa uno spazio normale, e le sue pagine non cambiano).
- **Stato non valido** (a mano): l'errore sotto lo stato è «Scegli «Confermata» o «In forse».» (il design non aveva il testo).
- **Test**: `RegistrationTestKit` e `RegistrationRows` preparano maestri, convivenza e iscrizioni (anche direttamente in tabella, per i test che non riguardano il farle); la prima
  convivenza parte da un venerdì a un mese di distanza con i tre giorni nello stesso mese, così le frasi sui giorni non dipendono da quando gira il test. Il database è condiviso:
  `GatheringSupport.reset()` cancella prima le iscrizioni.

## 2026-10-24: camere, cucina e solleciti nel primo rilascio (TALITA-1)

Decisione di Matteo, 24/10/2026: **camere** (TALITA-11), **cucina e menù** (TALITA-12) e **solleciti via email** (TALITA-13) entrano nel primo rilascio. I tre ticket sono sotto l'epica TALITA-1 (M1 · Primo rilascio). **Questa voce supera la parte della voce del 21/10/2026 («nascita di Talità») che metteva «camere, cucina e menù, solleciti via email» fuori dal primo rilascio**: quella voce è storia e non si riscrive; le altre cose che elenca fuori dal primo rilascio (rendiconto e raccolte, funzionamento senza rete, firma con valore legale, sesso e luogo di nascita, dati dei maestri per la struttura, documenti caricati) restano fuori.

Restano i vincoli già scritti nei ticket:

- **camere**: assegnate a mano dai maestri, senza registrare il sesso e senza mandare dati dei bambini a servizi esterni o a un'IA;
- **cucina**: il minimo indispensabile, mai nomi accanto ai dati sanitari;
- **solleciti**: prima si decide a chi si scrive e con quale scopo per l'indirizzo email.

Le analisi sono nei ticket.

## 2026-10-24: scelte di TALITA-6

Check-in dal telefono e stampe. Analisi e design approvati da Matteo il 23/10/2026. **Il ticket non si spezza**: un branch e una PR, con cinque passi fatti come commit in
quest'ordine: schema e servizi, Arrivi e scheda, quota recapito e segnalazioni nella scheda, stampe, chiusura. Cosa non c'è in questo ticket: rendiconto e restituzioni,
pagamenti online e ricevute, uscite e orari; **la cucina e il menù non sono in questo ticket: sono in TALITA-12**, e camere e solleciti in TALITA-11 e TALITA-13 (voce del
24/10/2026).

**Valori approvati**

- **Segnalazioni mai su un foglio stampato** (domanda 6: no): il foglio per i maestri ha solo bambino e recapito; non c'è la colonna `from_sheet` né letture dal foglio, e non c'è
  nessuna deroga alla regola 4. Le segnalazioni si vedono solo dalla scheda, con una lettura registrata (`docs/03-privacy.md`).
- **La parrocchia del bambino non si raccoglie** (domanda 1: no). **Niente note libere nell'app** (domanda 3): la colonna «Note» del registro stampato ha le indicazioni
  dell'app (in forse, dal cartaceo, possibile doppione, giorno non previsto) e lo spazio per scrivere a mano.
- **Elenco per la struttura**: gli affidatari più righe vuote per gli altri adulti (domanda 2). **Più pagamenti per iscrizione**, con il saldo calcolato (domanda 4).
  **«Presente» ogni giorno**, anche per chi dorme lì (domanda 5). Il design è approvato così com'è. Per l'inserimento dal cartaceo e per «Manleva cartacea ricevuta» valgono i
  testi di TALITA-5.
- **Un solo ticket e una PR**: il limite di CodeRabbit sono 100 file, e i mockup di `docs/design/TALITA-6/` non contano (sono esclusi da `.coderabbit.yaml`).

**A. Dati e regole**

- **Pacchetto `talita.checkin`**, template in `src/main/jte/checkin/`. La migrazione `V6__checkin.sql` ha `checkin` (una riga per iscrizione e giorno: la chiave è la coppia, e
  si scrive con `on conflict do nothing`) e `payment` (importo da 1 centesimo a 1.000 euro, maestro, momento e un codice della richiesta unico), con i vincoli provati sul
  database. Le chiavi verso `account` non hanno cascata (come in V5); verso l'iscrizione sì: presenze e pagamenti vanno via con lei (TALITA-7).
- **Un solo ordine dei blocchi** (`Registrations.lock`): l'iscrizione `for update`, poi la convivenza `for share`. Lo usano il ritiro, la correzione, il segno e il «Togli» della
  presenza, così un segno e un ritiro fatti insieme vanno in fila: la presenza nasce prima del ritiro o non nasce (due transazioni vere in un test). **Differenza dall'analisi**: l'analisi
  diceva `for share` anche sull'iscrizione, ma «in forse → confermata» nella stessa transazione del segno chiede di scriverla, quindi la presenza prende `for update` come il ritiro;
  i pagamenti, che non cambiano l'iscrizione, la leggono `for share`.
- **R3 per le presenze**: `talita.gathering` ha un'interfaccia (`ArrivalUsage`) che implementa `talita.checkin`, e il cambio delle date dice quali giorni hanno presenze, anche di
  iscrizioni ritirate: un giorno con presenze non si toglie. La quota dovuta resta la funzione di TALITA-5 (`Quota`): non si salva, e il saldo (dovuta meno pagata) nemmeno
  (R2). Un segno su un giorno non previsto nasce con l'avviso, e la quota non cambia finché non si corregge l'iscrizione.
- **L'importo si legge come le quote** (`GatheringChecks.amount`, virgola o punto, al più due decimali) e va da 0,01 a 1.000 euro. **Il form porta un codice della richiesta** che
  scrive il server: lo stesso form mandato due volte (doppio tocco, rete che torna) è un pagamento solo e la seconda risposta mostra lo stato; lo stesso codice per un'altra
  iscrizione non scrive niente (409).
- **Il design diceva «già tolto da Paolo Verdi»**, ma il modello dei dati non tiene chi toglie un pagamento (un pagamento tolto sparisce con tutti i suoi dati): il testo è «Quel pagamento era
  già stato tolto.». **Zero in parole**: «Pagata Niente» e non «0 €» (la guida e il commento di Grace lo chiedono; il mockup della scheda aveva «0 €»).
- **Giorno scelto e convivenza di Arrivi**: Arrivi riguarda la convivenza non in bozza che comincia per ultima; il giorno è oggi (il giorno di Roma, con il `Clock`), il primo prima
  dell'inizio e l'ultimo dopo la fine. Le presenze si segnano fino a oggi, non oltre; dopo la fine si correggono ancora (la trascrizione del registro di carta) con un avviso.

**B. Arrivi e scheda**

- **Una risposta per ogni tocco, con quello che è vero adesso**: la riga con il riepilogo (e una frase per il lettore di schermo), o per la scheda l'intero blocco `#scheda`; senza
  JavaScript un redirect che si porta dietro la conferma (letta una volta sola). 200 per «fatto» e «già fatto» (un'altra persona ha segnato un momento prima: nessun errore),
  409 per ciò che non si può più fare (ritirata nel frattempo, giorno dopo oggi o fuori dalle date), 422 per un importo sbagliato. Niente aggiornamento a tempo: ogni risposta è il database di quel momento.
- **Il filtro gira nel browser** (`app.js`, sui nomi già nella pagina): senza lettere maiuscole, accenti e apostrofi, ogni parola nel nome o nel cognome; nessun nome negli indirizzi né nei
  log; senza JavaScript il campo non c'è e la lista è intera. **Nessun service worker**: una pagina già aperta si stampa e si filtra senza rete, ma per aprirla serve la rete.
- **Segnalazioni**: «Mostra le segnalazioni» è un POST che passa da `HealthNotes` (la lettura si scrive e poi le segnalazioni si leggono, in una transazione) e risponde con la scheda aperta
  **solo in quella risposta**: ogni altra azione la richiude, e se la lettura non si scrive non si vede niente. Il test di TALITA-5 che fissa una sola classe resta com'era.
  La scheda chiusa è uguale per ogni bambino (un test confronta il markup con e senza segnalazioni).
- **`app.js`**: un POST rifiutato con 4xx (tranne 409, 422 e 429, che sono la risposta) mostra «Qualcosa non ha funzionato»; un frammento chiesto con GET che risponde 4xx resta muto.
- **Un doppio tocco non annulla il primo** (difetto del QA, commento 10948; il design, parte 1, punto 3.4, lo voleva e non era vero): il bottone nuovo, «Togli» al posto di «Segna presente» o
  l'inverso, sta dove stava il vecchio, quindi il secondo tocco (anche 80 ms dopo il primo) ci cadeva sopra e toglieva la presenza, o la rimetteva, senza domanda. **La correzione è solo CSS**:
  nella risposta a un tocco la riga della lista (`RowView.focus`) e il blocco del giorno della scheda (c'è l'avviso) hanno la classe `animate-touch-pause`, un'animazione di 700 ms che tiene
  `pointer-events: none` (si eredita fino al bottone e al nome, che col mouse sta sotto il punto del primo clic) e poi torna `auto` da sola. Nessun `disabled` (il fuoco `data-fuoco` si perderebbe e il nome accessibile direbbe «non disponibile»), nessun
  `aria-disabled`, nessun codice in `app.js`: il fuoco e il nome non cambiano. Senza JavaScript la classe non c'è nella riga (la prima pagina non ha `focus`) e nella scheda c'è con l'avviso:
  la pagina intera si comporta come prima, con la stessa pausa. Il tocco singolo dopo la pausa toglie la presenza come prima, e il criterio 6 resta: nessuna conferma. **Il limite**: la pausa
  è per il dito e per il mouse; chi preme Invio due volte sulla tastiera non è protetto. Gli e2e con Playwright aspettano da soli (il bottone non è il bersaglio del tocco finché dura la pausa).
- **Differenze dal codice di TALITA-5**: `Registrations` ha in più `lock`, `confirmIn` (in forse → confermata dentro la transazione del segno) e `restoreConfirmed` («Rimetti
  confermata», con le regole di TALITA-5); il dettaglio dell'iscrizione ha «Apri in Arrivi» e il modulo dal cartaceo sa tornare ad Arrivi (`ritorno=arrivi`); la pagina segnaposto
  di Arrivi non c'è più. La nota «Chi li riceve» delle due informative dice che la struttura riceve su carta nome e cognome (`docs/03-privacy.md`).
- **Le informative dicono presenze e pagamenti** (commento di CodeRabbit sulla PR #7, fuori dal diff, Major): `docs/03-privacy.md` li tratta come dati del servizio chiesto dal
  genitore, ma né l'informativa completa né quella breve li nominavano. Ora la completa li ha fra i dati raccolti («Segnati dai maestri durante la convivenza»: presenze per
  giorno e pagamenti, con il maestro che li ha segnati), fra gli scopi, in «Chi vede i dati» (solo i maestri) e in «Per quanto tempo» (con l'iscrizione, un anno dopo la fine); la
  breve ne parla in «A cosa servono» e in «Per quanto tempo». I testi esistenti non cambiano, si aggiunge soltanto; un test (`t6 c31`) controlla entrambe le pagine.

**C. Stampe**

- **Pagine intere** (`/arrivi/registro`, `/arrivi/elenco`, `/arrivi/foglio`) con il bottone «Stampa», nascosto nella pagina e mostrato da `app.js`; l'ora è quella del server alla richiesta. La
  pagina è larga `max-w-5xl` (`Shell.wide`); nessuna stampa legge le segnalazioni, quindi nessuna scrive una lettura.
- **Un foglio di carta è un blocco** con la sua tabella e la sua intestazione (Safari non ripete il `thead`) e un salto di pagina prima di ogni blocco dopo il primo; le righe non si
  spezzano. **Il server divide le righe** (`Pagination`, con un test: nessuna riga persa, nessun foglio vuoto, l'ultimo con il posto per quello che segue) con le capacità misurate dal
  design con Chromium, e conta il «di M» con la stessa regola; se l'ultimo foglio non ha posto per i totali, i maestri o la frase finale, vanno in un foglio a parte. Un test dei
  fogli veri (il PDF di Chromium, fuori dal repo) confronta le pagine con il «di M» per il registro a tre e a sette giorni, per l'elenco e per il foglio, anche con nomi su due righe.
  **Safari su iPhone lo prova Matteo prima del rilascio** (`docs/03-privacy.md`).
- **Dove il design taceva**: l'elenco senza iscrizioni confermate ha uno stato vuoto («Nessuna iscrizione confermata») fatto come quello del giorno senza presenti; la riserva dei maestri
  nell'elenco è 6 righe più gli affidatari (8 con due, come dice il design); l'elenco di un giorno ha i bambini presenti e non ritirati; un giorno che non è della convivenza è una pagina che non
  esiste; il riquadro che scorre del registro è una regione con nome e `tabindex="0"` (senza, axe segnala che la tastiera non lo raggiunge).
- **Nella guida** (`docs/design/README.md`): tre componenti nuovi, il selettore di giorno (4.20), il riepilogo con numeri (4.21) e la ricerca in una lista (4.22); la riga con azione rapida in 4.3, «Chiama» e «Stampa» in 4.1, le tabelle stampabili in 4.12 e la `select` in 4.2. **I test di navigazione** dei ticket precedenti
  cercano la voce nella navigazione principale: il selettore dei giorni di Arrivi è una seconda `nav`.

**D. Test**

- Ogni criterio ha il suo test: unitari (regole, saldo, importi, divisione in fogli), pagine su Postgres vero (anche con due transazioni dove il criterio lo chiede: ritiro e segno, due maestri
  insieme, due pagamenti uguali), indirizzi provati con un genitore, un maestro e senza accesso, log, parole vietate e pagine senza stili né script nel markup, e e2e su telefono e desktop con axe
  (lista, scheda, pagamenti, segnalazioni, stampe e una giornata intera).

## 2026-10-24: scelte di TALITA-7

Conservazione dei dati e cancellazioni automatiche. Analisi e design approvati da Matteo il 22/10/2026, con le raccomandazioni delle nove domande aperte e il design
così com'è, comprese le proposte della parte 4. **Il ticket non si spezza**: un branch e una PR, con cinque passi fatti come commit in quest'ordine: schema e
regole, job, cancellazione su richiesta, pagine, chiusura. Il perimetro è quello dell'analisi; le camere (TALITA-11) aggiungeranno una regola al job e alla cancellazione su
richiesta, e il modo per farlo è già pronto (sotto).

**Valori approvati** (domande dell'analisi, risposta: la raccomandazione)

- **Account vuoto** (non maestro, non nel registro delle letture, senza figli né iscrizioni): si cancella 30 giorni dopo la creazione, con il solo giorno di creazione (`account.created_on`), non con l'ultimo accesso, che sarebbe un dato sull'attività.
  **Inviti scaduti**: 30 giorni dopo la scadenza. **Account dei maestri tolti**: nessuna regola a parte, dopo «Togli» valgono quelle di tutti gli account; niente rimozione automatica di chi non viene più (per dopo, un promemoria in «Maestri»).
- **Registro delle letture**: un anno dalla fine, con l'iscrizione; l'account di chi ha letto resta con il solo indirizzo finché restano le sue letture, anche se chiede di cancellarlo.
- **Manleva quando il genitore chiede di cancellare tutto**: resta fino a un anno dalla fine (art. 17.3.e) solo se serve (iscrizione non ritirata di una convivenza finita, o con presenze o pagamenti); il resto va via subito. **Prima del
  rilascio** la persona competente controlla se un anno basta (`docs/03-privacy.md`): cambiarlo vuol dire una costante.
- **Backup**: nessuno più vecchio di 30 giorni; i requisiti per TALITA-8 sono in `docs/03-privacy.md`. **Nessuna mail prima di cancellare un account** (porterebbe l'indirizzo a Mailjet e somiglierebbe a un phishing). **Famiglie del cartaceo**: nessuna
  azione nell'app, le richieste arrivano al titolare (risponde entro un mese). **Figli di chi non torna**: vanno via con l'ultima iscrizione.

**A. Dati e regole**

- **Pacchetto `talita.retention`**: `RetentionPolicy` (le costanti e le date, l'unico posto che fa conti con le date; è un `data class` con i valori del prodotto in `STANDARD`, così un test ne costruisce uno con altri periodi), `RetentionTexts` (le parole dei tempi: il
  formattatore italiano `P1M` → «un mese», `P30D` → «30 giorni», le informative, gli stati «cancellati»), `RetentionRule` e le sue regole, `RetentionJob`, `RetentionSchedule`, `RetentionLog`, `ErasureService`, `YourDataPresenter` e `ErasureController`.
- **`V7__retention.sql`**: `account.created_on` (senza default: lo scrive l'applicazione con il `Clock`; le righe che c'erano prendono il giorno della migrazione), `registration.entered_by_account_id`, `checkin.recorded_by_account_id` e `payment.recorded_by_account_id`
  nullable con `on delete set null`, e il registro `retention_log` con i suoi vincoli. **Differenza dall'analisi**: la migrazione cambia anche tre vincoli di `registration` (V5). Quelli di V5 distinguevano la cartacea dall'iscrizione online con `account_id`
  (nullo = cartacea) e chiedevano che la cartacea avesse sempre il maestro che l'ha inserita; ma un'iscrizione online il cui genitore cancella l'account resta senza account (con l'accettazione, fino alla sua data), e una cartacea perde il
  maestro quando il suo account va via. Adesso **la cartacea è quella senza accettazione** (`RegistrationData.onPaper = custodyText == null`): `registration_paper_has_no_consent`, `registration_online_not_typed_in` e `registration_paper_form_is_paper` al posto dei tre di
  V5; `registration_online_has_custody` (chi ha un account ha accettato) resta. Le altre chiavi verso `account` (`child`, `registration`, il consenso delle segnalazioni, il registro delle letture) **non hanno cascata**: le sistema `ErasureService` prima del `DELETE`,
  e uno schema test prova che ognuna rifiuta.
- **«Cancellate» dipende dalla data e non dalle righe**: `Registrations` e `HealthNotes` non leggono più un dato oltre la sua data, anche nelle ore fra la mezzanotte e il job, e le pagine dicono «Cancellate il …» dal giorno della data. Così un dato sulla salute scaduto non si
  mostra mai e la pagina non cambia a seconda dell'ora. Per le iscrizioni è la regola consigliata dal design; l'ho fatta una volta sola, in `Registrations.select`.
- **Chi segnò una presenza o un pagamento** può non esserci più: `Checkin.byAccountId`, `Payment.byAccountId` e `Collected.byAccountId` sono nulli, e le pagine dicono «un maestro che non è più tra i maestri» (che c'era già per un maestro tolto).

**B. Il job**

- **Un elenco ordinato di regole**: `RetentionRule` (`name` e `apply(tx, context)`), una classe per regola con `@Order`: segnalazioni, iscrizioni (con i legami con gli affidatari), figli, inviti, account, richieste da rifare, numeri scaduti. **Aggiungere una regola è aggiungere un bean**: il job
  non cambia (le camere lo faranno così). Una regola è una transazione sotto un lock consultivo di Postgres (`pg_advisory_xact_lock` con la chiave del suo nome); non c'è ShedLock, perché l'istanza è una. Una regola che fallisce torna indietro e le altre girano.
- **Quando gira**: a ogni avvio (`ApplicationReadyEvent`) e ogni notte alle 4:15 (`@Scheduled(cron = "0 15 4 * * *", zone = "Europe/Rome")`, con `@EnableScheduling` e lo scheduler di Spring Boot a un thread). Guarda il giorno di Roma dal `Clock` e mai l'ora. I test dell'applicazione
  impostano `talita.retention.automatic=false` (il job gira a mano con un `Clock` fisso, e non cancella da solo sotto gli altri test); senza quell'impostazione, e senza profili, avvio e cron sono accesi, e un test lo prova. Lo smoke test del jar controlla il log dell'avvio.
- **Il log dice solo numeri**: la regola e quante righe (`Retention: rule notes deleted 12 rows.`); un errore dice il nome della regola e il tipo dell'eccezione, mai il suo messaggio.
- **Registro**: `notes`, `registrations`, `children`, `invitations`, `accounts` per le regole a tempo (una riga se hanno cancellato qualcosa), `child-request` e `account-request` per le richieste (con l'id), `child-redo` e `account-redo` per quelle rifatte (senza id). Il numero di righe è quello delle
  tabelle dei dati personali (`registration`, `child`, `health_note`, `teacher`…), senza contare la cascata. I numeri scaduti non scrivono una riga: il log dice quanti ne ha tolti.

**C. Cancellazione su richiesta**

- **Una sola classe** per il piano dei dialoghi, la transazione e il rifacimento dopo un ripristino (`ErasureService`): le frasi non possono dire altro da quello che si fa. **Il controllo dei blocchi sta nella transazione**: l'account `for update`, le iscrizioni `for update` e le loro
  convivenze `for share`, nell'ordine di ogni altra modifica di un'iscrizione; per il maestro, `Teachers.lockAndCheck` (lo stesso lock e le stesse regole di «Togli»: l'ultimo maestro, e l'affidatario di una convivenza non finita). Un test prova una richiesta che aspetta un ritiro non ancora salvato e poi lo trova.
- **Differenze dall'analisi**: il piano si chiama `planChild` e `planAccount` (non `plan(child)`); il rifacimento dopo un ripristino scrive `child-redo` e `account-redo`, senza id, perché la richiesta originale ha ancora il suo. **Una protezione in più**: se un account è rimasto per le letture (solo l'indirizzo) e la persona è
  rientrata e ha iscritto un bambino dopo la richiesta, il rifacimento non cancella quello che ha fatto dopo, ma solo quello che è più vecchio della richiesta (si guarda il momento della richiesta: vedi «Il rifacimento cancella il vecchio e tiene il nuovo»); senza, la notte dopo avrebbe cancellato i dati nuovi. Resta una cosa che non ho chiuso: le altre sessioni di un account che è rimasto per le letture restano
  dentro come un account vuoto (non c'è un'ora di creazione delle sessioni da confrontare con la richiesta); nessun dato è visibile.
- **Il rifacimento non cancella l'attività da maestro venuta dopo** (review di CodeRabbit sulla PR #8): un account rimasto per le letture può ricevere un invito da maestro, o accettarlo, senza iscrivere figli; `startedAgain` guardava solo le iscrizioni, e il rifacimento notturno avrebbe cancellato l'invito e la riga di `teacher`.
  Per saperlo serve un momento che non c'era: `teacher` aveva solo l'account e il nome, `teacher_invitation` solo l'indirizzo e la scadenza, e nessuna data che c'è già lo dice (`account.created_on` è dell'account, che c'era prima della richiesta; la scadenza dell'invito dipende dalla durata impostata, e `teacher` non ha niente).
  **Scelta**: `V8__teacher_moments.sql` aggiunge `teacher.created_at` e `teacher_invitation.invited_at`, `timestamptz not null` senza default (li scrive l'applicazione con il `Clock`: `Invitations.invite`, che a un nuovo invito lo rinnova con la scadenza, `Invitations.accept` e `Teachers.create`); le righe che c'erano prendono il momento della migrazione.
  È la sola cosa in più, con l'ora e non solo il giorno di `account.created_on` (lo stesso giorno la richiesta può venire prima o dopo di una riga di un backup), senza altri dati; scopo in `docs/02-modello-dati.md`. Una V8 e non una modifica di V7, perché V7 può essere già applicata su un database di sviluppo (il checksum non tornerebbe).
  La prima versione di questa correzione guardava il momento in `startedAgain` e saltava tutto il rifacimento se dopo l'ultima richiesta c'era un'iscrizione, una riga di `teacher` o un invito: la voce che segue la sostituisce, e `startedAgain` non c'è più.
- **Il rifacimento cancella il vecchio e tiene il nuovo** (seconda review di CodeRabbit sulla PR #8): saltare tutta la richiesta quando c'era qualcosa di nuovo lasciava anche i dati di prima che un backup aveva riportato (figli, iscrizioni, segnalazioni, riga di `teacher`), e l'account poteva restare in piedi perché il registro delle letture ne tiene l'indirizzo.
  Adesso `redo` passa a `eraseAccountIn` il momento dell'ultima richiesta (`since`) e **la stessa funzione della richiesta**, senza una seconda copia della logica, cancella solo quello che è nato prima:
  - le iscrizioni con `created_at` dopo la richiesta non si leggono nemmeno (non si classificano, non bloccano, non si cancellano), e un figlio che ne ha una resta attaccato all'account; le più vecchie vanno come nella richiesta (quelle che restano come prova perdono il legame con l'account);
  - le segnalazioni delle iscrizioni vecchie vanno sempre; il consenso dato dall'account si cancella solo se è di prima (`HealthNotes.removeConsentedBy(..., until)`, con `health_note.consent_at`);
  - la riga di `teacher` nata dopo la richiesta resta, e non si chiama `lockAndCheck` (non si toglie nessuno: né l'ultimo maestro né un affidatario); una più vecchia va via come con la richiesta, e quindi può anche bloccare (un `WARN` senza dati, decide il titolare); l'invito a quell'indirizzo si cancella solo se è più vecchio;
  - **l'account non si cancella se ha ancora qualcosa**: le letture, ma anche un'iscrizione o un figlio a suo nome, una riga di `teacher` (`on delete cascade` la porterebbe via in silenzio), un invito o un consenso. Per la richiesta della persona (`since` assente) non cambia niente.
  Le iscrizioni nate dopo la richiesta si trattano come il resto perché il ragionamento è lo stesso (nate dopo: della persona; nate prima: di un backup), e così non c'è più una condizione a parte per gli account con letture: il momento si guarda per ogni account. Per uno senza letture non cambia niente, perché un backup più vecchio della richiesta non ha righe nate dopo di lei. Se c'è solo il nuovo e nessun vecchio da cancellare, il rifacimento non scrive nel registro. **Il figlio non ha questo caso** (`child-redo` resta com'è): dopo la sua richiesta il figlio non c'è più o è staccato per sempre, quindi uno che è di nuovo di un account è tornato con un backup, intero.
- **Il profilo dice tutti i blocchi dell'account** (review di CodeRabbit sulla PR #8): un'iscrizione ritirata con presenze resta anche quando il figlio è staccato; se un maestro la rimette («Rimetti confermata») prima della fine della convivenza, la richiesta di cancellare l'account la trova come blocco (409), ma il piano contava solo i figli ancora attaccati e il profilo
  non diceva niente e metteva il bottone. Adesso `AccountPlan.blockers` è l'elenco intero di `classify`, lo stesso che la richiesta mette in `AccountErasure.Blocked`. **Una frase in più, da far vedere a chi cura il design**: «Iscrizioni» mostra in sola lettura l'iscrizione di un figlio staccato, quindi «ritira l'iscrizione» con il link sarebbe un vicolo cieco
  e «le iscrizioni sono chiuse» sarebbe falso; il blocco (`Blocker.detached`) dice «chiedi ai maestri di ritirare l’iscrizione di Luca alla «…»: un maestro l’ha rimessa dopo che avevi cancellato i dati di Luca.», senza link e anche a iscrizioni aperte. Un caso raro: un figlio staccato con un'iscrizione ritirata con presenze, rimessa durante la convivenza.
- **Un figlio che resta è staccato dall'account** (`child.account_id = null`) e l'iscrizione resta a nome del genitore, in sola lettura; dopo la cancellazione dell'account l'iscrizione perde anche il legame (`registration.account_id = null`) e mantiene l'accettazione con l'indirizzo copiato. Lo
  stesso `{id}` che non c'è più ma è nel registro risponde con il profilo e «Questi dati erano già stati cancellati.» (criterio 22); gli altri sono la 404.
- **Le proposte del design fuori dai criteri, approvate, ci sono**: la riga «Su carta» della scheda «Conservazione dei dati»; «Account cancellato.» anche per l'altro telefono e la seconda frase «Se ti serve, puoi rientrare…»; e le tre cose «dopo la data» (parte 3, sezione 5): dopo un anno dalla fine «Inserisci un’iscrizione» (anche da Arrivi) è la 404,
  e Iscrizioni e Arrivi hanno lo stato vuoto; dopo un mese dalla fine il modulo dal cartaceo non ha i campi delle segnalazioni, ma un avviso informativo, e non le scrive nemmeno se arrivano a mano; `…/correggi-segnalazioni` (GET e POST) risponde 303 al dettaglio con un avviso di attenzione, e «Aggiungi le segnalazioni» non c'è.

**D. Pagine**

- **«Cancella» e «Togli»** (vocabolario): «Cancella» è per sempre e riguarda dati personali; «Togli» si può rimediare. **«Account cancellato.» non ripete cosa resta**: l'ha detto il dialogo un attimo prima, e un avviso con le date su una pagina senza accesso porterebbe dati dell'iscrizione dove non c'è nessuno a leggerli; vale anche per l'altro telefono
  (la sessione si chiude e `/accedi` dice la stessa cosa, e non «Dopo un po’ che non usi Talità…»).
- **Il dialogo e le pagine** sono quelli del design: scheda «I tuoi dati» nel Profilo, bottone di pericolo in contorno, `erasureDialog` con le sezioni «Cancelliamo subito» e «Resta», avvisi con due paragrafi (`Alert` ha un `lead`, un'etichetta e un indirizzo opzionali), sola lettura con «Conservata fino al …» in «Iscrizioni», scheda «Conservazione dei dati»,
  segnalazioni cancellate (uguale per tutte, nessuna lettura), stati vuoti neutri di «Iscrizioni», «Arrivi» e delle tre stampe. Le due icone nuove sono `archive` e `shield-check`. Nella guida (`docs/design/README.md`): il pericolo in contorno (4.1), il dialogo con elenchi (4.8), le schede (4.4), la riga di un figlio (4.3), lo stato vuoto neutro
  (4.9), «Cancella» e «Togli», il tempo del verbo e le conferme con due frasi (6).
- **Un errore del server su un form del dialogo** è la pagina di errore dell'app, come per ogni form di una pagina (`app.js`: un 500 su una richiesta che cambia pagina la sostituisce): non è un messaggio a comparsa. Il messaggio a comparsa («Nessuna connessione», senza «Riprova») c'è per la rete assente, e un test e2e lo prova.
- **Dopo il QA (D1)**: i dialoghi si aprono dall'inizio, anche su un telefono piccolo. Il fuoco resta su «Annulla», in fondo, ma `app.js` rimette il pannello in cima (`scrollTop = 0` dopo `showModal()`, nel punto comune dei dialoghi), così titolo e «Cancelliamo subito» si leggono prima di «Resta» e dei bottoni; il lettore di schermo legge lo stesso il titolo, che è il nome del dialogo.
  Il motivo per cui un'iscrizione resta lo scrive un solo punto (`RetentionTexts.keptAs`): un'iscrizione ritirata resta «come registro della convivenza» nel dialogo, nell'avviso e nella riga della scheda di «Iscrizioni»; le altre «come prova dell'affidamento». Dopo la cancellazione delle segnalazioni, la scheda delle letture dice «Nessuno le ha lette.» (senza «ancora»).
- **Informativa**: i tempi della breve e della completa vengono da `RetentionTexts` (i periodi della policy), e il termine aperto di TALITA-5 («Da fissare con TALITA-7») non c'è più; il collegamento dal Profilo porta alla scheda `#per-quanto-tempo` nella stessa scheda del browser.

**E. Test**

- Ogni criterio ha il suo test: unitari (le date: 31 gennaio + un mese, 29 febbraio + un anno), Postgres vero con un `Clock` fisso (23:59 del 19 ottobre contro 00:30 del 20, il job con due thread, un lock tenuto da un'altra transazione, una regola che fallisce con un messaggio che porta un nome, un
  ripristino simulato con id esplicito), pagine (indirizzi provati con il genitore, un altro genitore, un maestro e senza accesso; le frasi dei dialoghi parola per parola; il log), schema (vincoli e chiavi) ed e2e su telefono e desktop con axe e a 320 px.
- **Test dei vecchi ticket cambiati**: gli schemi di V5 e V6 (il maestro può mancare, la cartacea senza accettazione), la scheda di una convivenza finita in «Iscrizioni» (finisce con «Conservata fino al …»), l'elenco delle migrazioni e l'informativa (il termine aperto non c'è più).
- **Axe non gira con JavaScript spento** (non può iniettarsi nella pagina): la pagina di conferma senza JavaScript si prova con le parole e con il form, non con axe.

**F. Cosa resta fuori (per dopo, con un ticket se serve)**: cancellazione su richiesta delle cartacee dalla pagina del maestro, promemoria per togliere i maestri che non partecipano più, esportazione dei dati, cambio d'indirizzo, eliminare una convivenza. Le camere (TALITA-11): una regola del job (un bean) e, se serve, un passo in
`ErasureService.deleteRegistrations`, l'unico punto che cancella le iscrizioni.

## 2026-10-29: scelte di TALITA-11

Camere: tenerne traccia nell'app. Analisi e design approvati da Matteo il 24/10/2026 («ok»), con le raccomandazioni delle domande 1-3 e la sua decisione sulla 4. **Il ticket non si spezza**: un branch e una PR, con cinque passi fatti come commit in quest'ordine:
schema e regole, pagine, stampa e Arrivi, conservazione, chiusura. Le camere non automatizzano niente: i maestri scelgono a mano, e l'app tiene traccia.

**Valori approvati** (domande dell'analisi)

- **Posti per notte: no.** Una camera per tutta la convivenza, e i posti si contano sulle persone che ci sono; la presenza accanto al nome dice a occhio chi dorme una notte sola. Per contarli notte per notte servirebbe sapere chi torna a casa la sera, che l'app non sa.
- **Maestri nelle camere**: gli affidatari compaiono fra chi non ha una camera, gli altri maestri si aggiungono da una camera (anche chi non è affidatario).
- **Chi vede le camere**: solo i maestri, nell'app e nella stampa «Camere», che si distrugge alla fine. Il genitore e la struttura non vedono niente.
- **Per quanto si tiene chi dorme dove: decisione di Matteo, non la raccomandazione.** «Le camere sono legate alla struttura, per cui si svuotano alla fine della convivenza»: chi dorme dove si cancella dal giorno dopo l'ultimo giorno (giorno di Roma, il job di TALITA-7 lo fa al primo giro di quel giorno), non un mese dopo come le segnalazioni.
  Le camere, con nome e posti, restano vuote per la copia dell'anno dopo. I testi del design e i mockup (`docs/design/TALITA-11/`) sono stati cambiati di conseguenza: dove dicevano «un mese dopo la fine» per le camere ora dicono «alla fine della convivenza».

**A. Schema**

- **`V9__rooms.sql`, non `V8`**: l'analisi diceva V8 perché TALITA-7 non era ancora sul ramo; TALITA-7 ha preso V7 (`retention`) e V8 (`teacher_moments`). Tre tabelle con le sole colonne dell'analisi (un test le fissa): `room`, `room_child` e `room_teacher`. Il nome è unico per convivenza senza contare maiuscole e spazi ai bordi (un indice su `lower(btrim(name))`).
- **Chiavi composte**: `registration` ha `unique (id, gathering_id)` solo per questo, e `room` ha `unique (id, gathering_id)`; `room_child` e `room_teacher` puntano a tutte e due con `(iscrizione, convivenza)` e `(camera, convivenza)`, così il database rifiuta un bambino in una camera di un'altra convivenza. La chiave di `room_child` è l'iscrizione (un bambino in una camera sola), quella di
  `room_teacher` è `(convivenza, maestro)`: un maestro in una camera per convivenza. Tutte e due vanno via in cascata con la camera, con l'iscrizione e con il maestro.
- **Una scelta fuori dall'analisi: `room.gathering_id` ha `on delete cascade`.** La convivenza non si cancella nell'app, ma i test la cancellano insieme alle iscrizioni (`GatheringSupport.reset`): con la cascata nessun helper dei test degli altri ticket ha bisogno di sapere che le camere esistono.
- Nel `check` delle regole di `retention_log` (V7) c'è `rooms`.

**B. Regole**

- **Una sola classe per le scritture** (`Rooms`) e una per i controlli (`RoomChecks`): nome da 1 a 50 caratteri su una riga (un a capo diventa uno spazio), posti da 1 a 50. **Il controllo sul sesso è una rete, come `PublicText`**: un elenco di parole nel codice (`maschi*`, `femmin*`, «bambina», «ragazze», «uomini», «donna», le inglesi `boys` e `girls`…) con il test unitario; «bambini» e
  «ragazzi» non ci sono di proposito (sono anche il plurale che dice figli, e «Bambini piccoli» dice un'età). Il nome di una persona («Camera di Paolo») non si riconosce: l'aiuto sotto il campo è l'unica difesa, e il messaggio non ripete la parola trovata.
- **Ogni scrittura è una transazione che prima blocca la convivenza `for share`** (come le iscrizioni) e controlla lì «finita» con il `Clock`: dal giorno dopo l'ultimo giorno ogni richiesta risponde 409 e non cambia niente. **Un bambino si mette in una camera dopo aver letto la sua iscrizione `for share`**, e il ritiro la blocca `for update` e toglie il bambino
  dalla camera **nella stessa transazione**: la camera o è tolta dal ritiro o non nasce (due test con due transazioni, nei due ordini). Per non far dipendere `Registrations` da `talita.room` il ritiro chiama un'interfaccia di `talita.registration` (`WithdrawalListener`), implementata da `RoomWithdrawal` in `talita.room`, che ha in mano solo la transazione
  (se avesse bisogno di `Registrations` ci sarebbe un giro fra i bean). La scheda «Camere» del dettaglio legge i conteggi da un'interfaccia di `talita.gathering` (`RoomSummaries`), come `RegistrationUsage`.
- **Due maestri insieme**: la scelta è `insert … on conflict do update`; due scelte per lo stesso bambino lasciano una riga e **nessuno riceve un errore**: la risposta dice dov'è adesso («Davide Costa è in Stanza azzurra. Prima era in Camera 2.») e legge il database dopo la scrittura. Due maestri che scrivono lo stesso nome insieme: la seconda richiesta trova l'indice unico e vede
  l'errore del campo. La copia delle camere usa `on conflict do nothing`: due copie insieme lasciano un solo insieme, e la seconda risponde «Ci sono già delle camere» (`NotEmpty`) e non «copiate 0»: una convivenza precedente ha almeno una camera, quindi zero righe inserite vuol dire che le ha scritte l'altra copia (correzione dopo la review di CodeRabbit).
- **Togliere una camera già tolta è «stato attuale» (200), una camera che non c'è o è di un'altra convivenza è 404**: le due cose non si distinguono guardando solo la tabella, e i numeri delle camere sono una colonna identity che non si riusa, quindi un numero che la sequenza ha già dato e che non c'è più è una camera tolta da un altro maestro.

**C. Stati e cancellazione**

- **Finita** è «non bozza e ultimo giorno passato» (`GatheringInfo.over`), come per il resto. Dal giorno dopo l'ultimo giorno la pagina non ha azioni. **Le persone si vedono finché il job non le ha cancellate** (nelle ore fra la mezzanotte e le 4:15, o se un giro è fallito); poi la pagina dice «Chi dormiva dove è stato cancellato il 20 settembre 2027, alla fine della convivenza.» e
  «Le camere restano, senza nomi». Il criterio per dirlo è nei dati (finita, con almeno una camera e nessuno in nessuna camera, `RoomBoard.peopleDeleted`): una convivenza con camere in cui nessuno è mai stato messo dice la stessa frase, perché non c'è modo di distinguerla (e non c'è niente da perdere). **Una convivenza finita senza camere non la dice**: non c'era niente da cancellare né da copiare, e la pagina (e la stampa) dicono solo che è finita (E, difetto del QA sul criterio 13).
  Il dettaglio della convivenza («Conservazione dei dati») dice invece «È stato cancellato il …» dal giorno della data, come le altre righe di TALITA-7, qualunque cosa abbia fatto il job; **tranne** in una convivenza finita senza camere, dove la riga non c'è (E).
- **La regola `rooms`** (`RoomsRule`, `@Order(15)`: dopo le segnalazioni e prima delle iscrizioni) cancella `room_child` e `room_teacher` delle convivenze non bozza il cui `RetentionPolicy.roomsExpired` è vero; la data è `finishedOn(ultimo giorno) + rooms`, con `rooms = Period.ZERO` nella policy di prodotto. **Il periodo c'è comunque**, così i testi
  (`RetentionTexts.roomsWhen`: «alla fine della convivenza», o «un mese dopo la fine della convivenza» con un altro periodo) seguono la policy e il numero è scritto in un posto solo. Una **bozza non si tocca** (come per ogni regola); il registro ha la riga `rooms` solo se la regola ha cancellato qualcosa, e il log dice solo il numero.
- **La cancellazione dei dati di un figlio** toglie subito dalle camere le iscrizioni che restano (`ErasureService.removeFromRooms`: quelle che vanno via portano via la camera con la cascata); il maestro tolto dai maestri o con l'account cancellato esce dalle camere con la cascata della riga di `teacher`.

**D. Pagine**

- **La pagina `/convivenza/{id}/camere`** (solo maestri: la convivenza è già nella regola di TALITA-3) con il blocco `#camere-contenuto` che ogni azione sostituisce intero (htmx), riepilogo e avvisi dei posti dentro, e **un solo messaggio nel posto toccato** (`Spot`: la riga del bambino per «Metti», la camera da cui parte per «Sposta» e «Togli dalla camera»,
  la camera per «Aggiungi un maestro», in cima per copia e «Togli la camera»), con la stessa frase nella regione `#esito`. **Il select non parte da solo**: due tocchi, scelta e «Metti»/«Sposta». Senza JavaScript ogni azione è un `POST` che risponde 303 alla pagina (con il messaggio letto una volta) o, se non è andata bene, la pagina intera.
- **Gli indirizzi**: la convivenza è nell'indirizzo, la persona (`b12`, `m7`) e la camera di «Metti» e di «Aggiungi un maestro» sono nel corpo; **il numero di una camera è nell'indirizzo solo nelle pagine del suo modulo e della sua rimozione** (`/camere/{id}/modifica`, `/camere/{id}/togli`), come nel design: l'analisi diceva «mai nell'indirizzo», ma una camera è la casa e non una persona, e le due pagine
  sono un GET. Mai il nome di nessuno.
- **`app.js`**: dopo la sostituzione di un blocco il fuoco va al primo campo sbagliato o al primo messaggio con `preventScroll` se l'elemento è già in vista (tenendo conto delle barre del telefono), come dice la guida; altrimenti scorre.
- **La stampa** (`/camere/stampa`): una pagina intera con il bottone che stampa, come quelle di Arrivi; ogni camera è un blocco (`break-inside-avoid`), «Senza camera» si può spezzare, su due colonne, con le righe intere. Provata con Chromium (PDF sotto una cartella temporanea, mai nel repo); Safari su iPhone lo prova Matteo prima del rilascio.
- **La scheda del bambino di Arrivi** ha la scheda «Camera» subito sotto «Giorni» (`RoomLookup`, un servizio di sola lettura); le liste, il registro, l'elenco per la struttura e il foglio per i maestri non cambiano.
- **Informativa** (due frasi che il design non aveva, in `registration/informativa.jte`): fra i dati «la camera in cui dorme ogni bambino, che non dice mai il sesso né il perché di una scelta» e, fra chi vede i dati, che la vedono solo i maestri; più la riga «Chi dorme in quale camera» nella scheda «Per quanto tempo», che il design aveva.
- Le icone: `bed-double` (guida 2.8). Il componente `field.jte` ha due parametri in più (`inputmode`, `width`) per i posti letto.

**E. Dove il design taceva, e differenze dall'analisi**

- **La presenza accanto al nome** è `Sab 18 · Dom 19` con il punto fra i giorni, come nel criterio 6 e nei mockup, e non `Sab 18, Dom 19` come le liste di TALITA-5 (`RegistrationFormat.presenceShort`): il criterio dice «come TALITA-5» ma scrive il punto; per i pranzi `Ven 17 · Sab 18 · pranzo Dom 19`.
- **Il messaggio di «Sposta» non dice «Prima era in…»**: sta già nella camera da cui la persona parte, e lo direbbe due volte; quello di «Metti» e di «Aggiungi un maestro» sì, quando un altro l'aveva già messa in una camera. Sul disegno la seconda riga è un secondo paragrafo; qui è la stessa frase (un solo paragrafo).
- **Messaggi che il design non ha**: «Ci sono già delle camere: non ho copiato niente.» (una copia a mano con camere già scritte), «Non c'è una convivenza precedente con delle camere.» e, in una convivenza senza bambini da mettere, «I bambini compaiono qui quando i genitori li iscrivono.» (vale anche per la bozza, che il design aveva).
  Una convivenza di un giorno senza camere non ha la scheda nel dettaglio; con una camera sì. Se nessun bambino è ancora iscritto la scheda non dice «Tutti hanno una camera».
- **Dopo la fine, senza camere, la scheda «Camere» non c'è** (review di CodeRabbit, commento 4416550991): come per una convivenza di un giorno, la scheda serve a scrivere o a vedere le camere, e dopo l'ultimo giorno la pagina non lascia aggiungerne (criterio 13): una riga «Scrivi le camere · Nessuna camera per ora.» porterebbe a una pagina che dice «La convivenza è finita: le camere non si cambiano più.». Non c'è un testo neutro («Vedi le camere · Nessuna camera») perché non porterebbe a niente da vedere. La pagina resta raggiungibile dall'indirizzo, senza azioni, come per ogni convivenza finita. Una convivenza finita **con** camere ha la scheda come prima («1 camera · 4 posti», solo la casa).
- **Finita e senza camere: la pagina dice che è finita** (difetto D1 del QA, criterio 13): in alto «La convivenza è finita: le camere non si cambiano più.», senza azioni, e lo stato vuoto non invita a scrivere camere (nessuno può più) né offre la copia: titolo «Nessuna camera» e sotto «In questa convivenza non sono state scritte camere.». Prima la regola «finita e nessuno in nessuna camera» era vera anche con zero camere, e la pagina diceva «Chi dormiva dove è stato cancellato…» e «le puoi copiare nella convivenza dell’anno dopo», frasi false.
  Lo stesso per la stampa dallo stesso indirizzo: «Nessuna camera da stampare» con la stessa frase (non «Quando scrivi le camere, le trovi qui da stampare.»). Lo stesso per la scheda del bambino in Arrivi (`RoomLookup`, stessa condizione di `RoomBoard.peopleDeleted`): finita e senza camere dice «Senza camera», come per ogni bambino che non è in una camera (criterio 15); con camere e nessuno dentro dice «Chi dormiva dove è stato cancellato il …».
- **Solo pranzo e senza camera: in Arrivi non c'è la scheda «Camera»** (review di CodeRabbit, commento 4417877102): la pagina «Camere» non elenca chi viene solo a pranzo (criterio 6), e «Senza camera» con «Vai alle camere» avrebbe portato a un elenco dove il bambino non c'è. `RoomLookup.cardOf` ora riceve l'iscrizione e decide con la regola della pagina (`RoomBoard.comesAtNight`, scritta una volta sola): prima legge la camera, e se non c'è e il bambino non dorme lì non dà la scheda. Chi aveva una camera e poi è passato a solo pranzo la tiene e la vede (criterio 12: solo il ritiro la toglie). Dopo la fine, con le camere svuotate, a chi veniva solo a pranzo la scheda non dice nemmeno «Chi dormiva dove è stato cancellato…»: lì non dormiva. Test in `RoomCardTests`.
- **Finita e senza camere: nel dettaglio manca la riga «Chi dorme dove» di «Conservazione dei dati»** (nota del QA, commento 10983, stesso tipo di frase falsa del difetto D1): con zero camere la riga diceva «È stato cancellato il …» e «Le camere restano, senza nomi, per copiarle l'anno dopo», e non era stato cancellato né restava niente. **Scelta: togliere la riga, non riscriverla.** Un testo nuovo («Non c'erano camere») avrebbe detto di nuovo qualcosa su camere che non ci sono, e la scheda elenca *quando si cancella* ogni dato, non cosa non è mai esistito; la pagina «Camere», la stampa e la scheda di Arrivi per la stessa convivenza dicono già solo che è finita, e la scheda «Camere» del dettaglio, nello stesso caso, manca (`roomsCard`). La condizione è la stessa di `RoomBoard.peopleDeleted` letta al contrario: finita e zero camere (`RoomSummary.rooms`, che `GatheringPresenter` legge una volta sola per la scheda «Camere» e per questa). Una convivenza **non finita** e senza camere ha la riga («Si cancella il …, quando le camere si svuotano»): i maestri possono ancora scriverle, e la riga dice cosa succederà. `RetentionTexts` non cambia: i testi seguono la policy come prima. Test in `RoomRetentionTests`.
- **Camere e Menù nel dettaglio** (merge con TALITA-12): le due schede stanno dopo «Iscrizioni» e prima di «Quando e dove», in quest'ordine: «Camere», «Menù». I due mockup le mettevano tutte e due nello stesso posto, ognuno senza l'altra; la scheda delle camere sta più vicina alle iscrizioni perché ne usa i bambini. In Arrivi la scheda «Camera» è nella scheda del bambino e «Menù» è il collegamento della pagina, e non si toccano.
- **«Togli» una camera che si è svuotata nel frattempo**: la pagina di conferma senza JavaScript, per zero persone, dice «Nessuno ci dorme.» invece di «Le 0 persone…», perché lo zero va in parole (guida, «Zero») e per una persona o più il testo è quello di prima. Succede solo se un altro maestro toglie le persone fra la pagina delle camere e il tocco su «Togli» (review di CodeRabbit, commento 4416551008).
- **Il numero «Senza camera»** nel titolo conta bambini e affidatari insieme (come il design) e non c'è se è zero; «Bambini senza camera» del riepilogo conta solo i bambini.
- **Il peso**: con 35 bambini e 10 camere la pagina è circa 190 KB di markup (circa 10 KB compressi), più dei circa 80 KB che il design stimava con il suo CSS dei mockup: le classi di Tailwind sono più lunghe e ogni riga ha il suo select. L'app non comprime ancora le risposte (lo fa il proxy, TALITA-8). Se in prova sul telefono con poco campo pesa, si passa a risposte a pezzi
  (`hx-swap-oob`) senza cambiare i testi, come dice il design.
- **Vecchie convivenze**: «Copia le camere di…» offre la convivenza più recente che comincia prima di questa e ha camere.

**F. Test**

- Ogni criterio ha il suo test (`t11 cNN …`): unitari (controlli, parole sul sesso, formati, date della policy), schema su Postgres vero (colonne, chiavi composte, cascata, indice del nome, due transazioni), servizi (anche con due thread: scelte insieme, scelta e ritiro nei due ordini, due copie), pagine (ogni indirizzo con il genitore A, con M e senza accesso; il log; il markup), il job con un `Clock` fisso, la stampa e la scheda di Arrivi, ed e2e
  su telefono e desktop con axe, a 320 px, con rete assente, senza JavaScript, con la convivenza che finisce a pagina aperta e con il PDF di Chromium.
- **Test dei vecchi ticket cambiati**: l'elenco delle migrazioni (V9), l'ordine delle regole del job (`rooms` fra `notes` e `registrations`) e i titoli delle schede del bambino di Arrivi (c'è «Camera» dopo «Giorni»).

**G. Cosa resta fuori (per dopo, con un ticket se serve)**: posti per notte, piani e «un adulto per piano», richieste dei genitori (fratelli o amici insieme), cartelli per le porte e piantina (i nomi sulle porte li legge chiunque passi), trascinamento, esportazione in file. Mai: il sesso, il perché di una scelta, note libere, dati dei bambini verso un'IA esterna, nemmeno con le sigle.

## 2026-10-29: scelte di TALITA-12

Cucina e menù, nella versione ridotta. **Decisione di Matteo, 24/10/2026**: «Keep it simple per ora mettiamolo solo come caricamento di un file per averlo sempre disponibile». Per ora TALITA-12 è **solo il file del menù della convivenza**: un maestro lo carica, lo sostituisce e lo toglie, i maestri lo scaricano. Il resto della bozza originale (menù per pasto, coperti calcolati dalle presenze, una vista per la cucina sulle segnalazioni, stampe per i tavoli) resta per un ticket futuro, con l'analisi lunga (commento 10942) come punto di partenza; **l'analisi lunga e il design vecchio (commenti 10931-10935) non valgono per questo ticket**. Approvazione di Matteo, 24/10/2026 («ok», commento 10952): analisi ridotta e design vanno bene, con le raccomandazioni delle due domande aperte: **il menù lo vedono solo i maestri** (niente genitori e niente pagina informativa) e **niente «copia il menù dell'anno prima»** (si scarica dalla convivenza vecchia e si carica nella nuova: il menù cambia ogni anno). Un branch e una PR, con quattro passi fatti come commit in quest'ordine: schema e regole del file, pagina e scheda, scarico e permessi, chiusura. I mockup sono in `docs/design/TALITA-12/`.

**L'eccezione a «niente documenti caricati»**

- **La regola resta**: «documenti caricati» è ancora fra i «Mai» di `docs/02-modello-dati.md`. Le manleve firmate, gli elenchi, i registri e le schede per la struttura si tengono fuori dall'app, e i documenti veri delle convivenze non si aprono nelle sessioni (regola 1 di `CLAUDE.md`).
- **L'eccezione è stretta e riguarda una cosa sola**: il file del menù. Un file per convivenza, che **non deve contenere dati personali**, visto, caricato, scaricato e tolto **solo dai maestri**, scaricato come file e mai mostrato nell'app. L'iscrizione continua a essere la manleva, senza firme né documenti caricati (principio di design).
- **Il rischio è il contenuto**, che l'app non legge (niente parser di PDF o di immagini: sarebbero superficie d'attacco per un file che nessuno guarda) e quindi non controlla: un nome accanto a un piatto, un'allergia, l'elenco dei bambini, una manleva scelta per sbaglio dal telefono. Le difese sono cinque: l'**avviso** sopra il campo («Nel file niente nomi, allergie o altri dati dei bambini: le allergie stanno nelle segnalazioni.», un avviso e non una riga d'aiuto, perché è l'unica difesa dell'app sul contenuto), **solo i maestri**, **mai nel log** (nemmeno il nome del file), **mai sulla pagina pubblica né nelle pagine dei genitori**, e **«Togli»**, che lo cancella subito dal database. Restano le copie scaricate nei telefoni, da cancellare a mano, e i backup, che lo perdono con il loro giro (TALITA-8). Un'allergia con il nome è un dato sanitario fuori dalle segnalazioni (regola 4): si toglie subito e si avvisa Matteo, che come titolare valuta se serve altro. Un PDF può portare l'autore e una foto il luogo dello scatto: l'app non li legge e non li toglie (servirebbe una libreria o riscrivere il file).

**Il file nel database, con un limite solo**

- **`V10__menu.sql`** (`gathering_menu`): una riga per convivenza (`gathering_id` è la chiave, con la cascata), `file_name` (da 1 a 104 caratteri, senza caratteri di controllo), `media_type` (`application/pdf`, `image/jpeg` o `image/png`), `content` (`bytea`, da 1 byte a 10 MB) e `uploaded_at`. Nessun dato personale, e chi l'ha caricato non si salva: non serve. **Differenza dall'analisi**: la migrazione è la V10 e non la V9, perché la V9 è di TALITA-11 (camere), sviluppato in parallelo; Flyway accetta il buco, e quando i due ticket sono su `main` i numeri sono V9 e V10 come previsto. Nel database e non su disco: l'immagine del container più il dump bastano ancora (stack portabile) e il menù entra nei backup cifrati di TALITA-8. `content` ha `storage external`: un PDF e un JPEG sono già compressi.
- **10 MB sono una costante sola**, `MenuFile.MAX_BYTES`: la usano il controllo, l'aiuto sotto il campo, l'errore («Il file è troppo grande: al massimo 10 MB.») e, scritto come 10485760 perché SQL non legge Kotlin, il vincolo `gathering_menu_content_size`; un test (`t12 c12`) verifica che vadano d'accordo, con un file di esattamente 10 MB che entra e uno di 10 MB più un byte che no.
- **Un solo pacchetto**: `talita.gathering` (`MenuFile` senza database né server, `GatheringMenus` con jOOQ, `MenuController`, `MenuPresenter`). Arrivi (`talita.checkin`) chiede a `MenuPresenter` se c'è un menù. Glossario: menù `menu`, file del menù `menu file`.
- **Il tipo si riconosce dai primi byte** (`%PDF-`, `FF D8 FF`, `89 50 4E 47 0D 0A 1A 0A`), mai dal nome né dal `Content-Type` del browser: una pagina con uno script chiamata `menu.pdf`, un SVG, un HEIC o un documento Word si rifiutano; un PNG chiamato `menu.pdf` si salva come PNG (`menu.png`). **Il controllo della dimensione viene prima di quello del tipo**: un file troppo grande lo è qualunque cosa sia, e non si legge. Il nome che si salva è l'ultima parte (dopo `/` e `\`), in NFC, senza caratteri di controllo né di direzione del testo (U+202E e simili) né altri caratteri invisibili (la categoria «format»), senza spazi ai bordi, al massimo 100 caratteri più l'estensione del tipo; se non resta niente, `menu`. Si mostra sempre come testo.
- **Scrivere il menù è un solo statement** (`insert … on conflict (gathering_id) do update`): due maestri che caricano insieme lasciano una riga con uno dei due file intero e nessun errore; un caricamento che si interrompe lascia il menù di prima. «Togli» su un menù già tolto da un altro maestro è la stessa conferma, senza errore. La scheda e Arrivi leggono nome, tipo, dimensione (`octet_length`, calcolata dal database) e data, mai il contenuto.

**Il form, lo scarico e il contenitore**

- **Il form è una pagina intera, fuori da htmx** (`hx-boost="false"`): il limite di 20 secondi di htmx taglierebbe un caricamento lento dal telefono. `multipart/form-data`, con il codice CSRF nel corpo, funziona senza JavaScript. La pagina del menù (`/convivenza/{id}/menu`) è una sola per caricare e sostituire; gli errori stanno sempre sotto il campo, con il fuoco sul campo (`autofocus`: la risposta è una pagina e `app.js` sposta il fuoco solo dopo uno scambio di htmx). **Il feedback mentre il file parte** (`data-carica`, una decina di righe di `app.js`: «Caricamento…», il bottone spento, la pagina attenuata) è nel design anche se non è un criterio: un test e2e con la risposta trattenuta lo prova.
- **Lo scarico è sempre `attachment`**, con il nome in `filename` (una copia in ASCII per i client che non conoscono l'altro) e in `filename*` (UTF-8), `X-Content-Type-Options: nosniff` e una `Content-Security-Policy: default-src 'none'; sandbox` **al posto** di quella delle pagine (Spring Security scrive la sua solo se la risposta non ne ha già una: un test controlla che l'intestazione sia una). Il `Cache-Control` resta quello di sempre (`no-store`). L'indirizzo non porta il nome del file. Il file non si apre mai sulla nostra origine; aprirlo `inline` e isolarlo con la `sandbox` avrebbe tolto a Chrome il suo visore PDF. Il costo è un tocco in più e una copia nei telefoni dei maestri, accettabile perché il file non ha dati personali. **La `sandbox` non impedisce lo scarico**: provato con Chromium (l'evento di download, nome e byte del file); se un browser lo rifiutasse, si terrebbe `default-src 'none'` e si toglierebbe `sandbox`.
- **Il contenitore** (`application.yaml`): `spring.servlet.multipart.max-file-size` e `max-request-size` a 20 MB (prima valevano quelli di Spring, 1 e 10 MB) e `server.tomcat.max-swallow-size` a 100 MB. Il limite di 10 MB lo controlla l'app; il contenitore prende fino a 20 MB così un file troppo grande per l'app riceve una risposta chiara (422, con la pagina).
- **Oltre i 20 MB: differenza dall'analisi, trovata con il server vero.** L'analisi pensava a un attributo di Tomcat (`org.apache.catalina.parameter_parse_failed_reason`) letto da `AccessHandler`, che avrebbe mandato la persona alla pagina del menù invece che alla home. Con Tomcat 11 (11.0.24) non è così: `getParameter`, che il filtro del codice CSRF di Spring Security chiama per primo, **lancia** un'eccezione (`InvalidParameterException`, causata da una `SizeException`); non arriva a nessun gestore di accesso, attraversa la catena e la risposta è una 413 con la pagina «Pagina non trovata». La soluzione è `TooLargeUploadFilter` (`talita.ui`), messo **prima** di `CsrfFilter` solo per gli indirizzi dei form con un file (`TooLargeUpload.forms`, un elenco solo: chi aggiunge un form con un file aggiunge qui il suo indirizzo): prende l'eccezione della dimensione, e solo quella, e risponde 303 alla stessa pagina, lasciando in sessione che il file era troppo grande; la pagina lo legge una volta sola e scrive lo stesso errore, con lo stesso aspetto, sotto il campo (un errore, un solo aspetto, e quindi una sola prova). **Il corpo si legge prima dei permessi** (il codice CSRF viene dal corpo): il limite vale anche per chi riceve la 403, che dopo il 303 trova la sua 403; chi non ha accesso va a `/accedi` dalla pagina del form, e per lui non si crea nessuna sessione. Si prova con il server vero e un client HTTP (25 MB, 20 MB, 15 MB, 60 MB) e nel browser con `FilePayload`, non con MockMvc (che non ha Tomcat).
- **Il log** (INFO e oltre): `Menu saved: gathering 12, application/pdf, 245760 bytes.`, `Menu refused: …` (con il motivo: nessun file, troppo grande, non è un PDF, un JPEG o un PNG), `Menu downloaded: …` e `Menu removed: …`; un file oltre i 20 MB dice solo la dimensione e l'indirizzo. Mai il nome né il contenuto del file.

**Pagine**

- **La scheda «Menù»** sta nel dettaglio della convivenza, dopo «Iscrizioni» e prima di «Quando e dove», in ogni stato (bozza, aperta, chiusa, finita), senza avvisi di stato; con il file, «Scarica» è secondario (il dettaglio ha già un solo primario), «Sostituisci» e «Togli» sono di testo; non c'è anteprima né miniatura, il bottone dice «Scarica» e mai «Apri». Il dialogo «Togliere il menù?» (`dialogo-togli-menu`) è un secondo dialogo, con un altro id, accanto a quello dei passi dello stato; non dice il nome del file e senza JavaScript è la pagina di conferma `/convivenza/{id}/menu/togli`. La scheda sta in un template incluso (`gathering/menuCard.jte`), con il suo dialogo accanto.
- **«Menù» in Arrivi**: una scheda sotto «Da stampare» con una riga (`utensils`, «Scarica il file · PDF · 240 KB», e `download` al posto della freccia), fuori da htmx. **Scelta dove il design taceva**: la scheda c'è anche quando Arrivi non ha ancora iscrizioni (lo stato vuoto), perché il criterio 9 dice «la sua convivenza con un menù» e non «con una lista»; con la sola bozza Arrivi non ha liste e non cambia. Senza menù la scheda non c'è.
- **Come si scrivono dimensione e data** (una funzione sola, con i suoi test): KB interi sotto 1 MB (almeno «1 KB»), da 1 MB in MB con una cifra decimale se serve («1,5 MB», «10 MB»), con 1 KB = 1.024 byte come il limite; **una dimensione da 1000 KB in su si dice in MB** («1 MB», non «1.023 KB», che si leggerebbe come mille e ventitré e come uno e ventitré: scelta dove il design taceva). La data è «3 settembre alle 21:40» (ora di Roma), con l'anno solo se non è quello di oggi.
- **Le icone nuove** sono `upload`, `download`, `image` e `utensils` (nella guida e in `static/icons/README.txt`); `linkButton` e `listLink` hanno `boost=false` per i collegamenti che salvano un file.

**Cosa non c'è e cosa resta**

- **Fuori** (per un ticket futuro): pasti e menù per pasto, coperti, vista per la cucina sulle segnalazioni («un pasto senza glutine» senza il nome del bambino), stampe per la cucina e per i tavoli, più file o versioni, anteprima dentro l'app, lettura del contenuto, pulizia dei metadati, foto ridimensionate, altri tipi (Word, HEIC, SVG), un controllo della dimensione sul telefono prima dell'invio (con poco campo un file da 12 MB parte e viene rifiutato solo alla fine). Nessuna modifica a TALITA-5, 6 e 7: la scheda «Conservazione dei dati» non cambia (il menù non è un dato personale: resta con la convivenza finché un maestro non lo toglie o lo sostituisce, come le vecchie convivenze).
- **Per TALITA-8** (commento 10944): il proxy davanti all'app deve lasciar passare richieste di almeno 20 MB (nginx, senza configurazione, si ferma a 1 MB).
- **Da provare a mano prima del rilascio** (Matteo): Safari su iPhone (scaricare e aprire il PDF, caricare una foto dalla libreria). La prova automatica usa Chromium.
- **Test**: ogni criterio ha il suo (`t12 cNN`): unitari (tipo, nome, limite, dimensione e data, il filtro), Testcontainers con MockMvc (pagine, permessi, log, schema), il server vero con un client HTTP (i file oltre i 20 MB) ed e2e su telefono e desktop con `FilePayload` (carica, scheda, scarica con nome e byte del download, sostituisci, togli, errori, Arrivi, 320 px, axe).

## 2026-10-29: scelte di TALITA-13

Solleciti via email a chi non si è ancora iscritto. Nel codice e nei documenti si chiamano **promemoria** (`talita.reminder`; glossario: promemoria `reminder`, tipi `maybe` e `notice`, invio `reminder_batch`, stop, avviso `notice`). Un branch e una PR, cinque passi fatti come commit in quest'ordine: schema e posta, destinatari e testi, invio dei maestri, consenso e stop, chiusura (permessi, cancellazione, documenti, guida, e2e). I mockup sono in `docs/design/TALITA-13/`.

**Le decisioni di Matteo (24/10/2026)**

- **Approvazione** (commento 10953, «ok»): analisi e design vanno bene con la modifica che segue; valgono le raccomandazioni delle quattro domande. **Domanda 1**: due tipi, «in forse» e «avviso»; mai account vuoti (un account lo crea chiunque, e la mail porterebbe il titolo e le date che il codice della pagina informativa protegge), mai indirizzi da fuori. **Domanda 2**: scopo nuovo dell'email «promemoria delle iscrizioni»; base 6.1.b per «in forse» e consenso (6.1.a) per l'avviso, da far verificare prima del rilascio (`docs/03-privacy.md`). **Domanda 3**: invio manuale, un bottone per tipo, al più uno per tipo ogni 7 giorni; niente invii a tempo né all'apertura delle iscrizioni, perché una mail partita per un tocco sbagliato non si ritira. **Domanda 4**: quota separata di 40 promemoria ogni 24 ore. Il ticket va dopo TALITA-7; in produzione serve TALITA-9 (dominio verificato in Mailjet).
- **Il promemoria «in forse» invita solo a confermare** (commento 10950, vincolante per sviluppo e QA). Le sue parole: «l'obiettivo è di far partecipare più bambini possibili, quindi le opzioni sono "iscrivilo" o "ci penso ancora un po'"». La mail ha due opzioni: **«Conferma l'iscrizione»**, il collegamento a `/iscrizioni` (dove dopo l'accesso si porta l'iscrizione a «Confermata»), e **«Ci penso ancora un po'»**, una frase senza collegamento che dice che non serve fare niente (l'iscrizione resta in forse finché le iscrizioni sono aperte). **Niente invito a ritirare e nessun collegamento per farlo**: il ritiro resta nelle pagine di TALITA-5, come prima, e un test (`t13 c08`) controlla che il testo non contenga «ritira» né «ritirare». «Iscrivilo» è diventato «Conferma l'iscrizione» perché la mail non dice il numero dei figli né il loro sesso. Il dialogo dei maestri dice «riceveranno un invito a confermare l'iscrizione» e la scheda dice «riceve un invito a confermarla». Dove analisi, design e mockup dicevano «confermarla o ritirarla», vale questa decisione: i mockup (la mail, il blocco «in forse», il dialogo, l'informativa) sono stati aggiornati.

**Schema e posta (passo 1)**

- **`V11__reminders.sql`** (e non la V10 dell'analisi: V9 e V10 sono di TALITA-11 e 12, sviluppati in parallelo; Flyway accetta il buco, e quando i tre ticket sono su `main` i numeri sono V9, V10 e V11: con l'unione di `main` nel branch l'elenco è V1-V11 in ordine). In `account`: `notice_consent_at` (il consenso all'avviso, con data e ora), `reminders_off_at` (lo stop) e `reminder_code` (16 caratteri base64url da 96 bit, unico, con il vincolo del formato), più il vincolo che consenso e stop **non ci siano insieme**: chi smette perde il consenso nella stessa istruzione, e chi vuole l'avviso dopo aver ripreso lo chiede di nuovo. Il tipo `reminder_kind` e la tabella `reminder_batch` (convivenza con `on delete cascade`, come le camere e il menù: una convivenza non si cancella, la cascata è solo l'ordine dei test; tipo, momento, `recipients >= 1`, `failed` fra 0 e `recipients`) con l'indice `(gathering_id, kind, sent_at desc)`. Il registro non ha destinatari né maestro: niente dati personali. L'applicazione non scrive mai una riga se non è partita almeno una mail, ma il vincolo è quello dell'analisi.
- **`Mailer.sendAll`** manda un elenco in **una sola connessione SMTP** (`JavaMailSender.send(vararg)`: 40 mail restano sotto i 20 secondi di htmx), con un **esito per ogni mail**: la libreria dice quali messaggi sono falliti (`MailSendException.failedMessages`), e le altre sono partite. Un indirizzo che non si può costruire è un fallimento di quella mail sola. `OutgoingMail` porta l'indirizzo per smettere (`unsubscribe`), che `Mailer` scrive in `List-Unsubscribe: <…>`; non è il «one click» dell'RFC 8058, perché la pagina chiede il tocco (stessa ragione di «Conferma l'accesso»). I timeout restano quelli di TALITA-3. Il log dice quante mail non sono partite e il tipo dell'eccezione, mai l'indirizzo.
- **Due conti** (`MailKind`: `ACCESS` 150, `REMINDER` 40): `tryAcquire(kind, count)` è tutto o niente, `remaining(kind)` dice quanti ne restano, e le mail che non partono restituiscono i posti. Le firme senza tipo restano quelle di prima (il conto dei link). Insieme 190, sotto le 200 al giorno di Mailjet gratuito.
- **Il conto dei promemoria è in memoria, come quello dei link** (la scelta di TALITA-3, scritta nel commento di `MailQuota`: a questa scala basta per fermare un ciclo impazzito o chi chiede link in massa; CodeRabbit, PR 11, commento 4418407611, chiedeva di persisterlo e non si fa). Dopo un riavvio i due conti ripartono da zero, ma per i promemoria c'è in più la regola dei 7 giorni (168 ore), che **sta nel database** (`reminder_batch`) e un riavvio non la tocca: per ogni convivenza e tipo parte al massimo un invio a settimana. **I tetti di 40 e di 190 valgono fra due riavvii, non attraverso un riavvio**: nessuna garanzia dopo che l'applicazione riparte. **Il caso peggiore**: l'attesa di 168 ore vale per convivenza e tipo, non per tutte le mail, quindi dopo un riavvio può partire un invio in più per ogni convivenza aperta e per ogni tipo, di poche decine di mail ciascuno (le due liste di una stessa convivenza non hanno persone in comune: chi è «in forse» non è nell'«avviso»). A questa scala, una convivenza all'anno, lo accettiamo, e la scelta del conto in memoria non cambia (CodeRabbit, commento 4423066696).

**Chi riceve (passo 2)**

- **Una classe sola** (`Reminders.recipients`) decide i destinatari, e i conteggi dei maestri sono le stesse persone. «In forse»: gli account con almeno un'iscrizione `maybe` a quella convivenza (una mail anche con due figli in forse; il cartaceo non ha un account). «Avviso»: gli account con un figlio in `child.account_id`, con il consenso e **senza nessuna iscrizione a quella convivenza, nemmeno ritirata**. Mai chi ha smesso, mai account vuoti, mai inviti. Chi si ritira o conferma dopo il calcolo riceve la mail già partita: «dall'invio dopo la persona non c'è più».
- **I testi** (`ReminderMails`) sono nel codice, solo testo, con le parole del design e la decisione del 24/10. L'oggetto normalizza gli spazi del titolo (un titolo con un a capo non rompe l'intestazione).

**L'invio dei maestri (passo 3)**

- **`/convivenza/{id}/promemoria`** (GET: pagina di conferma senza JavaScript; POST con il tipo nel corpo) sta sotto `/convivenza/**`, quindi è dei maestri (`TeacherPaths`): 403 a un genitore, anche a mano, e `/accedi` per chi non ha accesso. Un tipo che non è `maybe` né `notice` o una convivenza che non c'è è la pagina che non esiste e non parte niente.
- **La transazione dell'invio** prende `pg_advisory_xact_lock(13, convivenza × 2 + tipo)` e **dopo** il lock controlla, in quest'ordine: la convivenza (letta `for share`: chiudere le iscrizioni aspetta), le iscrizioni aperte e la fine non passata, i 7 giorni dall'ultima riga dello stesso tipo, i destinatari (calcolati lì), la quota che resta, poi scrive i codici per smettere mancanti **in una transazione a parte che fa commit prima che parta una mail**, manda le mail e scrive la riga del registro **solo se è partita almeno una mail**. Due tocchi, o due maestri insieme, mandano una volta: la seconda richiesta aspetta il lock, trova la riga e risponde 200 con «Questo promemoria è già stato mandato il …». Un test tiene il lock da un'altra transazione e prova che la seconda aspetta e poi non manda niente. La transazione tiene una connessione del pool finché le mail partono (al più una ventina di secondi) e per i codici ne prende una seconda per un attimo: accettato a questa scala (il pool ne ha 10, e i maestri sono pochi).
- **Dopo la review di CodeRabbit (PR 11, commento 4417207720): i codici sono durevoli prima delle mail.** Si scrivono con un `TransactionTemplate` in `PROPAGATION_REQUIRES_NEW`, non con `dsl.transaction`: quella di Spring Boot è `NESTED`, cioè un savepoint dentro la transazione che c'è già, e un rollback successivo se lo porterebbe via con tutto il resto (da un controller non c'è una transazione attorno, ma il codice non deve dipenderne). Prima, un errore dopo le mail (la riga del registro, una connessione persa) annullava i codici: i collegamenti «Non mandarmi più promemoria» già nelle caselle puntavano a codici che nessun account aveva, e la pagina per smettere, uguale per un codice che non esiste, non fermava nessuno e non lo diceva. Il passo sta **dopo** i controlli (aperta, sette giorni, destinatari, quota) e non prima del lock come proponeva la review: così non si scrive un codice per un invio che non parte, e «si scrive al primo promemoria dell'account» resta vero. Un codice rimasto senza mail non fa danni: l'account lo riusa al promemoria dopo. **Resta, accettato**: se la transazione torna indietro dopo che le mail sono partite manca la riga del registro, e un maestro potrebbe rimandare subito (due mail per persona); scriverla prima avrebbe chiesto un'altra transazione e una compensazione, per un guasto raro a 35 persone e un invio a settimana per tipo. Due test (`t13 c04`): un errore forzato sulla riga del registro dopo l'invio, e una transazione attorno a `send` che viene annullata.
- **Esiti** (tutti nella scheda `#promemoria`, sostituita come un blocco): mandato (`status`), mandato in parte con la data da cui si può rimandare (`alert`: la riga c'è, i 7 giorni valgono lo stesso, non c'è modo di rimandare solo a chi manca), nessuna mail partita (422: nessuna riga, il bottone resta), quota che non basta (429) o finita, già mandato (200). Il numero della conferma è quello vero al momento dell'invio, che può non essere quello del dialogo.
- **Differenza dall'analisi: l'attesa è di 168 ore esatte**, non di sette giorni di calendario alla stessa ora. La pagina e il controllo usano la stessa regola (`LastBatch.again`), quindi quello che la pagina dice è quando il bottone funziona; nella settimana del cambio d'ora la pagina dice l'ora vera (22:30 invece di 21:30). Un test lo prova a cavallo del 28 marzo.
- **Il pacchetto della convivenza non dipende da quello dei promemoria**: il dettaglio chiede la scheda a `ReminderCards` (interfaccia in `talita.gathering`, come `RoomSummaries` per le camere), che `ReminderPresenter` realizza. Il dialogo è in un solo paragrafo (`ConfirmModel` ha un testo solo): «…Non ci sono nomi né dati dei bambini. Una mail partita non si ritira, e non potrai mandare un altro promemoria di questo tipo per 7 giorni.» L'avviso dopo un invio in parte ha il «Mandato a 2 persone su 3: …» come riga in grassetto e la data sotto (`Alert` ha un `lead`).

**Consenso, stop e pagina per smettere (passo 4)**

- **La scheda dell'avviso** (`reminder/emailCard.jte`): in «Iscrizioni» (corta, in fondo, `#avviso-card`) e nel profilo (completa, fra «Il tuo accesso» e «I tuoi dati», `#email`, con lo stop). La casella non è mai spuntata prima e si salva con un bottone («Salva la scelta»): un consenso è un gesto (art. 7) e così funziona senza JavaScript. Spuntata si salva il momento (salvare di nuovo lo tiene), tolta il consenso si cancella. **Chi non ha figli non vede la scheda**, e una richiesta a mano è la pagina che non esiste; **chi ha smesso** la trova nel profilo (anche senza figli: è l'unico modo per riprendere) e in «Iscrizioni» solo se ha figli, con «Vai al profilo». Una richiesta dell'avviso di chi ha smesso è 409 e non scrive.
- **Tre indirizzi dell'account** (`/profilo/avviso`, `/iscrizioni/avviso`, `/profilo/promemoria/stop` e `/riprendi`): di ogni account, non sotto `TeacherPaths`, **non prendono nessun id** e cambiano solo l'account della sessione (un test prova A e B anche con l'id dell'altro nella richiesta). Lo stop toglie il consenso nella stessa istruzione e tiene il momento del primo; «Riprendi» non fa tornare il consenso. Nessun dialogo: si rimedia con un tocco.
- **`/promemoria/smetti?codice=…`** è in `PublicPaths` (con il suo test), nel **guscio senza accesso di `/accedi`** (non in quello pubblico della pagina informativa, che non ha né script né CSRF, e qui servono tutte e due le cose: scelta di Grace). **Aprirla non cambia niente**, il tocco è un POST con il codice CSRF. Un codice che non esiste, o che non ha la forma di un codice, o assente, ha la **stessa pagina e la stessa risposta byte per byte**, e il codice che non ha la forma non si ripete nel campo. Il codice sta solo nella query del collegamento e nel corpo del POST: mai nel log, mai in un messaggio. Il CSRF scaduto riporta alla stessa pagina (`AccessHandler`, come i form di `/accedi`) con «La pagina era aperta da troppo tempo. Riprova.». Chi la apre dentro un account ferma l'account del codice e nient'altro. La pagina ha `noindex` (meta e `X-Robots-Tag`), `Cache-Control: no-store` e nessun collegamento esterno.
- **Dove il design taceva**: una richiesta a mano senza destinatari risponde 200 con «Nessuno da avvisare.»; le iscrizioni chiuse mentre la pagina era aperta rispondono 409 con la scheda e la sua sola frase; la pagina di conferma senza niente da confermare torna al dettaglio con un 303; con più mail non partite l'avviso dice «per 2 le mail non sono partite»; per chi ha smesso e non ha figli il profilo ha la scheda, «Iscrizioni» no.

**Informativa e documenti (passo 5)**

- **Informativa breve e completa**: le frasi del design (dati raccolti, scopo e base, chi li riceve con il fornitore come titolare autonomo per l'antispam, per quanto tempo, diritti); le frasi della breve sono in `secondStep.jte` e `RetentionTexts`, quelle della completa in `informativa.jte` e `RetentionTexts` (una riga in «Per quanto tempo» e il secondo paragrafo dei diritti). La cornice «testo di prova» resta.
- **`docs/02-modello-dati.md`** (le righe del consenso, dello stop, del codice e del registro, e «Chi vede cosa»), **`docs/03-privacy.md`** (base, **la riga di Mailjet corretta**: gruppo Sinch, dati in UE a Francoforte e Saint-Ghislain **come dichiara il fornitore** e non «solo UE» finché il DPA non è verificato, titolare autonomo per antispam e sicurezza, sub-responsabili, SCC e DPF, 90 giorni; misure; conservazione; diritti; **«Prima del rilascio»**), **`docs/04-ambiente.md`** (la nuova quota e come provare i promemoria con Mailpit) e la guida del design (icone `send`, `bell`, `bell-off` e `mail-x`, la pagina per smettere nel guscio senza accesso, scheda con più blocchi, dialogo di invio, casella di consenso, htmx, i testi e le mail).
- **Cancellazione (TALITA-7)**: nessuna regola nuova. Consenso, stop e codice sono colonne dell'account e vanno via con lui; un account cancellato che rientra è nuovo, senza stop né avviso; il registro degli invii resta con la convivenza, senza dati personali.

**Test e cosa resta fuori**

- Ogni criterio ha il suo (`t13 cNN`): unitari (i testi, la quota, i vincoli), Postgres vero (destinatari, schema, due transazioni sul lock), MockMvc con le mail lette da Mailpit (pagine, permessi, log, il consenso, la pagina per smettere, un server SMTP finto che rifiuta un destinatario con un 550 vero, il server giù, senza indirizzo e senza mittente, la quota di 3 e 2), ed e2e su telefono e desktop con axe e a 320 px.
- **Test dei vecchi ticket cambiati**: l'elenco delle migrazioni (V1-V11: V9 le camere, V10 il menù, V11 i promemoria) e l'elenco degli indirizzi pubblici; per le nuove frasi dell'informativa nessuno, perché i test confrontano le pagine con le costanti.
- **Fuori** (per dopo, con un ticket se serve): la data di chiusura delle iscrizioni nella mail, un promemoria prima della partenza («cosa portare»), SMS o WhatsApp, un elenco di indirizzi che resterebbe dopo la cancellazione di un account, chi ha cominciato l'iscrizione senza finirla (l'iscrizione non ha bozze sul server).
- **Prima del rilascio**: il parere sulla base e sulla natura di servizio della mail «in forse», il testo del consenso, la verifica dei trasferimenti nel DPA di Mailjet, la DPIA, il dominio verificato (TALITA-9); l'elenco è in `docs/03-privacy.md`.

## 2026-10-30: scelte di TALITA-15

«Ricordami su questo telefono» e passkey: due modi facoltativi di entrare senza chiedere un link ogni volta, e la conferma con la passkey prima delle segnalazioni. Un branch e una PR, sei commit in ordine (schema e regole; casella e rientro; profilo dei dispositivi; passkey; conferma; chiusura), ognuno con la build verde. I mockup (51 pagine) sono in `docs/design/TALITA-15/`. Glossario: «Ricordami su questo telefono» `remember-me`, dispositivo collegato `remembered_device`, contatore delle sessioni `session_generation`, conferma con la passkey `passkey confirmation`.

**Le decisioni di Matteo (29/10/2026)**

- **Approvazione** (commento 10965, «ok, con la conferma con impronta prima delle segnalazioni»; commento 10974: Ready to Develop). Vincolanti per sviluppo e QA i commenti 10959, 10965, 10966 e 10970 (decisioni e analisi), e 10961-10963 e 10972 (design). **Domanda 1**: la casella la vedono tutti, con la durata del proprio ruolo. **Domanda 2**: genitori 30 giorni e maestri 7, dal giorno della spunta, con il ruolo letto a ogni rientro; sessione di 2 ore senza uso e un tetto di 12 ore. **Domanda 4**: nel gestore delle passkey il nome è «Talità», mai l'indirizzo. **Domanda 5**: la casella si chiama «Ricordami su questo telefono» (non «Resta collegato», che è al maschile).
- **Domanda 3 cambia** (commento 10965): niente link nuovo prima delle segnalazioni. Chi ha una passkey, prima di aprirle da uno dei tre punti (dettaglio dell'iscrizione, scheda di Arrivi, correzione di una cartacea che ne ha), conferma con l'impronta, il volto o il codice del telefono (WebAuthn con verifica della persona). Chi non ha una passkey non conferma (scelta 1 di Matteo), e il registro delle letture resta com'è.
- **Domande 6 e 7** (commento 10970, «ok alle tue proposte»). La conferma vale **10 minuti** da quando si fa, l'uso non la allunga e la finestra sta in `LoginSettings`; l'accesso con la passkey vale come conferma. Un maestro che ha già una passkey conferma anche per «Togli» e «Aggiungi»; se perde l'unica passkey «solo su un dispositivo», la toglie il titolare sul server (`docs/04-ambiente.md`).
- **Due punti del design come raccomandazione** (commento 10974): aggiungere la prima passkey non vale come conferma (la prima lettura dopo chiede la conferma, e l'avviso «Passkey aggiunta.» lo dice ai maestri); chi perde l'unica passkey scrive al titolare, con il collegamento alla sezione «Il titolare» dell'informativa.

**Schema e dipendenza**

- **`V12__devices_and_passkeys.sql`** (V9, V10 e V11 sono di TALITA-11, 12 e 13, già su `main`): `account.session_generation` e `account.passkey_handle` (64 byte casuali, unico, nasce con la prima passkey), `remembered_device` (account, selettore di 22 caratteri, SHA-256 del valore, giorno di creazione) e `passkey` (id della credenziale, account, chiave pubblica, contatore, tre flag, trasporti, giorno). Le chiavi verso `account` **non hanno cascata**, come in V7: le sistemano `ErasureService` e `AccountsRule` prima del `DELETE`, e uno schema di prova lo verifica. Una sola classe tocca ciascuna delle due tabelle (`RememberedDevices`, `Passkeys`), e un test lo controlla.
- **Dipendenza nuova: `spring-security-webauthn`**, versione della BOM di Boot (7.1.1). Porta **webauthn4j** 0.31.9 (Apache 2.0), che è una libreria: gira dentro l'app, non chiama il FIDO Metadata Service né altri servizi, e non c'è un fornitore nuovo in `docs/03-privacy.md`. Serve perché verificare una firma WebAuthn (sfida, origine, `rpId`, flag, firma, contatore) a mano non è una buona idea.

**«Ricordami su questo telefono»**

- **`DeviceRememberMeServices`**, nostro, sopra `AbstractRememberMeServices`: Spring ha `PersistentTokenBasedRememberMeServices`, **verificato su 7.1.1 e scartato**: salva il valore in chiaro e lo confronta con `equals`, conta la durata dall'ultimo uso (un dato sull'uso, che TALITA-7 aveva evitato), senza tetto e con l'orologio di sistema, e la sua uscita toglie i token di tutti i dispositivi. Il nostro: cookie `ricordami` con `selettore:valore` (128 e 256 bit casuali), `HttpOnly`, `SameSite=Lax`, `Secure` in HTTPS, che scade con la riga; nel database l'SHA-256 del valore e mai il valore; **il valore cambia a ogni rientro** (il selettore resta); un valore vecchio con un selettore buono è un cookie copiato: la riga si cancella, il cookie anche, e un WARN senza dati. La scadenza non si salva: è il giorno di creazione (giorno di Roma, dal `Clock`) più la durata del ruolo **di adesso** (`RetentionPolicy.devices`). Al massimo 10 dispositivi per account (l'undicesimo toglie il più vecchio); chi spunta di nuovo nello stesso browser ha una riga sola.
- **Un solo tentativo per richiesta.** La pagina d'errore di una richiesta ricontrolla il cookie: senza un'attenzione la rotazione lo userebbe due volte e scollegherebbe il dispositivo («cookie copiato» per un errore del server). Il risultato del primo tentativo sta in un attributo della richiesta. Un errore del database durante il rientro non cancella il cookie (al tocco dopo si riprova); un link che fallisce neanche. I file statici non usano il cookie.
- **La sessione ricorda come è nata** (`SessionOrigins`, in memoria): il numero delle sessioni dell'account, il momento, la riga del dispositivo. Un filtro (`SessionGuardFilter`) la chiude se la riga non c'è più, se il contatore è cresciuto o **dopo 12 ore, anche se usata**; sta **prima** del filtro del cookie di Spring, così chi ha un cookie buono rientra nella stessa richiesta senza passare da `/accedi`. Una sessione senza origine non conta: ogni modo di entrare (link, cookie, passkey) la scrive, e i test lo provano.
- **Il codice CSRF scaduto** di chi è dentro con il cookie (una pagina aperta da ore) lo lascia dentro: con htmx la pagina si ricarica, senza JavaScript va alla home con «La pagina era aperta da troppo tempo. Riprova.». **L'invito da maestro per chi è già dentro**: aprire `/accedi` porta ad «Accetta l'invito» se c'è un invito, alla home se no (la mail d'invito punta a `/accedi`).
- **Il contatore delle sessioni** (`account.session_generation`) chiude **il caso che TALITA-7 aveva lasciato aperto** («le altre sessioni di un account rimasto per le letture restano dentro come un account vuoto»): la richiesta di cancellare l'account che lo lascia per le letture lo alza. «Esci da tutti gli altri dispositivi» lo alza e cancella le righe degli altri: questo browser adotta il numero nuovo e resta dentro.
- **Il testo dell'avviso di inattività cambia** («L'accesso si chiude da solo dopo 2 ore che non usi Talità, e comunque dopo 12 ore dall'entrata.»): col tetto di 12 ore il vecchio sarebbe falso. Un test di TALITA-3 cambia con lui. Due prove di TALITA-3 che spostavano l'orologio di giorni **invecchiano ora l'invito nel database**, perché una sessione dura al massimo 12 ore.

**Passkey**

- **Operazioni e configurazione nostre, sopra le classi di Spring.** `Webauthn4JRelyingPartyOperations` di Spring, per verificare un'asserzione, rilegge l'attestazione salvata, che noi **non salviamo** (criterio 21: potrebbe dire il modello del telefono). `PasskeyOperations` fa la stessa verifica con webauthn4j e solo quello che salviamo (chiave pubblica, contatore, flag): sfida, origine, `rpId`, UP e UV obbligatorie (`userVerification: required`), attestazione `none`, passkey individuabili, escluse quelle che l'account ha già. E il `webAuthn { }` del DSL non permette di cambiare il fornitore dell'autenticazione, il gestore del successo né la strategia di sessione: `PasskeyConfigurer` mette gli stessi filtri di Spring con le nostre parti. Il fornitore (`PasskeyAuthenticationProvider`) **legge l'account per id e non lo crea mai**: una passkey di un account cancellato non lo fa rinascere (t7 c26). Gli indirizzi sono quelli di Spring (`/webauthn/register/options`, `/webauthn/register`, `/webauthn/authenticate/options`, `/login/webauthn`); gli ultimi due sono in `PublicPaths` con il loro test, e `DELETE /webauthn/register/**` è `denyAll`.
- **Le sfide stanno nella sessione**, per un uso solo e per 5 minuti (`confirmationChallengeValidity`), in tutte e tre le cerimonie (accesso, registrazione, conferma). Per l'accesso e la registrazione passano da repository nostri (`SessionRequestOptions` e `SessionCreationOptions` in `PasskeyConfigurer`) che scartano le opzioni dopo i 5 minuti: i repository di Spring le tengono finché non si usano, senza un limite di tempo, e per questo non si usano.
- **`rpId` e origine da `talita.public-url`**, mai da `Host`. Senza (o con un valore che non è un indirizzo) le passkey **non ci sono**: né bottoni né indirizzi, il resto dell'accesso funziona, e all'avvio un WARN lo dice (`PasskeyStartupCheck`). In sviluppo l'`rpId` è `localhost`.
- **Il gestore del successo risponde in JSON** `{"authenticated":true,"redirectUrl":…}` con la destinazione di sempre (invito, pagina chiesta prima, home): il file lo segue con `location.assign`, non con `hx-boost`, e la pagina nuova ha un id di sessione nuovo. Una passkey che non vale è un 401 senza dettagli e un WARN senza dati; il messaggio è nella pagina, nascosto.
- **Una passkey in un modulo** si indica con l'id della credenziale in base64url: non è un segreto (la chiave privata sta nel telefono), e chi manda l'id di un'altra persona riceve la risposta di un id che non esiste.
- **`passkeys.js`**: un file solo dell'app (mai in linea, la CSP di sempre), che toglie `hidden` ai blocchi `data-passkey` se `window.PublicKeyCredential` c'è, converte il base64url a mano (iOS 16 non ha `parseCreationOptionsFromJSON`), manda `X-CSRF-TOKEN` e **non scrive niente nella console**. I testi sono nella pagina (blocchi nascosti, `data-passkey-esito` e `data-conferma-esito`) e il file mostra l'uno o l'altro; per la rete e gli errori chiede ad `app.js` i messaggi a comparsa della guida (`talita:messaggio`).

**La conferma con la passkey**

- **Un punto solo da proteggere**: `HealthNotes.readForTeacher(id, proof)` vuole un `ConfirmationProof`, un'interfaccia sigillata la cui sola implementazione è una classe privata dentro `PasskeyConfirmations`. Nessun altro può farne uno, quindi **una chiamata che non è passata dal controllo non compila** (criterio 39). `HealthNotes` non sa niente di sessioni né di passkey; il controllo (`PasskeyConfirmations.gate`) dà `Granted(proof)` se il maestro non ha passkey (o non c'è un sito per le passkey) o ha una conferma valida, `Needed` se no. Un test controlla con la reflection che l'implementazione sia una sola e privata. Le sole chiamate sono le tre.
- **La conferma non è un accesso** (`POST /verifica-passkey/opzioni`, `POST /verifica-passkey`: per chi è dentro, con il codice CSRF, non in `PublicPaths`): usa le passkey dell'account ma niente `loginSuccess` e niente cookie. Se non serve, le opzioni dicono `{"serve":false}` e la richiesta di sempre parte subito (sempre un tocco solo). Altrimenti `userVerification: required`, `allowCredentials` con gli id delle passkey dell'account e i loro trasporti **più `hybrid`** (dal computer il browser propone il telefono con il QR). Al verificare: sfida, origine, `rpId`, firma, UP e UV, e che l'entità restituita sia dell'account della sessione; poi il contatore della passkey, `request.changeSessionId()` e il momento in sessione. Un rifiuto è 403 senza dettagli, la sfida è consumata e un WARN senza dati dice il tipo dell'eccezione (mai il messaggio, che potrebbe portare dati dell'asserzione).
- **Nella sessione solo il momento e la sfida fino al suo uso** (`Confirmed`, `PendingChallenge`, in memoria, di quell'account: la conferma di una persona non passa a un'altra che entra nella stessa sessione). Il registro delle letture ha la riga di sempre, senza segno della conferma.
- **Senza conferma niente**: 409 «Serve la conferma» (con htmx la scheda, senza htmx la pagina intera; senza JavaScript la frase che dice che la conferma lo vuole e che un altro maestro può aprire le segnalazioni); per la correzione di una cartacea la pagina senza i campi, e il bottone **ricarica** la pagina dopo la conferma. Decide il server a ogni richiesta (criterio 44): senza passkey si apre senza conferma, con una passkey nuova arriva «Serve la conferma», e una conferma già fatta vale fino alla fine della finestra anche se la sua passkey viene tolta.
- **La pagina senza campi non ha un form**, e lo script manda il codice CSRF della pagina con le sue due richieste: il codice sta in un campo nascosto che nessuno invia (un'asserzione di `t15 c37` lo controlla; l'e2e della correzione ha trovato il difetto: senza, `/verifica-passkey/opzioni` rispondeva con il rinvio alla home).
- **Il JavaScript ascolta `htmx:confirm`** sui form con `data-conferma` (che ci sono solo se l'account ha passkey al momento in cui la pagina si disegna): ferma la richiesta, chiede le opzioni e, solo dopo la verifica, lascia partire quella di sempre. Annullare non manda niente al server.
- **«Togli» e «Aggiungi» per un maestro con una passkey**: lo stesso controllo, davanti al nostro «Togli» e a `POST /webauthn/register/options` di Spring (un filtro prima del suo, che risponde 409 `{"stato":"serve-conferma"}`). La prima passkey di un maestro e tutte quelle dei genitori restano libere. Il salvataggio di una correzione delle segnalazioni **non** chiede la conferma (non mostra niente di salvato, e farebbe perdere quello che si è scritto a chi ci mette più di 10 minuti).
- **I limiti, scritti in `docs/03-privacy.md`**: il codice della conferma è quello del telefono e chi lo conosce la supera; un maestro senza passkey non ha la conferma; la posta di un telefono sbloccato, da sola, non apre le segnalazioni di un maestro con una passkey.

**Differenze dall'analisi**

- **`PasskeyConfigurer` e `PasskeyOperations` al posto di `webAuthn { }` e delle operazioni di Spring** (sopra): stessi indirizzi, stessi filtri, parti nostre dove l'analisi non poteva sapere che il DSL non le lasciava cambiare.
- **`ConfirmationProof` è un'interfaccia sigillata con un'implementazione privata** e non «un valore con costruttore privato»: è la forma più stretta (nessuna copia, nessun altro modo di farne uno), e un test la fissa.
- **La finestra della conferma e quella della sfida** sono due impostazioni (`confirmation-validity`, 10 minuti, e `confirmation-challenge-validity`, 5): l'analisi ne nominava una.
- **`SessionGuardFilter` sta prima del filtro del cookie** e non dentro `CurrentAccountFilter`: così chi ha un cookie buono rientra nella stessa richiesta.
- **La riga che dice «In attesa della conferma…» è una regione `aria-live="polite"`** e non `role="status"` come nel design, e **gli avvisi di esito nascosti non hanno un ruolo** finché lo script non li mostra (`data-role`, che `passkeys.js` trasforma in `role` mentre li mostra e li annuncia). Per chi legge lo schermo è la stessa cosa (`role="status"` vale `aria-live="polite"` e `aria-atomic="true"`), ma nelle pagine `role="status"` e `role="alert"` restano solo gli avvisi che ci sono davvero: i test e2e di TALITA-3, 7 e 8 li cercano per ruolo e un avviso nascosto in più li rendeva ambigui.
- **Il profilo ha la scheda «Passkey»** (un `h2` in più fra «Il tuo accesso» e «Il tuo nome»), come dice il design: gli elenchi dei titoli dei test e2e del profilo (TALITA-3, 7, 8) e quello dell'informativa (undici schede) la contano.

**Dove il design taceva (scelta prudente)**

- Un maestro con una passkey che apre la correzione di una cartacea **senza segnalazioni** non confonde la pagina: i campi ci sono e non si chiede niente (non c'è niente da leggere).
- Una conferma fatta con **la passkey di un altro account** (una credenziale che non è fra quelle dell'account della sessione) è rifiutata come ogni altra, con lo stesso 403.
- **Riavvio simulato nei test**: nei test di unità `Phone.forgetSession()` vale «due ore senza uso, un riavvio o il browser chiuso»; negli e2e si cancella il cookie `JSESSIONID`.
- **L'orologio dei test condivisi va solo avanti**: dove una prova aveva bisogno di giorni si invecchiano le righe del database e la sessione, e non si sposta l'orologio.

**Dopo la QA (commento 10994)**

- **D1, criterio 8: un tocco che passa da `passkeys.js` su una pagina rimasta aperta oltre la sessione.** Le richieste dello script (`fetch`) dicono di essere htmx (`HX-Request: true`), così il server risponde come per ogni altra richiesta dell'app: `HX-Redirect: /accedi` se l'accesso manca (senza la casella), `HX-Refresh: true` se la persona è ancora dentro con il cookie di «Ricordami» e solo il codice CSRF della pagina è vecchio. Lo script fa quello che fa htmx (va ad `/accedi`, o ricarica la pagina) e non mostra «Qualcosa non ha funzionato»; una risposta che è stata rinviata (`response.redirected`) vale come accesso che manca. L'avviso dell'inattività resta nella sessione per la pagina di accesso, che il `fetch` non consuma più seguendo il rinvio. **«Entra con una passkey» su un `/accedi` rimasto aperto** (`/webauthn/authenticate/options` e `/login/webauthn` con il codice scaduto) torna alla pagina di accesso con la sua frase «La pagina era aperta da troppo tempo. Riprova.», come i form del link: con htmx `HX-Redirect`, altrimenti un 303 (era un 302 senza avviso).
- **D2, criterio 21: l'`account.passkey_handle` si salva con la prima passkey e non prima.** Le opzioni di una registrazione per un account che non ha l'identificativo ne danno uno provvisorio, tenuto in memoria (`PasskeyOperations`: uno per account, cinque minuti, lo stesso per due schede aperte insieme) e dentro le opzioni che la sessione già tiene; annullando sul telefono non resta niente nel database. `Passkeys.addChecked` lo scrive nella stessa transazione della passkey, sotto il blocco dell'account; se l'account ne ha già uno diverso (due telefoni che fanno la prima passkey insieme) la seconda registrazione è rifiutata, e si riprova con quello salvato. Così `docs/02-modello-dati.md` e `docs/03-privacy.md` dicono il vero: «nasce con la prima passkey».
- **D3, criterio 46: il fuoco sulla scheda «Passkey».** La scheda ha `tabindex="-1"` (l'anello non si vede: lo toglie la regola di sempre per `[tabindex="-1"]:focus`), così dal bottone «Aggiungi una passkey» di Arrivi e da «Vai alle passkey» il fuoco arriva alla scheda e non resta su `body`.
- **Differenze dai mockup che costavano una riga:** dopo «annullata» e «rifiutata» la riga «Prima di mostrarle, il telefono ti chiede…» sparisce (il testo dell'attesa torna e la riga resta nascosta); le righe di attesa di «Togli» e «Aggiungi» nel profilo dicono anche «Dal computer, il browser può chiederti di usare il telefono.»; «Se cambi o perdi il telefono» ha l'icona `info` e non la chiave; **senza `talita.public-url` l'informativa non parla di passkey** (né nella scheda «Cookie e accesso», né fra i dati, gli scopi, chi vede, i tempi e i diritti), come le pagine.
- **Non toccati**, come da QA: la rotazione del cookie (poi decisa da Matteo: margine di 60 secondi, sotto) e l'attenuazione della pagina durante l'attesa (`opacity` 0,6, lo stato di sempre «richiesta in corso»; axe lo segnala solo in quegli stati).

**Margine di 60 secondi sulla rotazione del cookie «Ricordami» (decisione di Matteo, 31/10, «ok a tutto»)**

- **Il caso**: due schede che il telefono riapre insieme dopo la scadenza della sessione mandano lo stesso cookie. La prima ruota il valore; la seconda arrivava con quello vecchio ed era presa per un ladro (criterio 5): il dispositivo si scollegava e costava un link. Su Safari conviene non farlo.
- **La regola**: quando un rientro ruota il valore, **per 60 secondi vale anche il valore precedente**. Una richiesta che lo presenta entra (sessione nuova, come un rientro normale) ma **non ruota di nuovo e non tocca il cookie**, perché il cookie nuovo è già nel browser grazie alla prima risposta; non scrive niente nel log. Dopo i 60 secondi il valore vecchio torna a essere un furto: la riga si cancella, il cookie si cancella e il log ha il WARN senza dati. **Un valore di due cambi fa è un furto subito**: la riga tiene l'impronta di un valore solo, quello prima dell'ultimo.
- **Il caso di due richieste a pochi millisecondi**: la seconda può leggere la riga prima che la prima la cambi; il cambio è condizionato all'impronta letta (come prima), quindi quella che arriva seconda non lo ottiene, rilegge la riga e, se il suo valore è ora quello precedente dentro il margine, entra come sopra; altrimenti scollega, come prima (`used twice`).
- **I dati**: due colonne in `remembered_device`, `previous_hash` (SHA-256 del valore precedente, mai il valore) e `rotated_at` (il momento del cambio, dall'unico orologio dell'applicazione), vuote fino al primo rientro e **o tutte e due o nessuna** (un vincolo della tabella). **`rotated_at` è il momento dell'ultimo rientro con il cookie, cioè di fatto l'ultimo uso del dispositivo** (commento di CodeRabbit 4431508562): per la minimizzazione serve solo al margine e **il job di notte (`DeviceRotationsRule`, la regola dei dispositivi di TALITA-7) svuota le due colonne nelle righe in cui i 60 secondi sono passati**, quindi restano al più fino alla notte dopo; senza riga in `retention_log` e con una riga di log che dice solo quante righe (come per i dispositivi scaduti). Non si usa per altro e non si mostra nel profilo. Dove i documenti dicevano «niente ultimo uso» ora dicono la verità: `docs/02-modello-dati.md`, `docs/03-privacy.md` e l'informativa («teniamo anche l'ora di quel rientro … e la cancelliamo la notte dopo»; riga «Dispositivi collegati» di «Per quanto tempo»). V12 non è ancora su `main`, quindi la migrazione è cambiata sul posto e jOOQ rigenerato. Lo scopo delle colonne è in `docs/02-modello-dati.md`, la misura in `docs/03-privacy.md`.
- **Il margine non è una impostazione**: `RememberedDevices.ROTATION_MARGIN`, 60 secondi; un numero che decide che cos'è una copia non cambia con la configurazione.
- **Dove la riga conta**: `presentedRow` e `canEnter` (il profilo, «Esci», un codice CSRF scaduto) riconoscono anche il valore precedente dentro il margine, perché è un valore buono.
- **Test** (nei file esistenti): due richieste con lo stesso cookie a pochi millisecondi entrano tutte e due, la riga resta, il secondo non ruota e non tocca il cookie; il valore precedente a 59 secondi entra e a 61 è un furto con la riga cancellata e un WARN; un valore di due cambi fa è un furto subito; l'e2e con la seconda richiesta fatta con il cookie vecchio (un `Cookie` esplicito su un contesto senza altri cookie, perché una vera seconda scheda lo avrebbe mandato prima della risposta della prima). I test dei vecchi ticket che presentavano il valore vecchio subito dopo il cambio ora aspettano i 60 secondi: la riga dice «il cambio è stato 61 secondi fa» (l'orologio dell'applicazione è condiviso da tutti i test e non torna indietro).

**Dopo la review di CodeRabbit (PR 12)**

- **Nel rifacimento di una richiesta di cancellazione il contatore delle sessioni cresce solo se toglie davvero dispositivi o passkey** (commento 4429544816). Il rifacimento (`redo`) rifà la richiesta ogni notte alle 4:15 e a ogni avvio per i 37 giorni in cui il registro la ricorda; se alzava il contatore a ogni giro, chi era tornato dopo la richiesta (per esempio per iscrivere un figlio) veniva fatto uscire ogni notte. Il contatore cresce sempre nella richiesta originale; nel rifacimento, solo se `accessRows > 0`. Un dispositivo o una passkey nati dopo la richiesta vanno via lo stesso (criterio 30) e il contatore cresce una volta, alla prima notte che li toglie.
- **L'identificativo provvisorio di una prima registrazione si rinnova a ogni richiesta di opzioni** (commento 4429544789) e **dura quanto le opzioni che lo portano**: segue `talita.login.confirmation-challenge-validity` (5 minuti), la stessa impostazione dei repository delle opzioni tenute in sessione, e non una costante a parte che potrebbe divergere. Con opzioni chieste a T e di nuovo a T+4:30, una risposta a T+5:30 riesce.
- **Una registrazione che ha già trovato il suo account non può salvare la passkey dopo la cancellazione** (commento 4429823191). La registrazione risolve l'account, verifica quello che ha fatto il telefono e solo dopo aspetta il blocco dell'account: se in quel tempo la cancellazione fa commit e l'account resta per le letture (toglie le passkey, alza il contatore, svuota l'identificativo), una passkey salvata dopo darebbe di nuovo accesso a un account che la persona ha chiesto di cancellare. `Passkeys.addChecked` riceve il numero di sessioni con cui la registrazione è partita (quello della sessione che fa la richiesta, che la guardia ha lasciato entrare con quel numero; senza richiesta, quello dell'account al momento) e **sotto il blocco** lo confronta con quello di adesso: se è cambiato, o l'account non c'è più, la registrazione è rifiutata e non si salva niente. Prova con due transazioni (`AccessErasureTests`): la cancellazione tiene il blocco, la registrazione aspetta, la cancellazione fa commit e la registrazione è rifiutata senza passkey né identificativo; senza il controllo il test fallisce.
- **La regola degli account vuoti blocca prima i candidati** (commento di CodeRabbit sulla PR 12, fuori dal diff, `RetentionRules.kt`). `AccountsRule` cancellava dispositivi e passkey dei candidati prima del `DELETE` finale che ricontrolla che l'account sia ancora vuoto: se un'iscrizione aggiungeva un figlio fra la ricerca dei candidati e il `DELETE`, l'account restava ma senza passkey né dispositivi, e l'informativa non lo dice. Verificato che l'inserimento di un figlio (di un'iscrizione, di un maestro) prende un lock sulla riga dell'account (la chiave esterna: `FOR KEY SHARE`), che un `SELECT … FOR UPDATE` aspetta. Ora la regola prende i candidati `FOR UPDATE` in ordine di id, ricalcola in un'istruzione a parte quali sono ancora vuoti (`empty()`: vede quello che è stato salvato mentre aspettava il lock), esce se non ne resta nessuno, e cancella dispositivi, passkey e account **solo per quelli**. Prova (`AccessErasureTests`, `t15 c31`): una transazione che ha scritto un figlio e non ha ancora fatto commit tiene l'account mentre gira la regola; al commit l'account non è cancellato, nessuna regola fallisce e dispositivo e passkey restano. Senza il lock la regola non arriva in fondo (il `DELETE` aspetta, poi la chiave esterna lo rifiuta) e il test fallisce.
- **`awaitBlocked` nei test della cancellazione prova chi aspetta e chi tiene il lock**: non basta «un backend aspetta un lock». L'helper (copiato in privato da `RoomServiceTests`: TALITA-16 lo renderà comune) cerca un backend che aspetta un lock **tenuto dalla transazione che il test tiene aperta** (`pg_blocking_pids` contiene il suo `pg_backend_pid()`) con la sua istruzione (il testo della query della registrazione o della regola), e solo allora rilascia. Nessuna attesa a tempo: si interroga il database finché la condizione è vera.
- **Le sfide di Spring non restano valide finché non si usano nei nostri repository**: vedi sopra, le sfide di accesso e registrazione scadono dopo 5 minuti (commento 4429544783).

**Test e prova a mano**

- Ogni criterio ha il suo (`t15 cNN`): unitari (durate, vincoli, i testi, la reflection sulla prova), Postgres vero con MockMvc (la casella, il rientro, i permessi, gli schemi, la conservazione), un Tomcat vero per il cookie (`DeviceCookieTests`: `SameSite` e la data di scadenza, che MockMvc non scrive), un autenticatore scritto a mano (`SoftPasskey`: firma e errori veri, senza browser) per le passkey e la conferma, e e2e su telefono e desktop con l'**autenticatore virtuale di Chromium** (CDP): aggiungi, entra, annulla, togli, la conferma nel dettaglio, in Arrivi e nella correzione, la seconda scheda nella finestra, axe, nessuno scorrimento a 320 px. Mai un telefono né una passkey vera.
- **Da provare a mano prima del rilascio** (Matteo): Safari su iPhone e Chrome su Android, sul dominio vero, con la casella, la passkey e la conferma (**un gesto della persona: Safari può rifiutare `navigator.credentials.get` fuori da un tocco**), e la conferma dal computer con il telefono (QR). La prova automatica usa Chromium.
- **Per TALITA-8 e 9**: in produzione le passkey vogliono HTTPS e il dominio definitivo in `TALITA_PUBLIC_URL`, che non cambia più dopo il rilascio. Finché nessuno ha una passkey, i maestri leggono come oggi.
- **Prima del rilascio** (`docs/03-privacy.md`): la verifica dei cookie senza banner (interpretazione del Garante), e la lettura dell'informativa con la nuova scheda «Cookie e accesso».

## 2026-10-30: tempo massimo della CI

- **Il job `build` si ferma dopo 45 minuti, non più 30** (`timeout-minutes` in `.github/workflows/build.yml`). La build dura ormai circa 30 minuti, quasi tutti negli e2e su telefono e desktop: su `main` era già a 28,7 minuti, e la prima corsa della PR di TALITA-15, che aggiunge circa 150 test, è stata cancellata dal limite senza nessun test fallito. Il limite resta, per fermare un passo bloccato (un download, un container che non parte); il margine evita di cancellare una build senza difetti su un runner lento. Lo fissa il test t14 c11.

## 2026-10-31: scelte di TALITA-16

Test stabili e testi pubblici più protetti. Il ticket nasce dai seguiti di TALITA-11 e 13, e il 31/10 Matteo ha accorpato qui anche la durata della build, il testo dei promemoria e il tempo massimo dell'invio (commento 11000: «non creiamo issue a ogni passo, metti tutto nello sviluppo attuale. oggi voglio chiudere»; TALITA-17 e TALITA-18 sono chiusi). Un branch e una PR, i passi come commit in quest'ordine: i lock, l'output del test, gli e2e, la durata della build, il controllo nella build, gli aiuti, il controllo dei nomi, i promemoria. I mockup sono in `docs/design/TALITA-16/`.

**Le decisioni di Matteo (30 e 31/10/2026)**

- **Opzione B** (commento 10989, «vai con B»): oltre all'aiuto, un errore blocca il salvataggio quando un testo pubblico contiene il nome e il cognome di una persona che l'app conosce, **anche dei maestri** (stessa query, stessa regola 5). Il solo nome o il solo cognome non bastano (commento 10990: «ovviamente deve essere nome e cognome, non un generico nome di persona»).
- **Le parole dell'aiuto** (commento 10999): «Non scrivere nome e cognome di bambini o maestri, numeri di telefono né email.» Matteo ha confermato «segnaliamo quello che effettivamente blocchiamo»: vale questa frase e non «nomi di persone» del criterio 10. L'errore dice «nome e cognome di una persona».
- **Il perimetro allargato** (commento 11000): le parti 3, 4 e 5 e i criteri 18-21, qui sotto.

**Parte 1: i test aspettano una condizione, mai un tempo**

- **`LockWait.awaitBlocked`** (`src/test/kotlin/talita/`, visibile anche agli e2e) è l'unico modo di provare che una transazione aspetta un lock. Guarda `pg_stat_activity` del database del test (`wait_event_type = 'Lock'`: righe, transazioni, lock consultivi) ogni 20 ms per 30 secondi al massimo, e ritorna appena il compito è davvero in attesa. Prende la fotografia delle attese **prima** di far partire il compito (per questo il compito si passa come blocco: `awaitBlocked(dsl, "…") { pool.submit { … } }`), così un avanzo di un altro test non vale come prova, e fallisce con il messaggio del test («…was never blocked», con il risultato o l'eccezione) se il compito finisce senza aspettare o se il tempo passa. Una cosa scoperta scrivendolo: Postgres legge `pg_stat_activity` **una volta per transazione** e tiene la copia fino alla fine, quindi il test che tiene il lock con una transazione sua (`ReminderSendTests` t13 c05) non vedeva mai la seconda attesa; l'helper chiama `pg_stat_clear_snapshot()` a ogni giro. Il suo test è `LockWaitTests`. Le dieci attese a tempo (otto file) e le due copie di `awaitBlocked` (`RoomServiceTests`, `RoomsReviewQaE2eTest`) lo usano; `RoomSchemaTests` t11 c10 prova finalmente che la seconda scrittura aspetta la prima.
- **L'output catturato è quello del solo test.** `@ExtendWith(OutputCaptureExtension)` sulla classe apre due catture (la classe e il test) e `output.all` le unisce: nel log di un test finivano l'avvio del contesto e le righe di un thread rimasto attivo dopo un test fallito. Ora l'estensione sta **sul metodo**, con l'annotazione `@CapturesOutput`, in tutti i file che leggono il log (18 di prima di TALITA-15, e i 6 che TALITA-15 ha portato: `AccessErasureTests`, `AccessLogTests`, `PasskeyAccessTests`, `PasskeyConfirmationTests`, `RememberMeTests`, `PasskeyE2eTest`); `CapturesOutputTests` prova che una riga scritta in `@BeforeAll` non c'è e quella del test sì. Fanno eccezione `NoMailTests` e `BootstrapStartupTests` (e `PasskeysOffTests`, di TALITA-15), che leggono il log **dell'avvio** e tengono la cattura sulla classe, con un commento; `RepositoryRulesTests` non ne ammette altre.
- **Gli e2e** (`ShellPages.kt`): `awaitCondition` è l'unica attesa a giri degli e2e e ha un tempo massimo e il messaggio con gli ultimi valori letti; `waitUntil`, `focusIs` (prima copiata in cinque file), `waitForHtmxIdle` (era `settled` in `HistoryE2eTest`) e la posizione dopo un'azione (scorrimento dopo «Metti», avviso sotto l'intestazione) ci passano. Dopo `waitForResponse` di un form si aspetta che htmx abbia finito (`RoomsQaE2eTest.save`, `EnrollmentE2eTest`, `TeacherRegistrationsE2eTest`); le asserzioni «il fuoco non è qui» (`LoginE2eTest`, `ArrivalsE2eTest`) vengono dopo la pagina ferma. `Mailbox.waitForMails(indirizzo, n)` e `Mailbox.waitFor` sostituiscono le tre attese della posta.
- **Il controllo nella build** (`RepositoryRulesTests`, t16 c08): ogni `Thread.sleep(`, `TimeUnit….sleep(` e `waitForTimeout(` in `src/test` e `src/e2eTest` si confronta con un elenco, con il numero di attese e il motivo di ogni file; fallisce se un file non c'è nell'elenco o ne ha di più, e dice cosa usare al posto del tempo; fallisce anche se l'elenco ne ammette più di quante ce ne sono, perché resti vero. I tre motivi sono: un'attesa a giri con una condizione e un tempo massimo dentro un helper comune, un server lento simulato, la prova che qualcosa non succede o che un tempo deve passare (una prova così non fallisce per un runner lento: al più non prova niente). Nessun test di concorrenza è nell'elenco. **L'elenco di oggi**, in tutto 37 attese in 17 file:
    - **a giri** (3, ognuna in un helper comune con la sua condizione e il suo tempo massimo): `LockWait.kt` (il lock, 20 ms), `Mailbox.kt` (la posta, 100 ms), `ShellPages.kt` (`awaitCondition`, la pagina, 30 ms);
    - **server lento simulato** (2, uno per file): `FakeSmtpServer` (la modalità lenta, che risponde a ogni passo con 2 secondi di ritardo, per provare il tetto dell'invio) e `MenuSlowUploadE2eTest`;
    - **qualcosa che non succede, o un tempo che deve passare** (da 1 a 11 per file): `LoadingStateE2eTest` (5: la barra non lampeggia, e un `Thread.sleep` di 100 ms nel gestore che fa da server lento), `MessagesE2eTest` (1: il messaggio che dura 6 secondi), `NavigationE2eTest` (2), `HistoryE2eTest` (3), `HistoryRecoveryE2eTest` (1), `HistoryConsistencyE2eTest` (11: la risposta in ritardo di un «indietro» e il giro che aspetta che indirizzo e pagina vadano d'accordo), `ArrivalsDayE2eTest` (1: la sessione scaduta), `ArrivalsE2eTest` (1: il doppio tocco), `EnrollmentE2eTest` (1), `LoginE2eTest` (2), `RememberE2eTest` (2: la sessione che dura un secondo deve scadere, TALITA-15) e `RoomsQaE2eTest` (2: le frecce e la scelta che non spediscono niente).
    - Si sono tolte: le dieci dei test di concorrenza, `RoomServiceTests` e `RoomsReviewQaE2eTest` (copie dell'helper), `MaestriLayoutE2eTest` (lo scorrimento verso l'avviso), le tre della posta (`ReminderQaE2eTest`, `MaestriE2eTest`, `ReminderE2eTest`). Portare le ultime sull'orologio finto di Playwright (`page.clock()`) è un seguito possibile e non è in questo ticket.

**Parte 2: i testi pubblici (criteri 10-17)**

- **Gli aiuti** sono quattro costanti di `PublicText` (`TITLE_HELP`, `PLACE_HELP`, `INFO_HELP`, `BRING_HELP`), usate da `new.jte`, `datesForm.jte` e `infoForm.jte`: uguali in ogni pagina in cui il campo compare, ognuna con dove compare il testo e, in fondo, la regola (`RULE`). «Serve per aprire le iscrizioni» è uscito dall'aiuto di «Luogo» (lo dice il dettaglio della convivenza, con il collegamento al campo). Un test cerca le parole campo per campo e pagina per pagina (bozza, aperta, chiusa, finita), con `aria-describedby`; due test dei vecchi aiuti di «Informazioni» (`GatheringPagesTests`, `GatheringE2eTest`) passano alla nuova frase.
- **L'interfaccia `PublicNames`** sta in `talita.gathering` (il pacchetto non legge le tabelle dei bambini: regola di TALITA-4) e la realizza `KnownNames` in `talita.registration`, come `RegistrationUsage`. È **una sola query per tutti i testi di un form**, che riceve i testi e risponde solo sì o no per ciascuno, nello stesso ordine: i nomi restano nel database, non arrivano all'applicazione, non si salvano, non si tengono fra due richieste e non vanno nel log (a INFO nessun log delle query, e il codice non ne scrive). `GatheringChecks` resta fatto di funzioni pure: `title`, `place`, `info` e `whatToBring` danno un `TextCheck` con quello che hanno trovato (email, telefono, IBAN) e, se il testo non è vuoto né troppo lungo, `askForName`; il controller chiede i nomi per i testi che restano e `GatheringChecks.withNames` mette insieme gli errori. **Un solo errore per campo**, che elenca tutto: «Qui ci sono nome e cognome di una persona e un numero di telefono. Toglili: …», il nome per primo, sempre al plurale con il nome; senza il nome le frasi di prima non cambiano. La lunghezza si controlla prima e un campo vuoto non si controlla.
- **Come si confrontano i nomi** (`KnownNames`, la stessa normalizzazione da tutte e due le parti): `unaccent(lower(…))` come i doppioni di TALITA-5; gli apostrofi dritti e curvi sono uguali; un tab o uno spazio che non va a capo è uno spazio, e gli spazi di fila sono uno; ogni altro carattere che non è una lettera, una cifra, un trattino basso o un apostrofo (virgola, punto, trattino, parentesi, a capo) diventa un separatore. Il testo si legge con uno spazio prima e dopo, così il nome si trova solo come **parole intere**, e nome e cognome devono essere **vicini, con solo spazi in mezzo, in un ordine o nell'altro**: «Luca Rossi», «rossi luca» e «LUCA ROSSÌ» si trovano; «Lucarossi», «Luca, Rossi», «Luca e Rossi», «Luca» e «Rossi» da soli, no. Un nome di due parole («Anna Maria») si trova solo intero. Un testo con i caratteri di una regex o di un LIKE è solo testo (il confronto è una ricerca di sottostringa, senza espressioni regolari costruite con i nomi). **Scelta**: niente confronto con espressioni regolari costruite sui nomi, perché un cognome con parentesi o punti le romperebbe; la normalizzazione trasforma la punteggiatura in un separatore e il confronto è `position(…)`.
- **Chi conta**: ogni riga di `child` (di questa convivenza o di una passata, anche dal cartaceo) e di `teacher`; un bambino cancellato non conta più; senza bambini (il primo anno) restano i maestri; un testo salvato prima che il bambino arrivi resta com'è finché qualcuno non salva di nuovo quel form, e allora l'errore compare anche sotto un campo che il maestro non ha cambiato. I form restano solo per i maestri (403 a un genitore, anche a mano, con il suo test). Falsi positivi: un bambino che si chiama come un gioco («Marco Polo») blocca quel testo, e non c'è «salva lo stesso»: si scrive in un altro modo.
- **Documenti**: `docs/02-modello-dati.md` (le righe «Bambino», «Maestro» e «Convivenza»: il nuovo uso del nome), `docs/03-privacy.md` (fra le misure della pagina informativa e dei promemoria) e la guida (sezione 6, «Testi pubblici (TALITA-16)»). L'informativa non cambia: è una misura di protezione, e Matteo la fa verificare con le basi giuridiche già in lista.

**Parte 3: la durata della build (criteri 18 e 19)**

- **Misura** (la macchina di sviluppo, 12 core; sulla CI i numeri sono più alti e la ripartizione è la stessa; report di Gradle, `--profile` e i tempi per classe dei `TEST-*.xml`). Prima di questo ticket la build completa era di circa 29-30 minuti (sulla CI, 28,7 su `main`), così divisi:
    - **e2e su telefono e desktop: 26 min 6 s, l'89%.** 717 prove (377 test, ognuno su due profili) che sommano 1.542 s, cioè **2,15 s a prova** (mediana 1,67 s, il 90% sotto i 3,7 s): una distribuzione piatta, nessuna classe che pesa da sola (la più lunga, `ArrivalsDayE2eTest`, ha 28 prove e 117 s).
    - **unitari: 2 min 28 s, l'8%.** 980 test che sommano 139 s (0,14 s l'uno). Quello che li circonda è poco: 15 contesti Spring che si avviano (64 s in tutto) e 17 container (47 s: Postgres e Mailpit), perché i test con la stessa configurazione dividono un contesto solo e i 14 contesti diversi hanno proprietà diverse (il server giù, senza indirizzo, una quota piccola) che servono.
    - **preparazione: 46 s, il 3%.** jOOQ 3,5 s (un Postgres usa e getta e Flyway), Tailwind 0,2 s (il binario è in cache; il primo scaricamento no), Kotlin 38 s fra codice, test ed e2e (`compileTestKotlin` 21 s), jar 1 s.
    - **Dentro un e2e**: aprire contesto e pagina del browser 28 ms; accedere con il link 333 ms (mediana), il 20% di una prova media; l'avvio del contesto Spring e dei 3 container dell'intera corsa, 12 s e 5 s, una volta sola; **axe è il costo più grande**: su tre classi di prova (57 prove) 106 chiamate che costano 0,51 s di analisi più 0,10 s per aspettare le animazioni, 65 s su 152, cioè il **43%**. Un browser solo per tutta la corsa (già così). Spegnere le tracce di Playwright non cambia niente (191 s contro 195 s su 69 prove): non è lì.
- **La causa principale del passaggio da circa 6 a circa 30 minuti è il numero di e2e, non il costo di ognuno.** Da 89 test e2e (circa 180 prove, circa 6 minuti) alla fine di TALITA-2 a 377 (717 prove) dopo TALITA-13: quattro volte tante, con un costo per prova che non è cambiato (2,15 s). Ogni ticket ha aggiunto da 30 a 45 test e2e su due profili, e ogni test guarda la pagina con axe una o più volte. I contesti Spring, i container, il browser e l'accesso, che erano i sospetti, valgono insieme meno del 10% e non c'è un posto dove la build perda tempo senza motivo.
- **Correzioni economiche**, senza togliere test né criteri, senza servizi esterni e senza job a pagamento:
    - **Due JVM per gli e2e** (`maxParallelForks = 2` nella suite `e2eTest` di `build.gradle.kts`; `-Pe2eForks=1` per tornare a una sola, a guardare un guasto). Ogni JVM ha tutto suo: l'applicazione, il suo Postgres e il suo Mailpit di Testcontainers (porte a caso) e il suo Chromium, quindi i test non condividono niente (hanno già i loro dati e le loro convivenze: ognuno riparte da zero nel suo database); le classi vanno a chi è libero. **Misurato, con tutti i 723 e2e e `taskset` su 4 core per assomigliare al runner di GitHub: 13 min 45 s contro 26 min 6 s, il 47% in meno, con la stessa durata per prova (+3%) e tutti i test verdi.** Il guadagno vero lo dirà la CI della PR.
    - Le attese a tempo (parte 1) fanno guadagnare poco, ma tolgono le dieci che erano sui lock e le tre della posta; le 37 che restano, nei test su due profili, valgono circa un minuto in tutto.
    - **Dopo**: la build completa (`./gradlew build`: 1.013 unitari e 723 e2e) passa in **18 min 50 s** con la corsa limitata a 4 core (`taskset`) e la macchina carica (load average 8: la sessione di TALITA-15 lavorava accanto): unitari 2 min 50 s, e2e 15 min 50 s; i soli e2e, a macchina meno carica, 13 min 45 s. **Prima**, senza limiti di core, circa 29 min 20 s (26 min 6 s di e2e, 2 min 28 s di unitari, 46 s di preparazione). Con più core a disposizione e meno carico il confronto sarebbe più netto: questo è il peggiore. Lo smoke test del jar passa. Il numero vero, per la CI, lo dice la PR.
    - **Non si fa**: ridurre le chiamate ad axe (cambierebbe quello che ogni test verifica), un unico accesso per tutti i test (romperebbe l'isolamento: ogni test riparte da un maestro nuovo e dal suo database), spegnere la traccia (non serve). Se la CI dovesse mostrare più instabilità con due JVM, `maxParallelForks` torna a 1 con una riga e il limite di 45 minuti resta.

**Parte 4: il testo dei promemoria con ogni titolo (criterio 20)**

- Il titolo non ha mai un articolo davanti: va fra virgolette basse, dopo «per», che funziona con ogni titolo. Oggetti: «Iscrizione in forse per «Campo estivo»» e «Iscrizioni aperte per «Campo estivo»» (prima «alla …» e «: …»); testi: «c’è almeno un’iscrizione in forse per «Campo estivo» (date).» e «ora sono aperte le iscrizioni per «Campo estivo» (date).» (prima «quelle della …»). Il testo resta fisso nel codice e nessun dato dei bambini entra nelle mail; la guida (sezione 6, «Promemoria») ha le parole, e i test di t13 c08 sono aggiornati. Un test nuovo (`t16 c20`) prova cinque titoli, fra cui «Il ritrovo», e cerca un articolo prima delle virgolette.

**Parte 5: il tempo massimo dell'invio intero (criterio 21)**

- **Il problema**: i timeout di 10 secondi sono **per passo** (connessione, risposta, scrittura), e un server che accetta la connessione e poi non risponde li fa sommare: il saluto, poi `EHLO`, poi `HELO` sono 30 secondi; e un server che si ferma a metà elenco farebbe aspettare 10 secondi a ogni mail. Sopra i 20 di htmx.
- **Il tetto**: `Mailer.LIST_LIMIT`, **15 secondi** per l'invio di un elenco intero (una costante, non una proprietà: è un limite del protocollo con htmx, non una scelta di chi installa). `Mailer.sendAll` non usa più `JavaMailSender.send(vararg)` (che non dice a che punto è arrivato) ma manda le mail **una alla volta in una sola connessione** (`Transport` di `JavaMailSenderImpl`: stesso host, porta, utente e password), in un thread suo che il chiamante aspetta al massimo 15 secondi. Si distingue **per tipo di eccezione**, come la dà Angus Mail 2.0.5 (verificato con il server finto): una **`SendFailedException` semplice** è il rifiuto dei destinatari di quella mail, con un 5xx (l'indirizzo non esiste) o con un 4xx (greylisting, casella piena: `validUnsentAddresses` e nessun `invalidAddresses`) ed è un fallimento di quella mail sola: le altre vanno avanti. Fermano l'elenco ciò che non è una `SendFailedException` (un passo che non risponde, un socket rotto) e le sue sottoclassi, cioè i rifiuti dell'invio intero: `SMTPSendFailedException` (`MAIL FROM` rifiutato, `DATA` o il testo rifiutati, un 4xx del fornitore per il limite), `SMTPSenderFailedException` e `SMTPAddressFailedException` (che quella semplice porta dentro); stanno nel modulo di runtime, quindi il controllo è sulla classe esatta e non con `is`. In tutti i casi che fermano **le mail rimaste falliscono subito**, senza aspettare ognuna i suoi 10 secondi. Dopo ognuno di questi rifiuti la connessione resta aperta, e la mail dopo avrebbe la stessa risposta (stesso mittente, stesso testo, stesso limite): andare avanti non dava niente se non altri giri di comandi (commento di CodeRabbit 4433315905). **Una prima versione del controllo guardava gli indirizzi non validi, e fermava l'elenco anche per un 450 a un destinatario solo (D2 della QA, commento Jira 11010): corretto con la distinzione per tipo, e un test con un 450 e un 452 al secondo di quattro.** **Allo scadere dei 15 secondi non parte nessuna mail nuova; quella già in corso arriva lo stesso ma non viene contata, quindi la pagina e il registro possono dirne una in meno.** Il chiamante va avanti con i numeri di quel momento. Il tetto è un **momento assoluto** (`System.nanoTime()` più 15 secondi, preso prima di far partire il thread), lo stesso per il chiamante e per il thread: il thread lo guarda, sotto lo stesso lock, prima di ogni mail, **di nuovo subito prima di `sendMessage`** (dopo che la connessione è aperta e il messaggio è pronto: saluto ed `EHLO` sono passi con il loro tempo, e possono finire dopo la scadenza; secondo commento di CodeRabbit nello stesso thread) e quando una mail finisce, e non dipende dal chiamante (commento di CodeRabbit 4433480248: con il solo `gaveUp` impostato al ritorno del `join`, un invio che finisce proprio allo scadere poteva far partire un'altra mail). Una mail che finisce dopo la scadenza non si conta; il motivo si scrive una volta sola. Il thread chiude la connessione quando finisce il passo in cui si trova, al più dopo un altro timeout. Il test (`MailListTests`, t16 c21) accorcia il tetto a 2,5 secondi (`Mailer.listLimit`, solo per i test) con un server che risponde con 600 ms di ritardo: la prima mail comincia prima della scadenza e finisce dopo, arriva e non si conta, e la seconda non parte (un solo `MAIL FROM`); un secondo test (tetto di 1,5 secondi, risposte con 1,2 secondi di ritardo) apre la connessione dopo la scadenza e il server non vede nessun `MAIL FROM`.
- **Decisione di Matteo su D1** (rilievo della QA, commento 11005 di Jira): il comportamento del codice resta com'è e si correggono i documenti. La frase vale ovunque se ne parli: allo scadere dei 15 secondi non parte nessuna mail nuova; quella già in corso arriva lo stesso ma non viene contata, quindi la pagina e il registro possono dirne una in meno.
- **Due effetti dello stesso caso, accettati da Matteo** (commento di CodeRabbit 4431895585, Major, sulla PR 14; «sì su D1, esteso a questo caso», niente modifiche al codice): il chiamante va avanti, quindi `Reminders.send` rilascia il lock e `Mailer` restituisce il posto di ogni mail che non è `SENT`, anche di quella in corso. **(1) La quota**: il conto del giorno può segnarne una in meno di quelle partite davvero. **(2) Il sollecito doppio**: è possibile solo se nessuna mail è stata contata (`reached == 0`: nessuna riga in `reminder_batch`, quindi niente attesa di 7 giorni) e un maestro preme di nuovo prima che il thread chiuda, al più un timeout SMTP dopo (10 secondi): nel caso peggiore la persona la cui mail era in corso riceve due volte lo stesso sollecito. Con almeno una mail contata la riga c'è e il secondo invio trova «troppo presto».
- **Cosa resta come prima** (regole di TALITA-13): la pagina dice «Mandato a N persone su M…», la riga del registro c'è solo se almeno una mail è partita, i codici per smettere sono scritti e confermati prima dell'invio, il lock consultivo e la transazione si rilasciano quando la richiesta finisce, i posti non usati si restituiscono alla quota. La riga di TALITA-13 su `Mailer.sendAll` e su `MailSendException.failedMessages` è superata da questa.
- **Test** (`ReminderTimeLimitTests`, con `FakeSmtpServer` che ora può tacere dopo il saluto o dopo due mail): un server che saluta e poi tace fa fallire l'invio al primo passo che non risponde, senza mail partite, senza riga, con i codici scritti, il lock libero e la connessione chiusa; uno che si ferma dopo due mail di sei dà «Mandato a 2 persone su 6» in un passo solo e non in quattro; uno che risponde a ogni passo ma piano è fermato a 15 secondi, con i numeri di quel momento (le mail contate come partite sono state prese dal server; una in corso può essere arrivata e non contata). I test usano timeout di 3 secondi per passo e il tetto vero.

## 2026-11-02: scelte di TALITA-19

Il segno dell'arrivo vale per tutti i giorni a cui il bambino è iscritto. La richiesta è di Matteo, il 2/11, mentre provava l'app con dati di prova: in «Arrivi» ogni tocco segnava un solo giorno, e con 30 bambini erano circa 90 tocchi invece di 30; il registro di carta che l'app sostituisce segna solo l'arrivo. Un branch e una PR, tre passi come commit nell'ordine del piano: le regole, le pagine, i documenti (i mockup di Grace Kerning sono in `docs/design/TALITA-19/`, nel primo commit). **Nessuna migrazione e nessun campo nuovo**: la prossima resta V13.

**Le tre scelte, di Matteo (2/11/2026, commento 11019: «valgono le raccomandazioni»)**

- **L'arrivo vale per i giorni iscritti di fila.** Il segno scrive la riga del giorno e quelle dei giorni dopo che l'iscrizione comprende, uno dopo l'altro, e si ferma al primo che l'iscrizione non comprende, che non è della convivenza o che ha già la sua riga. Il solo pranzo conta come gli altri giorni. Chi non c'è sabato non è presente domenica per un arrivo di venerdì: si segna quando torna. Altrimenti un bambino che non torna resterebbe presente senza che nessuno l'abbia visto.
- **I giorni dopo oggi sono presenze solo dal loro giorno.** Le righe dei giorni che non sono arrivati ci sono, ma nessuna lista, riepilogo, registro o elenco per la struttura le conta; le mostra solo la scheda, come «Sarà presente», con «Togli». Altrimenti l'elenco di domenica stampato venerdì direbbe presenti bambini che nessuno ha ancora visto. A mezzanotte, senza scritture e senza job, diventano presenze.
- **«Togli» toglie il giorno e i giorni dopo di fila che hanno una riga**, cioè «da qui non c'è più». Per chi va via sabato sera si toglie la domenica dalla scheda (un giorno dopo oggi si può togliere); un segno sbagliato si annulla con un tocco, perché un tocco toglie tutto il segno.
- Matteo ha confermato anche **la nota di riga del design** (compare solo se il bambino aveva già altre presenze: sotto) **e la frase in più nell'informativa completa**, dove dice «il giorno e l'ora in cui un maestro segna che un bambino c'è»: aggiunge che il segno dell'arrivo vale anche per i giorni dopo a cui il bambino è iscritto, finché un maestro non lo toglie.

**Cosa vuol dire «presente» (criterio 7)**

Un bambino è **presente** in un giorno se, e solo se: l'iscrizione non è ritirata, c'è la riga di `checkin` di quell'iscrizione e di quel giorno, e il giorno non è dopo oggi (giorno di Roma, dal `Clock`). Lo decide una funzione sola, `ArrivalsData.present(registration, day)`, con «oggi» letto da `Arrivals.load` (`GatheringReader.today()`) e tenuto dentro `ArrivalsData`. La leggono la lista, il riepilogo, il registro e l'elenco per la struttura, e la leggeranno i moduli di TALITA-20; nessun'altra classe conta le righe di `checkin` per dire chi c'è (R3 e le cancellazioni guardano solo se le righe esistono, come prima). `presence()` resta la riga così com'è, e serve alla scheda, che distingue i giorni dopo oggi. Un test (`PresentRuleTests`, t19 c07), con le righe di Luca portate avanti, Sara ritirata con la riga di venerdì e Nicolò non previsto, prova che i quattro modi di leggere dicono gli stessi presenti.

**Nessun campo nuovo**

Il segno scrive subito le righe dei giorni dopo, nella stessa transazione e sotto `Registrations.lock` (`on conflict do nothing`, come prima); chi legge le conta come presenze solo dal loro giorno; un'uscita è togliere righe, non un dato in più (niente orario di uscita, che resta in «Mai» di `docs/02-modello-dati.md`). L'alternativa, salvare solo l'arrivo e calcolare i giorni dopo a ogni lettura, avrebbe chiesto una colonna per l'uscita e la stessa regola ripetuta in ogni lettura, anche nelle query di R3 e delle cancellazioni. Lo scopo di `checkin` non cambia (registro della convivenza, riepilogo del giorno, elenco per la struttura); la riga di un giorno dopo ha il maestro e il momento dell'arrivo, che non è il momento di quel giorno, e la scheda lo dice («con l'arrivo, venerdì 17 alle 18:47»). Esattezza (art. 5.1.d): le righe dopo oggi che non valgono più si cancellano al ritiro e alla correzione; il limite dichiarato è il bambino che va via senza che nessuno lo tolga, che resta presente, come sul registro di carta (la legenda del registro lo dice: «controlla con la conta della mattina»).

**Come si tiene vero (criteri 12-14)**

- **`FuturePresences`** (`talita.checkin`) è un componente che ha come dipendenza solo l'orologio e realizza due interfacce: `WithdrawalListener` (di TALITA-11, per il ritiro) e il nuovo **`CorrectionListener`** (`talita.registration`, con lo stesso schema: un'implementazione prende solo il `DSLContext` della transazione, così non c'è un giro di dipendenze con `Checkins`, che usa `Registrations`). `Registrations.update` lo chiama dopo `writeDays`, nella stessa transazione, con `ObjectProvider` come `onWithdrawal`. Tiene le righe dopo oggi solo se l'iscrizione non è ritirata, comprende ancora il giorno e il giorno prima ha una riga; le righe di oggi e dei giorni passati non si toccano, e un giorno tolto dall'iscrizione resta «non previsto». «Rimetti confermata» non chiama niente: non scrive righe (una ritirata non ha righe dopo oggi) e il bambino si segna di nuovo. Aggiungere un giorno non scrive righe.
- **`Checkins.mark`** scrive sempre la riga del giorno toccato (anche non previsto, con l'avviso di sempre) e poi i giorni dopo che sono della convivenza, compresi dall'iscrizione e senza riga; `MarkResult.Marked` porta i giorni scritti. **`Checkins.unmark`** controlla solo che il giorno sia della convivenza: togliere un giorno dopo oggi si può, e togliere un giorno senza riga è `AlreadyUnmarked` (200) anche dopo oggi; non c'è più `UnmarkResult.NotYet`, e `Unmarked` porta i giorni tolti.
- **L'invariante dei test** (t19 c14): dopo ogni segno, «Togli», ritiro, correzione, «Rimetti confermata», cambio delle date e mezzanotte, ogni riga di un giorno dopo oggi ha l'iscrizione non ritirata, il giorno compreso e una riga il giorno prima. È un test casuale con il seme fisso (240 passi, tre mezzanotti, 4 bambini, i giorni della convivenza che cambiano), che conta anche quante volte ha trovato righe dopo oggi prima di un ritiro e di una correzione. Con `corrected` svuotato in `FuturePresences` falliscono t19 c13 e c14 (il passo 79 del test casuale).

**Scelte di sviluppo che non sono nell'analisi**

- **La nota di riga cambia il criterio 16** (il design, norma 4, e Matteo): «Segna presente» che scrive più giorni mette la nota «Segnata anche per…» solo se il bambino aveva già altre righe, e «Togli» che toglie più giorni la mette sempre («Tolta anche per…»). Come si sa che aveva altre righe: dopo il segno il controller chiede le righe dell'iscrizione e ne cerca una che non è fra i giorni scritti (`Checkins.ofRegistration`, una query). La nota dice i giorni dopo quello della riga.
- **La riga piccola della scheda** (`CardPresenter.whenMarked`): «alle 18:47» se la riga è stata scritta nel suo giorno, «con l'arrivo, venerdì 17 alle 18:47» se è stata scritta in un giorno prima (il giorno è quello in cui è stata scritta, non quello dell'arrivo vero), «il 20 settembre alle 10:07» se dopo il suo giorno (la trascrizione). Lo usa anche «Era già presente»: se la riga trovata viene da un arrivo di un giorno prima, la frase lo dice.
- **L'avviso di un giorno che non è arrivato** è un solo paragrafo di testo semplice, come nel mockup (il grassetto del commento di design segnava solo la frase nuova nella tabella). Il nome accessibile di «Togli» che toglie più giorni lo decide `ArrivalsData.takenWith` (i giorni dopo, di fila, che hanno una riga), letto uguale nella lista e nella scheda.
- **Le parole in un posto solo** (`CheckinFormat`): `daysInSentence` (1, 2, 3 giorni o «da giovedì a domenica»), `markedHead` e `unmarkedHead` («Presenza segnata», «Presenza segnata per venerdì, sabato e domenica»), `GROUP_RULE` e `staysNote`; la legenda del registro è `PrintPresenter.LEGEND`. La guida (sezioni 2.8, 5 e 6) ha la regola e le parole, e il test dei documenti cerca la legenda.
- **Test**: `ArrivalWeekend` è il set-up comune di venerdì, sabato e domenica con Luca, Sara e Nicolò (oggi è il giorno `first` dopo venerdì). `PresentRuleTests` sposta l'orologio di giorni interi (`MutableClock`, che di solito va solo avanti e vale per tutti i test dello stesso contesto): ha un contesto suo (la proprietà `talita.test.moves-the-clock`) e **ogni test che sposta l'orologio lo rimette com'era alla fine, anche se fallisce**, con `MutableClock.offset()` e `restore()` (in `@BeforeEach`/`@AfterEach` in `PresentRuleTests`, in un `try`/`finally` in `ArrivalWeekendE2eTest.keepingTheClock`): gli altri test non dipendono dall'ordine e non trovano giorni di troppo (è l'unica eccezione alla regola «l'orologio non torna indietro»: i dati del test sono suoi, le convivenze degli altri nascono da «oggi»). Negli e2e l'accesso si chiude dopo 12 ore, con lo stesso orologio, quindi dopo ogni mezzanotte la persona rientra con un link nuovo (`nextDay()` di `ArrivalWeekendE2eTest`).
- **Il genitore** non vede mai le presenze: 403 a mano su `/arrivi/{id}/presenze` e `/presenze/togli` (`ArrivalsAccessTests`, t19 c19), e le sue pagine non dicono «presente» né «arrivo». Il ritiro e la correzione fatti dal genitore cancellano le righe dopo oggi come quelli del maestro, senza mostrargliele. Nessun nome nel log (t19 c19, sui servizi e sulle pagine).

**I test di TALITA-6 che cambiano**

- **Per le regole** (l'arrivo scrive più righe; dove il test vuole una riga sola si usa un'iscrizione con quel giorno solo, come dice l'analisi): `CheckinServicesTests` t6 c04 c06, c06 (il nome dice «quando nessun giorno dopo ha una riga»), c07, c08 (in forse), c08 (ritirata), c15 (prima dell'inizio: «Togli» dopo oggi non è più 409), c15 (dopo la fine), c20 (due maestri) e c20 (lo stesso maestro); `ArrivalsPagesTests` t6 c04 (Segna presente), c04 c06 (Togli) e c20; `ChildCardTests` t6 c06 (la scheda), c06 (senza JavaScript) e c07; e2e `ArrivalsE2eTest` t6 c04 (la lista, il doppio tocco su Segna presente e quello su Togli), c05 c06 (doppio tocco sulla scheda), c19 c20 e c21, `ArrivalsDayE2eTest` t6 c32 (una giornata) e c03 c04 c13 c17 c24 (senza JavaScript), `CardMoneyE2eTest` t6 c17.
- **Per le parole nuove** (frasi con i giorni, «da sabato in poi» nel nome di «Togli», avviso di un giorno che non è arrivato, legenda del registro, stato vuoto dell'elenco): `ArrivalsPagesTests` t6 c01 (il giorno dell'indirizzo), c04 e c04 c06; `ChildCardTests` t6 c08 (in forse); `PrintPagesTests` t6 c23 e c25; e2e `ArrivalsE2eTest` t6 c04 (la lista), c05 c06 (la scheda) e c07, `ArrivalsDayE2eTest` t6 c32, c29 e c30, `PrintE2eTest` t6 c23 c26. Il test t6 c31 delle informative (`ArrivalsLogAndPagesTests`) cerca la frase in più.

**Fuori da questo ticket**: un «Togli» direttamente nella lista di un giorno dopo oggi, per chi va via sabato sera (oggi si apre la scheda e si tocca «Togli» su domenica): da vedere dopo la prima prova con i maestri; un'uscita con firma e l'orario di uscita (restano in «Mai»); chi dorme lì notte per notte (la presenza resta per giorno, TALITA-11); i moduli della struttura, come il registro per la tassa di soggiorno (TALITA-20, che legge `present`).

## 2026-11-02: scelte di TALITA-20

Anagrafica delle strutture: il luogo e le camere non sono più della convivenza ma della casa dove si fa, e i moduli che la casa chiede si stampano dall'app. Un branch e una PR, in tre parti come passi dello stesso lavoro, ognuno con la build verde e i suoi documenti: **1. strutture e luogo** (criteri 1-11), **2. camere della struttura** (criteri 12-19), **3. moduli e dati dei maestri** (criteri 20-27 e 29-31, dopo il merge di TALITA-19). I mockup sono in `docs/design/TALITA-20/` (73 pagine, l'indice dice a quale parte appartiene ognuna). Le parti 1 e 2 si sviluppano prima, e la parte 3 dopo che TALITA-19 è su `main`.

**Le decisioni di Matteo (2/11/2026)**

- **L'idea** (descrizione del ticket): un'anagrafe delle strutture, cioè delle case per ritiri, con le **camere** (nome e posti letto) e i **moduli** che quella struttura chiede. I moduli sono documenti come il registro dei bambini presenti nella struttura, utili per la tassa di soggiorno o per adempimenti simili, e ogni struttura può chiederne di suoi; li vedono **solo i maestri**. **Il menù non c'entra**: resta della convivenza (TALITA-12), come se fosse un catering esterno. **Il luogo** e **le camere** della convivenza sono quelli della struttura. **Il referente** della struttura resta fuori: nessun nome né telefono di persone. **L'anagrafe si conserva** per più convivenze. **Scala minima**: due o tre strutture in tutto, niente ricerca, mappe o foto. **Si fa nel primo rilascio**, insieme a TALITA-19.
- **Commento 11017: i moduli sono una stampa generata dall'app** (opzione A), non un PDF caricato dalla struttura. «Documenti caricati» resta fra i «Mai», con la sola eccezione del menù.
- **Commento 11020**: (1) la pagina per i genitori e l'anteprima del link mostrano anche il **nome della struttura**, oltre al luogo: il nome non è un dato personale e ha i controlli dei testi pubblici; (2) **i dati dei maestri per la struttura** (il documento d'identità e il codice fiscale): l'app non li raccoglie e non li conserva, si inseriscono **nella funzione di stampa del modulo, al momento della stampa, e non si salvano**: campi compilati nel browser, senza invio, senza log e senza autocompletamento; (3) **un solo ticket**, con un branch e una PR, tenendo d'occhio il limite di 100 file di CodeRabbit (mockup esclusi); (4) **l'età al primo giorno** al posto della data di nascita.
- **Commento 11022: il codice fiscale dei maestri è confermato, compilato solo nel browser.** Il codice fiscale contiene sesso, data e luogo di nascita, che CLAUDE.md (regola 3) vieta di raccogliere: Talità non lo riceve e non lo salva (il campo non ha `name`, sta fuori da ogni form, non passa dal server né dal log), quindi la regola resta rispettata, e la conferma è questa riga. **Il foglio potrebbe non essere mai stampato**: la «stampa» può finire in un PDF salvato dal browser e mandato alla struttura; quel PDF contiene i valori scritti, ma resta sul dispositivo del maestro, fuori da Talità. `docs/03-privacy.md` e l'aiuto della stampa lo dicono. La verifica della persona competente sul codice fiscale resta fra le cose «prima del rilascio» di `docs/03-privacy.md`.
- **Commento 11023**: approvazione di analisi e design aggiornati. Un solo ticket; nome e luogo della struttura sulla pagina per i genitori; moduli come stampa dell'app con l'età al primo giorno; campi dei maestri solo nel browser. Le parti 1 e 2 si sviluppano subito, la parte 3 parte dopo il merge di TALITA-19.

**Parte 1: strutture e luogo (criteri 1-11)**

- **`V13__venues.sql`** (la prossima dopo V12: TALITA-19 non ha migrazioni). `venue` (`id`, `name`, `place`): il nome da 1 a 60 caratteri, con l'indice unico su `lower(btrim(name))` (`venue_name_unique`), e il luogo da 1 a 200. `gathering.venue_id` senza cascata (`gathering_venue_id_fkey`), con un indice; `gathering.place` sparisce, e il vincolo «completa fuori dalla bozza» chiede `venue_id` al posto di `place`. **I dati che ci sono passano** con un blocco `do $$ … $$`: ogni luogo diverso (senza maiuscole e spazi ai bordi) diventa una struttura, la più vecchia per prima (il primo `id` di convivenza che lo ha scritto), con **il testo della convivenza più recente** fra quelli che differiscono solo per maiuscole e spazi, e come nome il luogo tagliato a 60 caratteri e senza spazi ai bordi; se due luoghi hanno lo stesso nome dopo il taglio, il secondo prende ` (2)`, il terzo ` (3)` e così via, **tagliando prima il testo** perché in tutto stiano in 60 (e il ciclo riprova finché il nome è libero). Le convivenze con quel luogo la scelgono; una bozza senza luogo resta senza struttura. Il test di Flyway (`VenueMigrationTests`, criterio 11) apre un Postgres suo, applica fino a V12, scrive righe sintetiche con SQL semplice (le classi di jOOQ sono quelle dell'ultimo schema) e poi lascia girare V13: sei convivenze, quattro strutture, il nome reso unico, la bozza senza struttura, la colonna che non c'è più.
- **`GatheringVenues`** (`talita.gathering`, realizzata da `talita.venue.Venues`, come `RoomSummaries`): `find`, `findIn(context, id, lock)` e `all`. Il pacchetto della convivenza non legge la tabella `venue`. **`Gathering` ha solo `venueId`**: nome e luogo si chiedono ogni volta a chi li custodisce (`PublicInfos`, `GatheringPresenter`, `GatheringReader`), non si copiano. `GatheringInfo` ha `venueId`, `venueName` e `place` (`place` serve ancora al testo dell'affidamento e non cambia). `Missing.PLACE` diventa `Missing.VENUE` («Scegli la struttura», `#struttura`), `GatheringChecks.place` e `PLACE_MISSING` spariscono, `Limits.VENUE_NAME` (60) si aggiunge e `GatheringChecks.publicLine` è l'unico posto dei controlli di una riga pubblica (titolo, nome e luogo della struttura): le frasi sono le stesse.
- **Le due transazioni vanno in fila, nei due ordini** (criterio 5). La conferma di un'iscrizione legge **prima la convivenza e poi la sua struttura, tutte e due `for share`** (`GatheringReader.sharedIn`); la modifica della struttura (`Venues.update`) prende la riga della struttura `for update`; il cambio di struttura di una convivenza (`Gatherings.saveDates`) prende la convivenza `for update` e la nuova struttura `for share`. Nessuna scrittura prende le due righe nell'ordine opposto, quindi non c'è un incrocio che si blocchi. Il testo salvato ha sempre il luogo del database in quel momento: se la modifica viene prima, la conferma aspetta e trova il luogo nuovo (`TextChanged`, niente salvato); se la conferma viene prima, la modifica aspetta (`VenueTextTests`, due transazioni vere per ordine, con `LockWait`). **Cambiare il solo nome non rende vecchio nessun testo**: il nome non è nel testo dell'affidamento; cambiare luogo o struttura sì, e i testi già accettati non cambiano (sono salvati interi).
- **Una struttura usata non si toglie, e non perché lo dice solo il codice**: la chiave da `gathering` non ha cascata, e una richiesta a mano riceve 409 (`VenueRemoval.InUse`) con la pagina com'è e «Non è stato tolto niente. Questa struttura è usata da 1 convivenza.». Il conto si fa con la riga della struttura bloccata `for update`, e una convivenza che la sceglie nello stesso momento la blocca `for share` prima di scrivere la sua chiave: la rimozione aspetta e poi trova la convivenza (`VenueServiceTests`); se qualcosa sfuggisse, l'errore di chiave esterna (SQLSTATE 23503) vale lo stesso «usata». Una struttura che non c'è più, nella pagina o in una richiesta a mano, è la 404 di sempre (non c'è un «era già tolta» come per le camere: una struttura non si toglie con un tocco ripetuto).
- **La scelta nel form «Modifica titolo, date e luogo»**: il campo è `venue` (l'id) e il select ha id `struttura`; un valore che non è un numero, o è zero o negativo, è «Scegli la struttura.» (anche per una bozza, che altrimenti può restare senza struttura con il valore vuoto); un numero che non è una struttura (la pagina era vecchia, o una richiesta a mano) è lo stesso errore, 422 (`DatesResult.VenueNotFound`), con le scelte di adesso. Senza nessuna struttura al posto del select c'è la frase e «Nuova struttura», con un paragrafo che ha id `struttura` e `tabindex="-1"`, così il collegamento «Scegli la struttura» dell'apertura arriva da qualche parte. Il form porta `data-valore-struttura` (la struttura di adesso) per le righe di `app.js` del cambio con persone nelle camere.
- **«Nuova struttura» salvata** dice «Per usarla, scegli «…» in «Modifica titolo, date e luogo» della convivenza.» con «Vai alla convivenza», che porta al **dettaglio della convivenza corrente** (bozza o aperta) o a `/convivenza` se non ce n'è: un tocco, come dice il design. L'elenco, nella parte 1, ha il nome, il luogo e «Usata da N convivenze»; le camere e i moduli entrano nella riga con le parti che li creano.
- **`TeacherPaths`** ha `/strutture/**` (con il suo test: un genitore riceve 403 su ogni indirizzo, con una pagina e con un form, anche htmx, e chi non ha fatto l'accesso va a `/accedi`); la voce corrente della navigazione è «Convivenza». Un'icona nuova, `Icon.BUILDING_2` (`building-2`), e `listLink` ha il parametro `more` per le righe di dettaglio sotto la prima.
- **I test che c'erano** si adattano senza perdere nulla: `GatheringSupport.make` trova o scrive la struttura con il luogo che riceve (`place`, o `venue` con l'id), `makeVenue` ne scrive una e `reset` le cancella con le convivenze; i test che scrivevano il luogo della convivenza ora scelgono la struttura (e quelli del controllo dei nomi di TALITA-16 provano anche i due campi della struttura, con le stesse frasi).

**Documenti** (criterio 28, per quello che cambia in questa parte): `docs/02-modello-dati.md` (la riga «Struttura», «Convivenza» con il luogo dalla struttura, il nuovo nome dei controlli di TALITA-16 e l'affidamento), `docs/03-privacy.md` (la pagina informativa e l'anteprima con il nome della struttura, i cinque testi pubblici), `docs/01-contesto.md` (le strutture), questa voce e la guida (i mockup, `building-2`, la voce corrente, la riga con più dettagli, il dialogo di «Togli la struttura», la scelta della struttura, htmx e le parole). Un test (`VenueDocsTests`) cerca le frasi.

**Parte 2: camere della struttura (criteri 12-19)**

- **`V14__venue_rooms.sql`** (la prossima dopo V13: TALITA-19 non ha migrazioni). `room.venue_id` al posto di `room.gathering_id`, con la cascata dalla struttura (una struttura che nessuna convivenza usa si toglie con le sue camere), il nome unico nella struttura (`room_name_in_venue`, su `lower(btrim(name))`) e `unique (id, venue_id)`; `gathering` ha `unique (id, venue_id)`. `room_child` e `room_teacher` hanno anche `venue_id` e due chiavi composte ciascuna: verso la camera `(room_id, venue_id)` e verso la convivenza `(gathering_id, venue_id)`. Il database rifiuta una persona in una camera di un'altra struttura (`room_child_room`, `room_child_gathering_venue`, `room_teacher_room`, `room_teacher_gathering_venue`) e un cambio di struttura con persone nelle camere di prima, perché la chiave verso la convivenza non ha cascata sull'aggiornamento; quella verso la camera cascata sulla cancellazione, quindi una camera tolta lascia le sue persone senza camera, in ogni convivenza.
- **I dati di prima passano** (criterio 19; test `VenueRoomsMigrationTests` su un Postgres suo con dati sintetici): di ogni struttura una convivenza, fra quelle che hanno camere, tiene le sue, che diventano della struttura con gli stessi id, e chi ci dorme resta dov'è; le altre si cancellano con chi ci dormiva (nessuno, a convivenza finita: erano copie della stessa casa), e così quelle di una bozza senza struttura. **L'ordine della scelta** (corretto dopo la review di CodeRabbit, PR #16 e #17): prima la convivenza le cui camere hanno persone (`room_child` o `room_teacher`, che esistono solo per una convivenza non finita, perché `RoomsRule` le cancella). Fra quelle con persone, **prima le non finite** (l'ultimo giorno è oggi o dopo, giorno di Roma): se la V14 gira prima del job di pulizia, le assegnazioni rimaste in una convivenza già finita non devono vincere su una convivenza futura, che perderebbe le sue. Poi la **più vecchia** per primo giorno, poi l'id più basso (quella che sta succedendo: una più avanti, per esempio una aperta con i maestri già sistemati, non deve scalzarla). Se nessuna ha persone, una convivenza che non è una bozza, poi il primo giorno più recente, poi l'id più alto. Con il solo primo giorno, una convivenza chiusa ma in corso, con le persone nelle camere, perdeva le camere (e chi ci dorme, a cascata) per una bozza dell'anno dopo nella stessa struttura che le aveva già copiate. Due convivenze della stessa struttura con persone nelle camere non possono tenerle tutte e due (il nome è unico nella struttura): resta la più vecchia, e le persone dell'altra vanno rimesse nelle camere. La V14 non era su `main` né in produzione, e si è potuto cambiare il file. In produzione non ci sono dati (TALITA-8 e 9 aperti), ma la migrazione deve reggere dati veri.
- **`RoomAssignments`** (`talita.gathering`, realizzata da `talita.room.Rooms`, come `RoomSummaries`): `peopleIn` e `clearAll` di una convivenza. `Gatherings.saveDates` la riceve come parametro, come `usage` e `arrivals`, per non fare un giro fra i pacchetti (`talita.gathering` non legge le tabelle delle camere). `RoomSummary` dice anche la struttura (id e nome), per la scheda del dettaglio.
- **Il cambio di struttura con persone nelle camere** (criterio 12): con JavaScript il form «Modifica titolo, date e luogo» ha il dialogo «Cambiare la struttura?» (`#cambia-struttura`, di pericolo), che `app.js` apre quando la scelta cambia (il form ha `data-valore-struttura`, la struttura di adesso) e che al bottone scrive in `cambio` quante persone ha detto e manda il form; senza JavaScript, o se la pagina era vecchia, la risposta è la pagina `gathering/changeVenue.jte` con le stesse parole. Il server conta di nuovo le persone **sotto il blocco della convivenza** (`for update`, la nuova struttura `for share`): se sono di più di quelle che il maestro ha letto chiede di nuovo (`DatesResult.PeopleInRooms`), se no le toglie dalle camere (`RoomAssignments.clearAll`) nella stessa transazione del cambio e dice «Le 5 persone nelle camere di Casa del bosco sono senza camera.» (`VenueChanged`). Cambiare lo stesso valore, o una convivenza senza struttura o senza persone nelle camere, non chiede niente. **Il dialogo resta aperto mentre la risposta arriva** (difetto D1 del QA, mockup `convivenza-date-cambio-caricamento`): il bottone prende la classe `htmx-request` (la variante `busy:` mostra «Cambio…») ed è disattivato, e se la richiesta fallisce il messaggio chiude il dialogo e il campo `cambio` si svuota.
- **Una scelta e un cambio di struttura insieme** (criterio 16): la scelta di una persona legge la convivenza `for share`, come ogni altra modifica, e la camera `for share` fra le camere della struttura della convivenza; il cambio prende la convivenza `for update`. Chi arriva dopo il cambio con una camera della struttura di prima riceve **409** con le camere di adesso e «Non è stato fatto niente: nel frattempo la struttura della convivenza è cambiata. Le camere qui sotto sono quelle di adesso.» (`PlaceResult.OtherVenue`); una camera che non esiste è 404, come sempre.
- **Le camere si scrivono nella pagina della struttura** (`talita.venue.VenueRoomsController`: `/strutture/{id}/camere/nuova`, `…/{camera}/modifica`, `…/{camera}/togli`, solo maestri per `TeacherPaths`), con le regole di TALITA-11 (`RoomChecks`) e **in ogni momento**, qualunque sia lo stato delle convivenze, anche a tutte finite: le camere sono della casa. «Togli» di una camera con persone ha un dialogo (non di pericolo: le persone tornano fra quelle senza camera) che dice quante sono nelle convivenze **non finite** e, da due convivenze in su, «Succede in 2 convivenze.»; una camera dove nessuno dorme si toglie subito. La risposta è il blocco `#camere-struttura` intero con l'avviso `role="status"` in cima (htmx), o un 303 alla pagina con l'avviso lasciato in sessione in una chiave sua (`RoomFlash`); una camera già tolta è 200 con «La camera era già stata tolta.», mai un errore; una camera di un'altra struttura è 404. `Rooms.remove` prende la camera `for update` e dice quante persone e in quante convivenze (`RemoveResult.Removed`).
- **«Camere» della convivenza** (criteri 14 e 15): niente moduli di una camera e niente copia (`Rooms.copyPrevious`, `CopyResult` e i loro indirizzi spariscono: 404). La pagina ha tre stati: le camere della struttura, con «Per aggiungere, cambiare o togliere una camera apri Casa del bosco.» e il collegamento «Apri la struttura»; una struttura senza camere («Casa del bosco non ha ancora camere. Scrivile nella pagina della struttura: poi le trovi qui.», «Scrivi le camere»); una convivenza senza struttura («Le camere sono quelle della struttura: scegli prima dove si fa la convivenza.», «Scegli la struttura»). La scheda del dettaglio ha gli stessi tre stati. **«La convivenza è finita: chi dorme dove non si cambia più.»** al posto di «le camere non si cambiano più»: dopo la fine le camere della casa si cambiano ancora, chi dorme dove no.
- **Una camera cambiata durante una convivenza** (criterio 16): nome e posti nuovi sono in ogni pagina (le camere, la stampa, la scheda del bambino in Arrivi) perché si leggono dalla struttura a ogni richiesta, e i posti si ricontano; niente si copia.
- **Dopo la fine** (criteri 17 e 18): `RoomsRule` non cambia. Chi dorme dove si cancella e le camere restano con la struttura: «Le camere restano con la struttura, senza nomi: le trovi anche nella convivenza dell’anno dopo.» (`RetentionTexts`, la scheda della conservazione, la pagina e la stampa delle camere, l'informativa completa). La convivenza dell'anno dopo nella stessa struttura trova le camere vuote.
- **Una registrazione ritirata non è una persona della camera** nel conto di «Togli» e del dialogo: la riga non dovrebbe esserci (il ritiro la toglie nella stessa transazione), ma un backup può riportarla.
- **I test che c'erano**: `RoomTestKit` ha `venueOf`, `roomOfVenue` e `put`/`putTeacher` con la struttura, e `otherGathering` fa la convivenza in **un'altra** struttura (o in quella che gli si dà), perché le camere ora sono della casa; le scelte e i moduli di una camera passano a `VenueRoomFormsTests`, la copia sparisce, `TalitaApplicationTests` conta V14 e `ProjectFilesTests` non toglie più `building-2` (ora lo usano le strutture).

**Documenti (parte 2)**: `docs/01-contesto.md`, `docs/02-modello-dati.md` (la riga «Camera», il paragrafo delle camere della struttura), `docs/03-privacy.md` (le camere sono della struttura, la riga della conservazione), questa voce e la guida (il blocco delle camere nella pagina della struttura, i due dialoghi, le parole, la voce corrente). `VenueDocsTests` cerca le frasi.

**Parte 3: moduli e dati dei maestri (criteri 20-27 e 29-31)**

- **Dopo il merge di TALITA-19**: il branch porta `main` con un merge (non un rebase), e la stampa usa la regola «presente in un giorno» di TALITA-19 (`ArrivalsData.present`), l'unica che dice chi c'è: i bambini del modulo sono quelli presenti **in almeno un giorno** (non ritirati, per cognome e nome, un giorno che non è ancora arrivato non è una presenza). Le migrazioni restano in fila: V13 (strutture), V14 (camere), **V15** (`venue_form`); TALITA-19 non ne ha.
- **`V15__venue_forms.sql`**: `venue_form` (`id`, `venue_id` con cascata, `name` da 1 a 60 caratteri con l'indice unico `venue_form_name_in_venue` su `lower(btrim(name))`, e le quattro scelte `with_age`, `with_days`, `with_teacher_document`, `with_teacher_tax_code`, spente di partenza). **Un modulo è un nome e quattro scelte, mai un valore**: un test (`VenueFormsTests`) fissa le colonne e che l'unico testo è il nome.
- **Interfaccia e pacchetti**: `talita.checkin` dichiara `ArrivalForms` (`ofVenue`, `find`) e `VenueFormRef` (il nome e le quattro scelte, con `columns()` che dice «Nome e cognome, età al primo giorno e giorni di presenza. Maestri: documento e codice fiscale.»), e la realizza `talita.venue.VenueForms`, come `RoomSummaries`: Arrivi non legge la tabella dei moduli. Il modulo è della struttura: l'id di un modulo di un'altra struttura è un id che non c'è (404).
- **Scrivere i moduli** (`talita.venue.VenueFormsController`: `/strutture/{id}/moduli/nuovo`, `…/{modulo}/modifica`, `…/{modulo}/togli`, solo maestri per `TeacherPaths`): nome e quattro caselle in due gruppi, **mai spuntate di partenza**; 422 con il nome com'era scritto e le caselle com'erano spuntate; «Togli» risponde con il blocco `#moduli-struttura` intero e l'avviso in cima (htmx), un modulo già tolto è 200 con «Il modulo era già stato tolto.»; senza JavaScript la pagina di conferma e un 303 con l'avviso in sessione (`FormFlash`). Due maestri che scrivono lo stesso nome insieme: un 303 e un 422, mai un errore (prova con due transazioni vere). La riga della struttura, nell'elenco, dice anche i moduli («3 camere, 10 posti · 2 moduli»), e il dialogo di «Togli la struttura» dice che si cancellano anche le camere e i moduli.
- **Il nome del modulo non è pubblico ma ha i controlli dei testi pubblici**: email, telefono, IBAN e nome e cognome di una persona che l'app conosce, con la sua frase finale «Toglili: scrivi solo il nome del documento.» (`PublicText.DOCUMENT_CLOSING`; `Findings` porta la frase finale, quella dei testi pubblici resta «la pagina la legge chiunque abbia il link»).
- **La stampa del modulo** (`/arrivi/modulo/{id}`, `PrintController`, `ModulePresenter`, `checkin/moduleSheet.jte`): nome del modulo, convivenza, struttura, data e ora di stampa; i bambini presenti con, se il modulo lo chiede, l'**età in anni il primo giorno** (`RegistrationFormat.age`: mai la data di nascita) e una colonna per giorno; la tabella dei maestri con gli affidatari e tre righe vuote, con un campo per colonna (nelle righe vuote anche il nome). **Le righe dei bambini non hanno campi.** Un solo indirizzo con l'id del modulo, senza htmx e senza nomi in un indirizzo; senza bambini presenti lo stato vuoto che porta all'«Elenco per la struttura». Cosa non c'è mai è fissato da un test che cerca nel markup data di nascita, recapiti, segnalazioni, quote, pagamenti, camere e le indicazioni dell'app, e dal fatto che la stampa non legge le segnalazioni (nessuna lettura scritta).
- **I fogli**: `Pagination.module` (20 righe sul primo foglio e 26 sugli altri fino a 4 giorni, 19 e 25 oltre), la tabella dei maestri sullo stesso foglio se restano 8 righe (`venueReserve`), altrimenti su uno nuovo; «pagina N di M» (la parola del design, come le altre stampe, al posto di «foglio N di M» dell'analisi). **I giorni restano nella tabella dei maestri finché al nome restano almeno 27 mm** (`ModuleLayout.daysFit`, A4 verticale, 174 mm): con una colonna dei maestri fino a 6 giorni, con due fino a 3; l'età resta. Provato con il PDF di Chromium: 35 bambini, 7 giorni, età e due campi sono 2 fogli A4, con il titolo di colonna su ogni foglio e nessuna riga spezzata.
- **I campi dei maestri sono nella pagina e basta** (criteri 29-31, commenti 11020 e 11022): `<input type="text">` fuori da ogni `<form>` e senza `name`, con `autocomplete`, `autocorrect`, `autocapitalize` e `spellcheck` spenti, `maxlength` 20, 16 e 60 (il limite della cella, nessuna validazione), `data-solo-carta`, nome accessibile con colonna e persona o riga, nessun id né valore; `hx-history="false"` sulla pagina; **nessun codice copia il valore**: lo stampa il browser come testo della cella (il campo non ha bordo in stampa). In `app.js` solo poche righe: al `pageshow` con `persisted` svuotano i campi segnati. Un e2e (`ModuleSheetE2eTest`, `t20 c31`) prova che nessuna richiesta, nessun archivio del browser e nessun log hanno i valori di prova, che il PDF li ha e che dopo il ritorno e il ricaricamento i campi sono vuoti.
- **La conferma sul codice fiscale resta scritta in questa voce** (commento 11022, sopra): il codice fiscale contiene sesso, data e luogo di nascita, che CLAUDE.md (regola 3) vieta di raccogliere; Talità non lo riceve né lo salva, quindi la regola resta rispettata. Va con la persona competente prima del rilascio (`docs/03-privacy.md`, «Prima del rilascio»), insieme alla base giuridica dell'età e dei giorni e alla prova da Safari su iPhone.
- **Le informative** (criterio 27): «Chi li riceve» nella breve e «Chi vede i dati» nella completa dicono che la struttura riceve su carta da Talità nome e cognome dei bambini e dei maestri affidatari e, se il modulo lo chiede, l'età il primo giorno (non la data di nascita) e i giorni di presenza, e nient'altro; la completa dice anche che un maestro scrive al momento della stampa documento e codice fiscale degli affidatari, che restano nel suo browser e nel foglio, e che Talità non li riceve e non li conserva.
- **I test che c'erano**: `TalitaApplicationTests` conta V15, `VenuePagesTests` e gli e2e delle strutture dicono «· Nessun modulo» e il nuovo testo dello stato vuoto, e `ArrivalsLogAndPagesTests` cerca le frasi nuove delle informative. Il test della regola «niente email nei file» ha fermato un indirizzo scritto per intero in un test: gli indirizzi dei test si scrivono a pezzi.

**Documenti (parte 3)**: `docs/01-contesto.md`, `docs/02-modello-dati.md` (la riga «Modulo della struttura», i nuovi usi di «Data di nascita» e «Presenza», il «Mai» sui dati dei maestri), `docs/03-privacy.md` (cosa riceve la struttura, la riga «Modulo della struttura» in «Carta», i campi dei maestri e i loro limiti fra le misure, e in «Prima del rilascio» la base giuridica, il codice fiscale con la persona competente e Safari su iPhone), questa voce e la guida (la riga con riquadro d'icona, la scheda «Moduli», le caselle, i campi dei maestri, la stampa del modulo, la voce «Strutture» e le parole). `VenueDocsTests` cerca le frasi.

## 2026-11-18: scelte di TALITA-21

API REST di configurazione con il token personale di un maestro. Un branch e una PR, in tre parti come passi dello stesso lavoro (come TALITA-20), ognuna con la build verde, i suoi test e la sua parte di `docs/06-api.md`: **1. token e guscio delle API**, **2. strutture, camere e moduli**, **3. convivenza e documenti**.

**Le decisioni di Matteo (18/11/2026)**

- **Commento 11082: le API sono generiche.** Sono API REST che chiedono un token di autenticazione; che le usi Claude è un caso particolare. Per questo **Claude non compare** nell'interfaccia, nei testi, nei nomi di classi e rotte: la scheda del profilo è **«Token per le API»**, il pacchetto è `talita.api`, e `docs/06-api.md` descrive le API per qualunque client (un solo paragrafo dice come le usa Claude Code dal PC di Matteo). `docs/03-privacy.md` dice che le API non danno né ricevono dati personali, senza nominare un fornitore.
- **Commento 11083: le due domande aperte.** (1) Aprire, chiudere e riaprire le iscrizioni e mandare i promemoria **restano nell'app**: hanno effetti sui genitori e una mail non si ritira. (2) **Il controllo dei nomi risponde anche alle API** e si scrive in `docs/03-privacy.md`.

**Parte 1: token e guscio delle API (criteri 1-12 e 25-29 per quello che c'è)**

- **`V16__api_tokens.sql`**, la prossima dopo V15. `api_token` (account verso `teacher(account_id)` con la cascata e unico; SHA-256 di 32 byte, unico; giorno di creazione) e `api_request` (momento, metodo fra `GET`, `POST`, `PUT` e `DELETE`, rotta fino a 100 caratteri, codice fra 100 e 599, indice sul momento). Un test fissa le colonne di tutte e due.
- **Il token** è `talita_` e 43 caratteri base64url da 256 bit casuali (`ApiTokens`, l'unica classe che usa `api_token`, come `RememberedDevices`). Vale **fino al giorno di creazione più 30 compreso** (un giorno di Roma): `RetentionPolicy.apiTokenLastDay` e `apiTokenExpired`, e la riga si cancella la notte dopo con la regola `api-tokens`; il registro si svuota con `api-requests` (30 giorni). Tutte e due, come i dispositivi, non scrivono nel registro delle cancellazioni: il log dice solo quante righe.
- **La catena di sicurezza di `/api/…`** è una seconda `SecurityFilterChain` con `@Order(1)` e `securityMatcher("/api/**")`, senza sessione (`STATELESS`), CSRF, link, cookie né passkey. La catena delle pagine non cambia e non guarda l'intestazione `Authorization`: con un token le pagine mandano ad `/accedi` (con 302, come per ogni accesso mancante). `ApiResponseFilter` (dopo `HeaderWriterFilter`, così gli errori scritti da noi non perdono le intestazioni di Spring) dà a ogni risposta `Cache-Control: no-store` e `nosniff`, trasforma ogni `sendError` del framework in un errore JSON (404 per un indirizzo che non c'è, 405, 415) e ogni eccezione in un 500 senza dettagli. `ApiTokenFilter` legge `Authorization: Bearer`, conta la richiesta nel limite del token (`ApiRateLimit`, 60 al minuto a finestra fissa dal primo colpo, in memoria), rifiuta un corpo oltre 64 KB (`Content-Length`, e uno stream che conta per i corpi senza lunghezza) e scrive una riga nel registro con come è finita. Un `401` non scrive righe e ha una sola risposta (`ApiErrors.unauthorized`), uguale byte per byte; il log ha al più una riga WARN al minuto, con il numero dei rifiuti.
- **Il registro** (`ApiRequests`): la rotta è il modello della mappa di Spring (`/api/strutture/{id}/camere`), e un indirizzo che nessuna rotta di `/api/` ha preso è `/api/{altro}` (il gestore dei file statici ha `/**`, e quel modello non è una rotta delle API). **Una richiesta con un metodo che il registro non ammette (`PATCH`, `OPTIONS`, `HEAD`) non lascia una riga**: la tabella ha quattro metodi, e il rifiuto di un metodo che nessuna rotta usa non dice niente di utile al maestro. La scheda mostra «18 settembre alle 21:40 · POST camere · 201», con l'orario di Roma e senza anno, e la frase del codice sotto.
- **Il profilo** (`ApiTokenController`, `ApiTokenPresenter`, `profile/tokenBlock.jte`, `profile/tokenLog.jte`; il registro è fuori da `#token-contenuto`). **Differenze e aggiunte rispetto all'analisi e al design**: (1) gli indirizzi sono quelli dei dialoghi di sempre senza JavaScript, quindi oltre a `POST /profilo/token` e `/profilo/token/revoca` ci sono `GET /profilo/token` (il blocco di nuovo, per «Fatto»), e le pagine `…/revoca/conferma` e `…/nuovo/conferma`; `TeacherPaths` ha `/profilo/token/**` e il suo test di tabella cambia di una riga (`RolesTests`: l'elenco dei pattern e l'esempio di indirizzi, un cambiamento che il ticket impone). (2) **Senza JavaScript** la conferma con la passkey non c'è: `POST /profilo/token` risponde 409 con il profilo intero e dice che la conferma vuole JavaScript (stesso modo di «Togli una passkey»); anche «a mano», senza htmx, la risposta è un 409. (3) **«Crea un token nuovo» da attivo** ha il dialogo `#nuovo` con `azione=nuovo`; da vuoto e da scaduto il bottone è un form che crea subito. (4) **Il nome del file** (`dev.header`) è la proprietà `talita.api.header-file` (`TALITA_API_HEADER_FILE`), che il comando di salvataggio mostra. (5) **Un token scaduto** resta nella scheda («Scaduto», «È scaduto il …» con l'ultimo giorno in cui valeva) finché il job non lo cancella, e non c'è «Revoca». (6) L'avviso dopo «Esci da tutti gli altri dispositivi» arriva con `hx-swap-oob="true"` e senza `data-fuoco` (il fuoco resta all'avviso dei dispositivi); senza JavaScript lo lascia `AccessFlash` per la scheda. (7) Il registro è sempre in pagina per i maestri, anche vuoto. (8) `copyLink` di `app.js` cerca l'annuncio e l'errore nel gruppo `data-copia-ambito` più vicino (due cose da copiare nella stessa scheda), e senza gruppo come prima (nel dettaglio della convivenza non cambia).
- **«Esci da tutti gli altri dispositivi»** revoca il token nella stessa transazione (`OtherDevices.closeAllBut` ora dice anche se c'era un token); il dialogo e la riga sotto il bottone ne parlano solo se c'è. **«Cancella il mio account»** dice «Il token per le API, se ne hai uno: smette di funzionare.» per i maestri, **subito dopo la riga del ruolo** e non dopo quelle dei dispositivi come nel design: così la riga che il test di sempre cerca («Il tuo accesso a Talità. Il tuo nome e cognome…») resta com'è. I dialoghi dei maestri tolti hanno la frase in fondo («Se hai un token per le API…» / «Se ha un token…», sempre, senza interrogare chi ce l'ha). **L'informativa completa** ha una riga nella scheda dei tempi, con la frase del design.
- **Nessuna dipendenza nuova.** Jackson e il suo modulo Kotlin ci sono già. Il corpo delle richieste non passa dal `@RequestBody` di Spring (che per default ignora i campi sconosciuti e non distingue un campo mancante da uno `null`): `ApiBody` legge il JSON in modo stretto (un oggetto, solo i campi della classe della richiesta, i tipi giusti, quelli richiesti presenti) e `@ApiRequest` dice a `ApiDocsTests` di quale classe sono i campi della rotta.
- **Il pacchetto `talita.api`** non usa `DSLContext` né le classi di jOOQ, **tranne `ApiTokens` e `ApiRequests`**, che sono le due classi che possiedono la loro tabella (come `RememberedDevices`): il test del criterio 14 lo dice così.
- **Un'icona nuova**, `Icon.BOT` (`bot`), e `4.27` nella guida.
- **La graffa che mancava** alla fine di `docs/design/TALITA-20/talita-20.css` (segnalata dalla designer) è chiusa nel primo commit, insieme ai mockup di questo ticket.
- **`RepositoryRulesTests`** ha la regola che nessun file tracciato contenga `talita_` seguito da 43 caratteri base64url.

**Parte 2: strutture, camere e moduli (criteri 13, 14 e 22-24)**

- **Un punto solo per area, chiamato da form e API.** `VenueEdits`, `VenueRoomEdits` e `VenueFormEdits` (`talita.venue`) tengono i controlli (`VenueChecks`, `RoomChecks`, `VenueFormChecks`), la domanda sui nomi di persone (`PublicNames`) e la scrittura, e rispondono con un risultato (`Saved`, `Invalid` con i controlli di ogni campo, `NotFound`). Il nome già usato è un `Invalid` con la frase del form. `VenueController`, `VenueRoomsController` e `VenueFormsController` lo traducono in pagine come prima (stessa pagina, stesso codice, stessi campi riscritti); `VenueApi`, `VenueRoomApi` e `VenueFormApi` lo traducono in JSON. **I test delle pagine delle strutture, delle camere e dei moduli non sono cambiati.**
- **`Rooms.remove` ha `refusePeople`** (default `false`, come per le pagine) e un risultato in più, `RemoveResult.HasPeople(people)`: il conto delle persone (quelle delle convivenze non finite, lo stesso conto del dialogo) si fa sotto il lock della camera, nella stessa transazione del `DELETE`. Le pagine non lo chiedono mai: il loro dialogo è la conferma, e un `HasPeople` che arrivasse lì è un errore di programma.
- **`DELETE` risponde `200` con `{"message": …}`**, le stesse frasi dell'app («Struttura tolta.», «Camera tolta.», «La camera era già stata tolta.», «Modulo tolto.», «Il modulo era già stato tolto.»). `POST` risponde `201` con la cosa nuova; `PUT` `200` con la cosa com'è dopo.
- **La struttura ha un `notice`** nella risposta di un `PUT` quando una convivenza la usa, con la frase del form (`VenueTexts.SAVED_USED`). Il corpo di una lettura ha `notice: null`.
- **I campi dei moduli si chiamano come quelli del form** (`withAge`, `withDays`, `withTeacherDocument`, `withTeacherTaxCode`). In un `POST` quelli che non si scrivono sono `false`; un `PUT` li scrive tutti. I campi mancanti di un `POST` (il nome, il luogo, i posti) sono vuoti e danno il `422` del form, non un `400`: il `400` per un campo che manca è solo dei `PUT`, come dice l'analisi (criterio 9).
- **I posti letto sono un numero intero nel JSON**; un testo è un `400`. Il controllo dei posti è quello del form (da 1 a 50), con la sua frase nel `422`.

**Parte 3: convivenza e documenti (criteri 13, 15-21, 25 e 28)**

- **`GatheringEdits`** (`talita.gathering`) tiene quello che stava nel controller delle pagine: «Nuova convivenza» (la bozza che c'è già), «titolo, date e luogo» (dopo la fine le date non cambiano, la struttura e la quota intera fuori dalla bozza, la domanda sui nomi, l'ordine dei controlli), le quote (R2) e le informazioni, con i risultati `CreateEdit`, `DatesEdit`, `FeesEdit` e `InfoEdit`; e le frasi che dicono perché una quota o un giorno non si tolgono, `feesNotice` e la frase della bozza che c'è già. `GatheringController` le traduce in pagine, come prima: la stessa pagina, lo stesso codice e gli stessi campi riscritti, e **i test delle pagine della convivenza non sono cambiati**. `Gatherings.saveDates` non cambia: le API non mandano il numero delle persone da confermare (`confirmedPeople` resta `null`), quindi per un cambio di struttura con persone nelle camere il risultato è `PeopleInRooms`, che le API traducono in un `409` con il numero (`VenueChangeTexts.apiLeave`; una persona sola: «c’è 1 persona»).
- **Un campo `venue` che manca o non è un numero** si legge come nel form: per una bozza vuoto è «nessuna struttura», fuori dalla bozza è «Scegli la struttura.» (`422`, campo `venue`). Nel JSON `venue` è un intero o `null`, non un testo.
- **`GET /api/convivenza/{id}`** ha `missing` solo per una bozza: dopo l'apertura «cosa manca per aprire» non ha senso. Lo stato (`draft`, `open`, `closed`) non si cambia dalle API, né gli affidatari (nomi di maestri).
- **`GatheringReader.summaries()`** è la lettura dell'elenco senza affidatari, codice né conteggi: le API non passano da `GatheringInfo`, che li ha.
- **Un test legge ogni rotta con i dati di ogni tipo** (`t21 c25`): bambini con le segnalazioni, un'iscrizione cartacea, presenze, pagamenti, il registro delle letture, un invito, chi dorme dove e i maestri con il nome; chiama ogni rotta e gli errori (anche il rifiuto di un testo con il nome di un bambino e di un maestro) e cerca i valori sintetici uno per uno nei corpi e nelle intestazioni. Fra le rotte c'è la prova che ogni rotta di `/api/` è stata chiamata.
- **`docs/06-api.md`** ha una sezione per ogni rotta, con i campi e le regole; `ApiDocsTests` legge le rotte dal `RequestMappingHandlerMapping` (con il modello senza il limite del numero: `{id}` e non `{id:[0-9]{1,18}}`) e i campi dalle classi che ogni rotta dichiara con `@ApiRequest`, e fallisce se manca o avanza qualcosa.
- **`ProjectFilesTests`** ha `docs/06-api.md` fra i documenti del progetto; **tre test e2e dei profili dei maestri** (`MaestriE2eTest` c47, `RetentionE2eTest` c23, `ErasureE2eTest` c16 c21) hanno la scheda «Token per le API» fra i titoli del profilo di un maestro: è la scheda che il design mette dopo «Passkey», e i test controllano l'elenco dei titoli.
- **Un test e2e che passava solo di venerdì** (`ArrivalWeekendQaE2eTest` t19 c13, «la correzione dei giorni»): dipendeva dal giorno della settimana in cui si lancia: cercava i campi `fri`, `sat` e `sun`, ma la convivenza del test parte da oggi, quindi passava solo se lanciato di venerdì. Corretto in un commit a parte dello stesso branch: la correzione dei giorni prende le date del test e i campi hanno il nome del loro giorno vero (`Quota.key`).

**Correzioni dopo il QA (TALITA-21)**

- **Indirizzi rifiutati dal firewall** (`//`, `;`, `%2e%2e`, `/api/..`): un `RequestRejectedHandler` (`ApiSecurityConfiguration`) risponde in JSON con le intestazioni delle API per `/api/…`, e per le pagine lascia il 400 di sempre. **Limite**: `%ZZ`, `%00` e `%2f` li rifiuta Tomcat prima dell'applicazione, con la sua pagina HTML (400); portarli a JSON vorrebbe dire toccare il connettore o mettere una valvola fuori dall'app, un rischio che non vale il caso. Il test `t21 c09` copre solo gli indirizzi che l'app può gestire.
- **Il blocco dei dispositivi segue il token**: ogni risposta htmx del token (crea, «Fatto», «Revoca», sostituzione) porta anche `#dispositivi-contenuto` con `hx-swap-oob`, senza avviso (il fuoco resta uno), così la frase sotto «Esci da tutti gli altri dispositivi» e il dialogo parlano del token appena nato o sparito.
- **Le risposte JSON hanno tutte `application/json`**, senza `charset` (i byte sono UTF-8).
- **Resta com'è**: 413, 415 e 429 su una rotta vera finiscono nel registro come `/api/{altro}` (la scheda dice «altro»), perché il filtro del token li risponde prima che una rotta sia scelta; sapere la rotta vorrebbe dire risolverla due volte. Il registro dice comunque metodo e codice.

**Correzioni dopo la review di CodeRabbit (TALITA-21)**

- **I nomi delle camere passano dalla domanda sui nomi di persone** (`VenueRoomEdits`, il punto in comune: vale per le pagine e per le API), perché le API passano i nomi delle camere a un programma esterno (regola 6). I nomi già salvati non si controllano: la produzione non c'è ancora (TALITA-8), basta il controllo sulle scritture. Una camera la cui frase contiene nome e cognome di una persona nota è rifiutata con «Scrivi il nome della camera nella casa, non il nome di una persona.». È un cambiamento delle pagine delle camere: nessun test esistente lo toccava.
- **Controlli sotto il lock** (`Gatherings.saveDates` e `saveFees`): una convivenza aperta nel frattempo non resta senza struttura né senza quota intera (`VenueNotFound`, `FullFeeMissing`: un errore di campo e non un 500), e una convivenza finita a mezzanotte non cambia le date (`DatesClosed`, il 409 di sempre). Tre test nuovi.
- **Le risposte delle scritture si costruiscono dopo il commit**: non le ho portate nella stessa transazione (richiederebbe di passare un contesto di transazione a ogni lettura, per un guasto del database a metà richiesta). `docs/06-api.md` non promette più che un `500` lasci tutto com'era: solo i `4xx`, e dice di fare un `GET` prima di ripetere una `POST`. Il numero di convivenze e `notice` di un `PUT` di una struttura vengono dalla scrittura, non da una seconda lettura.
- **`Retry-After` è arrotondato per eccesso**; un `405` tiene `Allow`; un corpo con un campo ripetuto (`{"beds":"2","beds":2}`) è un `400`; un `multipart/*` su `/api/` è un `415` prima che il resolver lo legga; un `null` per le scelte di un modulo è un `400` (non azzera più); le date di un `PUT /date` non possono essere `null` (`422`).
- **Solo il primo `429` del minuto scrive una riga nel registro** (le altre rifiutano e basta): un'inondazione non riempie la tabella né spinge fuori dalla scheda le richieste vere.
- **Gli `id` di una camera e di un modulo sono positivi** (`0` è un 404). Resta il limite di `wasHere` (il conto della sequenza globale): una camera tolta da una struttura risponde «già tolta» anche se la richiesta è per un'altra struttura; non ho cambiato lo schema per una prova per struttura.
- **Il comando di salvataggio** fa `rm -f` prima di `cat >`, così il file nasce nuovo a 600; il testo dice di premere Invio e di andare avanti solo se è partito senza errori; `docs/04-ambiente.md` dice di scrivere `dev.url`. Il giorno di creazione si legge una volta (a cavallo della mezzanotte il profilo e il job concordano); `TokenBlock` non stampa la riga; ogni bottone «Copia» ha il suo timer. La scheda con un token **già creato in un'altra scheda** non lo sostituisce senza il dialogo: il form vuoto manda `azione=crea` e il server, se c'è un token che vale, risponde con la scheda di adesso.
- **Non cambiati** (le risposte sono per ogni commento): il registro è uno solo per tutti i maestri e le sue parole le ha approvate Matteo; la scheda del token dopo un nuovo «Esci da tutti» perso per la rete si aggiorna al ricaricamento; le due letture del token nel profilo (carta e dispositivi) nello stesso istante; le date rese dalla convivenza a cavallo della mezzanotte.

**Seconda review di CodeRabbit (TALITA-21)**

- **Un corpo che è un form su `/api/…` è un `415` prima di tutto.** `FormContentFilter` di Spring MVC gira prima della catena di sicurezza e legge per intero il corpo di un `PUT`, `PATCH` o `DELETE` con `application/x-www-form-urlencoded`: su `/api/…` sarebbe un corpo letto prima del token e del limite di 64 KB. Invece di spegnere il filtro per tutta l'app, un filtro (`ApiFormBodyGuard`, il primo della catena dei servlet, solo su `/api/*`) risponde `415` JSON senza leggere il corpo. Nessuna pagina manda form con quei metodi (nessun `hx-put`, `hx-patch` o `hx-delete`), quindi per le pagine non cambia niente. Le API prendono solo JSON; un non autenticato con un form riceve `415` e non `401`. Test con un `PUT` da 200 KB senza token.
- **«Crea un token» da una scheda senza token si decide sotto il lock del maestro** (`ApiTokens.createUnlessThere`): se c'è un token che vale risponde `Exists` e non cambia niente, se è scaduto lo sostituisce; il dialogo «Crea un token nuovo» (`nuovo`) sostituisce sempre (`create`). Due schede che chiedono insieme fanno un token solo (test con due thread). Il controllo prima del lock del giro precedente c'era solo nel controller.
- **`docs/06-api.md`** dice che il registro non è un conto completo (salta i `429` dopo il primo del minuto, e una scrittura del registro che fallisce non cambia la risposta) e che «sempre JSON» vale per quello che produce Talità, con il `Content-Type` da guardare per gli errori del contenitore.
- **La scansione dei token legge il contenuto dell'indice** (`git ls-files -s`, poi `git cat-file --batch`): un token nell'area di staging e tolto dalla copia di lavoro, o un file in staging cancellato dalla copia, si trova. I sottomoduli (modo 160000) non hanno un blob e si saltano apposta; un collegamento simbolico (120000) è un blob con la destinazione dentro e si legge come gli altri.

**Terza review di CodeRabbit (TALITA-21)**

- **Il `415` per un form non passa dal limite né dal registro**: `ApiFormBodyGuard` risponde prima del controllo del token, senza leggere il corpo. Una risposta che non costa niente (non legge, non scrive, non cerca il token) non ha bisogno del limite delle richieste; il registro non ne ha una riga perché non sa a quale token appartiene. È scritto in `docs/06-api.md`, nell'elenco di ciò che il registro non ha e nella riga del `415`. Il test della creazione contemporanea ora ha un'attesa a tempo, chiude il pool e pulisce l'account in un `finally`.

**Un test che falliva fra le 23 e mezzanotte (TALITA-21, dopo il merge)**

- **`ApiTokenTests` t21 c12** metteva la riga vecchia del registro a «adesso meno 31 giorni» con un `OffsetDateTime`, che tiene lo scarto da UTC di adesso. Nel mese dopo la fine dell'ora legale, dalle 23 in poi, quel momento cade nel primo giorno che il registro tiene, e il job giustamente non lo cancella. Il test falliva solo quando l'orologio dei test (l'ora vera più quanto lo spostano gli altri test) era fra le 23 e mezzanotte: per questo è passato sul branch ed è fallito su `main` con lo stesso codice. Ora il test mette una riga un secondo prima del primo giorno tenuto, che va via, e una all'inizio di quel giorno, che resta, con `RetentionPolicy.apiRequestsKeptFrom`. Il codice dell'app non cambia.

## 2026-12-21: il dominio è un sottodominio di quello di una parrocchia (TALITA-9)

- **Talità sta su un sottodominio del dominio di una delle due parrocchie**, che gestisce Matteo, invece che su un dominio eu.org. La richiesta a eu.org è partita il 31 ottobre, dopo un primo rifiuto per un indirizzo incompleto, e a fine dicembre non ha ancora una risposta. Il deploy (TALITA-8) e il mittente delle email (TALITA-9) hanno bisogno di un dominio, e dopo la messa in produzione il dominio non si cambia senza far perdere le passkey (`docs/04-ambiente.md`).
- **Le altre strade scartate.** `talita.dedyn.io` (deSEC) non si può creare: deSEC ha sospeso le nuove registrazioni su dedyn.io dal 21 settembre 2026, senza una data di riapertura. Lo ha notato CodeRabbit nella PR #20, chiusa senza merge. Un dominio a pagamento no: i nomi corti in `.it`, `.eu` e `.de` sono già occupati, e per un nome di ripiego non vale la spesa. I servizi gratuiti di sottodomini condivisi (per esempio `dpdns.org`) hanno molti abusi e una cattiva reputazione per la posta, e in `pp.ua` il numero di telefono del titolare è pubblico.
- **Perché il dominio della parrocchia**: è gratuito, ha una reputazione pulita per la posta e lo gestisce Matteo, quindi i record si mettono senza chiedere a nessuno. Servono il record dell'indirizzo del server e quelli di Mailjet (SPF e DKIM) per il sottodominio, nel DNS dove il dominio sta già: deSEC non serve. Il servizio DNS non riceve dati personali (`docs/03-privacy.md`, «Fornitori che ricevono dati»).
- **Il nome non va nel repo, nei ticket né nelle PR**, perché contiene il nome della parrocchia. Sta solo nella configurazione del server (`TALITA_PUBLIC_URL`, `TALITA_MAIL_FROM`). Nei documenti si scrive «un sottodominio del dominio di una delle due parrocchie».
- **Prima della produzione** (in `docs/03-privacy.md`, «Prima del rilascio»):
  - l'ok della parrocchia, perché il dominio è suo e Talità compare sotto il suo nome, mentre il titolare dei dati resta Matteo, come dicono le informative;
  - la prova della posta: Mailjet verifica il sottodominio con SPF e DKIM, e una mail vera arriva nella posta in arrivo, non nello spam, su caselle di almeno due fornitori diversi. Se finisce nello spam si corregge prima del deploy, perché dopo il dominio non si cambia.
- **Il dominio della parrocchia non deve scadere** finché si usa Talità: il suo rinnovo diventa una cosa di cui Talità ha bisogno. Se un giorno la parrocchia lo lasciasse, il cambio di nome segue `docs/04-ambiente.md` e fa perdere le passkey.
- **La richiesta a eu.org resta aperta, ma non serve più.** Se arriva, il dominio non cambia.
