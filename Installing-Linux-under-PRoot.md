### Preface

Technically any Linux distribution can be used:
[debootstrap](https://wiki.debian.org/Debootstrap) utility to prepare a Debian rootfs for example;
though I see no reason to ignore already prebuilt rootfses (see below).

**Note:** Yes, **Termux** has its own *"minimal base distribution"* but I see no reason to mess with it
as long as **linuxcontainers.org** already provides us with a very good prebuilt rootfses
that could be installed just by copy-paste of a short quick install snippet (see next section):
* **Alpine** if you need it small: ≈15MB with `openssh-client` added (as of version 3.9);
* **Debian** or **CentOS** if you need it comfortable with a big software repository.

### Making it quick: linuxcontainers.org to the rescue

Their images are licensed under: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

List of the images: [Page](https://us.images.linuxcontainers.org/) / [Index file](https://us.images.linuxcontainers.org/meta/1.0/index-user)

Install script source: <https://github.com/green-green-avk/AnotherTerm-scripts/blob/master/install-linuxcontainers.sh>

If you want to access the application's private directory (where all your PRoot rootfses with their metadata are located) from your PRooted environment, see `/etc/proot/run.cfg`.

Copy-paste snippets for download and install (you can specify any distribution and release from the list):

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