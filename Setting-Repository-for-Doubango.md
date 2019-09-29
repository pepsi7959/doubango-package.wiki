# Set apt Repository Source
> 

1. Add list of apt source to **_/etc/apt/sources.list_**
  > Note: add them on top of file.
  ```bash
deb [trusted=yes] http://104.248.154.68/ubuntu/pkg ./
deb http://104.248.154.68/ubuntu/ bionic main restricted
deb http://104.248.154.68/ubuntu/ bionic-updates main restricted
deb http://104.248.154.68/ubuntu/ bionic universe
deb http://104.248.154.68/ubuntu/ bionic-updates universe
deb http://104.248.154.68/ubuntu/ bionic multiverse
deb http://104.248.154.68/ubuntu/ bionic-updates multiverse
deb http://104.248.154.68/ubuntu/ bionic-backports main restricted universe multiverse
  ```
2. Update you repo
 ```bash
 apt-get update
 ```
3. Install packages as you need
  ```bash
  apt-get install doubango
  ```