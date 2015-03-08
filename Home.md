Pic32prog is a utility for loading data into a flash memory of
[Microchip PIC32 microcontrollers](http://www.microchip.com/pagehandler/en-us/family/32bit/).
Supported adapters and protocols:
 * [Microchip PICkit2](http://www.microchip.com/DevelopmentTools/ProductDetails.aspx?PartNO=pg164120)
 * [Microchip PICkit3](http://www.microchip.com/Developmenttools/ProductDetails.aspx?PartNO=PG164130) with scripting firmware (use [Scripting Tool](http://ww1.microchip.com/downloads/en/DeviceDoc/PICkit3_scripting_v03.00beta.zip ) to upgrade)
 * [AN1388 HID bootloader](http://www.microchip.com/wwwAppNotes/AppNotes.aspx?appnote=en554836)
 * Legacy FS_USB HID bootloader
 * [Olimex ARM-USB-Tiny](http://www.olimex.com/dev/arm-usb-tiny.html) JTAG adapter
 * [Olimex ARM-USB-Tiny-H](http://www.olimex.com/dev/arm-usb-tiny-h.html) JTAG adapter
 * [Olimex ARM-USB-OCD-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-OCD-H/) JTAG adapter
 * [Olimex MIPS-USB-OCD-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-OCD-H/) JTAG adapter
 * [Bus Blaster v2](http://dangerousprototypes.com/docs/Bus_Blaster_v2_design_overview) JTAG adapter from Dangerous Prototypes
 * [Bus Blaster v3c for MIPS](http://www.seeedstudio.com/depot/Bus-Blaster-V3c-for-MIPS-Kit-p-2258.html)
 * [Flyswatter](http://www.tincantools.com/product.php?productid=16134) JTAG adapter from TinCanTools
 * [Arduino-compatible bootloader](https://github.com/majenkotech/PIC32-avrdude-bootloader) (stk500v2 protocol)
 * [mikroE MINI-32 bootloader](http://www.mikroe.com/mini/pic32/) (UHB protocol).

# Usage #

When called without parameters, pic32prog utility detects a type of microcontroller
and device configuration.  For example:

    % pic32prog
    Programmer for Mictochip PIC32 microcontrollers, Version 1.0
        Copyright: (C) 2011 Serge Vakulenko
          Adapter: PICkit2 Version 2.32.0
        Processor: 795F512L (id 04307053)
     Flash memory: 512 kbytes
    Configuration:
        DEVCFG0 = 7ffffffd
                         1 Debugger enabled
                         8 Use PGC2/PGD2
        DEVCFG1 = ff6afd5b
                         3 Primary oscillator with PLL
                       1   Primary oscillator: XT
                       4   CLKO output active
                      3    Peripheral bus clock: SYSCLK / 8
                      4    Fail-safe clock monitor disable
                      8    Clock switching disable
                     a     Watchdog postscale: 1/1024
        DEVCFG2 = fff8f9d9
                         1 PLL divider: 1/2
                        5  PLL multiplier: 20x
                       1   USB PLL divider: 1/2
                      8    Disable USB PLL
                           Enable USB PLL
                     0     PLL postscaler: 1/1
        DEVCFG3 = 3affffff
                     7     Assign irq priority 7 to shadow set
                           Ethernet RMII enabled
                   2       Default Ethernet i/o pins
                           Alternate CAN i/o pins
                           USBID pin: controlled by port
                           VBuson pin: controlled by port

Writing to flash memory:

    pic32prog [-v] file.srec
    pic32prog [-v] file.hex

Reading memory to file:

    pic32prog -r file.bin address length

Parameters:

 * file.srec   - file with firmware in SREC format
 * file.srec   - file with firmware in Intel HEX format
 * file.bin    - binary file
 * address     - address in memory
 * -v          - verify only (no write)
 * -r          - read mode

Input file should have format SREC or Intel HEX.
You can convert ELF format (also COFF or A.OUT) to SREC using objcopy utility,
for example:

    objcopy -O srec firmware.elf firmware.srec


# Olimex JTAG adapter #

[Olimex ARM-USB-Tiny](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-TINY-H/) JTAG adapter is equipped with 20-pin connector:

![JTAG](https://www.olimex.com/Products/ARM/_resources/arm-jtag-layout.gif)

PIC32-based boards usually use 14-pin JTAG connector:

![EJTAG](https://raw.githubusercontent.com/wiki/sergev/pic32prog/images/mips-14pin.jpg)

The cable:

JTAG-Tiny | PIC32 board | Signal
----------|-------------|---------------------
   3      |  1          | /TRST -- yellow/blue
   4      |  2          | GND -- black
   5      |  3          |  TDI -- yellow
   7      |  7          | TMS -- blue
   9      |  9          | TCK -- green
   13     |  5          | TDO -- red
   15     |  11         | /RST -- yellow/red

# Sources #

Sources are distributed under the terms of GPL.
You can download sources via SVN:

    svn checkout http://pic32prog.googlecode.com/svn/trunk/ pic32prog

To build it on Ubuntu, a few additional packages need
to be installed:

    sudo apt-get install libusb-dev libusb-1.0-0-dev libudev-dev