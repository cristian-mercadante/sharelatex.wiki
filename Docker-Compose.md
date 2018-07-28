## Introduzione
Per ulteriori informazioni visitare la documentazione ufficiale di [Docker Compose](https://docs.docker.com/compose/install/).

## Download e installazione

Download Docker Compose.
```bash
sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```

Applicare i permessi di esecuzione al binario.
```bash
sudo chmod +x /usr/local/bin/docker-compose
```

Testare l'installazione.
```bash
docker-compose --version
```

## Setup
Creare una directory dal nome `sharelatex` e inserire [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml). Oltre a creare il container di ShareLaTeX, imposta Redis e MongoDB. Inoltre il file di Docker Compose fornisce una buona interfaccia per fornire impostazioni a ShareLaTeX.
```bash
mkdir sharelatex
cd sharelatex
wget https://raw.githubusercontent.com/cristian-mercadante/sharelatex/master/docker-compose.yml
```

Infine avviare i container di MongoDB, Redis e ShareLaTeX usando le impostazioni in [`docker-compose.yml`](https://github.com/cristian-mercadante/sharelatex/blob/master/docker-compose.yml).
```bash
sudo docker-compose up -d
```

## Utilità
- Questo [video](https://youtu.be/V9AKvZZCWLc?t=3m44s) spiega modo semplicemente come usare Docker Compose.
- `sudo docker ps` mostra i container in esecuzione.
- `sudo service docker restart` riavvia Docker.