# Installation Guild 
   clone source from repository `https://github.com/pepsi7959/doubango-package.git`
```bash
cd /tmp/
git clone https://github.com/pepsi7959/doubango-package.git
```

## Create Docker
   *You have to install docker engine via `https://docs.docker.com/`
```bash
docker run -idt --name build-doubango-package -v $(pwd)/doubango-package:/root/ pepsi7959/doubango-build
```

## Remote to docker
```bash
docker exec -it  build-doubango-package /bin/bash
```

## Goto `/root/` folder inside your container
```bash
cd /root/
```

## Clean patch folder
```bash
rm -rf /root/doubango-1.0/debian/patches/*
```

## Write your change log
  - set build version: `1.0-2` to `1.0-3`
  - write summary details

```bash
cd /root/doubango-1.0/debian/
vim changelog
```

For example,
```txt
doubango (1.0-3) bionic; urgency=low

  * Build my doubango

 -- Narongsak Mala naronsak.mala@gmail.com  Thu, 06 Jun 2019 15:19:41 +0000
```

## Commit your change
```bash
dpkg-source --commit

Enter the desired patch name: your-patch-name
```

## Build 
```bash 
debuild -uc -us
```
## Tricky
how to ignore error in case of adding binary in a package.[ref](https://stackoverflow.com/questions/9677971/having-trouble-building-python-deb-package-complain-about-modified-binary)
```
debuild -uc -us --source-option=--include-binaries --source-option=-isession
```

The `doubango_1.0-3_amd64.deb` will be created on the `/root/` path.