# BMOW Internal/External Drive Switcher for Apple IIc

## Apple IIc revisions

There are 3 hardware revisions and 5 ROM revisions.
The ROM version can be determined with `PRINT PEEK(64447)` or displaying `$FBBF` at the monitor.
Revisions are, in chronological order, 255, 0, 3, 4, 5.

Booting capabilities:
- ROM 255 can boot from the external drive (not a SmartPort device) with `PR#7` although this will not solve the issue of poorly written software that hardcodes the floppy drive slot.
- later ROM revisions can boot from a SmartPort device with `PR#5` but not from a "dumb" external 5"¼ floppy drive.

With respect to hardware revisions:
- The original hardware `A2S4000`, the one with Apple's own keyboard switches and no RAM expansion connectors, has ROM 255 or ROM 0.
- Hardware `A2S4100` with the better Alps keyboard and the RAM expansion connector, has ROM 3 or 4.
- The IIc+ `A2S4500` with an internal 3"5 floppy drive, has ROM 5.

## The IIc drive switcher board

A full hardware solution for booting from an external 5"¼ drive, most useful when the external drive is actually a Floppy Emu, is the **Internal/External Drive Switcher for Apple IIc** from https://www.bigmessowires.com/switcher/

With just a small cable dangling from the back of the IIc, the [Drive Switcher](https://www.bigmessowires.com/switcher/) is a more elegant solution than leaving your IIc open and plugging the Floppy Emu ribbon cable directly in lieu of the internal drive (although the IIc would be better than the Laser 128 that has the floppy drive ribbon cable soldered to the motherboard).
Plus, you get to keep the physical internal drive, as Slot 6 Drive 2, so that you can copy disk images to real diskettes.

There are 2 revisions of the Switcher external board:
- the original one, visible on the first picture at the top of https://www.bigmessowires.com/switcher/, had only a single switch for swapping the internal and external drives, or restoring stock operation.
- the newer revision has a second switch for a dual external drives mode, for use with Floppy Emu Model C.

### Other BMOW goodies

- BMOW has the Dual 5.25 Adapter for Disk II Interface Card https://www.bigmessowires.com/dual525/ for dual drive emulation with a single Floppy Emu Model C attached to a IIe with Disk II controller.
- We advise against the Noisy Disk https://www.bigmessowires.com/shop/product/noisy-disk/, whose sound is of limited interest (a speaker in the Floppy Emu would have been much more realistic) and who may or may not be responsible for the demise of one of our Floppy Emu units (apparently dead CPLD, replacement is possible with a hot air gun) - maybe it has back EMF issues; to be investigated.

## Other methods for booting a IIc

Floppy Emu can also emulate a SmartPort hard disk or 3"5 UniDisk but this is not supported on a ROM 255 IIc.
Combinations at https://www.bigmessowires.com/floppy-emu/#compatibility.

https://github.com/mgcaret/rom4x provides patched ROM 4 for IIc and ROM 5 for IIc+ with improved support for resident ramdisk and a menu-driven solution for booting from an external 5"¼ drive, although this will suffer the same limitations as the original ROM 255 `PR#7` regarding hardcoded software.

### Upgrading the IIc ROM

The motherboard had mask ROMs but was designed with EPROM compatibility in mind thanks to a socketed ROM and some PCB traces that can be cut or bridged with solder blobs.
https://www.bigmessowires.com/2015/05/29/apple-iic-rom-upgrade/ explains how to burn and install your own EPROM: cut `W1` and bridge `W2`.

## References
- https://comp.sys.apple2.narkive.com/T5lckfnp/apple-iic-models-and-rom-numbers
- https://en.wikipedia.org/wiki/Apple_IIc#Revisions
- http://www.apple2faq.com/knowledgebase/apple-c-rom-versions/
- https://www.apple.asimov.net/documentation/hardware/machines/apple_iic_rom_versions.pdf

../..