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