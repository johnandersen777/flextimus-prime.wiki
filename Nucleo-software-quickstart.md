## Nucleo software setup:
### Linux
* clone and build `https://github.com/texane/stlink`
  * `git clone https://github.com/texane/stlink`
  * `cd stlink`
  * `make`
  * `cd build/Release`
  * `sudo make install`
* install `gdb-arm-none-eabi` from repos
  * `sudo apt install gdb-arm-none-eabi`
* run `sudo ldconfig`
* OPTIONAL: test setup with example code
  * download and extract `http://eleceng.dit.ie/frank/arm/BareMetalSTM32F042Nucleo/blinky.tar.gz`
  * find the location of the file `armv6-m` using `find / -name armv6-m 2>/dev/null` or whatever; there will be several entries, pick the one like `/usr/lib/gcc/arm-non-eabi/x.x.x/armv6-m`
  * edit the Makefile's LIBSPEC line to read `LIBSPEC=-L /PATH/TO/FILE/HERE`
  * build with `make`
* plug in Nucleo
* run `st-util` to start debugging/flashing daemon
* grab a new terminal, switch to code directory, and run `arm-none-eabi-gdb main.elf` OR `arm-none-eabi-gdb -tui main.elf`
* attach to debugging daemon using `tar extended-remote :4242`
* load code using `load`
* resume executing using `cont`