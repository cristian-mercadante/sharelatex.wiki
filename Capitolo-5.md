# Configurazione

## Primo avvio

Una volta eseguito Docker Compose, il sistema risulta avviato,
funzionante e raggiungibile sulla porta 80, dall’host all’indirizzo
`localhost`, oppure da una macchina collegata alla rete locale tramite
`hostname`. Per quanto riguarda l’installazione fatta in ateneo, la
macchine è raggiungibile all’indirizzo `sharelatex.ing.unimore.it`, che
verrà preso come esempio per i passi
successivi.

### Registrazione dell’amministratore

![Launchpad](immagini/launchpad_1.png)

<span id="fig:sharelatex_launchpad_1" label="fig:sharelatex_launchpad_1">\[fig:sharelatex\_launchpad\_1\]</span>

![Schermata di
controllo](immagini/launchpad_2.png)

<span id="fig:sharelatex_launchpad_2" label="fig:sharelatex_launchpad_2">\[fig:sharelatex\_launchpad\_2\]</span>

<span id="fig:sharelatex_launchpad" label="fig:sharelatex_launchpad">\[fig:sharelatex\_launchpad\]</span>

Per registrare l’amministratore del sistema, visitare la pagina
all’indirizzo  
`sharelatex.ing.unimore.it/launchpad`. Una volta inseriti indirizzo
e-mail e password dell’amministratore, verrà richiesto il primo login.
Inserite le credenziali dell’amministratore, verrà mostrato il
launchpad, il quale mostra lo stato dell’editor e delle websocket e dal
quale è possibile inviare un’email di test a un indirizzo a scelta\[1\].

### Gestione utenti

L’amministratore può registrare utenti normali all’applicazione
aggiungendo la loro email nella pagina ‘Manage Users’. La piattaforma
genera un link per impostare la password del nuovo account.

Per eliminare un utente e tutti i progetti salvati sul suo account è
invece necessario eseguire il seguente comando, indicando l’indirizzo
mail dell’account da
    eliminare:

    sudo docker exec sharelatex /bin/bash -c "cd /var/www/sharelatex; grunt user:delete --email user@sharelatex.com"

## Interfaccia

`docker-compose.yml` permette anche di impostare variabili d’ambiente
all’interno dei container. ShareLaTeX è altamente configurabile sotto
questo aspetto. Si elencano le variabili d’ambiente utilizzate per
l’installazione in ateneo:

  - `SHARELATEX_APP_NAME`: nome dell’applicazione, che sarà mostrato
    nella barra di navigazione del browser.

  - `SHARELATEX_NAV_TITLE`: nome dell’applicazione, che sarà mostrato in
    alto a sinistra nell’homepage del profilo utente.

  - `SHARELATEX_HEADER_IMAGE`: URL di un’immagine, che sarà mostrata in
    alto a sinistra. Nel caso in cui `SHARELATEX_NAV_TITLE` fosse
    impostato, allora  
    `SHARELATEX_HEADER_IMAGE` avrà la priorità.

  - `SHARELATEX_SITE_URL`: indirizzo della macchina host del servizio.

  - `SHARELATEX_ADMIN_EMAIL`: indirizzo e-mail dell’amministratore di
    sistema, che sarà mostrata in fase di registrazione utente.

  - `SHARELATEX_LEFT_FOOTER`: array JSON in cui si può aggiungere testo
    HTML che verrà mostrato in basso a sinistra nell’homepage.

  - `SHARELATEX_RIGHT_FOOTER`: array JSON in cui si può aggiungere testo
    HTML che verrà mostrato in basso a destra nell’homepage.

  - `SHARELATEX_SITE_LANGUAGE`: lingua dell’applicazione. Di default la
    lingua impostata è inglese, ma sono disponibili anche:
    
      - es = spagnolo
    
      - pt = portoghese
    
      - de = tedesco
    
      - fr = francese
    
      - cs = ceco
    
      - nl = olandese
    
      - sv = svedese
    
      - it = italiano
    
      - tr = turco
    
      - cn = cinese
    
      - no = norvegese
    
      - da = danese
    
      - ru = russo
    
      - ko = coreano
    
      - ja = giapponese

## SMTP

In fase di registrazione di un nuovo utente, come si è già detto, viene
generato un link di iscrizione. Tale link deve essere in qualche modo
consegnato al nuovo utente. Se il servizio email è configurato, allora
questa fase sarà automatica. I parametri sono passati mediante variabili
d’ambiente. Si raccomanda di impostare `SHARELATEX_SITE_URL` per
generare link di iscrizione funzionanti. Si elencano le variabili
d’ambiente utilizzate per l’installazione in ateneo:
  - `SHARELATEX_EMAIL_FROM_ADDRESS`: indirizzo del mittente del
    messaggio.

  - `SHARELATEX_EMAIL_SMTP_HOST`: host del servizio SMTP.

  - `SHARELATEX_EMAIL_SMTP_PORT`: porta SMTP da utilizzare.

  - `SHARELATEX_EMAIL_SMTP_SECURE`: valore booleano che, se vero, attiva
    SMTPS.

  - `SHARELATEX_EMAIL_SMTP_USER`: nome utente da autenticare.

  - `SHARELATEX_EMAIL_STMP_PASS`: password dell’utente da autenticare.

  - `SHARELATEX_EMAIL_STMP_TLS_REJECT_UNAUTH`: valore booleano che, se
    vero, rifiuta connessioni TLS (Transport Layer Security) non
    autorizzate.

  - `SHARELATEX_EMAIL_STMP_IGNORE_TLS`: valore booleano che, se vero,
    disattiva il supporto STARTTLS.

  - `SHARELATEX_CUSTOM_EMAIL_FOOTER`: testo HTML con cui si può
    personalizzare il footer delle email.