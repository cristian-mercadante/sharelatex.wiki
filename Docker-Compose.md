## Introduction
For further explanations visit [Docker Compose documentation](https://docs.docker.com/compose/install/).

## Download and Installation

Download Docker Compose.
```
sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```

Apply executable permissions to the binary.
```
sudo chmod +x /usr/local/bin/docker-compose
```

Test the installation.
```
docker-compose --version
```

## Setup
Create a directory named `sharelatex` and paste in [docker-compose.yml](https://github.com/cristian-mercadante/sharelatex_ubuntu/blob/master/docker-compose.yml). In addition to installing and starting ShareLaTeX it also setup redis and mongodb, with an option of https. The docker compose file also allows for a nice interface for passing settings to ShareLaTeX.
```
mkdir sharelatex
cd sharelatex
vim docker-compose.yml
```

Next start MongoDB, Redis and ShareLaTeX containers using [docker-compose.yml](https://github.com/cristian-mercadante/sharelatex_ubuntu/blob/master/docker-compose.yml) settings.
```
sudo docker-compose up -d
```

## Utilities
- This [video](https://youtu.be/V9AKvZZCWLc?t=3m44s) simply explains how to use Docker Compose.
- `sudo docker ps` shows the running containers.
- `sudo service docker restart` restarts Docker.