# Description #

<img src="images/USB_DFU.png" alt="USB DFU" width="150px" align="right"/>

USB DFU is a DFU based bootloader written by Gareth McMullin. It is a simple bootloader, which normally jumps directly to the main firmware but can switch to an upgrade mode if the system is reset with a specific button held down. It is best tested on the STM32F1 series of microcontrollers.

It can be easily modified to jump to DFU mode for other reasons, such as by recognising a special pattern in memory or by looking at the reset reason (which is held in a register with the RCC block).

# Getting started #

This getting started guide provides a worked example to get USB DFU working on an Olimex STM32-H103 and uses software available for most common host operating systems including GNU/Linux, Mac OS X and Microsoft Windows.

It should be trivial to adapt to other development boards based on STM32F1 microcontrollers (just change the GPIOs used in the usb_dfu and button examples).

## Building and installing the bootloader ##

USB DFU builds and installs just like all other libopencm3 examples:

* `cd libopencm3-examples`
* `make -j`
* Edit `examples/stm32/f1/Makefile.include` if needed to support your programmer
* `make -j -C examples/stm32/f1/stm32-h103/usb_dfu/ flash`

Note: On GNU/Linux if you have not configured udev to support your 
programmer by setting correct file permissions when it is hotpluged 
then the final command must be run as root.

If you do not have a JTAG or SWD programmer it is also possible to
program most STM32F1 devices but changing the boot mode pins so that the
device boots into a UART based program downloader based in mask programmed
ROM.

## Building firmware to work with USB DFU ##

The bootloader occupies the bottom 8k of FLASH. The only change required
to modify an existing program to work with the bootloader is to change its
linker settings to avoid this 8k region.

To adapt the examples:

* Edit `examples/stm32/f1/stm32-h103/stm32-h103.ld`, changing the `ORIGIN` of
  the `rom` memory region from `0x08000000` to `0x08002000`.
* make (this will relink all the examples so they work with the bootloader)

Note: USB DFU is an example program and is therefore affected by the change we have just made. Make sure USB DFU has been put in FLASH before making this change. Alternatively copy the original version of `stm32-h103.ld` into `examples/stm32/f1/stm32-h103/usb_dfu` and edit `examples/stm32/f1/stm32-h103/usb_dfu/Makefile` to change `LDSCRIPT` to `stm32-h103.ld` (i.e. remove the `../` prefix).

## Loading firmware using USB DFU ##

dfu-util (available from http://dfu-util.sourceforge.net/) supports the bootloader out of the box. It is also available through the package manager in most GNU/Linux distributions.

To upload the button example for the Olimex STM32-H103:
* `cd libopencm3-examples`
* `make -j`
* `make -C examples/stm32/f1/stm32-h103/button/`
* `dfu-util -a 0 -d 0483:df11 -s 0x08002000:leave -D examples/stm32/f1/stm32-h103/button/button.bin`

Note: On GNU/Linux, unless udev is configured to change the file permissions for USB VID/PID 0483:df11 then the final command must be run as root.
      
## Configuring udev (GNU/Linux only) ##

udev can be configured to automatically set suitable file permissions on the
USB device nodes.

The following example, which should be placed in /etc/udev/rules.d/99-dfu.rules,
will allow any member of the plugdev group access to the device nodes:

```sh
  # STMicroelectronics STM Device in DFU Mode (and clones)
  SUBSYSTEM=="usb", ATTR{idVendor}=="0483", ATTR{idProduct}=="df11", MODE="660", GROUP="plugdev"
```