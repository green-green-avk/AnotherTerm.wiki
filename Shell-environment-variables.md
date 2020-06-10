<ul type="none">
<li><code>DATA_DIR</code> &#x2014; default persistent data directory.</li>
<li><code>PROTECTED_DATA_DIR</code> &#x2014; default device-protected persistent
data directory (set if available).</li>
<li><code>SHARED_DATA_DIR</code> &#x2014;
directory on the primary shared/external storage device
where the application can place persistent files it owns
(set if available).
Any other application with the storage access permissions can also access this place.</li>
<li><code>EXTERNAL_DATA_DIR</code> &#x2014;
an alias to <code>SHARED_DATA_DIR</code>.</li>
<li><code>LIB_DIR</code> &#x2014; native binaries path.</li>
<li><code>APP_ID</code> &#x2014; application id.</li>
<li><code>APP_VERSION</code> &#x2014; application version.</li>
<li><code>MY_DEVICE_ABIS</code> &#x2014; supported architectures list
from the most preferable to the least preferable.</li>
<li><code>MY_ANDROID_SDK</code> &#x2014; Android SDK version.</li>
<li><code>SHELL_SESSION_TOKEN</code> &#x2014; associated with related data
including <b>termsh</b> permissions. It can be unset to avoid propagation
of any permissions.</li>
</ul>
