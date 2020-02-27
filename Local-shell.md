# About sandboxes

PRoot can provide sandboxing on some level with relatively fine access permissions granularity.
The only thing it can't manage is the **termsh**.
In order to provide a fine granularity access control, a dedicated mechanism has been created:

* Each connection settings element aka "favorite" has permission settings.
* Each terminal window has a session data with an instance of these permission settings connected to it.
* `SHELL_SESSION_TOKEN` environment variable contains the unique key of this session data
and is used by **termsh** to determine its rights.
* The session data is revoked when the terminal window is closed.

# Dedicated menu options

<kbd>Send SIGINT</kbd> and <kbd>Send SIGHUP</kbd> &#x2014; If the terminal is in a mode when it does not intercept some control bytes. These options send appropriate signals to the foreground process group.

<kbd>Revoke permissions</kbd> &#x2014; Tools (only **termsh** now) for interaction with the Android environment are supposed to be controlled on what they can do. This option removes any granted permissions from the current session permanently.
