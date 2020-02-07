Install scripts:

* [Different distributions from linuxcontainers.org](https://github.com/green-green-avk/AnotherTerm-scripts/blob/master/install-linuxcontainers.sh) ([Full list](https://us.images.linuxcontainers.org/)/[Index file](https://us.images.linuxcontainers.org/meta/1.0/index-user))

Copy-paste snippets for download and install:

* Debian Buster

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S debian buster )`

* Alpine Edge

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S alpine edge )`

* CentOS 8

`( S=install-linuxcontainers.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S centos 8 )`

See also https://github.com/green-green-avk/AnotherTermLite/wiki/Installing-Linux-under-PRoot .
