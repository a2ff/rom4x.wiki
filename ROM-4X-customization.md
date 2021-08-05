# ROM 4X customization and installation

https://github.com/mgcaret/rom4x provides patched ROM 4 for IIc and ROM 5 for IIc+ with improved support for resident ramdisk and a menu-driven solution for booting from an external 5"¼ drive, although this will suffer the same limitations as the original ROM 255 PR#7 regarding hardcoded software.


## ROM 4X boot message customization

`rom4x/B1_E000_rom4x.s` line 154
```
          .byte $07,$5f,"By M.G."
msg2:     .byte $07,$db,"ROM 4X 10/01/18"
```


## Compiling ROM 4X

ROM 4X requires `cc65` from https://cc65.github.io (available from MacPorts https://www.macports.org/install.php with `sudo port install cc65`) and Ruby's `rake` from http://www.ruby-lang.org/ (Ruby is already installed in MacOS).
```
git clone https://github.com/a2ff/rom4x.git
cd rom4x/rom4x
rake
```

An Internet connection is needed for grabbing the original [ROM 4 image]( https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Computers/Apple%20II/Apple%20IIc/ROM%20Images/Apple%20IIc%20ROM%2004%20-%20341-0445-B.bin) or you may deposit your own copy as `./rom4x/rom4x/iic_rom4.bin` before invoking `rake`.

The resulting ROM image `./rom4x/rom4x/iic_rom4x.bin` can be burnt into a `27C256` UVPROM.
Typically these are 21V or 25V `Vpp` devices, requiring a high-voltage EPROM burner like the `GQ4x4`.

A `27C512` UVPROM or its Flash EEPROM equivalent the `27SF512` may also be used by burning the image into the upper half (or just concatenating the image to itself with `cat iic_rom4x.bin iic_rom4x.bin > 27SF512.bin`) because pin 1 (`Vpp` of a `27C256`, `A15` of a `27C512`) is tied to `Vcc`.
A `27SF512` is more convenient as it does not require a UV eraser, requires only a 5V programmer, and albeit old 5V Flash technology will be newer and thus probably more reliable than an older UVPROM.

### ROM 5X for IIc+

Follow the same procedure in `./rom4x/rom5x/`

## Installing an EPROM into a IIc

The motherboard had mask ROMs but was designed with EPROM compatibility in mind thanks to a socketed ROM and some PCB traces that can be cut or bridged with solder blobs.

https://www.bigmessowires.com/2015/05/29/apple-iic-rom-upgrade/ explains how to burn and install your own EPROM: cut `W1` and bridge `W2`.

More details at http://www.apple2faq.com/knowledgebase/apple-iic-rom-upgrade/.

*To be confirmed, the procedure seems to be the same for all revisions of the IIc motherboard.*


## References
- Chapter 5 *Video Display Output* figure 5-5 *Map of 40-column text display* page 107 of the [Apple IIc Technical Reference Manual](https://www.apple.asimov.net/documentation/hardware/machines/Apple%20IIc%20Technical%20Reference%20Manual.pdf) March 1987, ISBN 0-201-17752-8 also available at [archive.org](https://archive.org/details/Apple_IIc_Technical_Reference_Manual), or just about any revision of the II, IIe, IIc Reference Manuals
- Equivalently, Gary Little's [Inside the Apple IIc](https://archive.org/details/Inside_the_Apple_IIc_1985_Brady_Communications) 
- Or 

../..