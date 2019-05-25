# Installazione

L’installazione di ShareLaTeX è stata fatta su una macchina virtuale
ospitata da un server del laboratorio AImageLab. Tale macchina ha nome
`sharelatex` ed esegue il sistema operativo Ubuntu 18.04 LTS, il più
recente alla data corrente. Il sistema è accessibile sia dall’interno
dell’ateneo (se collegati alla rete locale), sia dall’esterno, grazie
all’apertura della porta 443, all’indirizzo
[sharelatex.ing.unimore.it](https://sharelatex.ing.unimore.it). L’installazione
e la configurazione sono avvenute seguendo i passi sotto riportati.
L’attuale amministratore del sistema è il Dott. Federico Bolelli.

## Docker

Per il progetto ShareLaTeX si è optato per l’installazione di Docker CE,
in quanto non risultano necessarie le funzionalità aggiuntive
dell’Enterprise Edition, rivolte invece alle grandi imprese.
L’installazione può avvenire in diversi modi, come indicato nella
[guida ufficiale](https://docs.docker.com/install/linux/docker-ce/ubuntu). Si è scelto di utilizzare il metodo raccomandato da Docker, ovvero tramite i loro repository.

### Download

Aggiornare l’indice dei pacchetti di `apt-get`:

    sudo apt-get update

Installare i pacchetti necessari per permettere a `apt-get` di
utilizzare un repository su HTTPS:

    sudo apt-get install \ 
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common

Aggiungere la chiave GPG ufficiale di
    Docker:

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Verificare di possedere la chiave con la fingerprint  
`9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`  
confrontando gli ultimi 4 byte della fingerprint:

    sudo apt-key fingerprint 0EBFCD88

che dovrebbe produrre un output simile al seguente:

    pub   4096R/0EBFCD88 2017-02-22
    Key fingerprint = 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
    uid     Docker Release (CE deb) <docker@docker.com>
    sub     4096R/F273FCD8 2017-02-22

Montare il repository specificando l’architettura (in questo caso x64):

    sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"

### Installazione

Installare l’ultima versione di Docker CE:

    sudo apt-get install -y docker-ce

Verificare che Docker CE sia installato correttamente avviando
l’immagine `hello-world`:

    sudo docker run hello-world

## Docker Compose

Docker Compose non è incluso all’interno di Docker CE. La sua
installazione è necessaria ai fini del progetto per poter gestire i tre
container che strutturano l’applicazione: ShareLaTeX, MongoDB e Redis.

![Esecuzione di Docker Compose e dipendenze fra container](https://raw.githubusercontent.com/cristian-mercadante/sharelatex-tesi/master/immagini/docker_container_dependencies.png)
*Esecuzione di Docker Compose e dipendenze fra container*

### Download e installazione

Con il comando che segue è possibile scaricare la versione 1.21.2 di
Docker Compose. Per installare un’altra versione del software,
eventualmente più aggiornata, è necessario modificare l’URL inserendo la
[versione richiesta](https://github.com/docker/compose/releases).

    sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

Occorre quindi applicare i permessi di esecuzione al file binario:

    sudo chmod +x /usr/local/bin/docker-compose

e testare l’installazione:

    docker-compose --version

### Configurazione

Creare una directory dal nome `sharelatex` e inserirvi
`docker-compose.yml`. Il template fornito dagli sviluppatori di
ShareLaTeX per l’installazione tramite Docker è il seguente:

``` yaml
version: '2'
services:
    sharelatex:
        restart: always
        image: sharelatex/sharelatex
        container_name: sharelatex
        depends_on:
            - mongo
            - redis
        privileged: true
        ports:
            - 80:80
        links:
            - mongo
            - redis
        volumes:
            - ~/sharelatex_data:/var/lib/sharelatex
            - /var/run/docker.sock:/var/run/docker.sock
        environment:
            SHARELATEX_MONGO_URL: mongodb://mongo/sharelatex
            SHARELATEX_REDIS_HOST: redis
            SHARELATEX_APP_NAME: Our ShareLaTeX
            # SHARELATEX_SITE_URL: http :// sharelatex . mydomain .com
            # SHARELATEX_NAV_TITLE: Our ShareLaTeX Instance
            # SHARELATEX_HEADER_IMAGE_URL: http://somewhere.com/mylogo.png
            # SHARELATEX_ADMIN_EMAIL: support@it.com
            # SHARELATEX_LEFT_FOOTER: '[{" text ": " Powered by <a href =\" https :// www . sharelatex .com \"> ShareLaTeX </a> 2016"} ,] '
            # SHARELATEX_RIGHT_FOOTER: '[{" text ": " Hello I am on the Right "} ]'
            # SHARELATEX_EMAIL_FROM_ADDRESS: "team@sharelatex.com"
            # SHARELATEX_EMAIL_SMTP_HOST: smtp.mydomain.com
            # SHARELATEX_EMAIL_SMTP_PORT: 587
            # SHARELATEX_EMAIL_SMTP_SECURE: false
            # SHARELATEX_EMAIL_SMTP_USER:
            # SHARELATEX_EMAIL_SMTP_PASS:
            # SHARELATEX_EMAIL_SMTP_TLS_REJECT_UNAUTH: true
            # SHARELATEX_EMAIL_SMTP_IGNORE_TLS: false
            # SHARELATEX_CUSTOM_EMAIL_FOOTER: "<div > This system is run by department x </div >"

    mongo:
        restart: always
        image: mongo
        container_name: mongo
        expose:
            - 27017
        volumes:
            - ~/mongo_data:/data/db

    redis:
        restart: always
        image: redis
        container_name: redis
        expose:
            - 6379
        volumes:
            - ~/redis_data:/data
```
*Template di docker-compose.yml*

Oltre a creare il container di ShareLaTeX, il file configura MongoDB e
Redis. Inoltre fornisce una buona interfaccia per [fornire impostazioni a
ShareLaTeX](https://github.com/cristian-mercadante/sharelatex/wiki/Capitolo-5#configurazione).

    mkdir sharelatex
    cd sharelatex
    wget https://raw.githubusercontent.com/aimagelab/sharelatex/master/docker-compose.yml

Infine avviare i container di ShareLaTeX, MongoDB e Redis usando le
impostazioni di `docker-compose.yml`. L’opzione `-d` serve per avviare i
container in modalità ‘detached’, ovvero in background.

    sudo docker-compose up -d

Per visualizzare i container attualmente attivi, eseguire il comando:

    sudo docker ps

## TeX Live

[TeX Live](https://www.tug.org/texlive) è un distribuzione del sistema TeX per installare, gestire e
aggiornare pacchetti utilizzati per scrivere in LaTeX. L’installazione
completa dei pacchetti di TeX Live è essenziale per poter utilizzare
qualsiasi pacchetto all’interno dei propri documenti. La totalità dei
pacchetti occupa molta memoria sul disco (circa 7 GB), pertanto
l’immagine di ShareLaTeX in Docker Hub presenta solo un’installazione
parziale di TeX Live. La procedura di installazione richiederà molto
tempo (circa 2 ore). L’immagine utilizzata per il container ShareLaTeX
contiene la versione 2017 di TeX Live. Per l’installazione completa dei
pacchetti di TeX Live 2018 e la risoluzione dei conflitti dei pacchetti
preinstallati versione 2017, si è seguita la [guida di aggiornamento](https://www.tug.org/texlive/upgrade.html)
fornita da TeX Live.

### Fasi preliminari

Modificare la variabile d’ambiente `PATH`. Il modo più efficace e
persistente consiste nell’aggiunta di `PATH` fra le variabili d’ambiente
di ShareLaTeX in `docker-compose.yml`:

    environment:
        PATH: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/texlive/2018/bin/x86_64-linux

Si ricorda che il ripristino/ricreazione di un qualunque container
eliminerà tutte le modifiche ad esso apportate. Ciò significa che un
eventuale riavvio del container ShareLaTeX dopo l’installazione completa
di TeX Live ripristinerebbe lo stato dell’installazione iniziale. Questo
può succedere, ad esempio, a seguito di modifiche al file
`docker-compose.yml` e all’esecuzione di `sudo docker-compose up -d`.
Pertanto è opportuno montare un volume esterno in corrispondenza della
directory `/usr/local/texlive/2018` per rendere persistenti i file
dell’aggiornamento:

    volumes:
        - ~/sharelatex_texlive:/usr/local/texlive/2018

Salvare quindi le modifiche e riavviare i container:

    sudo docker-compose up -d

### Aggiornamento

Per eseguire l’aggiornamento è necessario avviare una bash all’interno
del container ShareLaTeX. Docker permette di avviare comandi all’interno
dei container mediante il comando `exec`. Le opzioni `-t` e `-i` servono
rispettivamente per creare una pseudo-TTY e per renderla interattiva:

    sudo docker exec -ti sharelatex bash

Una volta all’interno del container, visitare il percorso
`/usr/local/texlive` e copiare il contenuto della directory `2017` in
`2018`, generata dopo aver montato il volume e riavviato il container:

    cd /usr/local/texlive
    cp -a 2017/* 2018
    cd 2018

Scaricare ed eseguire lo script d’aggiornamento
`update-tlmgr-latest.sh`:

    wget http://ctan.mirror.garr.it/mirrors/CTAN/systems/texlive/tlnet/update-tlmgr-latest.sh
    sh update-tlmgr-latest.sh -- --upgrade
    tlmgr update --self --all

Ripristinare la cache lualatex/fontspec:

    luaotfload-tool -fu

Infine uscire dal container con `exit`.

### Installazione

L’installazione completa di TeX Live sarà avviata tramite il comando
`exec` dall’esterno (l’operazione richiederà molto tempo):

    sudo docker exec sharelatex tlmgr install scheme-full

Attendere fino al termine dell’installazione. Eventuali interruzioni non
comprometteranno l’installazione, che potrà ricominciare da dove era
stata interrotta rilanciando il comando precedente.

## NGINX reverse proxy

[NGINX](https://www.nginx.com/) è un software open source che può essere utilizzato come web
server, strumento di caching, load balancer, media streamer, ma anche
come reverse proxy. In questo paragrafo si vedrà come installare e
configurare un reverse proxy NGINX per utilizzare il protocollo HTTPS
con ShareLaTeX. Per far ciò è stato necessario ottenere certificato e
chiave SSL (Secure Sockets Layer), entrambi forniti dall’amministratore
di rete del dipartimento e disponibili sulla macchina nella directory
`sharelatex.ing.unimore.it`.

### Installazione

NGINX sarà installato tramite Docker. Si utilizzerà l’immagine
[`jwilder/nginx-proxy`](https://hub.docker.com/r/jwilder/nginx-proxy), che configura un container con NGINX e
*docker-gen*. Questo è un generatore di file che crea configurazioni per
NGINX, per adattare il reverse proxy a seconda dei container attivi.
Quindi bisogna includere in `docker-compose.yml` il nuovo container:

    nginx-proxy:
            image: jwilder/nginx-proxy
            container_name: nginx-proxy
            ports:
                - "443:443"
            volumes:
                - /var/run/docker.sock:/tmp/docker.sock:ro
                - /home/sharelatex/tmp:/etc/nginx/certs

È necessario montare i volumi esterni per rendere persistente la
configurazione del proxy server. Le directory interessate sono
`sharelatex.ing.unimore.it` e `nginx_confd`:

``` 
            - ~/sharelatex.ing.unimore.it:/etc/nginx/cert
            - ~/nginx_confd:/etc/nginx/conf.d
```

Successivamente, aggiungere tre variabili d’ambiente a ShareLaTeX:

  - `VIRTUAL_HOST`: indica l’indirizzo IP con cui il proxy può
    raggiungere il container ShareLaTeX.

  - `SHARELATEX_SECURE_COOKIE`: abilita lo scambio di Secure Cookie fra
    client e server.

  - `SHARELATEX_BEHIND_PROXY`: notifica all’applicazione dell’esistenza
    del proxy.

<!-- end list -->

    VIRTUAL_HOST: 103.112.212.22
    SHARELATEX_SECURE_COOKIE: 'true'
    SHARELATEX_BEHIND_PROXY: 'true'

Riavviare quindi i container:

    sudo docker-compose up -d

### Configurazione

Esplorare la directory `nginx_confd`. Sarà presente il file
`default.conf`, generato dal container. Questo file configura il proxy
includendo qualsiasi file con estensione `.conf`. Scaricare quindi il
file `sharelatex.conf`:

    cd nginx_confd
    wget https://raw.githubusercontent.com/aimagelab/sharelatex/master/sharelatex.conf

Il file è il seguente:

```
server {
    listen 443 ssl;
    server_name 103.112.212.22;
    ssl on;
    ssl_certificate /etc/nginx/cert/sharelatex.ing.unimore.it.pem ;
    ssl_certificate_key /etc/nginx/cert/sharelatex.ing.unimore.it.key;

    ssl_protocols TLSv1 TLSv1 .1 TLSv1 .2;
    ssl_prefer_server_ciphers on;

    # used cloudflares ciphers https://github.com/cloudflare/sslconfig/blob/master/conf
    ssl_ciphers EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;

    # config to enable HSTS ( HTTP Strict Transport Security )
        https://developer.mozilla.org/en-US/docs/Security/HTTP_Strict_Transport_Security to avoid ssl stripping
        https://en.wikipedia.org/wiki/SSL_stripping#SSL_stripping
    add_header Strict-Transport-Security "max -age =31536000; includeSubdomains ;";

    server_tokens off;

    add_header X-Frame-Options SAMEORIGIN ;

    add_header X-Content-Type-Options nosniff ;

    client_max_body_size 50M;

    location / {
        proxy_pass http://103.112.212.22;
        proxy_set_header X-Forwarded-Proto $scheme ;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade ;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 3m;
        proxy_send_timeout 3m;
    }
}
```

Si configura il server per ascoltare sulla porta 443, abilitando SSL,
indicando certificato e chiave SSL. È importante indicare `proxy_pass
http://103.112.212.22`, per inoltrare tutto il traffico all’indirizzo IP
103.112.212.22, che corrisponde al `VIRTUAL_HOST` di ShareLaTeX.