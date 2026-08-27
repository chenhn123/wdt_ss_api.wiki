<html><body>
<!--StartFragment--><html><head></head><body><h1>WDT CT OSS User Guide</h1><h2>1. Overview</h2><p><code>wdt_ct_oss</code> is a command-line utility for managing and testing Weida touch controller devices.</p><p>The tool can be used to:</p><ul><li><p>Display connected device information</p></li><li><p>Update device firmware</p></li><li><p>Verify the device firmware checksum</p></li><li><p>Reset the connected device</p></li><li><p>Select a specific device when multiple devices are connected</p></li><li><p>Enable debug output for troubleshooting</p></li></ul><p>Current version:</p><pre><code class="language-text">wdt_ct_oss 1.0.9
</code></pre><hr><h2>2. Basic Usage</h2><p>Run the program without any option:</p><pre><code class="language-bash">./wdt_ct_oss
</code></pre><p>If no operation is specified, the tool displays:</p><pre><code class="language-text">No operation specified.
wdt_ct_oss 1.0.9

Usage: ./wdt_ct_oss [OPTIONS] [FW_FILE|SUB-ARG]
</code></pre><p>To display the help message:</p><pre><code class="language-bash">./wdt_ct_oss --help
</code></pre><p>or:</p><pre><code class="language-bash">./wdt_ct_oss -h
</code></pre><hr><h2>3. Command Options</h2>
Option | Long Option | Description
-- | -- | --
-h | --help | Display the help message
-d | --debug | Enable debug mode
-v | --update | Update firmware with verification
-s | --info | Display device information
-j | --verify | Verify device checksum with firmware
-r | --reset | Reset the connected device
-l DEV | --dev_path=DEV | Specify the device path/location

