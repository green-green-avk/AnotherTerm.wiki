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

See [here](https://green-green-avk.github.io/AnotherTerm-docs/snippets/linuxcontainers.org.html).

### Other prebuilt Linux rootfses list
* PRoot list: https://proot-me.github.io/#downloads
* Alpine: https://www.alpinelinux.org/downloads/
* UserLAnd:
  * Debian: https://github.com/CypherpunkArmory/UserLAnd-Assets-Debian/tree/master/assets
  * And many others: https://github.com/CypherpunkArmory?tab=repositories