# Touch screen mouse
Not all Android setups have the same touch event propagation logic.
As a result the touch screen mouse feature does not work properly on **Samsung Galaxy Note II** (SCH_I605) with Android 4.4.2.

The workaround can be a bit complicated...
Please, ask me if you think, you need it.

# termsh
It seems, access to <code>/proc/self/fd/</code> is restricted for the Dalvik VM process on **Samsung Galaxy Note II** (SCH_I605) with Android 4.4.2 if it executes bytecode from a signed APK. It effectively blocks new files creation by **termsh** (as it interferes with the chrooted paths resolution logic). The debug version of the **Another Term** APK with the default Android Studio signature works correct though.

The workaround is pretty simple but I'm lazy: the only known affected device is too old...
Please, ask me if you think, you need it.

# USB UART dongles support
Due to an USB bug in Android itself, it's highly recommended not to use the USB UART
with devices running Android 5.1.1 Lollipop.
See <https://github.com/felHR85/UsbSerial/issues/142> for more details.

The workaround looks impossible.

# Bluetooth UART dongles support
Alas, UART port settings (*baud rate*, *data bits*, *stop bits*, *parity*, *flow control*) cannot be applied to Bluetooth dongles using the Android Bluetooth stack.
See https://stackoverflow.com/a/23888958/13020093 for the details.

The workaround looks impossible.

# No READ_EXTERNAL_STORAGE and WRITE_EXTERNAL_STORAGE permissions
- Short answer: they are dangerous and not so useful, application dedicated shared storage (see [[SHARED_DATA_DIR|Shell environment variables]]) and content providers (accessible via **termsh**) look a way better.
- Long answer: <https://github.com/green-green-avk/AnotherTermLite/issues/1>.

But please, ask me if you think, you need it, I would change my mind.
