Welcome to the ShutdownWatcher wiki!
# GENERAL
This program runs on Raspbery pi, and does the following:
* Adds a 'shutdown' button using any of the GPIO pins for input.
* Provides a heartbeat on one of the output GPIO pins.
* Upon startup, reads a GPIO pin and configures I/O for either UART or SPI bus.

# Config File
A Variety of paramters control the program as follows:
* CONFIGUART=<string> (default /boot/config.uart.txt)
* CONFIGMAIN=<string> (default /boot/config.txt)
* SHUTDOWN=<gpioPinNo> (default GPIO pin 18)
* UARTPIN=<gpioPinNo>  (default GPIO pin TBD)
* LEDPIN=<gpioPinNo>   (default GPIO pin TBD)
* HEARTBEAT=<time>    (default 500 msecs). Duty cycle is fixed at 50%.


