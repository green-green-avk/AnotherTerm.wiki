# Another Term
## What it is

The successor of [Another Term Lite](https://github.com/green-green-avk/AnotherTermLite).

See [README.md](https://github.com/green-green-avk/AnotherTerm/blob/master/README.md).

Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to [Termux](https://termux.com/).
Built-in SSH client has also been added.

## Shell features

* passing content between shell and Android applications — [[termsh commands list|shell utility]];
* [[shell plugins]] in separate APKs with dev API and signature checking;
* it's supposed to use PRoot with existing Linux repositories — [[Installing Linux under PRoot]];
* [[libusb (with device enumeration and hot plug/unplug events) support on nonrooted Android|Installing-libusb-for-nonrooted-Android]];
* access USB serial dongle right from the shell:

        ... | $TERMSH serial 9600 | ...

* implemented a bit better than Termux:
  * passing descriptors via *SCM_RIGHTS* ancillary messages instead of copying data;
  * credentials checking;
* but no `am` command analog yet.
