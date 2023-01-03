It depends. The short answer is that **80 buttons per endpoint** is a reasonably safe choice for wide compatibility.

The known limits are:

* **Xinput**, the current Windows API: each controller has a maximum of 4 axes, 10 buttons, 2 triggers and 8 directional digital pads. The reason for these very specific requirements is that Xinput is specifically supposed to support Xbox controllers, and nothing else. In practice, applications such as flight simulators that need more buttons use Direct Input instead.

* **Direct Input**, the legacy Windows API that will nevertheless not go away: each controller has up to 8 axes, 128 buttons, and a full-range point-of-view (POV) axis.

* The **Windows Joystick Test application (`joy.cpl`)** can only show 32 buttons, even though more may be available (and work fine in applications). The Arduino Joystick Library authors recommend http://www.planetpointy.co.uk/joystick-test-application/ instead.

* The **Arduino Joystick Library** supports more (they claim they tested up to 128 buttons, [example](https://github.com/MHeironimus/ArduinoJoystickLibrary/issues/100#issuecomment-652063934)).

* **Linux** has a limitation of 80 buttons per Joystick (as of Kernel 5.14). Apparently the main people trying [to get this limit raised](https://patchwork.kernel.org/project/linux-input/patch/CACa7zykn0q9XJAUvrqnNATr4DUv3Kc7XujF3vm6sfRB5pE6YNQ@mail.gmail.com/) are other flight simulator cockpit vendors :-) Unfortunately their patch wasn’t merged.

If more buttons are needed, the device can present multiple input devices to the computer and distribute the buttons over those input devices. This can be done either by presenting multiple USB endpoints or one USB endpoint with multiple HID reports. However:

* **Atmega32u4** allows up to 6 USB endpoints, of which 3 are used by CDC Serial. Meaning there are only enough endpoints for e.g. 2 joysticks and 1 keyboard at a time.

* **USB** allows up to 16 endpoints per device.

* **Host side USB controllers** (hardware) have a specific maximum number of endpoints, typically 64. Even though this limit is usually not reached, it is a limited resource shared among all devices connected to that controller. Some reading: https://www.cambrionix.com/help_pages/connecting-devices/endpoint-limitation

* **Linux** allows only one input device per HID report (which means only one input device per USB endpoint) - unless HID_QUIRK_MULTI_INPUT is set, either directly in the kernel source, or as module parameter. Plenty of VID’s/PID’s where the quirk is enabled can be found in the kernel’s `drivers/hid/usbhid/hid-quirks.c`, and for a hobby project the easiest solution is to configure one of the already whitelisted VID's/PID's via PlatformIO's `platformio.ini` or Arduino's `platform.txt` (the latter is unfortunately a system-wide, not project-wide, setting. Another reason to avoid Arduino and use PlatformIO.). For a commercial solution, one would contribute a patch to Linux and wait a few years for it to make it to users.

More strange limitations are documented at https://github.com/NicoHood/HID/wiki/API-Documentation