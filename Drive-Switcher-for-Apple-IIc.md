# BMOW Internal/External Drive Switcher for Apple IIc

# Apple IIc revisions

There are 3 hardware revisions and 5 ROM revisions.
The ROM version can be determined with `PRINT PEEK(64447)` or displaying `$FBBF` at the monitor.
Revisions are, in chronological order, 255, 0, 3, 4, 5.

- ROM 255 can boot from the external drive (not a SmartPort device) with `PR#7` although this will not work with software that hardcodes the floppy drive slot.
- later ROM revisions support SmartPort but cannot boot from an external floppy drive at all.
- The original hardware `A2S4000`, the one with Apple's own keyboard switches and no RAM expansion connectors, had ROM 255 or ROM 0.
- Hardware `A2S4100` with the new Alps keyboard and the RAM expansion connector, had ROM 3 or 4.
- The IIc+ `A2S4500` with the 3"5 floppy drive, had ROM 5.

The motherboard had mask ROMs but was designed with EPROM compatibility in mind thanks to some PCB traces that can be cut or bridged with solder blobs.
https://www.bigmessowires.com/2015/05/29/apple-iic-rom-upgrade/ explains how to burn your own EPROM for 

https://github.com/mgcaret/rom4x provides 

The IIc+ 


## References
- https://www.bigmessowires.com/switcher/
- https://www.bigmessowires.com/floppy-emu/#compatibility
- https://comp.sys.apple2.narkive.com/T5lckfnp/apple-iic-models-and-rom-numbers
- https://en.wikipedia.org/wiki/Apple_IIc#Revisions
- http://www.apple2faq.com/knowledgebase/apple-c-rom-versions/
- https://www.apple.asimov.net/documentation/hardware/machines/apple_iic_rom_versions.pdf
- https://www.bigmessowires.com/2015/05/29/apple-iic-rom-upgrade/

../..