It depends. 64 buttons per controller is a reasonably safe choice for wide compatibility. The known limits are:

* Xinput, the current Windows API: each controller has a maximum of 4 axes, 10 buttons, 2 triggers and 8 directional digital pads. The reason for these very specific requirements is that Xinput is specifically supposed to support Xbox controllers. In practice, applications such as flight simulators that need more buttons use Direct Input instead.

* Direct Input, the legacy Windows API that will nevertheless not go away: each controller has up to 8 axes, 128 buttons, and a full-range point-of-view (POV) axis.

* The Windows Joystick Test application (`joy.cpl`) can only show 32 buttons, even though more may be available (and work fine in applications). The Arduino Joystick Library authors recommend http://www.planetpointy.co.uk/joystick-test-application/ instead.

