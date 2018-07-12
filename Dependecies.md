## Redis Server
Check [Redis official site](https://redis.io/topics/quickstart) for further explanations.

- Download and install `redis-server`.
```
sudo add-apt-repository ppa:chris-lea/redis-server
```

- Install `redis-server`.
```
sudo apt-get update
sudo apt-get install -y redis-server
```

- Edit `/etc/redis/redis.conf` and set `appendonly yes` in order not to lose some document updates after a restart.
```
sudo vim /etc/redis/redis.conf
```

## MongoDB
Check [MongoDB official site](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) for further explanations.

- Download `mongodb-org`.
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
```

- Install `mongodb-org`.
```
sudo apt-get update
sudo apt-get install -y mongodb-org
```

## TeXLive
Check [TeXLive official site](https://www.tug.org/texlive/quickinstall.html) for further explanations.

- Download.
```
wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
tar -xvf install-tl-unx.tar.gz

```

- Install. The name of `install-tl-*` depends on the current day.
```
cd install-tl-*
sudo ./install-tl
```

- Enter command `i`. This will take a while.

- Edit PATH. The year in the PATH depends on the current year.
```
export PATH=/usr/local/texlive/2018/bin/x86_64-linux:$PATH
```

- Install `latexmk`.
```
sudo apt-get install latexmk
```