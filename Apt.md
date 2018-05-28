# Apt

The apt-based linux distributions provide packaged version of Paris-traceroute.

## Debian

Paris-traceroute is available under Debian.
* Debian Jessie or older releases of Debian provide the legacy implementation of Paris-traceroute (written in C++, no more maintained)
* Debian Stretch and newer releases of Debian provide the new implementation of Paris-traceroute (written in C)

```
apt-get update
apt-get install paris-traceroute
```

## Ubuntu

Paris-traceroute is available under Ubuntu.
* Ubuntu Xenial (16.04) or older releases of Debian provide the legacy implementation of Paris-traceroute (written in C++, no more maintained)
* Ubuntu Artful (17.10) and newer releases of Debian provide the new implementation of Paris-traceroute (written in C)

First, you need to enable the [Universe repository is enabled(https://help.ubuntu.com/community/Repositories/Ubuntu). On modern Ubuntu releases, you can rely on the following command, otherwise, we refer you to [this link](https://askubuntu.com/questions/148638/how-do-i-enable-the-universe-repository).

```
sudo add-apt-repository universe
```

Second, update and install the package:

```
sudo apt-get update
sudo apt-get install paris-traceroute
```