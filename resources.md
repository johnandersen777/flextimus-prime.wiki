# Microcontroller things

## Nucleo

STM32F042K6 sourcing: https://octopart.com/stm32f042k6t6-stmicroelectronics-34084834

Mbed Nucleo page: https://os.mbed.com/platforms/ST-Nucleo-F042K6/

STM32F042 breakout: http://ebrombaugh.studionebula.com/embedded/stm32f042breakout/index.html

Bare metal STM32F042: http://eleceng.dit.ie/frank/arm/BareMetalSTM32F042Nucleo/index.html

STM32F042K6 resources page: http://www.st.com/en/microcontrollers/stm32f042k6.html

Documents:
 * STM32F0xx technical reference manual: http://www.st.com/resource/en/reference_manual/dm00031936.pdf
 * STM32F0xx datasheet: http://www.st.com/resource/en/datasheet/stm32f042k6.pdf
 * STM32F0xxx programming manual: http://www.st.com/content/ccc/resource/technical/document/programming_manual/fc/90/c7/17/a1/44/43/89/DM00051352.pdf/files/DM00051352.pdf/jcr:content/translations/en.DM00051352.pdf
 * LCD HD44780 standard: http://www.playembedded.org/blog/wp-content/uploads/2016/04/Datasheet_HD44780.pdf

### Programming

STM32F042 programming:
 * https://hackaday.com/2017/08/04/take-the-blue-pill-and-go-forth/
 * https://hackaday.com/2017/04/19/moving-forth-with-mecrisp-stellaris-and-embello/
 * https://hackaday.com/2017/03/30/the-2-32-bit-arduino-with-debugging/
 * Starterware http://www.st.com/en/embedded-software/stsw-stm32048.html
 * GPIO Tutorial http://hertaville.com/stm32f0-gpio-tutorial-part-1.html

**Available GPIO Pins**  

The Nucleo-32 STM32F042 board comes with GPIO header pins for ports A (registers' base address: 0x48000000), B (registers' base address: 0x48000400) and F (registers' base address: 0x48001400). Specifically, the pins are A0–A12, B0, B1, B3–B7, F0, and F1.
 
# Manufacturing things

## EagleCAD

https://hackaday.com/2016/09/22/making-a-pcb-eagle-part-1/

https://hackaday.com/2016/09/23/making-a-pcb-eagle-part-2/

https://hackaday.com/2016/09/29/creating-a-pcb-in-everything-eagle-drc-and-gerber-files/

https://github.com/oresat/oresat-solar/blob/master/1u_panel/eagle/lib/STM32F042K.lbr

https://learn.sparkfun.com/tutorials/using-eagle-schematic

## Board routing

https://github.com/psu-epl/psu-epl.github.com/wiki/a406-sop