> The important bits.

1. [Reference Manual](http://www.st.com/content/ccc/resource/technical/document/reference_manual/c2/f8/8a/f2/18/e6/43/96/DM00031936.pdf/files/DM00031936.pdf/jcr:content/translations/en.DM00031936.pdf)
2. [Programming Manual](http://www.st.com/content/ccc/resource/technical/document/programming_manual/fc/90/c7/17/a1/44/43/89/DM00051352.pdf/files/DM00051352.pdf/jcr:content/translations/en.DM00051352.pdf)
3. [Datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/52/ad/d0/80/e6/be/40/ad/DM00105814.pdf/files/DM00105814.pdf/jcr:content/translations/en.DM00105814.pdf)
4. [Drivers](https://my.st.com/content/ccc/resource/technical/software/firmware/77/53/ee/f2/dc/34/46/19/stm32f0_stdperiph_lib.zip/files/stm32f0_stdperiph_lib.zip/jcr:content/translations/en.stm32f0_stdperiph_lib.zip)
5. [Nucleo](http://www.st.com/content/ccc/resource/technical/document/user_manual/e3/0e/88/05/e8/74/43/a0/DM00231744.pdf/files/DM00231744.pdf/jcr:content/translations/en.DM00231744.pdf)
6. [Low Power RTC](http://www.st.com/content/ccc/resource/technical/document/application_note/group0/71/b8/5f/6a/8e/d5/45/0a/DM00226326/files/DM00226326.pdf/jcr:content/translations/en.DM00226326.pdf)

## Pin Usage

| Internal Function | External I/O | Pins Used |
|---|---|---|
| ADC | Flex Sensor | PA0-PA7, PB0, PB1 |

Table 10. Alternate function mapping

## AHB to APB bridge (APB)

The AHB to APB bridge provides full synchronous connections between the AHB and the
APB bus.

Refer to Section 2.2.2: Memory map and register boundary addresses for the address
mapping of the peripherals connected to this bridge.

After each device reset, all peripheral clocks are disabled (except for the SRAM and Flash).
Before using a peripheral you have to enable its clock in the RCC_AHBENR,
RCC_APB2ENR or RCC_APB1ENR register.

> When a 16- or 8-bit access is performed on an APB register, the access is transformed into
a 32-bit access: the bridge duplicates the 16- or 8-bit data to feed the 32-bit vector.