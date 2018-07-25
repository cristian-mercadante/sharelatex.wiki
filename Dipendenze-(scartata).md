# Questa guida è stata scartata
## Introduzione
Queste fasi possono essere saltate utilizzando il tool [Docker Compose](https://github.com/cristian-mercadante/sharelatex/wiki/Docker-Compose).

## Redis Server
Per ulteriori informazioni visitare la documentazione ufficiale di [Redis](https://redis.io/topics/quickstart).

- Download di `redis-server`.
```
sudo add-apt-repository ppa:chris-lea/redis-server
```

- Installazione di `redis-server`.
```
sudo apt-get update
sudo apt-get install -y redis-server
```

- Modificare `/etc/redis/redis.conf` impostando `appendonly yes` per evitare di perdere alcuni aggiornamenti ai documenti dopo un riavvio.
```
sudo vim /etc/redis/redis.conf
```

## MongoDB
Per ulteriori informazioni visitare la documentazione ufficiale di [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/).

- Download di `mongodb-org`.
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
```

- Installazione di `mongodb-org`.
```
sudo apt-get update
sudo apt-get install -y mongodb-org
```
- **Attenzione**: durante l'installazione di Docker, il comando `curl` potrebbe non funzionare correttamente. In questo caso bisogna disinstallare e reinstallare `libcurl4`. Infine installare `mongodb` in un altro modo:
```
apt remove -y libcurl4
apt install -y libcurl4 curl
sudo apt-get install -y mongodb
```

## TeXLive
Per ulteriori informazioni visitare la documentazione ufficiale di [TeXLive](https://www.tug.org/texlive/quickinstall.html).

- Download.
```
wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
tar -xvf install-tl-unx.tar.gz
```

- Installazione. Il nome della directory `install-tl-*` dipende dal giorno corrente.
```
cd install-tl-*
sudo ./install-tl
```

- Digitare `i` e premere invio per avviare l'installazione. Questa operazione richiederà del tempo (circa 45 minuti).

- Modificare la variabile d'ambiente PATH. L'anno nel path da aggiungere dipende dalla versione di TexLive.
```
export PATH=/usr/local/texlive/2018/bin/x86_64-linux:$PATH
```

- Installare `latexmk`.
```
sudo apt-get install latexmk
```