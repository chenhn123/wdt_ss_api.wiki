<html><body>
<!--StartFragment--><html><head></head><body><h1>WDT CT OSS User Guide</h1><h2>1. Overview</h2><p><code>wdt_ct_oss</code> is a command-line utility for managing and testing Weida touch controller devices.</p><p>The tool can be used to:</p><ul><li><p>Display connected device information</p></li><li><p>Update device firmware</p></li><li><p>Verify the device firmware checksum</p></li><li><p>Reset the connected device</p></li><li><p>Select a specific device when multiple devices are connected</p></li><li><p>Enable debug output for troubleshooting</p></li></ul><p>Current version:</p><pre><code class="language-text">wdt_ct_oss 1.0.9
</code></pre><hr><h2>2. Prerequisites</h2><h3>2.1 Root Privileges</h3><p><code>wdt_ct_oss</code> requires <strong>root privileges</strong> to access and communicate with the touch controller.</p><p>Therefore, run the tool with <code>sudo</code>:</p><pre><code class="language-bash">sudo ./wdt_ct_oss [OPTIONS] [FW_FILE|SUB-ARG]
</code></pre><p>For example:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -s
</code></pre><p>If the tool is executed without sufficient privileges, device access may fail.</p><h3>2.2 Check sudo Access</h3><p>Before using the tool, make sure the current user has permission to use <code>sudo</code>.</p><p>You can verify this with:</p><pre><code class="language-bash">sudo -v
</code></pre><p>If prompted, enter the user's Linux password.</p><hr><h1>3. Basic Usage</h1><p>Run the help command:</p><pre><code class="language-bash">sudo ./wdt_ct_oss --help
</code></pre><p>or:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -h
</code></pre><p>The tool displays:</p><pre><code class="language-text">wdt_ct_oss 1.0.9

Usage: ./wdt_ct_oss [OPTIONS] [FW_FILE|SUB-ARG]
</code></pre><blockquote><p><strong>Note:</strong> <code>sudo</code> is required for all <code>wdt_ct_oss</code> operations.</p></blockquote><hr><h1>4. Command Options</h1>
Option | Long Option | Description
-- | -- | --
-h | --help | Display the help message
-d | --debug | Enable debug mode
-v | --update | Update firmware with verification
-s | --info | Display device information
-j | --verify | Verify device checksum with firmware
-r | --reset | Reset the connected device
-l DEV | --dev_path=DEV | Specify the device path/location

