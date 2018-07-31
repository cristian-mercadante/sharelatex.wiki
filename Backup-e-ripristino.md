## Introduzione
È necessario pianificare le attività di ripristino dei dati dell'applicazione in quanto, a seguito di aggiornamenti dei container (MongoDB, Redis e ShareLaTeX), le impostazioni e i documenti si perderebbero (in quanto a ogni ricreazione dei contaniner si ha l'eliminazione dei rispettivi dati).

Inoltre bisogna tener conto delle situazioni in cui il disco o la macchina possano andare in avaria. Pertanto è necessario copiare i dati su una macchina esterna.

### Osservazioni
Il template di [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml) imposta di default il montaggio di volumi esterni per la persistenza dei dati a seguito di riavvii dei container. Tali directory saranno infatti disponibili all'esterno del container nella directory home col nome `sharelatex_data`, `mongo_data` e `redis_data`. Per far ciò si utilizzaranno due comandi: **`rsync`** e **`crontab`**.

## Backup dei container
### MongoDB
MongoDB possiede due tool chiamati **`mongodump`** e **`mongorestore`** che useremo per esportare il dataset in un formato sicuro per il backup. Per ulteriori informazioni visitare la documentazione ufficiale di [MongoDB](https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/#back-up-and-restore-with-mongodb-tools).

Per prima cosa bisogna eseguire `mongodump`:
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
`rsync` è un software per Unix che sincronizza file e cartelle da una posizione all'altra minimizzando il trasferimento di dati, in quanto copia solo i file differenti. Un utile tutorial è disponibile al seguente [link](https://www.youtube.com/watch?v=qE77MbDnljA). Per ulteriori informazioni si visiti la documentazione ufficiale di [rsync](https://download.samba.org/pub/rsync/rsync.html).

Innanzitutto si installa il software:
```bash
sudo apt-get update
sudo apt-get install rsync
```

Successivamente... [_**TODO**_]

#### Note:
* L'opzione `-r` sincronizzerà tutto l'albero delle directory a partire dalla radice specificata. È importante inserire `/` dopo la radice, altrimenti sincronizzerà la radice e non i suoi elementi.
```bash
# ad esempio
rsync -r Original/ Backup/
# e non
rsync -r Original Backup
```

* L'opzione `-a` oltre ad avere le funzionalità del `-r`, preserva link, permessi, tempi di modifica, gruppi, possessori eccetera.

* L'opzione `-v` aumenta la verbosità dell'output.

* L'opzione `-n` permette di visualizzare le modifiche senza apportarle. È utile per evitare modifiche indesiderate.

* L'opzione `--delete` permette di eliminare dalla directory destinazione tutti i file che non sono presenti nella directory sorgente.
> **Attenzione**: se si perdono dati nella directory sorgente e si esegue `rsync` con opzione `--delete`, questi saranno persi anche a destinazione.

* Per il trasferimento in rete sono utili le opzioni `-z` per la compressione dei dati durante il trasferimento, e `-P` per mostrare il progresso di invio. È necessario indicere il nome di una macchina a cui accedere via SSH.
```bash
# ad esempio
rsync -zaP /source_path username@ip_address:/destination_path
```
### crontab
`cron` è un software che consente la pianificazione di comandi da mandare in esecuzione periodicamente in maniera automatica. Un utile tutorial è disponibile al seguente [link](https://www.youtube.com/watch?v=QZJ1drMQz1A). Per ulteriori informazioni si visiti la documentazione ufficiale di [crontab](https://linux.die.net/man/1/crontab).

Innanzitutto si installa il software:
```bash
sudo apt-get update
sudo apt-get install cron
```

Successivamente... [_**TODO**_]

#### Note
* `crontab -l` mostra le attività programmate.

* Per modificare la lista utilizzare `crontab -e`.

* Le configurazioni si compongono di 5 valori separati da spazio, seguiti dal comando da eseguire.

* Un `*` in uno specifico campo indica la ripetizione continua.

* Un valore può essere costituito da più valori separati da
    * `,` per indicare più valori distinti;
    * `-` per indicare un intervallo di valori;

* Per indicare la ripetizione periodica (ad esempio, ogni _x_ minuti/ore/giorni/mesi) si usa `*/` seguito dal valore _x_.

```bash
# ┌───────────────────── minuti(0 - 59)
# │ ┌─────────────────── ore (0 - 23)
# │ │ ┌───────────────── giorno del mese (1 - 31)
# │ │ │ ┌─────────────── mese (1 - 12)
# │ │ │ │ ┌───────────── giorno della settimana (0 - 6)
# | | | | |              (dalla domenica al sabato;
# │ │ │ │ │              7 è anche domenica in qualche sistema)
# │ │ │ │ │
# │ │ │ │ │
# * * * * * comando da eseguire

## ESEMPI:
# Elimina il contenuto di una cartella ogni venerdì alle 17.
0 17 * * 5 rm -rf /directory_path

# Scrivi "Hello World" ogni mezz'ora, dal lunedì al venerdì, alle 9 e alle 17.
*/30 9,17 * * 1-5 echo 'Hello World' >> /tmp/test.txt

# Fai il backup di una directory ogni notte a mezzanotte.
0 0 * * * rsync -a /source_path/ /destination_path
```