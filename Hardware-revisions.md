# Controller (I2C port expander)

## Rev 1

State: manufactured & tested

Errata:

* silkscreen to indicate port 0 / port 1 would have been useful
* should’ve added a levelshifter (Arduino Pro Micro is single voltage only, and the 3.3V version is only 8MHz; PCA9575 is 3.3V only), or found a 5V compatible IC (difficult @ 16 I/O’s, 16 addresses, low cost, I2C, 400kHz, integrated toggle-able pull-up, and in stock during the 2021 chip shortage). Fortunately, I received the 3.3V version of the Atmega32u4 eval board by mistake.
* should’ve renamed the project when it turned into a simple port expander
* I2C pull-up should be removed – having a pull-up on the expander board means the effective/total value gets lower as more boards are connected to the bus. This leads to a stuck I2C bus, and that leads to USB resets. There’s more analysis in another section, but the short version is: there should be a single pull-up on the bus, not one per expander board.
* consider using higher line resistances on the I/O pins. The current ones are calculated to be just below the maximum allowable current. However, need to calculate that the drive strength is still enough to pull the voltage low enough (taking into account the integrated pull-ups).
* dupont plugs are somwhat flimsy. It’s the only cheap, compact, easily detachable option, but maybe at least the I2C lines could’ve profited from an actual plug? Dupont is also difficult to get in just the right length. Maybe a screwless terminal block would’ve been nicer? But much less compact. Terminal blocks are more expensive, but the dupont cables turned out to be pretty expensive as well, so.
* wrong wiring pattern for I2C. Should have used SDA/VCC/GND/SCL to separate SDA and SCL to reduce direct crosstalk (reference: “Wiring pattern of the bus lines” section in NXP’s UM10204, I2C-bus specification and user manual)

What went right:

* pin headers on different edges of PCB aligned the same way (instead of mirrored on PCB axis)
* two row PCB headers (one row signal, one row ground)
* making all pins on expander boards short circuit safe


# Button panel

## Rev 1

State: manufactured & tested

Errata: wrong joystick pinout

## Rev 2

State: designed & manufactured

Errata: none known

Changes from previous rev:

* fixed joystick pinouts in schematic & board
* fixed some DRC’s (no electrical difference)
* changed silkscreen to rev 2
* All components are in same position as rev 1

# Rotary encoder breakout boards

## Rev 1

State: manufactured & tested

Errata:

* No actual problem, but SW1/SW2/SW2/COMMON/A/B (ie, duplicate SW2 pin and COMMON on SW side instead of between A/B) would have been better than SW1/SW2/A/COMMON/B, because then I could have bridged SW2 and COMMON (which are both GND) with a jumper and saved 1 dupont cable (less cable mess)