<hr><h1>4. Quick Examples</h1><h2>4.1 Display Device Information</h2><p>Use <code>-s</code> to display information about the connected touch controller:</p><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><p>Long-option form:</p><pre><code class="language-bash">./wdt_ct_oss --info
</code></pre><p>This operation can be used to check whether the tool can communicate with the touch controller before performing a firmware update.</p><hr><h2>4.2 Reset the Device</h2><p>Use <code>-r</code> to reset the connected device:</p><pre><code class="language-bash">./wdt_ct_oss -r
</code></pre><p>Long-option form:</p><pre><code class="language-bash">./wdt_ct_oss --reset
</code></pre><p>A typical use case is to reset the controller before or after other operations.</p><hr><h2>4.3 Update Firmware</h2><p>Use <code>-v</code> together with a firmware file:</p><pre><code class="language-bash">./wdt_ct_oss -v firmware.bin
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">./wdt_ct_oss --update firmware.bin
</code></pre><p>The <code>-v</code> option performs a firmware update <strong>with verification</strong>.</p><h3>Recommended update procedure</h3><ol><li><p>Connect the touch controller.</p></li><li><p>Confirm that the device is detected.</p></li><li><p>Display device information.</p></li><li><p>Update the firmware.</p></li><li><p>Verify that the update completed successfully.</p></li></ol><p>Example:</p><pre><code class="language-bash">./wdt_ct_oss -s
./wdt_ct_oss -v firmware.bin
</code></pre><hr><h2>4.4 Verify Firmware Checksum</h2><p>Use <code>-j</code> together with the firmware file:</p><pre><code class="language-bash">./wdt_ct_oss -j firmware.bin
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">./wdt_ct_oss --verify firmware.bin
</code></pre><p>This operation compares the checksum of the firmware on the device against the specified firmware file.</p><p>Example:</p><pre><code class="language-bash">./wdt_ct_oss -j firmware.bin
</code></pre><p>This is useful when you want to check whether the device already contains the expected firmware without performing an update.</p><hr><h2>4.5 Enable Debug Mode</h2><p>Use <code>-d</code> to enable debug output:</p><pre><code class="language-bash">./wdt_ct_oss -d -s
</code></pre><p>For firmware update debugging:</p><pre><code class="language-bash">./wdt_ct_oss -d -v firmware.bin
</code></pre><p>Debug mode is useful when troubleshooting communication or firmware-update problems.</p><hr><h1>5. Selecting a Specific Device</h1><p>If more than one supported device is connected to the system, use <code>-l</code> to specify the device path.</p><pre><code class="language-bash">./wdt_ct_oss -l DEV -s
</code></pre><p>For example:</p><pre><code class="language-bash">./wdt_ct_oss -l /dev/hidraw0 -s
</code></pre><p>The exact device path depends on the operating system and how the touch controller is exposed.</p><p>The same device path can be used with other operations.</p><h3>Firmware update</h3><pre><code class="language-bash">./wdt_ct_oss -l /dev/hidraw0 -v firmware.bin
</code></pre><h3>Firmware verification</h3><pre><code class="language-bash">./wdt_ct_oss -l /dev/hidraw0 -j firmware.bin
</code></pre><h3>Reset</h3><pre><code class="language-bash">./wdt_ct_oss -l /dev/hidraw0 -r
</code></pre><hr><h1>6. Long-Option Examples</h1><p>The tool supports both short and long command-line options.</p><h3>Display information</h3><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><p>or:</p><pre><code class="language-bash">./wdt_ct_oss --info
</code></pre><h3>Reset</h3><pre><code class="language-bash">./wdt_ct_oss -r
</code></pre><p>or:</p><pre><code class="language-bash">./wdt_ct_oss --reset
</code></pre><h3>Firmware update</h3><pre><code class="language-bash">./wdt_ct_oss -v firmware.bin
</code></pre><p>or:</p><pre><code class="language-bash">./wdt_ct_oss --update firmware.bin
</code></pre><h3>Firmware verification</h3><pre><code class="language-bash">./wdt_ct_oss -j firmware.bin
</code></pre><p>or:</p><pre><code class="language-bash">./wdt_ct_oss --verify firmware.bin
</code></pre><hr><h1>7. Recommended Firmware Update Example</h1><p>The following is a simple example of a complete firmware-update workflow.</p><h3>Step 1: Check the device</h3><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><p>Confirm that the expected touch controller is detected.</p><h3>Step 2: Update the firmware</h3><pre><code class="language-bash">./wdt_ct_oss -v firmware.bin
</code></pre><p>The tool performs the firmware update and verification.</p><h3>Step 3: Check the device again</h3><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><p>Use the device information to confirm the expected firmware/device state.</p><hr><h1>8. Firmware Verification Without Updating</h1><p>If you only want to determine whether the device firmware matches a firmware file, use:</p><pre><code class="language-bash">./wdt_ct_oss -j firmware.bin
</code></pre><p>Unlike <code>-v</code>, this operation is intended for verification rather than performing a firmware update.</p><p>Example:</p><pre><code class="language-bash">./wdt_ct_oss -s
./wdt_ct_oss -j firmware.bin
</code></pre><hr><h1>9. Troubleshooting</h1><h2>9.1 No Operation Specified</h2><p>If the program is executed without an operation:</p><pre><code class="language-bash">./wdt_ct_oss
</code></pre><p>the tool displays:</p><pre><code class="language-text">No operation specified.
</code></pre><p>Specify an operation such as:</p><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><hr><h2>9.2 Device Not Found</h2><p>First check which device path is available on the system.</p><p>For example:</p><pre><code class="language-bash">ls /dev/hidraw*
</code></pre><p>Then specify the desired device:</p><pre><code class="language-bash">./wdt_ct_oss -l /dev/hidraw0 -s
</code></pre><hr><h2>9.3 Firmware Update Failure</h2><p>Enable debug mode to obtain additional diagnostic information:</p><pre><code class="language-bash">./wdt_ct_oss -d -v firmware.bin
</code></pre><p>If multiple devices are connected, explicitly specify the device:</p><pre><code class="language-bash">./wdt_ct_oss -d -l /dev/hidraw0 -v firmware.bin
</code></pre><hr><h1>10. Command Summary</h1><p>The most commonly used commands are:</p><pre><code class="language-bash"># Show help
./wdt_ct_oss -h

# Show device information
./wdt_ct_oss -s

# Reset device
./wdt_ct_oss -r

# Update firmware with verification
./wdt_ct_oss -v firmware.bin

# Verify firmware checksum
./wdt_ct_oss -j firmware.bin

# Show device information with debug output
./wdt_ct_oss -d -s

# Update a specific device
./wdt_ct_oss -l /dev/hidraw0 -v firmware.bin

# Verify a specific device
./wdt_ct_oss -l /dev/hidraw0 -j firmware.bin

# Update with debug output
./wdt_ct_oss -d -v firmware.bin
</code></pre><hr><h1>11. Usage Reference</h1><pre><code class="language-text">wdt_ct_oss 1.0.9

Usage: ./wdt_ct_oss [OPTIONS] [FW_FILE|SUB-ARG]

Options:
  -h, --help      Print this help message
  -d, --debug     Enable debug mode
  -v, --update    Update firmware with verification
  -s, --info      Show device information
  -j, --verify    Verify device checksum with firmware
  -r, --reset     Reset the connected device
  -l DEV, --dev_path=DEV
                  Designate a device path(location)
</code></pre><h2>12. Typical Usage</h2><p>For normal production use, the basic workflow is:</p><pre><code class="language-text">Connect Device
     |
     v
Show Device Information
     |
     v
Update Firmware
     |
     v
Firmware Verification
     |
     v
Device Ready
</code></pre><p>Example:</p><pre><code class="language-bash">./wdt_ct_oss -s
./wdt_ct_oss -v firmware.bin
./wdt_ct_oss -s
</code></pre></body></html><!--EndFragment-->
</body>
</html>