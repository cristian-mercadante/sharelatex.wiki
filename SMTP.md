## Introduzione
L'amministratore può registrare utenti normali all'applicazione aggiungendo la loro email nella pagine "Manage Users". La piattaforma genera un link per impostare la password del nuovo account. Questo link deve essere in qualche modo consegnato al nuovo utente. Se il servizio email è configurato, allora questa fase sarà automatica. I parametri sono passati mediante variabili d'ambiente.

## Setup
`SHARELATEX_EMAIL_FROM_ADDRESS` è il "from" address.

`SHARELATEX_EMAIL_SMTP_HOST` è l'hostname SMTP.

`SHARELATEX_EMAIL_SMTP_PORT` è la porta SMTP da utilizzare.

`SHARELATEX_EMAIL_SMTP_SECURE` è un valore booleano. Se vero, si utilizza SMTP secure.

`SHARELATEX_EMAIL_SMTP_USER` è il nome dell'utente da autenticare.

`SHARELATEX_EMAIL_SMTP_PASS` è la password dell'utente da autenticare.

`SHARELATEX_EMAIL_SMTP_TLS_REJECT_UNAUTH` è un valore booleano. Se vero, saranno rifiutate connessioni tls non autorizzate.

`SHARELATEX_EMAIL_SMTP_INGORE_TLS` è un valore booleano. Se vero, spegne il supporto STARTTLS.

`SHARELATEX_CUSTOM_EMAIL_FOOTER` è una stringa HTML con cui si può personalizzare il footer delle email.