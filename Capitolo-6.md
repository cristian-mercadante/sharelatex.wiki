# Manutenzione

In questa capitolo si spiega come conservare lo stato dell’installazione
locale di ShareLaTeX. Per farlo è necessario pianificare le attività di
ripristino dei dati del sistema in quanto l’avvio dei container con
immagini aggiornate potrebbe impedire il corretto funzionamento del
sistema o la perdita di dati e documenti finora creati. Si ricorda
inoltre che un semplice riavvio dei container comporta il loro
ripristino.

## Backup e ripristino

Il template di `docker-compose.yml` mostrato nel capitolo ["Installazione"](https://github.com/cristian-mercadante/sharelatex/wiki/Capitolo-4#configurazione) possiede già
impostazioni riguardanti la persistenza dei dati dei tre container
installati. Saranno aggiunte altre impostazioni per rendere più sicura
la procedura di aggiornamento del sistema in futuro.

### ShareLaTeX

I dati relativi a ShareLaTeX sono salvati all’interno del container in
`/var/lib/sharelatex` e il template di `docker-compose.yml` crea di
default un volume per la persistenza dei dati:

    volumes:
        - ~/sharelatex_data:/var/lib/sharelatex

### MongoDB

MongoDB possiede due tool chiamati `mongodump` e `mongorestore` che
saranno utilizzati per esportare ed importare il database in un formato
sicuro per il backup. Per ulteriori informazioni visitare la
[documentazione ufficiale di MongoDB](https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools).
Innanzitutto eseguire `mongodump`:

    sudo docker exec mongo mongodump

L’output sarà all’interno del container MongoDB in `/dump`. Per rendere
questi file persistenti occorre montare un volume esterno. Si noti che
Il template di `docker-compose.yml` crea di default un volume per la
persistenza dei dati, che non è sufficiente in caso di upgrade o
downgrade di MongoDB:

    volumes:
        - ~/mongo_data:/data/db
        - ~/mongodump_data:/dump

Riavviando il container, l’output di `mongodump` sarà accessibile nella
home directory dell’host. Con `mongorestore` sarà poi possibile
ripristinare lo stato di MongoDB:

    sudo docker exec mongo mongorestore /dump

### Redis

Redis è utilizzato come meccanismo di caching, per cui contiene dati a
breve termine, ma può essere comunque importante eseguire un backup dei
dati. Il template di `docker-compose.yml` crea di default un volume per
la persistenza dei dati. Questo conterrà un unico file nominato
`dump.rdb`:

    volumes:
        - ~/redis_data:/data

### Ridondanza della memoria del sistema

Il server su cui è stata installata la macchina `sharelatex` possiede
storage con RAID 5. Guasti sulla macchina virtuale non comprometteranno
lo stato del servizio, dei profili utente e dei progetti, in quanto la
ridondanza introdotta permette il ripristino della macchina in caso di
failure. Inoltre, di tutte le macchine virtuali attive sul server viene
eseguito un backup giornaliero con periodo di rotazione di 5 giorni.

## Aggiornamento

Una volta eseguiti i passi per gestire l’operazione di backup e
ripristino, è necessario definire gli step per eseguire l’upgrade (o
downgrade) dei container in modo sicuro, senza perdita di dati.

### Logout degli utenti

È opportuno impedire agli utenti di utilizzare l’applicazione durante la
fase di aggiornamento. Per far ciò l’amministratore deve fare login e
accedere al pannello di gestione del sito presso
`sharelatex.ing.unimore.it/admin`.

![Pannello di controllo dell’amministratore](https://raw.githubusercontent.com/cristian-mercadante/sharelatex-tesi/master/immagini/close_editor.PNG)
*Pannello di controllo dell’amministratore*

1.  Accedere alla scheda ‘Close Editor’.

2.  Cliccare sul bottone ‘Close Editor’: impedisce agli utenti di
    caricare l’editor di progetto.

3.  Cliccare sul bottone ‘Disconnect all users’: chiunque sia connesso
    all’editor verrà rinviato ad una pagina di avviso manutenzione.

L’unico modo per riavviare l’editor consiste nel riavvio dei container.

### Esecuzione di mongodump

Per eseguire il backup dei dati di MongoDB bisogna eseguire:

    sudo docker exec mongo mongodump

Non sarà necessario conservare la directory `mongo_data` in quanto
`mongorestore` sarà in grado di ripristinarla a dovere. L’output di
`mongodump` avverrà in `/dump` all’interno del container. Avendo montato
un volume in `~/mongodump_data`, tale percorso sarà accessibile
dall’esterno del container e persistente.

### Sospensione e rimozione dei container

Si può scegliere se agire su tutti e tre i container o solo sul
container da aggiornare, ad esempio:

    sudo docker stop sharelatex mongo redis
    sudo docker rm sharelatex mongo redis

### Rimozione dei dati precedenti

Eliminare la directory sull’host `mongo_data`:

    sudo rm -r ~/mongo_data

Questo è necessario in quanto i container possono rifiutare l’avvio con
dati diversi: è il caso di MongoDB. Non bisogna eliminare invece la
directory sull’host `mongodump_data` perché frutto del montaggio di un
volume esterno necessario per eseguire `mongorestore`. Se al successivo
riavvio del sistema il container Redis dovesse rifiutare il riavvio,
aggiungere agli step precedenti l’eliminazione della diretory sull’host
`redis_data`:

    sudo rm -r ~/redis_data

### Riavvio del sistema

Il template di `docker-compose.yml` imposta come immagine di default per
ogni container quella con tag `latest`. È possibile anche selezionare
una specifica immagine da scaricare. L’elenco delle immagini disponibili
è su Docker Hub. Ad esempio, se si vuole l’immagine `v1.0.0` di
ShareLaTeX è necessario appendere il tag selezionato nel campo `image`
mediante `:`.

    services:
        sharelatex:
            restart: always
            image: sharelatex/sharelatex:v1.0.0
            container_name: sharelatex

Quindi riavviare i container:

    sudo docker-compose up -d

### Ripristino con mongorestore

Si presenterà una nuova installazione dell’applicazione. Per
ripristinare i dati precedenti occorre eseguire `mongorestore`:

    sudo docker exec mongo mongorestore /dump

## Agevolazione degli aggiornamenti: update.sh

Per agevolare il processo di aggiornamento dei container è stato
prodotto lo script  
`update.sh`. Questo script esegue il procedimento precedentemente
descritto passo per passo, mostrando all’utente lo stato di ogni fase.
Per eseguire lo script è necessario scaricarlo e ottenere i permessi di
esecuzione:

    wget https://raw.githubusercontent.com/aimagelab/sharelatex/master/update.sh
    chmod +x update.sh

Lo script accetta un parametro che identifica una directory. Tale
directory deve contenere un file `docker-compose.yml` da utilizzare per
avviare e configurare i container:

    sudo ./update.sh <dir>

Avendo inserito tale file in una directory chiamata `sharelatex`, il
comando sarà il seguente:

    sudo ./update.sh sharelatex

Lo script controlla innanzitutto il numero dei parametri: se non
sufficiente, allora lo notifica all’utente. Esegue quindi un controllo
sul parametro, per verificare che identifichi una directory
traversabile. Procede eseguendo `mongodump`, arrestando i container,
eliminando i dati superflui, riavviando i container, per poi
ripristinare i dati con `mongorestore`. Mostra infine lo stato attuale
dei container attivi e chiede all’utente se proseguire con
l’installazione completa (o aggiornamento) di TeX Live.

Si raccomanda di utilizzare questo script anche in caso di semplice
riavvio dei container: dato che è stato impostato in
`docker-compose.yml` che l’immagine da utilizzare per la creazione dei
container è quella con tag ‘latest’, l’eventuale release di un’immagine
aggiornata comporterebbe il suo download e la sostituzione con
l’immagine precedente, il che costituisce un vero e proprio
aggiornamento.

Segue lo script `update.sh`.

``` bash
#!/bin/bash

# Controllo numero dei parametri = 1
case $# in
1)	;;
*)	echo Numero di parametri invalido
	echo Utilizzo: update.sh directory
	exit 1
	;;	
esac

# Assegnamenti
D=$1
TEX=0

# Controllo $D directory traversabile
if test ! -d $D -o ! -x $D; then
	echo Errore: $D non e\' una directory traversabile
	exit 2
fi

echo ESECUZIONE DI MONGODUMP...
sudo docker exec mongo mongodump

echo
echo -----------------------
echo STOP DEI DOCKER CONTAINER
sudo docker stop sharelatex mongo redis

echo
echo -----------------------
echo RIMOZIONE DEI DOCKER CONTAINER
sudo docker rm sharelatex mongo redis

echo
echo -----------------------
echo BACKUP DEI DATI
~/copyData.sh

echo
echo -----------------------
echo RIMOZIONE DEI DATI
sudo rm -r ~/redis_data
sudo rm -r ~/mongo_data

echo
echo -----------------------
echo ESECUZIONE DI DOCKER-COMPOSE
cd $D
sudo docker-compose up -d
# Se il comando fallisce, allora interrompi
if test $? -ne 0; then
	exit 1
fi

echo
echo -----------------------
echo RIPRISTINO DEI DATI
sudo docker exec mongo mongorestore /dump

echo
echo -----------------------
echo VISUALIZZAZIONE DEI CONTAINER ATTIVI
sudo docker ps

# Installazione tex live

echo
echo -----------------------
echo Procedere con l\'installazione completa di TeX Live?
echo L\'operazione richiede molto tempo.
while true; do
	read -p "(S/N): " TEX
	case $TEX in
	[Ss]*)	echo INSTALLAZIONE COMPLETA DI TEX LIVE
		sudo docker exec sharelatex tlmgr install scheme-full
		break
		;;
	[Nn]*)	echo Installazione completa annullata
		exit 3
		;;
	*)	echo "Input non valido (S/N)"
		;;
	esac
done
```