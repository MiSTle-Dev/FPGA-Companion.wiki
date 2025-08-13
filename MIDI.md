# MIDI

MIDI was a popular musical interface standard in the home computer
era and especially the Atari ST was famous for its built-in MIDI
interface. Separate MIDI interfaces existed for virtually every
other computer of that time.

Since MiSTle/MiSTeryNano started as an Atari ST recreation, a MIDI interface
was added to the hardware. Most other cores adopted to this, and MIDI is
also supported by the NanoMig, the NanoMac and the C64Nano.

Many games of that time also support external MIDI hardware. Especially
the Sierra Online games like Space Quest will output additional music
to an external MIDI synth like the
[Roland MT32](https://en.wikipedia.org/wiki/Roland_MT-32).

![MIDI](.assets/midi_m5.jpeg)

The primary use for the MIDI interfaces is the connection to vintage
music hardware, which can be a little pricey nowadays. It's also
possible to use recent devices like the [M5 SAM 2695
MIDI](https://docs.m5stack.com/en/unit/Unit-MIDI). This little device
comes with physical MIDI connectors as well as a direct UART
connection. The MIDI connectors are compatible with the usual MiSTle
shields while the UART connector can be used to directly connect to
the appropriate pins on the FPGA in setups where not physical MIDI is
present.