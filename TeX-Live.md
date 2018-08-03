## Introduzione
L'installazione completa dei pacchetti di TeX Live è essenziale per poterli utilizzare all'interno dei propri documenti. La totalità dei pacchetti occupa molta memoria sul disco (circa 7 Gb), pertanto l'immagine di ShareLaTeX in Docker presenta solo un'installazione parziale dei pacchetti. La procedura di installazione richiederà inoltre molto tempo (circa 2 ore).

La procedura risulta però ostacolata da un conflitto fra l'ultima versione disponibile di TeX Live (2018) e quella installata sul container alla versione v1.2.2 (2017). Per risolvere il problema sarà necessario aggiungere qualche step, come suggerito dal [sito ufficiale di TeX Live](https://www.tug.org/texlive/upgrade.html).

> **Attenzione**: il ripristino/ricreazione del container _eliminerà tutte le modifiche apportate_. Il che vuol dire che se dopo l'installazione completa di TeX Live il container venisse riavviato, ad esempio a seguito di modifiche `docker-compose.yml` e loro applicazione con `sudo docker-compose up -d`, si dovrebbe ripetere tutta la procedura di installazione di TeX Live. Pertanto è opportuno montare un volume esterno in corrispondenza della directory `/usr/local/texlive/2018`

## Setup
Seguiremo ora la guida del [sito ufficiale di TeX Live](https://www.tug.org/texlive/upgrade.html). In più monteremo un volume esterno dal nome `sharelatex_texlive` per la persistenza dell'aggiornamento (2018) e dell'installazione completa.

Innanzitutto si modifica la variabile d'ambiente PATH. Il modo persistente e più semplice consiste nell'aggiungere fra le variabili d'ambiente di ShareLaTeX all'interno di `docker-compose.yml`:
```yml
        environment:
            PATH: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/texlive/2018/bin/x86_64-linux
```

Ora bisogna montare il volume:
```yml
        volumes:
            - ~/sharelatex_texlive:/usr/local/texlive/2018
```
Riavviare ora i container con `sudo docker-compose up -d`.

Successivamente è necessario avviare una bash all'interno del container. Per fare ciò eseguire:
```bash
sudo docker exec -ti sharelatex bash
```
Ci si trova ora all'interno del file system del container. Entrare nella directory `/usr/local/texlive` e copiare la directory il contenuto della directory `2017` in `2018`, preservando i link simbolici. Entrare poi nella directory appna create `/usr/local/texlive/2018`.
```bash
cd /usr/local/texlive
cp -a 2017/* 2018
cd 2018
```
Scaricare ed eseguire `update-tlmgr-latest.sh` con i seguenti comandi:
```bash
wget http://ctan.mirror.garr.it/mirrors/CTAN/systems/texlive/tlnet/update-tlmgr-latest.sh
sh update-tlmgr-latest.sh -- --upgrade
```
Avviare l'aggiornamento:
```bash
tlmgr update --self --all
```
Ricreare la cache lualatex/fontspec (_non essenziale_):
```bash
luaotfload-tool -fu
```
Infine uscire dal terminale del container tramite `exit`

## Installazione
L'installazione completa di TeX Live richiederà molto tempo (circa 2 ore). Basta eseguire il seguente comando:
```bash
sudo docker exec sharelatex tlmgr install scheme-full
```
Si attenda fino al termine dell'installazione.