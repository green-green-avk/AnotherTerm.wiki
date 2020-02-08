# Another Term
## What it is

The successor of [Another Term Lite](https://github.com/green-green-avk/AnotherTermLite).

See [README.md](https://github.com/green-green-avk/AnotherTerm/blob/master/README.md).

Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to [Termux](https://termux.com/).
Built-in SSH client has also been added.

## Shell features

* see [[command list|shell utility]];
* it's supposed to use PRoot with existing Linux repositories, see [[Installing Linux under PRoot]];
* [[libusb support on nonrooted Android|Installing-libusb-for-nonrooted-Android]];
* access USB serial dongle right from the shell:

        ... | $TERMSH serial 9600 | ...

* passing content between shell and Android applications (implemented a bit better than in Termux as long as it passes opened descriptors via the SCM_RIGHTS message instead of copying data);
* no \`am' command analog yet;
* no commands to access phone features like battery stats, location etc. yet.
