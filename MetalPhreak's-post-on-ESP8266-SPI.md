> Curator Comment: I have recently been looking at the MCP23S17 and I also was studying the SPI registers of the ESP8266 and saw some of the things he has detailed in these blog posts. I never got to the point of organizing my findings. So this was a nice find, that I did not want to slip away.

Extracted/Reconstructed and reformated from decommissioned website D.av.id.[AU], [wayback link](https://web.archive.org/web/20180425205107/http://d.av.id.au:80/blog/tag/hspi/)<br/>
It looks like the site went offline after June 29, 2018<br/>
The author David Ogilvy is known on GitHub as [MetalPhreak](https://github.com/MetalPhreak).<br/>
His last activity on Github was October 1, 2016. :disappointed: <br/>
<!--
YouTube channel https://www.youtube.com/user/MetalPhreakAU/videos<br/>
Looks like there is an active Twitter account https://twitter.com/metalphreak/likes?lang=en
-->
# Table of Contents - Reordered

[Hardware SPI Clock Registers](MetalPhreak's-post-on-ESP8266-SPI#hardware-spi-clock-registers)

[Hardware SPI (HSPI) Command & Data Registers](MetalPhreak's-post-on-ESP8266-SPI#hardware-spi-hspi-command--data-registers)
* [SPI_USER](MetalPhreak's-post-on-ESP8266-SPI#spi_user)
* [SPI_USER1](MetalPhreak's-post-on-ESP8266-SPI#spi_user1)
* [SPI_ADDR](MetalPhreak's-post-on-ESP8266-SPI#spi_addr)
* [SPI_USER2](MetalPhreak's-post-on-ESP8266-SPI#spi_user2)
[SPI Dummy Bits](MetalPhreak's-post-on-ESP8266-SPI#esp8266-spi-dummy-bits)


[ESP8266 Hardware SPI Driver Code / “Library”](MetalPhreak's-post-on-ESP8266-SPI#esp8266-hardware-spi-driver-code--library)

[ESP8266 Hardware SPI Driver Code UPDATE!](MetalPhreak's-post-on-ESP8266-SPI#esp8266-hardware-spi-driver-code-update)

[Microchip MCP23S17 SPI GPIO Expansion for the ESP8266](MetalPhreak's-post-on-ESP8266-SPI#microchip-mcp23s17-spi-gpio-expansion-for-the-esp8266)

[ESP8266 16 GPIO Output control over TCP connection using MCP23S17](MetalPhreak's-post-on-ESP8266-SPI#esp8266-16-gpio-output-control-over-tcp-connection-using-mcp23s17)

# ESP8266 16 GPIO Output control over TCP connection using MCP23S17

Posted on April 29, 2015 by metalphreak

https://github.com/MetalPhreak/ESP8266_GPIO16_TCP_Example

Microchip MCP23S17 SPI GPIO expander connected over the hardware HSPI module.

TCP Listener configured on port 33333. Send it a 2-byte command to turn the outputs on or off.

On Linux/OSX: `echo -ne ‘\xFF\xFF’ | nc 192.168.5.1 33333`

Could easily be expanded to a project controlling relays, triacs, etc.

<!-- [YouTube related link](https://www.youtube.com/watch?v=jhxlQObz1GI) -->
[![IMAGE ALT TEXT](https://img.youtube.com/vi/jhxlQObz1GI/0.jpg)](https://www.youtube.com/watch?v=jhxlQObz1GI)




# Microchip MCP23S17 SPI GPIO Expansion for the ESP8266

Posted on April 24, 2015 by metalphreak

https://github.com/MetalPhreak/ESP8266_MCP23S17

Finished off my MCP23S17 library yesterday and tested it tonight. Works great 😀

Up to 8 of these chips can be connected to the same SPI bus (and the same Chip Select pin!) for a total of 128 GPIO.

ESP8266 + hardware SPI + MCP23S17 GPIO expander

[![IMAGE ALT TEXT](https://img.youtube.com/vi/-w1QLGGXjZM/0.jpg)](https://www.youtube.com/watch?v=-w1QLGGXjZM)

# ESP8266 Hardware SPI Driver Code UPDATE!

Posted on April 18, 2015 by metalphreak

https://github.com/MetalPhreak/ESP8266_SPI_Driver

Code library has been updated with much more functionality.

Command Support:

You can now include a command component in the SPI transaction. Commands can be up to 16 bits long.

Address Support:

You can now include an address component in the SPI transaction. Addresses can be up to 32 bits long.

Dummy Bit Support:

The number of dummy bits can now be set if required.

 

**Most importantly, it now implements reading data up to 32 bits in length!**


Example code snippets and function descriptors are in the README.md file and on the GitHub page.


# ESP8266 SPI Dummy Bits

Posted on April 18, 2015 by metalphreak

Did some quick testing to see how the dummy registers worked in the SPI module. It simply inserts a number of zero outputs bits into the output sequence. Could be useful if your SPI slave device needs a couple of clock cycles between sending it a command and it being ready to receive/send data.

If the `SPI_USR_MISO` function is NOT enabled (not reading back any data from the device), then the dummy bits will be inserted between the ADDRESS section (`0xAD`) and the DATA OUT section (`0xD0`).

![Screen Shot 2015-04-18 at 8.39.49 pm](https://github.com/mhightower83/ESP8266_SPI_Driver/blob/wiki/assets/Screen-Shot-2015-04-18-at-8.39.49-pm-1200x372.png)

 

If the `SPI_USR_MISO` function IS enabled (you are reading in data), then the dummy bits are inserted after DATA OUT (D0) and before data is read in.

![Screen Shot 2015-04-18 at 8.37.47 pm](https://github.com/mhightower83/ESP8266_SPI_Driver/blob/wiki/assets/Screen-Shot-2015-04-18-at-8.37.47-pm-744x231.png)
 

Interesting stuff to know if you need it, seeing as how none of it is documented (until now).

# ESP8266 Hardware SPI Driver Code / “Library”


Posted on April 11, 2015 by metalphreak

https://github.com/MetalPhreak/ESP8266_SPI_Driver

Currently only supports sending data packets up to 32bits in size.

You can get started pretty quick with the following code snippet. The spi_init function sets up the hardware to a predefined clock of 4MHz.
```cpp
 spi_init(HSPI);
 spi_tx8(HSPI, 0x7A); //send 8 bits of data
 spi_tx16(HSPI, 0x7A43); //send 16 bits of data
 spi_tx32(HSPI, 0xCAFEFEED); //send 32 bits of data
 spi_txd(HSPI, 9, 0b101101110); //send 9 bits of data (useful for driving LCDs with 9bit commands).
```

















# Hardware SPI (HSPI) Command & Data Registers

Posted on April 10, 2015 by metalphreak

The following is what I’ve learnt from playing around with the ESP8266 SPI registers. This post is mainly going to be an information dump, and I’ll write up something a bit clearer and easier to follow for beginners later. Hopefully, this helps those wanting to use the hardware SPI functions of the ESP8266.

If you haven’t already, have a look at the `spi.c` and `spi_register.h` files included with the Espressif SDK examples. Being familiar with the standard functions will help you understand where the following information is applied. The code examples given below are simply modifications or additions to the existing code.

There are three main registers that control the hardware SPI settings in terms of data that is sent and received.

`SPI_USER` – Controls which functions of the SPI controller will be used. Essentially used to toggle settings on and off.

`SPI_USER1` – Defines Address, Data Out (MOSI), Data In (MISO), and Dummy Data lengths.

`SPI_USER2` – Defines Command data length, and is also used to store the actual command data.

## `SPI_USER`

This is the register you’ll want to setup first. The register is a 32-bit value like the others. You can see the full list of individual bit definitions in the spi_register.h file. I’ll explain what each bit does in a second. To configure the register, you would use the following commands:
```cpp
SET_PERI_REG_MASK(SPI_USER(spi_no), SPI_CS_SETUP|SPI_CS_HOLD|SPI_USR_COMMAND|SPI_USR_ADDR|SPI_USR_MOSI);

CLEAR_PERI_REG_MASK(SPI_USER(spi_no), SPI_FLASH_MODE|SPI_USR_MISO);
```
You need to SET all the functions you want to use by adding them to the second parameter using | (Logical OR). Above, I wanted CS Setup, CS Hold, Command data, Address data, and Output Data (MOSI).

You should CLEAR at least `SPI_FLASH_MODE` (this is included in the example code). It is good practice to CLEAR unneeded settings like `SPI_USR_MISO` just in case they have been SET by previous code.

`SPI_CS_SETUP`: Enabling this ensures that your chip select (CS) line is pulled low a couple of CPU cycles before the SPI clock starts, giving your SPI slave device some time to get ready if required. I don’t see any harm in having this on by default.

`SPI_CS_HOLD`: As above, except it holds the CS line low for a few CPU cycles after the SPI clock stops. Again, a good idea to enable this by default unless your SPI slave devices have specific requirements about when the CS line goes high.

`SPI_USR_COMMAND | SPI_USR_ADDR | SPI_USR_DUMMY | SPI_USR_MISO | SPI_USR_MOSI`:

Ok, the data clocked out during one entire SPI cycle is defined by these options. If a particular option is not set, the data for it is simply skipped and not clocked out. Just enable the parts you need depending on your application. If all options are enabled, the data is clocked out in the following order:

(NOTE: I haven’t yet tested the DUMMY option, but I’m guessing it may come between MOSI and MISO data?)

`[COMMAND DATA]-[ADDRess DATA]-[MOSI DATA]-[MISO DATA]`

I have my code setup for an SPI EEPROM which uses COMMAND + ADDR + MOSI for writing data, and COMMAND + ADDR + MISO for reading in data.

For example, a write would be:

`COMMAND = 0b101` (3 bits)

`ADDRess = 0x14F` (9 bits)

`MOSI data = 0xAB` (8 bits)

With the `SPI_USER` register setup like I showed before, I would get `[101][101001111][10101101]` on the SPI MOSI line.

If you just want to send ‘x’ bits of data and handle assembling the data packet yourself, you can just use the MOSI option without the command or address registers. However, this is a much cleaner way and advantageous when writing multiple data bytes in a row.

MISO DATA: During this period, the MOSI line simply outputs 0, while all the data on the MISO line is clocked into the internal `SPI_W`x registers. It is important to note that data in is only collected during this period. Communication is half-duplex. For an SPI EEPROM, I simply use `SPI_USR_MISO` instead of `SPI_USR_MOSI`. The COMMAND register holds the read command (100), and the ADDR register holds the address to be read.

When `SPI_USR_MOSI` is enabled, output data is sourced starting from the `SPI_W0` register first, followed by W1, W2 etc. (more on controlling number of bytes sent later).

When `SPI_USER_MISO` is enabled, input data is stored into the `SPI_W0` register first, followed by W1, W2 etc.

Since the MISO period comes after the MOSI output, you could use the entire 16x32bit space for output data, and then overwrite it all with the input data. However, if you want to keep the output and input data intact, you can split the `SPI_W`x registers into two groups of 8.

`SPI_USR_MOSI_HIGHPART`: enabling this means all MOSI output data is sent from `SPI_W8` through `SPI_W15`.

`SPI_USR_MISO_HIGHPART`: enabling this means all MISO input data is stored from `SPI_W8` through `SPI_W15`.

You would only enable one of these to split the storage registers between input and output data.

`SPI_USR_DUMMY`: I assume this inserts ‘x’ bits of dummy 0’s into the SPI output stream. I haven’t had a chance to test this yet, so not sure exactly where the dummy bits get inserted. Could be useful for some SPI devices.

`SPI_WR_BYTE_ORDER`: By default, it sends out 8-bit (1 byte) chunks of the 32-bit `SPI_W`x registers at a time. By default, it will send the lowest byte first. Use this to swap the order from highest to low. Only affects the MOSI option.

For example, SPI_W0(HSPI) = `0xFEEDBEEF`. This would clock out as `0xEFBEEDFE` unless this byte order setting was set.

`SPI_RD_BYTE_ORDER`: Same as above, but for storing incoming data. Only affects the MISO option.

That’s about it for `SPI_USER` register.

 

## `SPI_USER1`

This is simply where you define how many bits long your MOSI, MISO, and ADDRess data are (also # of DUMMY cycles).

`SPI_USR_ADDR_BITLEN`: maximum value of 0x1F or 31 (although the spi_register.h file suggests 0x3F, the register that holds the address is only 32bits). The actual number of bits in your address is this value + 1. Set it to 7 if you have an 8bit address, 15 for a 16bit address etc.

`SPI_USR_MOSI_BITLEN`: maximum value of 0x1FF or 511. Again, this is one less than the actual number of bits. A maximum of 512bits of data is conveniently 16x 32bit registers (`SPI_W0` to `SPI_W15`). 🙂

`SPI_USR_MISO_BITLEN`: Exactly as per above, but for MISO input data length.

`SPI_USR_DUMMY_CYCLELEN`: Max value of 0xFF. One less than the number of dummy cycles needed. Max number of dummy cycles is 256.

Example code to setup lengths:
```cpp
WRITE_PERI_REG(SPI_USER1(spi_no), ((7&SPI_USR_MOSI_BITLEN)<<SPI_USR_MOSI_BITLEN_S)| //8bits of data out
((7&SPI_USR_MISO_BITLEN)<<SPI_USR_MISO_BITLEN_S)| //8bits of data in
((8&SPI_USR_ADDR_BITLEN)<<SPI_USR_ADDR_BITLEN_S)); //address is 9 bits A0-A8
```
If you don’t turn on ADDR, MISO, or MOSI in SPI_USER, then these lengths are ignored and have no effect.

 

## `SPI_ADDR`

This is the register where you store the address data you want to send out as part of the SPI data packet. Data is clocked out from the Most Significant Bits. If you set your address length to say, 9 bits, then only the 9 MSB bits are sent!

`SPI_ADDR = 0b00000000000000000000000123456789` where `123456789` is the 9 bit address.

Using this will not work, as it will simply clock out the 9 leftmost 0’s instead! You need to shift your 9-bit address to the top most bits when storing it into the `SPI_ADDR` register. For example:
```cpp
WRITE_PERI_REG(SPI_ADDR(spi_no), (uint32) 0b123456789<<(32-9)); //write 9-bit address
```
This shifts it (32-9=) 23 bits to the left. The actual data stored into `SPI_ADDR` is now `0b1234567890000000000000000000000` and the first 9 bits are shifted out into the SPI data packet correctly as required.

 

## `SPI_USER2`

This register holds both the command bit length and the actual command data itself.

`SPI_USR_COMMAND_BITLEN`: Max value of `0xF` or `15`. Thus max command length is 16-bits. Again, you set a value one less than the actual bit length. You cannot tell it that the command length is zero bits as it would be pointless (just don’t enable SPI_USR_COMMAND!).

`SPI_USR_COMMAND_VALUE`: Actual command value. This is a 16-bit value.

Now, just to confuse the hell out of you, the way data is clocked out from the command register is different again!

`SPI_USR_COMMAND_VALUE = 0x24DF` (for example)

The command value has a high byte and a low byte. `0x24` is the high byte, `0xDF` is the low byte.

The LOW BYTE is always clocked out first, from MSB to LSB. Followed by the HIGH BYTE from MSB to LSB. If you set the command length to:

4 bits: you would get 0xD as the output

8 bits: you would get 0xDF as the output

12 bits: you would get 0xDF followed by 0x2

If you decide what’s going on in the Espressif 9-bit LCD write code, they are essentially rearranging bits to make it work with the above logic. Bits 8 through Bit 2 get shifted down a bit. Bit 1 is discarded for now. Bit 9 becomes bit 8. Finally, the original Bit 1 is moved to Bit 15! But in the final output stream, you get Bit 9, then 8, etc as required. Tricky business!

For my 3 bit command, I simply shift it to the left 5 bits so it sits in the upper half of the low byte:
```cpp
WRITE_PERI_REG(SPI_USER2(spi_no), (((2&SPI_USR_COMMAND_BITLEN)<<SPI_USR_COMMAND_BITLEN_S) | 0b101<<5));
```
 

 

Once you have everything setup for the SPI packet, simply set the `SPI_USR` bit in the `SPI_CMD` register!
```cpp
SET_PERI_REG_MASK(SPI_CMD(spi_no), SPI_USR);
```
 

Hopefully the above is of some help. It’s a lot to take in, and there are no pretty graphs to help you along (yet!). Some of this may not be entirely 100% correct as I didn’t try every possible combination. I believe I tried enough cases to narrow it down to these rules though! Best thing to do is verify the output on a scope (preferably with SPI decoding) or on a Saleae Logic type device.

I’m working on a generic SPI driver which can be used for testing as the current driver code needs to be modified to suit each case. I might do a walkthrough of my SPI EEPROM code as well as an example. It needs two separate functions for read and write. For write, MOSI is enabled and MISO disabled. For read, MOSI is disabled, and MISO enabled. This is only setup in the spi_init function in the espressif driver, but can be easily added to each write/read function as needed without doing a whole new init process.

I am currently looking for information on how to invert the polarity of the HSPI CS line, as I can’t seem to find a defined register for it. It just happens that my SPI EEPROM is one of the uncommon devices that requires CS active high, not active low like the ESP8266 default.

Any corrections or additions are more than welcome. Please post in the comments below.

# Hardware SPI Clock Registers

Posted on April 8, 2015 by metalphreak
```cpp
#define SPI_CLOCK(i) (REG_SPI_BASE(i) + 0x18)
#define SPI_CLK_EQU_SYSCLK (BIT(31))
#define SPI_CLKDIV_PRE 0x00001FFF
#define SPI_CLKDIV_PRE_S 18
#define SPI_CLKCNT_N 0x0000003F
#define SPI_CLKCNT_N_S 12
#define SPI_CLKCNT_H 0x0000003F
#define SPI_CLKCNT_H_S 6
#define SPI_CLKCNT_L 0x0000003F
#define SPI_CLKCNT_L_S 0
```
This register range sets the SPI clock frequency (For SPI or HSPI). There are 5 main variables you can set.

– `SPI_CLK_EQU_SYSCLK`
Setting this bit (and only this bit) will give you a clean SPI clock @ 80MHz (same speed as CPU SYS Clock). Pretty straightforward. If you enable the other bits as well, you might get weird lower clock pulses superimposed on your 80Mhz clock.

To set this, just use:
```cpp
WRITE_PERI_REG(SPI_CLOCK(HSPI), SPI_CLK_EQU_SYSCLK);
```
You also want to make sure bit9 is SET in the `PERIPHS_IO_MUX` or it won’t work:
```cpp
WRITE_PERI_REG(PERIPHS_IO_MUX, 0x305); //set bit9
```
> Curator comment: After looking at the Arduino ESP8266 `./esp8266/libraries/SPI/SPI.cpp`, I realize his description above is for getting an 80 MHz _SPI Clock_. Bit 9 is not OR-ed in for other clock rates but cleared. In addition to be safe, if you need to set bit 9 at PERIPHS_IO_MUX, it would be best to read the current value of PERIPHS_IO_MUX, OR in bit 9, and then write back.

You won’t normally be touching SPI, so I’ve used HSPI hardcoded here. If you are modifying the standard `SPI.c` file, then it’d have spi_no instead of HSPI. 

– `SPI_CLKDIV_PRE`
This is a clock pre-divider. It takes your system clock of 80MHz and divides it down to a lower frequency before it gets passed into the SPI clock circuit. The frequency set here is used for the next section where it defines the length of a CLKCNT (clock count). The value you set here is always one less than the division ratio. That is, the division ratio is N+1. Setting a zero indicates a division of 1. Setting a 7 results in a division of 7+1 = 8 to give 10MHz.

– `SPI_CLKCNT_N`
This is the number of pre-divided clocks you want to use to define one entire SPI clock pulse. Again, its N+1, so you set a value one less than what you actually want. (Using the pre-division ratio of 8 above) If you set SPI_CLKCNT_N to 9, you would end up with an SPI clock frequency of 1MHz ( [ 80 / 8 ] / 10 = 1MHz).

– `SPI_CLKCNT_H` & `SPI_CLKCNT_L`
These registers set the number of CLKs in each group of CLKCNT_N pulses that the SPI clock is high or low. For a normal SPI clock, you want the High and Low periods to be the same. Following on from the example above, you would want the clock to be high for 5 out of the 10 clock counts, and low for the remaining five.

Now, each register, `_H` and `_L`, don’t correspond exactly to the number of clocks for each period. If they did, you could set both to 3, and what happens during the remaining 4 clock periods? If you did set both to 3, you would find the SPI clock is low all the time! Why?

Both registers need to be used together to determine the ratio between high and low periods. It takes the difference between the two registers and sets the ratio from there.

If `SPI_CLKCNT_H` is higher in value than `SPI_CLKCNT_L`, then the difference is the number of clock periods that the SPI clock is HIGH.

If `SPI_CLKCNT_H` is lower in value than `SPI_CLKCNT_L`, then the difference is the number of clock periods that the SPI clock is LOW.

Both `SPI_CLKCNT_H` and `SPI_CLKCNT_L` must be lower than `SPI_CLKCNT_N`. Not sure why, but setting values higher breaks the clock output.

These are my findings by playing around with the various values for each register and observing the clock output on an oscilloscope. I’m pretty sure this is how it all works, and so far the assumptions above have held for all the values I’ve tested.

You can edit the default `spi.c` file included with the Espressif SDK to get the SPI clock speed you need. The below section of code is what you need to change. In this case, I wanted an SPI clock of 2MHz for an SPI EEPROM chip.
```cpp
WRITE_PERI_REG(SPI_CLOCK(spi_no),
((0x07&SPI_CLKDIV_PRE)<<SPI_CLKDIV_PRE_S)| //Pre-div by 8
((0x04&SPI_CLKCNT_N)<<SPI_CLKCNT_N_S)| //Further divide by 5 clocks
((0x04&SPI_CLKCNT_H)<<SPI_CLKCNT_H_S)|
((0x02&SPI_CLKCNT_L)<<SPI_CLKCNT_L_S)); // High for 2 clocks, low for remaining 3 clocks.
```

DS1Z_QuickPrint4
![DS1Z_QuickPrint4](https://github.com/mhightower83/ESP8266_SPI_Driver/blob/wiki/assets/DS1Z_QuickPrint4.png)

And for fun, here’s the same SPI output at 80MHz. The breadboard, jumper wires, and scope probes do a nice job of distorting the signal, but it’s still readable 🙂

DS1Z_QuickPrint5
![DS1Z_QuickPrint5](https://github.com/mhightower83/ESP8266_SPI_Driver/blob/wiki/assets/DS1Z_QuickPrint5.png)

 