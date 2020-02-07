Install scripts:

* [Different distributions from linuxcontainers.org](https://github.com/green-green-avk/AnotherTerm-scripts/blob/master/install-linuxcontainers.sh) ([Full list](https://us.images.linuxcontainers.org/)/[Index file](https://us.images.linuxcontainers.org/meta/1.0/index-user))

Copy-paste snippets for download and install:

* Debian Buster

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S debian buster )`

* Alpine Edge

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S alpine edge )`

* CentOS 8

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S centos 8 )`

### Notes
* Please, take into account that mentioned Alpine Linux rootfses have a problem with its terminfo database that prevents mouse from working in Midnight Commander. Terminfo database from some other Linux distribution could resolve this problem. Another related problem is <kbd>Shift-F*</kbd> keys mapping... Other distributions seems free of such problems.

* More Linux rootfses:
  * PRoot list: https://proot-me.github.io/#downloads
  * https://us.images.linuxcontainers.org/images/
  * Alpine: https://www.alpinelinux.org/downloads/
  * UserLAnd:
    * Debian: https://github.com/CypherpunkArmory/UserLAnd-Assets-Debian/tree/master/assets
    * And many others: https://github.com/CypherpunkArmory?tab=repositories
