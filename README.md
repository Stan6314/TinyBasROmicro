Microcomputer TinyBasROmicro
============================

![screenshot](withoutcase.jpg)

The TinyBasROmicro microcomputer is a modified version of the TinyBasRO for use as a single-chip control circuit in simple devices. No special printed circuit board is required for construction. After assembling and programming the microcomputer memory via the WCHLinkE programmer, it can be programmed very easily using the Tiny BASIC language, which should be manageable even for those who have never programmed before. The basis is a small 32-bit RISC-V processor with three passive components and a universal printed circuit board reduction from SOIC to DIL.

TinyBasROmicro can be used as a control element for simple electronic devices. The Tiny BASIC program is written to TinyBasROmicro using the connected OLED display and CardKB keyboard from M5STACK. No PC is required for program development, it can be debugged directly on the device.

Differences against TinyBasRO
-----------------------------

TinyBasROmicro does not have the option of connecting external memory to store the Tiny BASIC program. The program is stored in the microcontroller memory and there can only be one. Programs written for both versions are compatible with each other, the difference is reflected in the FILE and DISK commands. TinyBasROmicro processes these commands, does not report an error, but does not do anything.


Technical data for TinyBasROmicro
---------------------------------

*   HW documents - diagram and example of PCB layout is shown below
*   src - Source files for TinyBasROmicro for CH32V003 created in the ch32fun environment
*   Bin - Translated binary content in HEX format for direct loading into CH32V003 memory
*   Manuals for the Tiny BASIC programming language and its examples and advice for beginners can be found at TinyBasRO
*   Case - STL models of cases for printing on a 3D printer

Build requirements
------------------

*   Printed circuit board - SOIC to DIL 8 or 16 pin reduction
*   CH32V003 in SOIC version with either 8 or 16 pins
*   2 x 4K7 resistor ideally in size 0204
*   100 nF SMD capacitor
*   pin strip for outputs from the printed circuit board 

![screenshot](schem_ROmicro.png)

The connection of TinyBasROmicro is very simple. Two resistors added to the microcontroller only provide the level on the I2C bus. The capacitor serves to filter the supply voltage. All components can be connected directly to the universal adapter for SOIC circuits - see the picture above.

Programming firmware with Tiny BASIC
------------------------------------

*   You need a WCHLinkE programmer to program the CH32V003

To program CH32V003, use the procedure found in the HW manual for TinyBasRO. When selecting the program, select either TinyBasROmicro8pin.HEX or TinyBasROmicro16pin.HEX depending on the processor used. Connect only the GND, +5V and SWDIO wires between WCHLinkE and CH32V003.

Using a microcomputer
---------------------

To develop the program, it is necessary to connect the OLED display and the CardKB keyboard from M5STACK to the TinyBasROmicro. They are connected via the I2C bus signal wires. After debugging the program, it is then possible to enable automatic program start using the RUN command on line 0. 
After uploading the firmware, the Mini Tetris program is written as an example in the CH32V003 memory. It can be deleted and you can create your own program according to your needs. Since the TinyBasROmicro does not have an external program memory, only a single program with 128 lines can be loaded into its memory. You can follow the TinyBasRO manual. The only difference is that the FILE and DISK commands are empty, they do nothing.

TinyBasROmicro can be manufactured in two versions. Depending on the size of the microcontroller case used, the user has the following signals available:

8 pins:

![screenshot](TinyMicro8pin.png)

or 16 pins:

![screenshot](TinyMicro16pin.png)

The assembled microcomputer requires only a 5 V power supply. The 128x128 OLED display with the SH1107 controller and the CardKB keyboard are only required during the program debugging phase. External circuits can be controlled via inputs/outputs. Among other things, the TinyBasROmicro allows you to easily light up a string of up to 100 WS2812 LEDs. The PCF8575 can be controlled via the I2C bus, but the external memory is not active.

Microcomputer case
------------------

![screenshot](withcase.jpg)

If you would like to make your own "integrated circuit", you can print a case on the TinyBasROmicro. The printing materials are available in STL format.

* * *

Mikropočítač TinyBasROmicro
===========================

![screenshot](withoutcase.jpg)

Mikropočítač TinyBasROmicro je upravená verze TinyBasRO pro použití jako jednočipového řídicího obvodu v jednoduchých zařízeních. Ke stavbě není potřeba speciální plošný spoj. Po sestavení a naprogramování paměti mikropočítače přes programátor WCHLinkE jej lze velmi jednoduše programovat pomocí jazyka Tiny BASIC, který by měl zvládnout i ten, kdo dříve neprogramoval. Základem je malý 32bitový RISC-V procesor se třemi pasivními součástkami a univerzální redukce plošného spoje ze SOIC na DIL.

