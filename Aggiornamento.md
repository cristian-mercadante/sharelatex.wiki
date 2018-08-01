## Introduzione
I container su Docker Hub potrebbero essere aggiornati dai rispettivi creatori. Per aggiornare l'installazione locale è necessario seguire alcuni step. Questi sono presenti nello script [`backup-update.sh`](https://github.com/cristian-mercadante/sharelatex/blob/master/backup-update.sh), ad eccezione dello step [Lougout degli utenti](#head2).

## Logout degli utenti
È opportuno impedire agli utenti di utilizzare l'applicazione durante la fase di aggiornamento. Per far ciò l'amministratore deve fare login e accedere al pannello di gestione del sito `/admin`.

1. Accedere alla scheda "Close Editor"
2. Cliccare sul bottone "Close Editor": impedisce agli utenti di caricare l'editor.
3. Cliccare sul bottone "Disconnect all users": chiunque sia connesso all'editor verrà rinviato ad una pagine di avviso manutezione.

L'unico modo per riavviare l'editor sarà riavviare il container.

## Esecuzione di `mongodump`
Per eseguire il backup dei dati di MongoDB bisogna eseguire `mongodump`. Non sarà necessario conservare la directory `mongo_data` in quanto `mongorestore` sarà in grado di ripristinarla a dovere. L'output di `mongodump` avverrà in `/dump` all'interno del container `mongo`. Avendo montato un volume in `~/mongodump_data`, tale percorso sarà accessibile dall'esterno del container e persistente.
```bash
sudo docker exec mongo mongodump
```

## Sospensione e rimozione dei container
Si può scegliere agire su tutti e tre i container o solo sul container da aggiornare.
```bash
sudo docker stop sharelatex mongo redis
sudo docker rm sharelatex mongo redis
```

## Backup dei dati
Invece per ShareLaTeX e Redis basta una copia dei dati, ad esempio con rsync. Si propone ora uno script shell per velocizzare questa fase ([`copyData.sh`](https://github.com/cristian-mercadante/sharelatex/blob/master/copyData.sh))
```bash
#!/bin/bash

echo Sincronizzo \"mongodump_data\"
rsync -av ~/mongodump_data ~/backup_data/

echo ------------------------
echo Sincronizzo \"redis_data\"
rsync -av ~/redis_data ~/backup_data/

echo ------------------------
echo Sincronizzo \"sharelatex_data\"
rsync -av ~/sharelatex_data ~/backup_data/
```

## Rimozione dei dati precedenti
Rimuovere ora i dati di `mongo`. È necessario in quanto i container possono rifiutare l'avvio con dati diversi: è il caso di MongoDB.
> **Attenzione**: non eliminare `mongodump_data` perché questa directory deve essere montata sul container `mongo` per eseguire `mongorestore`.
```bash
sudo rm -r ~/mongo_data
```

## Aggiornamento
Mediante `sudo docker-compose up -d` verranno scaricate le immagini più recenti dei container. Altrimenti è possibile selezionare una specifica immagine da scaricare, modificando `docker-compose.yml`. Ad esempio, selezioniamo l'immagine `v1.0.0` di ShareLaTeX appendendo il tag selezionato nel campo `image` mediante `:`. L'elenco delle immagini disponibili è su [Docker Hub (ShareLaTeX)](https://hub.docker.com/r/sharelatex/sharelatex/tags/).
```yml
version: '2'
services:
    sharelatex:
        restart: always
        image: sharelatex/sharelatex:v1.0.0
        container_name: sharelatex
```

## Ripristino
Dopo aver eseguito:
```bash
sudo docker-compose up -d
```
Ci si presenterà una nuova installazione dell'applicazione. Per ripristinare i dati precedenti occorre eseguire `mongorestore`
```bash
sudo docker exec mongo mongorestore /dump
```
