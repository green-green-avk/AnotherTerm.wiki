### Preface

Technically any Linux distribution can be used:
[debootstrap](https://wiki.debian.org/Debootstrap) utility to prepare a Debian rootfs for example;
though I see no reason to ignore already prebuilt rootfses (see below).

### Making it quick: linuxcontainers.org to the rescue

Install scripts:

* [Different distributions from linuxcontainers.org](https://github.com/green-green-avk/AnotherTerm-scripts/blob/master/install-linuxcontainers.sh) ([Full list](https://us.images.linuxcontainers.org/)/[Index file](https://us.images.linuxcontainers.org/meta/1.0/index-user))

Copy-paste snippets for download and install:

* Debian Buster

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S -a debian buster )`

* Alpine Edge

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S -a alpine edge )`

* CentOS 8

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S -a centos 8 )`

### Other prebuilt Linux rootfses list
* PRoot list: https://proot-me.github.io/#downloads
* Alpine: https://www.alpinelinux.org/downloads/
* UserLAnd:
  * Debian: https://github.com/CypherpunkArmory/UserLAnd-Assets-Debian/tree/master/assets
  * And many others: https://github.com/CypherpunkArmory?tab=repositories