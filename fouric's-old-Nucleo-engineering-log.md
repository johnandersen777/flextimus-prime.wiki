### 2017-03-02:

The Nucleo-F042K6 arrived today. I took it out of its packaging, cloned `https://github.com/texane/stlink`, ran `make` in the root of that repo, `cd`d to `build/Release`, and ran `sudo make install`.

Running `st-info --probe` gave me

    st-info: error while loading shared libraries: libstlink-shared.so.1: cannot open shared object file: No such file or directory

A quick `find / -name libstlink-shared.so.1 2> /dev/null` revealed

    /usr/local/lib/libstlink-shared.so.1

Huh, that looks right. I went back to `compiling.md` at `https://github.com/texane/stlink/blob/master/doc/compiling.md` and found that I needed to run `sudo ldconfig`, so I did. Then re-running `st-info --probe` gave me

    Found 1 stlink programmers

...which was good, because I had my Nucleo plugged in.

I also had to install `gdb-arm-none-eabi` in order to get GCC and GDB.

After looking around on the internet for some example code, I found `http://eleceng.dit.ie/frank/arm/BareMetalSTM32F042Nucleo/index.html`, with a project called `Blinky`.

I downloaded it to `nucleo/`, untarred it, then edited the LIBSPEC line in the Makefile to read

    LIBSPEC=-L /usr/lib/gcc/arm-none-eabi/4.9.3/armv6-m

...which I got using `find / -name armv6-m 2>/dev/null`.

Running `st-util` gave me

    st-util 1.3.1-4-g9d08810
    2017-03-02T17:34:13 INFO src/common.c: Loading device parameters....
    2017-03-02T17:34:13 INFO src/common.c: Device connected is: F04x device, id 0x10006445
    2017-03-02T17:34:13 INFO src/common.c: SRAM size: 0x1800 bytes (6 KiB), Flash: 0x8000 bytes (32 KiB) in pages of 1024 bytes
    2017-03-02T17:34:13 INFO src/gdbserver/gdb-server.c: Chip ID is 00000445, Core ID is  0bb11477.
    2017-03-02T17:34:13 INFO src/gdbserver/gdb-server.c: Listening at *:4242...
    2017-03-02T17:34:15 INFO src/gdbserver/gdb-server.c: Found 4 hw breakpoint registers
    2017-03-02T17:34:15 INFO src/gdbserver/gdb-server.c: GDB connected.
    2017-03-02T17:34:19 INFO src/common.c: Attempting to write 1024 (0x400) bytes to stm32 address: 134217728 (0x8000000)
    Flash page at addr: 0x08000000 erased
    2017-03-02T17:34:19 INFO src/common.c: Finished erasing 1 pages of 1024 (0x400) bytes
    2017-03-02T17:34:19 INFO src/common.c: Starting Flash write for VL/F0/F3 core id
    2017-03-02T17:34:19 INFO src/flash_loader.c: Successfully loaded flash loader in sram
    2017-03-02T17:34:19 INFO src/common.c: Starting verification of write complete
    2017-03-02T17:34:19 INFO src/common.c: Flash written and verified! jolly good!


I then switched to another terminal and ran `arm-none-eabi-gdb main.elf`

Running `tar extended-remote :4242` in GDB gave me

    Remote debugging using :4242
    0x08001920 in ?? ()

Looks good so far! Now all I have to do is load the binary:

    (gdb) load
    Loading section .text, size 0x270 lma 0x8000000
    Start address 0x8000000, load size 624
    Transfer rate: 1 KB/sec, 624 bytes/write.
    (gdb)



### 2017-03-03:

Interesting. As the blinky program was written to the Nucleo's flash, when I plugged it in again, the program started running right away. When I ran st-link and it connected to the board, the blinking stopped. After poking around on the Github page for stlink, I was reminded that gdb allows you to abbreviate commands; this time, instead of "target extended-remote :4242", I just ran `tar ext :4242` and got the same results.

After some more poking around, I discover that the stlink repo comes with a GDB stub with a correct memory map. Apparently, the SRAM start address is `0x20000000`, and the flash start address is `0x80000000`. Oh, hey, there's example code in `stlink/doc/app-example/main.c`! Wait, just kidding, it's for an application that runs on a host machine and talks to the Nucleo. The example "Blinky" code that I found online loads to the flash by default. I want to change that. Oh, there's a "main.map" file here. It's long and complicated, is it what I want? After renaming it and rebuilding the project, it becomes clear that `main.map` is output from arm-none-eabi-ld, which used `linker-script.ld` to generate it. I wonder what's in there?

