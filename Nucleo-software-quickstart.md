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
* clone this repo `git clone --recursive git@github.com:pdxjohnny/flextimus-prime && cd flextimus-prime`
* find the location of the file `armv6-m` using `find /usr -name armv6-m 2>/dev/null` or whatever; there will be several entries, pick the one like `/usr/lib/gcc/arm-non-eabi/x.x.x/armv6-m`
  * edit the Makefile's LIBSPEC line to read `LIBSPEC=-L /PATH/TO/FILE/HERE`
  * build with `make`
* plug in Nucleo
* run `st-util` to start debugging/flashing daemon
* grab a new terminal, switch to code directory, and run `arm-none-eabi-gdb main.elf` OR `arm-none-eabi-gdb -tui main.elf`
* attach to debugging daemon using `tar extended-remote :4242`
* load code using `load`
* resume executing using `cont`