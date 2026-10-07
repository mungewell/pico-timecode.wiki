# Digi-Slate with PT-Papa and I2C LED modules

Expanding the hardware that Pico-Timecode supports, this time the ability to display the current Timecode
on a pair of I2C LED modules to form a Digi-Slate. Switches detect when the slate is 'clapped' and/or
rotated (for tail slating).

![14-seg or 7-seg displays](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/7seg-blur.png)

The `pico_slate.py` script uses a full size Pico with the 'Rev-1' board, or can be run on a 'naked' Pico to demo it. 

**NOTE:** The 7-segment code is now included (v3.2 and above) within the 'PT Thrifty' code... and enabled via the `libs/config.py` file.

A video demo of the PT-Thrifty 'digi-slate':
- https://www.youtube.com/watch?v=2LTr7OHFoa8&list=PL1t1GwpUNc-VbEAXxscaxrPQlrt16c4yX&index=10

# PT-Thrifty

Even lower cost that the original Pico based board, PT-Thrify is based around the WaveShare RP2040_Zero 
board and has a minimal UI of just one button and one LED. More details [here](docs/PT-Thrifty.md).

![PT-Thrifty PCB](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/PT_Thrifty_PCB.JPG)

We also have a 'New Timer' mechanism which is more reliable than using timers after the PIOs cause 
interrupts. Expect a new release towards the end of summer....

# PT-Ghetto

"Two ~~turntables~~ resistors and a micro~~phone~~ -controller."

Low cost to the extreme! You'd be much better off building a PT-Thrifty, but the same code can be (ab)used to run on a 'naked' Pi Pico to output LTC (via the resistors) and MTC (via the USB port).

![PT-Ghetto](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/pt_ghetto.png)

# PT-Touch

_There is a future where I use a RP2350-Touch-LCD-2, I have prototyped some hardware but not yet done any software for it..._
[RP2350-Touch-LCD-2](https://www.waveshare.com/wiki/RP2350-Touch-LCD-2)