This linker script looks awful. The syntax is horrendous. At least there was a comment that hinted at where to find command syntax. Interestingly, this script puts the flash start address at `0x08000000`. What?



### 2017-03-24:

I have returned from my Nucleo hacking hiatus prompted by the horror that is PSU engineering classes. Because I am working on battlebox right now, I had to redownload, compile, and install the stlink project. Back to trying to figure out how the memory map works...

I think that I'll paste it here, just so I don't have to keep switching back and forth between spacemacs buffers to reference it:

    MEMORY {
        flash : org = 0x08000000, len = 32k
        ram : org = 0x20000000, len = 6k
    }
    
    SECTIONS {
        . = ORIGIN(flash);
        .text : {
            *(.vectors); /* The interrupt vectors */
            *(.text);
        } >flash
        . = ORIGIN(ram);
        .data : {
            INIT_DATA_VALUES = LOADADDR(.data);
            INIT_DATA_START = .;
            *(.data);
            INIT_DATA_END = .;
        } >ram AT>flash
        BSS_START = .;
        .bss : {
        
            *(.bss);
        
        } > ram
        BSS_END = .;
    }

2017-03-25:

Continued trying to figure out how the memory map works, with the help of galois. We started out by looking through the 371 notes (winter 2017 revision), found a section called .rsthand, and were not able to figure out what it contained by trolling the internet.

We then began looking through the GNU linker manual page (http://web.archive.org/web/20160423194538/http://ftp.gnu.org/old-gnu/Manuals/ld-2.9.1/html_chapter/ld_3.html) to decipher the cryptic syntax of the linker command language.

We quickly determined that in the following section:

.text : {
*(.vectors); /* The interrupt vectors */
*(.text);
} >flash

the first ".text" is the name of the output section, while the ".vectors" and ".text" describe where the data for that output section comes from. The surrounding splat and parens specify which files those input sections come from; "*(vectors)" means to grab the .vectors sections from all input files. Therefore, the above snippet says that the .vectors and .text sections from all input files should be labeled with the .text label in the output and have a the relocation address associated with "flash".

The *relocation addresses* are the...addresses that are in the binary, while the *load addresses* are the addresses that the code "takes on" while actually being loaded and ran. If no "AT" is used, then the relocation and load addresses are the same. If we do something like ">ram AT>flash", then...well, *theoretically*, the preceding section will have relocatable addresses in RAM but load addresses in flash. Unfortunately, that does not appear to be the case in real life.

Unfortunately, we encountered a problem: every time we tried to reload code, the processor would get stuck on line 20 of main.c:

while( (RCC_CR & BIT25)); // wait for PLL ready to be cleared

The only way to resolve this appears to be hard resetting the processor, restarting st-link, and restarting GDB.

x/4ub 0x40021000

right after reboot:

0x40021000:     131     88      0       0

"dirty":

0x40021000:     131     88      0       3

Looking at the comments at the beginning of main.c/initClock, we see

// This is potentially a dangerous function as it could
// result in a system with an invalid clock signal - result: a stuck system

We comment out the function, and the code runs, albeit much more slowly. However, given that that function also initializes flash prefetch, we should probably factor it out instead of just commenting out the entire block.

PLL: Phase-Locked Loop
HSI: High-Speed Internal (clock)



2017-03-27:

Thallia's machine didn't want to compile the stlink repo, so we installed libusb-1.0-0-dev or something like that and it worked (https://github.com/texane/stlink/blob/master/doc/compiling.md).

We've managed to assemble main.c into thumb code. Initially, we were compiling without -mthumb, which resulted in full ARM instructions. This resulted in the code not flashing properly onto the Nucleo. No additional flags were required for assembling. 

We noted that in the makefile, main.elf is objcopyed to main.hex. Hex files are plain ASCII. The memory locations are explicit. ELF files have symbol look-ups and can be relocated anywhere in memory, and have offsets like data, text, bss, etc.

Type "set arm force-mode thumb" in gdb to dissassemble the object code on the device as thumb.
