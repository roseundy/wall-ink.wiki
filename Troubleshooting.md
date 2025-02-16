# Firmware issues
#### Flashing the device doesn't change the password
Admin mode settings are stored in the EEPROM.  Flashing the firmware will not clear these settings.  To clear the EEPROM, follow the [EEPROM clearing instructions](https://github.com/roseundy/wall-ink/wiki/Wall-ink-Memory#flashing-the-device-doesnt-clear-the-eeprom).

#### The device will accept the firmware, and admin mode works, but it just blinks and doesn't update the screen.

This situation occurs when the esp8266 is flashed with the wrong board manager.  Check for the correct Arduino board manager version in the sketch and flash again with the correct board manager.

# The device does not seem to be updating, even after manually rebooting it!
First off, the device will only update the screen IF the image it has downloaded is different than the one downloaded previously.  It compares the hash of the previous image to the current image, and just turns off if they are the same.

The second reason why a wall-ink device will not update the screen is if there is a problem on the wall-ink-server, and a device checks in and an image cannot be downloaded for some reason, by default, the device will keep the current image on the screen and try back later.  It will try to connect back several times before giving up and placing and error on the screen.  The check-ins will be logged on the wall-ink-server, but the device screen will not change until several failed attempts have occurred.  This "feature" was enabled to allow systems administrators time to be notified by the Nagios script of a failure and fix the problem before all of the devices appear to be broken, causing phone calls, etc.



# Debug mode
Putting the wall-ink device in [debug mode](https://github.com/roseundy/wall-ink/wiki/Admin-mode#debug-mode-1) enables the serial port on the printed circuit board.  The serial port displays detailed line-by-line operations that are being run in the firmware.

<img src="https://i.imgur.com/xeLgBpA.png" width=500>

# Wall-ink device run-time errors
The wall-ink device sketch is programmed to display some errors to the e-ink screen.  These errors have been broken down into two groups; device connection errors, and data transmission, handling, and security errors and described below.
<img src="https://i.imgur.com/E6yCQgc.png" width=600>

The device pictured above is experiencing an error handled by the firmware sketch.  It is displaying the error:  "Error connecting to server".  The sketch also dumps to the screen a great deal of network connection information such as SSID, IP Address, device MAC Address, etc.  Also note that the device is showing that the last time that device ran it experienced an error "403" as specified in the URL.  An http error 403 is "forbidden".  This should help troubleshoot the problem.  To further troubleshoot a problem such as this, check the server web logs, the [wall-ink-server logs], enable the [server debug mode](https://github.com/roseundy/wall-ink-server/wiki/Troubleshooting#wall-ink-server-debug-mode), and try manually accessing get_image.php from a web browser.  Note that the times specified on the e-ink screen for last successful and unsuccessful attempts are in Unix time format.

### Device connection errors
Device connection errors occur when the wall-ink device is unable to establish a WiFi connection and establish communication with the server.

#### "WiFi connection failed", "WiFi connection lost", "Error connecting to WiFi", "SSID not available"
The wall-ink device is experiencing general WiFi connection issues.   

#### "Connection Weak"
If the WiFi signal is below a threshold set in the firmware code, the firmware will throw this error and exit.


### Data transmission, handling, and security errors

#### "Error connecting to server"
This error occurs when the wall-ink device has established a WiFi connection, but the URL specified did not return data for some reason.  The device may be pointed to the wrong URL. The web server may be down.  There may also be a problem with a plugin or other php code that causing the wall-ink-server to crash.  Verify the [Base URL](https://github.com/roseundy/wall-ink-server/wiki/get_image.php#base-url) in [Admin mode](https://github.com/roseundy/wall-ink/wiki/Admin-mode), and [verify the operation of the get_image.php script manually from a web browser](https://github.com/roseundy/wall-ink-server/wiki/get_image.php#manually-check-the-operation-of-the-get_imagephp-script).  Turning on [debug mode](https://github.com/roseundy/wall-ink-server/wiki/Troubleshooting#wall-ink-server-debug-mode) on the wall-ink-server may help identify the problem if it is in the wall-ink-server code.

#### "Time data or password failed verification test"
(Error 3) 
The header of the [wink file](https://github.com/roseundy/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling#wink-file-format) was somehow altered or damaged in transit, or the [image key on the wall-ink device](https://github.com/roseundy/wall-ink/wiki/Admin-mode#image-key) does not match the [image key on the server](https://github.com/roseundy/wall-ink-server/wiki/Settings.cfg#imagekey). If the server password was changed in the config, it is necessary to do a ```make clean``` followed by a ```make``` for this change to take effect since the image key is contained in the compiled C code on the server.  Another possibility is the wall-ink device experiencing the failed verification test is using firmware older than v4.00a, and a wall-ink-server newer than Dec 3, 2018 which was re-written to be more secure.     See the article on [image security](https://github.com/roseundy/wall-ink-server/wiki/Security-considerations#image-security) for more information.

#### "Image failed verification test"
The [raw image](https://github.com/roseundy/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling#raw-image-file) received from the server was somehow altered or damaged in transit.  It is possible that the [image key on the wall-ink device](https://github.com/roseundy/wall-ink/wiki/Admin-mode#image-key) does not match the [image key on the server](https://github.com/roseundy/wall-ink-server/wiki/Settings.cfg#imagekey).  A mismatch of image keys is unlikely to cause this error since the image key is previously verified when inspecting the wink header.  If the server password was changed in the config, it is necessary to do a ```make clean``` followed by a ```make``` for this change to take effect since the image key is contained in the compiled C code on the server.  See the articles on [image security](https://github.com/roseundy/wall-ink-server/wiki/Security-considerations#image-security) and [Wink formatting](https://github.com/roseundy/wall-ink-server/wiki/Wall-ink-image-formats-and-image-handling#wink-file-format) for more information.

#### "File too small or not found"
The get_image.php script builds an image based on the MAC address passed to it from a wall-ink device.  Get_image.php creates a "wink file" in the ```image_data``` folder on the server.  It will be named <mac_address>.wink, where <mac_address> is the MAC address of the requesting wall-ink-device.  Get_image.php then passes the path to this file back to the wall-ink device for it to download.  If this file is missing, or 0 bytes, a problem has occured with the wall-ink-server generating the image.  Turn on wall-ink-server [debugging](https://github.com/roseundy/wall-ink-server/wiki/Troubleshooting#wall-ink-server-debug-mode) and  [manually check the operation of the get_image.php script](https://github.com/roseundy/wall-ink-server/wiki/get_image.php#manually-check-the-operation-of-the-get_imagephp-script) from a web browser.

#### "Error:404"
An "error 404" means that the URL requested by the wall-ink device was not found by the web server.  

#### "Error 8: Replay attack detected"
The device expects that each time it checks in, time will have passed. If that doesn't happen, possibly because someone is just resending the same .wink file, this error will be displayed.  This error can also be triggered if a plugin is broken, is not writing a new wink file, and is sending an old copy of a wink file to a device.  To clear this error, remove the batteries and reset the device to clear the RTC memory.

## Recovering from a prolonged outage
When a wall-ink device cannot successfully connect to the specified server, it enters an error condition.  It will try back in one minute, then four minutes, then 16 minutes, and so on, quadrupling the time period that it checks back at, until it reaches a maximum of checking in once a day. This was designed to help prolong battery life in the event of a power outage, or other interruption of service.  (You can see how long the current sleep cycle is by looking at the "Next attempt in XXXXX seconds" on the error screen.)  When the wall-ink-server becomes available again, the wall-ink devices will try and connect to the server when their sleep cycle is complete.  This becomes a bit complicated, since the ESP8266 can only sleep for a limited amount of time.  To facilitate sleep cycles greater than an hour or so, the wall-ink device firmware instructs the device to sleep for multiple short periods of time.  The exact maximum reliable duration of the sleep cycle is a moving target as newer more reliable firmware becomes available.  Depending on the firmware used, it may range from 30 minutes to longer than an hour.  If the device is in the middle of a multiple sleep-cycle loop, pressing the reboot button on the device, will NOT force the device to check in with the server, but instead will push the device into the next step in the sleep cycle loop.  For instance, if the device was told to "sleep for a day" and the maximum sleep cycle time is 30 minutes, you would have to push the reset button up to 48 times before the device would actually wake up and check-in with the wall-ink-server.  This behavior can be bypassed by clearing the RTC memory and then rebooting the device.  You can clear the RTC memory by entering Admin mode, or removing the batteries and turning on the device with the batteries removed.