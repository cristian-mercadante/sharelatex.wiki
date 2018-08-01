# Guida d'installazione locale di ShareLaTeX

## Introduzione
ShareLaTeX è un editor LaTeX online, real-time, open-source e collaborativo. I suoi punti di forza sono:
* **Collaborazione**: ShareLaTeX fa sì che tu sia sempre aggiornato con i tuoi collaboratori e con ciò che fanno. Esiste una sola versione principale di ogni documento a cui ognuno ha accesso. È impossibile fare modifiche conflittuali, e non dovrai aspettare che i tuoi colleghi ti inviino le ultime bozze prima che tu possa continuare a lavorare. Non c'è problema se più persone vogliono lavorare su uno stesso documento in uno stesso momento. Puoi vedere dove i tuoi colleghi stanno scrivendo direttamente nell'editor, e le loro modifiche vengono mostrate immediatamente sul tuo schermo.
* **Storico dei documenti**: ShareLaTeX include la cronologia di tutte le tue modifiche così che tu possa esattamente vedere chi ha modificato cosa, e quando. Questo rende estremamente facile mantenersi aggiornati con tutti i progressi fatti dai tuoi collaboratori e permette di revisionare gli ultimi lavori. Sia in collaborazione che in proprio, si possono fare errori. Ritornare a versioni precedenti è semplice e rimuove il rischio di perdere lavoro o rimpiangere una modifica.
* **Facilità d'uso**: Non c'è niente di complicato o difficile da installare, e puoi iniziare a usare LaTeX da subito, anche se non l'hai mai visto prima. ShareLaTeX è un ambiente LaTeX completo e pronto che viene eseguito sui nostri server. Con ShareLaTeX hai le stesse impostazioni LaTeX dovunque tu sia. Lavorando con i tuoi colleghi e studenti su ShareLaTeX, sai che non avrai nessuna inconsistenza fra versioni o conflitti fra pacchetti. Supportiamo quasi tutte le funzionalità di LaTeX, inclusa l'aggiunta di immagini, bibliografie, equazioni e molto altro.

## Intallazione locale
### Docker
ShareLaTeX è open-source e può essere installato localmente sul prioprio dispositivo grazie alla piattaforma Docker. Docker è una piattaforma per sviluppare, spedire e avviare applicazioni usando la tecnologia dei container. La containerization utilizza il kernel del sistema operativo host per eseguire molteplici file system root, chiamati appunto container. Ciascuno di questi possiede i propri processi, memoria, device e stack di rete. Pertanto i container risultano più leggeri rispetto a macchine virtuali perché non necessitano dell'installazione di un sistema operativo guest. Inoltre richiedono meno CPU, RAM e spazio d'archiviazione. Infine sono maggiormente portabili, in quanto le applicazioni installate funzionano in un ambiente controllato e preparato ad hoc, anziché richiedere hardware e software specifici.

Per l'installazione di Docker si segua la [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/Docker).

### Immagine Docker di ShareLaTeX
Docker mette a disposizione un archivio pubblico che contiene un gran numero di immagini disponibili per l'utilizzo. Alcune sono ufficiali come Ubuntu, Tomcat, Node e tante [altre](https://hub.docker.com/explore/). Altri repository sono pubblici. Fra questi troviamo [ShareLaTeX](https://hub.docker.com/r/sharelatex/sharelatex/). Questo a sua volta richiede l'installazione di altri due container, ovvero [MongoDB](https://hub.docker.com/_/mongo/) e [Redis](https://hub.docker.com/_/redis/).

### Docker Compose
Docker Compose è un tool per creare e gestire applicazioni multi-container. ShareLaTeX risulta essere una di queste in quanto necessita di MongoDB e di Redis. Tutti i container sono definiti in un unico file chiamato `docker-compose.yml`, che definisce i parametri di avvio dei singolo container e i link fra questi. Docker Compose avvierà tutti i container citati con un singolo comando: `docker compose up -d`

Per l'installazione di Docker Compose si segua la [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/Docker-Compose). In questo repository è possibile torvare il template di [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml).

### ShareLaTeX
L'instanza locale di ShareLaTeX sarà disponibile dal browser in `localhost:80`. Innanzitutto è necessario creare l'utente amministratore. È possibile far ciò recandosi in `localhost/launchpad`. L'amministratore, oltre a poter svolgere il ruolo di utente normale, godi di privilegi che riguardano la creazione di nuovi account utente e la gestione dell'applicazione.

`docker-compose.yml` dovrà poi essere modificato per impostare le variabili d'ambiente, come spiegato nella [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/ShareLaTeX).

Inoltre risulterà essenziale configurare il servizio mail per poter permettere ai nuovi utenti registrati di impostare la password di accesso all'account. Per fare ciò si segua la [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/SMTP).

### TeX Live
L'applicazione funzionerebbe perfettamente, se non per l'assenza di tutti i pacchetti espansivi di LaTeX. Infatti il container, al fine di risparmiare spazio, contiene solo un'installazione parziale di TeX Live.

Per l'installazione completa si segua la [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/TeX-Live).

## Aggiornamento, backup e ripristino
I container possono essere aggiornati con immagini nuove fornite dai proprietari mediante Docker Hub. È importante eseguire gli aggiornamenti in modo sicuro per evitare di perdere dati.

Per la procedura completa si segua la [guida dedicata](https://github.com/cristian-mercadante/sharelatex/wiki/Backup-e-ripristino). Per ulteriori informazioni sui comandi utilizzati, si osservi la [guida](https://github.com/cristian-mercadante/sharelatex/wiki/Backup-e-ripristino).