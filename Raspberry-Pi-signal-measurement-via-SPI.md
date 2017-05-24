
# Background

Accurately measuring a pulse width with a traditional MCU usually relies on a hardware timer that can be either gated by and external signal or the use of a timer's input capture function.  Using either of these two methods can avoid issues with other compute loads on the processor.

Since the Raspberry Pi does not have either of these two hardware methods accurate pulse measurement becomes harder. 
 Traditionally to measure a pulse width on the Raspberry Pi one can poll for a pin to change state and read the time at each event.  One can also set up user land edge event callbacks to avoid polling.  In either case the accuracy is affected by other tasks running on the Pi.

# Using the SPI

An accurate width measurement can made by using the SPI hardware.  We can use the SPI as a high speed single bit digital sampling device.  When using DMA the other process running on the Pi have no affect on the rate at which the data is sent. 
 The SPI device can send a maximum of 4096 bytes via DMA before interrupting the processor for more data.   This limits the sampling size to 4096 * 8 = 32768 bits.  The sampling rate is controlled by the SPI clock frequency.

If we set the SPI clock to 1MHz we can measure signals with 1us resolution as long as the period is less that 32ms.
Slower clock rates can extend the period while sacrificing resolution.  

The buffer read back from the SPI can be inspected to measure pulse width, period or frequency.




