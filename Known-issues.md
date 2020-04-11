# Screen mouse
Not all Android setups have the same touch event propagation logic.
As a result the screen mouse feature does not work properly on **Samsung Galaxy Note II** (SCH_I605) with Android 4.4.2 and **BLU Dash L2** with Android 6.0.

The workaround can be a bit complicated...
Please, ask me if you think, you need it.

# termsh
It seems, access to <code>/proc/self/fd/</code> is restricted for the Dalvik VM process on **Samsung Galaxy Note II** (SCH_I605) with Android 4.4.2 if it executes bytecode from a signed APK. It effectively blocks new files creation by **termsh** (as it interferes with chrooted paths resolution). The debug version of the **Another Term** APK with the default Android Studio signature works correct though.

The workaround is pretty simple but I'm lazy: the only known affected device is too old...
Please, ask me if you think, you need it.

# "PRNG not seeded" error
Affected devices (all are Android 4.4.X):
* GT-I9060M (Samnsung Galaxy Grand Neo)
* SM-G360H (Samnsung Galaxy Note II)
* GT-I9060I (Samnsung Galaxy Grand Neo Plus)

The error affects the OpenSSL random number generator and thus the whole OpenSSH package and all the related software at least.
See <https://github.com/bumptech/glide/issues/1510> for more info.

The workaround seems possible. Please, ask me if you think, you need it.

# USB UART dongles support
Due to an USB bug in Android itself, it's highly recommended not to use the USB UART
with devices running Android 5.1.1 Lollipop.
See <https://github.com/felHR85/UsbSerial/issues/142> for more details.

The workaround looks impossible.

# No READ_EXTERNAL_STORAGE and WRITE_EXTERNAL_STORAGE permissions
- Short answer: they are dangerous and not so useful, content providers (accessible via **termsh**) looks better.
- Long answer: <https://github.com/green-green-avk/AnotherTermLite/issues/1>.

But please, ask me if you think, you need it, I would change my mind.
