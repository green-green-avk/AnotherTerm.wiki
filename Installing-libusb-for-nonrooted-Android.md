This approach could give you a way to, for example, flashing and debugging of MCUs right from your regular stock phone without rooting it. OpenOCD seems working pretty well with Olimex ARM-USB-TINY at least.

In contrast with Termux, there is no special command line utility for it: the helper service is already running inside Another Term.

It's supposed to use a PRooted environment to install this libusb version (see https://github.com/green-green-avk/AnotherTerm/wiki/Installing-Linux-under-PRoot first).

Script to build it right on your phone (under PRooted Linux and with `bash` installed):

* [install-patched-libusb-1.0.23.sh - for Debian, Alpine, CentOS and supposedly Ubuntu](https://github.com/green-green-avk/AnotherTerm-scripts/blob/master/install-patched-libusb-1.0.23.sh)

Copy-paste snippet to download, build and install:

`( S=install-patched-libusb-1.0.23.sh ; "$TERMSH" copy -f -fu "https://raw.githubusercontent.com/green-green-avk/AnotherTerm-scripts/master/$S" -tp . && chmod 755 $S && ./$S )`

Note: Don't forget that busybox is usually statically linked with libusb, so install `usbutils` package first if you want to use `lsusb` etc. (in case of Alpine Linux at least).

See also https://github.com/green-green-avk/AnotherTermLite/wiki/Installing-libusb-for-nonrooted-Android .
