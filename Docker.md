## Introduzione
Per ulteriori informazioni visitare la documentazione ufficale di [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce).

## Download e setup
Aggiornare l'indice di `apt-get`.
```bash
sudo apt-get update
```

Installare i pacchetti per permettere ad `apt-get` di utilizzare un repository su HTTPS.
```bash
sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
```

Aggiungere la chiave GPG ufficiale di Docker.
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Verificare di possedere la chiave con il fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88` cercando gli ultimi 8 caratteri della fingerprint.
```bash
sudo apt-key fingerprint 0EBFCD88
```
Output dovrebbe essere:
```bash
pub   4096R/0EBFCD88 2017-02-22
Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid                  Docker Release (CE deb) <docker@docker.com>
sub   4096R/F273FCD8 2017-02-22
```

Impostare il repository stabile.
```bash
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"
```

## Installazione
Installare l'ultima versione di Docker CE.
```bash
sudo apt-get install -y docker-ce
```

Verificare che Docker CE sia installato correttamente avviando l'immagine `hello-world`.
```bash
sudo docker run hello-world
```