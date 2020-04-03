# Screen mouse
Not all Android setups have the same touch event propagation logic.
As a result the screen mouse feature does not work properly on **Samsung Galaxy Note II** *SCH_I605 / Android 4.4.2* and **BLU Dash L2** *Android 6.0*.

The workaround can be a bit complicated...
Please, ask me if you think, you need it.

# termsh
It seems, access to <code>/proc/self/fd/</code> is restricted for the Dalvik VM process on **Samsung Galaxy Note II** *SCH_I605 / Android 4.4.2* if it executes bytecode from a signed APK. It effectively blocks new files creation by **termsh** (as it interferes with chrooted paths resolution). The debug version of the **Another Term** APK with the default Android Studio signature works correct though.

The workaround is pretty simple but I'm lazy: the only know device is too old...
Please, ask me if you think, you need it.