Lze jej nasadit jako řídicí prvek pro jednoduché elektronické přístroje. Program v jazyku Tiny BASIC do TinyBasROmicro se zapisuje pomocí připojeného OLED displeje a klávesnice CardKB od M5STACK. Pro vývoj programu není potřeba PC, lze jej ladit přímo v zařízení.

Rozdíly proti TinyBasRO
-----------------------

TinyBasROmicro nemá možnost připojení externí paměti pro uložení Tiny BASIC programu. Program je uložen v paměti mikrořadiče a může být pouze jeden. Programy napsané pro obě verze jsou vzájemně kompatibilní, rozdíl se projeví u příkazů FILE a DISK. Tyto příkazy TinyBasROmicro zpracuje, nehlásí chybu, ale nic neprovádí.


Technické podklady pro TinyBasROmicro
-------------------------------------

*   HW podklady - schéma a příklad osazení plošného spoje je uvedeno níže
*   src - Zdrojové soubory k TinyBasROmicro pro CH32V003 vytvořené v prostředí ch32fun
*   Bin - Přeložený binární obsah ve formátu HEX pro přímé nahrání do paměti CH32V003
*   Manuály pro programovací jazyk Tiny BASIC a jeho příklady a rady pro začátečníky lze najít u TinyBasRO
*   Case - STL modely pouzder pro tisk na 3D tiskárně

Požadavky pro stavbu
--------------------

*   Deska plošného spoje - redukce SOIC na DIL 8 nebo 16 vývodů
*   CH32V003 ve verzi SOIC buď s 8 nebo 16 vývody
*   2 x rezistor 4K7 ideálně ve velikosti 0204
*   kondenzátor 100 nF v provedení SMD
*   kolíkovou lámací lištu pro vývody z plošného spoje 

![screenshot](schem_ROmicro.png)

Zapojení TinyBasROmicro je velmi jednoduché. Dva rezistory doplněné k mikrořadiči pouze zajišťují klidovou úroveň na sběrnici I2C. Kondenzátor slouží pro filtraci napájecího napětí. Všechny součástky je možné připojit přímo na univerzální redukci pro SOIC obvody - viz obrázek nahoře.

Naprogramování firmware s jazykem Tiny BASIC
--------------------------------------------

*   Potřebujete programátor WCHLinkE pro naprogramování CH32V003

Pro naprogramování CH32V003 použijte postup, který najdete v HW manuálu u TinyBasRO. Při volbě programu si vyberte buď TinyBasROmicro8pin.HEX nebo TinyBasROmicro16pin.HEX podle použitého procesoru. Mezi WCHLinkE a CH32V003 propojte pouze vodiče GND, +5V a SWDIO.

Použití mikropočítače
---------------------

Pro vývoj programu je nutné k TinyBasROmicro připojit OLED displej a klávesnici CardKB od M5STACK. Připojují se přes signálové vodiče I2C sběrnice. Po odladění programu je pak možné zapnout automatický start programu pomocí příkazu RUN na řádku 0. 

V paměti CH32V003 je po nahrání firmware zapsán jako příklad program Mini Tetris. Ten je možné vymazat a vytvořit si vlastní program podle svých potřeb. Protože TinyBasROmicro nemá externí paměť pro programy, lze do jeho paměti vložit pouze jediný program s 128 řádky. Můžete se řídit manuálem pro TinyBasRO. Rozdíl je pouze v tom, že příkazy FILE a DISK jsou prázdné, nedělají nic.

TinyBasROmicro je možné vyrobit ve dvou provedeních. Podle velikosti pouzdra použitého mikrořadiče má uživatel k dispozici tyto signály:

S 8 vývody:

![screenshot](TinyMicro8pin.png)

nebo s 16 vývody:

![screenshot](TinyMicro16pin.png)

Sestavený mikropočítač vyžaduje pouze napájecí zdroj 5 V. OLED displej 128x128 s řadičem SH1107 a klávesnice CardKB jsou nutné jenom ve fázi ladění programu. Externí obvody je možné ovládat přes vstupy/výstupy. Mimo jiné TinyBasROmicro umožňuje snadno rozsvěcovat řetězec až se 100 LED WS2812. PCF8575 je možné přes I2C sběrnici ovládat, externí paměť ale není aktivní.

Pouzdro mikropočítače
---------------------

![screenshot](withcase.jpg)

Pokud byste si chtěli vyrobit svůj "vlastní integrovaný obvod", můžete si na TinyBasROmicro vytisknout pouzdro. Podklady jsou k dispozici v STL formátu.