<hr><h1>5. Display Device Information</h1><p>Use <code>-s</code> to display information about the connected touch controller:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -s
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">sudo ./wdt_ct_oss --info
</code></pre><p>This operation can be used to check whether the tool can communicate with the touch controller before performing a firmware update.</p><hr><h1>6. Reset the Device</h1><p>Use <code>-r</code> to reset the connected device:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -r
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">sudo ./wdt_ct_oss --reset
</code></pre><hr><h1>7. Update Firmware</h1><p>Use <code>-v</code> together with a firmware file:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -v firmware.bin
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">sudo ./wdt_ct_oss --update firmware.bin
</code></pre><p>The <code>-v</code> option performs a firmware update <strong>with verification</strong>.</p><h3>Recommended update procedure</h3><ol><li><p>Connect the touch controller.</p></li><li><p>Confirm that the device is detected.</p></li><li><p>Display device information.</p></li><li><p>Update the firmware.</p></li><li><p>Check the device again after the update.</p></li></ol><p>Example:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -s
sudo ./wdt_ct_oss -v firmware.bin
sudo ./wdt_ct_oss -s
</code></pre><hr><h1>8. Verify Firmware Checksum</h1><p>Use <code>-j</code> together with the firmware file:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -j firmware.bin
</code></pre><p>Equivalent long-option form:</p><pre><code class="language-bash">sudo ./wdt_ct_oss --verify firmware.bin
</code></pre><p>This operation verifies the checksum of the firmware on the device against the specified firmware file.</p><p>Example:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -s
sudo ./wdt_ct_oss -j firmware.bin
</code></pre><p>This is useful when you want to check whether the device already contains the expected firmware without performing an update.</p><hr><h1>9. Enable Debug Mode</h1><p>Use <code>-d</code> to enable debug output:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -d -s
</code></pre><p>For firmware update debugging:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -d -v firmware.bin
</code></pre><p>Debug mode is useful when troubleshooting device communication or firmware-update problems.</p><hr><h1>10. Selecting a Specific Device</h1><p>If more than one supported device is connected to the system, use <code>-l</code> to specify the device path.</p><p>For example:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -l /dev/hidraw0 -s
</code></pre><p>Firmware update:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -l /dev/hidraw0 -v firmware.bin
</code></pre><p>Firmware verification:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -l /dev/hidraw0 -j firmware.bin
</code></pre><p>Reset:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -l /dev/hidraw0 -r
</code></pre><blockquote><p><strong>Note:</strong> Replace <code>/dev/hidraw0</code> with the actual device path of the target touch controller.</p></blockquote><hr><h1>11. Troubleshooting</h1><h2>11.1 Permission Denied</h2><p>If the tool reports a permission or access error, make sure it is executed with <code>sudo</code>:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -s
</code></pre><p>Do not run:</p><pre><code class="language-bash">./wdt_ct_oss -s
</code></pre><p>if the current user does not have sufficient permission to access the device.</p><hr><h2>11.2 Device Not Found</h2><p>First check which HID device paths are available:</p><pre><code class="language-bash">ls /dev/hidraw*
</code></pre><p>Then specify the desired device:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -l /dev/hidraw0 -s
</code></pre><hr><h2>11.3 Firmware Update Failure</h2><p>Enable debug mode to obtain additional diagnostic information:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -d -v firmware.bin
</code></pre><p>If multiple devices are connected, explicitly specify the target device:</p><pre><code class="language-bash">sudo ./wdt_ct_oss -d -l /dev/hidraw0 -v firmware.bin
</code></pre><hr><h1>12. Command Summary</h1><p>The most commonly used commands are:</p><pre><code class="language-bash"># Show help
sudo ./wdt_ct_oss -h

# Show device information
sudo ./wdt_ct_oss -s

# Reset device
sudo ./wdt_ct_oss -r

# Update firmware with verification
sudo ./wdt_ct_oss -v firmware.bin

# Verify firmware checksum
sudo ./wdt_ct_oss -j firmware.bin

# Show device information with debug output
sudo ./wdt_ct_oss -d -s

# Update a specific device
sudo ./wdt_ct_oss -l /dev/hidraw0 -v firmware.bin

# Verify a specific device
sudo ./wdt_ct_oss -l /dev/hidraw0 -j firmware.bin

# Update with debug output
sudo ./wdt_ct_oss -d -v firmware.bin
</code></pre><hr><h1>13. Typical Firmware Update Workflow</h1><p>A typical firmware update can be performed as follows:</p><pre><code class="language-text">Before updating the firmware, wdt_ct_oss checks that:

The firmware file version is greater than the current device firmware version.
The Project Part Number in the firmware file is the same as the Project Part Number of the connected device.

The firmware update is performed only when both conditions are satisfied.

A typical firmware update can be performed as follows:

Connect Touch Device
        |
        v
Check Device Information
        |
        v
Check Firmware Version
        |
        v
Check Project Part Number
        |
        +----------------------------+
        |                            |
        | Compatible?                |
        |                            |
       No                           Yes
        |                            |
        v                            v
   Stop Update                 Update Firmware
                                     |
                                     v
                              Verify Firmware
                                     |
                                     v
                           Check Device Information
                                     |
                                     v
                                Device Ready
</code></pre><hr><h1>14. Usage Reference</h1><pre><code class="language-text">wdt_ct_oss 1.0.9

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
</code></pre><blockquote><p><strong>Important:</strong> <code>wdt_ct_oss</code> requires root privileges. Use <code>sudo</code> when running the tool.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>