# Creating Debian Package

1. Create Folder to keep packages on private repository

```bash
mkdir -p /var/www/html/ubuntu/pkg
```

2. Move a **_.deb_** file to `/var/www/html/ubuntu/pkg/`

```bash
mv mypackage.deb /var/www/html/ubuntu/pkg/
```

3. use `dpkg-scanpackages` utility to generate package lists

```bash
cd /var/www/html/ubuntu/pkg/
dpkg-scanpackages . | gzip -c9  > Packages.gz
```

4. Adding this repositoty to your software source, follow this [link](https://github.com/pepsi7959/doubango-package/wiki/Setting-Repository-for-Doubango)

Ref: https://linuxconfig.org/easy-way-to-create-a-debian-package-and-local-package-repository

