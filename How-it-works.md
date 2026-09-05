
# How it works

All of the LTC de/encoding is done in the PIO blocks. All 8 are used and each has it's own task.

[PIO blocks described in detail](PIO.md)

They are all clocked with the **same** clock (32 x LTC bit clock) which is derived from
the CPU clock (180MHz), which is turn is multiplied up from XTAL (12MHz). By using the 
same clock, and the fact that the PIO engines have deterministic timing, we can ensure
that they stay synchronized.

## Clocks

The PICO is supplied 'stock' with a passive (non-temp compensated) XTAL of 12MHz. This
is multipled up (normally) to a CPU clock of 133MHz.

For our purpose setting the CPU to 180MHz means that the required clocks for the PIO 
are easier to achieve. From this 180MHz we actually want 32x LTC bit clock, 80 bits per frame which works out
as:

![Clock Divider Values](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/clockdiv_values.png)

Since the divider value is not always integer, we rely on the fractional divider built 
into the PICO/PIO system. These are a 16-bit integer value, and a 8-bit fractional part.

![Clock Divider Register](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/clockdiv_register.png)

As you can see we get a 'perfect' value for most (assuming XTAL is perfect), but for '23.98'
we have a slight inaccuracy. Given that the XTAL will not be perfect I believe that this
is acceptable.

## FIFO

The LTC data is pre-computed and passed to the PIO blocks via their FIFO's ("First In, First Out" pipeline).

The microPython script needs to monitor the FIFOs, to keep them feed or emptied. As
the FIFO is 32bit wide, and the LTC 'word' is 80bits the CPU alternately loads either
2x 32-bit words, or 4x 32-bit words (with 2 SYNC's).

![FIFO Pipeline](https://github.com/mungewell/pico-timecode/blob/main/docs/pics/FIFO.png)

Since the FIFO is automatically emptied by the PIO blocks as time requires, the loading process is NOT time critical.

The CPU just needs to ensure that the output (TX) FIFO is **never** empty, and that the input
(RX) is **never** full. An "Under-Flow" condition is triggered if that ever happens, and this
is a bad thing...

## Note on accuracy/precision

The **whole** purpose of the time-code system it to be time precise, this is not normally something that
you'd expect from a Python script - let alone one running on a micro-controller.

The newer code adds 'calibration' which uses a correction factor for each FPS setting, this determines
how many 'clicks' of the 'fraction divider' to offset by and then uses the 'float' part to
modulate between adjacent values (ie. %duty in 10s period).

A self-imposed requirement is for Pico-Timecode to have less then +/-0.5 frame drift in 8 hours of operation.



