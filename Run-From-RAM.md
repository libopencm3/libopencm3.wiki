# Introduction #
This article shows you how to boot the STM32F4Discovery from the embedded SRAM using libopencm3. This would be useful if you intend to debug your code in RAM.

# Board Configuration #
By default, the STM32F4 boots from flash, so you would need to indicate to the board that it should boot from the internal SRAM instead. To do so, both **BOOT0** and **BOOT1** pins must be pulled high. This can be done by desoldering SB19 and placing a jumper across **BOOT0** and **VDD**, however there are other ways of doing this- refer to the datasheet for more information on setting boot configurations.

== Code Placement ==
Since the STM32F4 maps the internal SRAM to address 0x20000000, when booting from SRAM your code should start at that location. But by default libopencm3, places your code at 0x08000000 (in flash), so you would need to adjust the memory regions.
Open the linker script "../libopencm3/lib/stm32/f4/stm32f405x6.ld" - you should see the following lines of code:

```ld
 /* Define memory regions. */
 MEMORY
 {
 	rom (rx) : ORIGIN = 0x08000000, LENGTH = 1024K
 	ram (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
 }
 /* Include the common ld script. */
 INCLUDE libopencm3_stm32f4.ld
```
The _rom_ memory region is where your code would reside, and the _ram_ memory region is where your data would reside.

1. change the **ORIGIN** value of _rom_ to 0x20000000
2. change the **LENGTH** value of _rom_ to "< 128K" (e.g. 112K)
3. change the **ORIGIN** value of _ram_ to "0x20000000 + <length of ''rom'' memory region>"
4. change the **LENGTH** value of _ram_ to "0x20020000 - <origin of ''ram'' memory region>"

Note: the STM32F4Discovery only has 128K of memory so both **LENGTH** values must be <=128K

Here is an example using practical values for both memory regions:

```ld
 /* Define memory regions. */
 MEMORY
 {
 	rom (rx) : ORIGIN = 0x20000000, LENGTH = 112K
 	ram (rwx) : ORIGIN = 0x2001C000, LENGTH = 16K
 }
 /* Include the common ld script. */
 INCLUDE libopencm3_stm32f4.ld
```
This gives us 112KB for our code and 16KB for our data