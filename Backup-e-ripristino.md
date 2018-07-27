## Introduzione
È necessario pianificare le attività di ripristino dei dati dell'applicazione in quanto, a seguito di aggiornamenti dei container (MongoDB, Redis e ShareLaTeX), le impostazioni e i documenti si perderebbero (in quanto a ogni ricreazione dei contaniner si ha l'eliminazione dei rispettivi dati).

Inoltre bisogna tener conto delle situazioni in cui il disco o la macchina possano andare in avaria. Pertanto è necessario copiare i dati su una macchina esterna.

### Osservazioni
Il template di [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml) imposta di default il montaggio di volumi esterni per la persistenza dei dati a seguito di riavvii dei container. Tali directory saranno infatti disponibili all'esterno del container nella directory home col nome `sharelatex_data`, `mongo_data` e `redis_data`. Per far ciò si utilizzaranno due comandi: **`rsync`** e **`crontab`**.

## Backup dei container
### MongoDB
MongoDB possiede due tool chiamati **`mongodump`** e **`mongorestore`** che useremo per esportare il dataset in un formato sicuro per il backup. Per prima cosa bisogna eseguire `mongodump`:
```bash
sudo docker exec mongo mongodump
```
L'output sarà all'interno del container in `/dump`. Per rendere questi file accessibili dall'esterno, bisogna montare un volume. Il template di `docker-compose.yml` crea di default un volume per la persistenza dei dati. A questo aggiungiamo un nuovo volume:
```yml
        volumes:
            - ~/mongo_data:/data/db
            - ~/mongodump_data:/dump
```
`mongo_data` non sarà però sufficiente se si tenta ripristinare il sistema a seguito di un aggiornamento del container di MongoDB. Sarà infatti necessario utilizzare `mongorestore`:
```bash
sudo docker exec mongo mongorestore /dump
```


### Redis
Redis contiene dati a breve termine, ma può essere comunque importante eseguire un backup dei dati. Il template di `docker-compose.yml` crea di default un volume per la persistenza dei dati. Conterrà un unico file nominato `dump.rdb`
```yml
        volumes:
            - ~/redis_data:/data
```

### ShareLaTeX
I dati relativi a ShareLaTeX sono salvati all'interno del container in `/var/lib/sharelatex` e il template di `docker-compose.yml` crea di default un volume per la persistenza dei dati.
```yml
        volumes:
            - ~/sharelatex_data:/var/lib/sharelatex
```

## Sincronizzazione dei dati
### rsync
`rsync` è un software per Unix che sincronizza file e cartelle da una posizione all'altra minimizzando il trasferimento di dati. Un'utile tutorial è disponibile al seguente [link](https://www.youtube.com/watch?v=qE77MbDnljA).


### crontab


## Procedura di aggiornamento e ripristino

...fine