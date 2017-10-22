note: bad, should be fixed

https://github.com/andrewgreenberg/eaglecad-things



new project using new -> project, then name

right-click on your project -> new -> schematic

"help" to get help, "help script" to get info on the script command

"help scr" is unique enough to resolve to "help script"

"wire" will create wires

"del" and C-d will delete

"scr" then "assign-hotkeys-for-schematic.scr"

scroll will zoom, middle-click-drag will pan

"assign-ctrl-for-panning.scr" will allow you to hold ctrl to pan

`SET Interface.UseCtrlForPanning 0` will disable

"grid" to create a grid, Greenberg suggests size 0.05, multiple 2, display to on

"grid 0.05 2 on" will also do this, "grid off" to turn off

hit C-1 because

"add" or "a" or C-a

set up libraries: "use", C-a to select all, click button to remove, add all sparkfun libraries and the adafruit one at the bottom (name, not author)

re-add eagle libraries atmel, frames, pinhead, rcl, supply1, supply2, testpad

read the README file in andrewgreenberg/eaglecad-things

"add" then go to "frames" and add the first one

"w f" will fit window

"assign" allows you to add your own hotkeys

then "add" or "a" and "Sparkfun-IC-Microcontrollers"->"ATTINY84"->"ATTINY84ATTINY84-20MU" (in the QFN20 package) then RET and click to place the ESC

"nets and nodes" nets connect nodes together

nets are named, and all lines with the same name *are the same net*

https://en.wikipedia.org/wiki/Electronic_symbol is a good reference for symbols

how to make a schematic: start with central components, add passive components, add documentation

"a" sparkfun-powersymbols -> 3.3v add a few then ESC select GND add a few and then ESC ESC

then C-r for "route" click on green circles to start adding wires, connect GND to attiny

C-m to move

add sparkfun-connectors -> avr_spi_prog_3x2 -> 2x3-ns (description)

connect programmer vcc to 3.3v net and gnd to gnd net

connect programmer pin 1 MISO to attiny pin 20 MISO, programmer pin 4 MOSI to attiny pin 16 MOSI, programmer 3 SCK to attiny 1 USCK, programmer 5 RST to attiny 13 ~RESET

add -> rcl -> C-EU -> (description) 0805 put next to power supply (we need a...filtering? capacitor for our power supply)

sparkfun-ic-power -> v_reg_mic5205 -> v_reg_mic52053.3v (sot23-5)

use "copy" to copy 3.3v net then wire to OUT of 5205

add sparkfun-connectors -> usb-micro-b -> female-smt

middle mouse button to mirror

right-click while placing to rotate

add -> rcl -> R-US_ -> R-US_R0805

C-g to group, click-and-drag for box, multiple clicks to make polygon select (right-click to finish selection, all you need is to get the origin boxes)

"v(alue)" then click resistor, change to 10k, change cap to 100n

wire power supply BP pin to 100n cap then cap to ground

2.2u cap between usb VBUS / power supply IN and gnd

add testpad -> TP -> TPPAD1-13 to EN pin of power supply, VBUS, and 3.3v

putting the r1 between usb vbus/in and psu en is that you can use the testpoint to ground the enable signal

add pinhead -> PINHD-1X14 -> 1X14



(break)



board then "yes"

routing is an *alternative* to copper etching; you just cut thin lines to just barely break the electrical connections instead of etching away *everything*

to get between layers, we use vias

a hole is a hole drilled through the pcb

a via is a hole that has been chemically plated to be conductive

C-1 shows you the top layer of the board, C-2 is bottom, C-3 is both

"show @ C4"

C-S-r or "ratsnest" to update airwires on layout

"dis(play)" will list all layers and allow you to select for display

the most important layers are 1 (very top) and 16 (very bottom)

change board dimensions by moving (C-m or "move") the board edges (orange)

C-i change properties/dimensions of edges to make square

C-r to route

"change" -> "width" -> .2032 then click on wires or "change width .4" then click

"rip" rips up wires

route on top layer, middle-click to get via, auto-changes to bottom layer, route, middle-click for via, top of board, route

drc for design rule check

"text" (or C-t) RET "power supply" RET change "nets" green layer to "info" gray

"wire" on an info layer in schematic can be used to create boxes for sections of components

use layer 21 (tPlace) for text on board

C-A-1 shows you what's gonna get manufactured

"smash"...makes the component name available as a movable object? smash resistor to get origin of component, then move

you can put silkscreen over *traces* but not *copper contact pads*

"grid mm" will mean that "grid .25" is in mm



(intermediate)



only layers that really matter are modules, nets, busses, pins, symbols, names, values, info, guide

snap to grid by moving (C-m or "move"), then Ctrl-click on grid

want to make a new part: control panel -> file -> new -> library

four things: device, package, 3d package, and symbol

symbol is usually generic (family of LEDs or resistors)

"pin short" to add short pin(s)

"change dir" for I/O direction ("change dir pwr" for VDD and GND, for instance)

scr and "assign-hotkey-for-schematic.scr"

library -> table-of-contents

a "pad" is a through-hole part that goes through all of the layers of the board

"smd" adds an smd pad

"wire (-1 .625) (1 .625) (1 -.625) (-1 -.625) (-1 .625)"

if you have several things on top of each other, click on one, get a hand, right-click to cycle

C-i and click is "info"

always put a marker of some sort on pin 1!

go back to libraries -> create new device

C-a to add symbol and place at origin

prefix U because it's an IC

"new" to add package

now we need to map the pins

then "connect"

select a pin, then a pad, then click "connect"

add -> available -> browse -> use

ALWAYS BYPASS CAPS FOREVER ON ALL CHIPS EVERYTIME

"label" to label a net

"name" to place the net name on the schematic

!RESET is RESET with a bar over it

"cross reference label" is the name for a thing that is used to visually indicate that "this not goes somewhere else" ("label xref")

you can make some extremely complex boards by making your top layer have only horizontal traces and your bottom be only vertical or vice versa

another thing to make your life easier: flooded ground planes (implemented with polygons in eagle)

"polygon" draw box in/on/around board, when you finish it it turns dotted, then C-S-r to ratsnest, then "name" click and name GND

before selling an electronic thing, you *must* have it tested for EMC/EM radiation and it must pass; if you design without knowing this, you will be screwed

"rip @;" or something will rip up a polygon

"polygon 'gnd'" will make your polygon have the gnd name

use ground plane vias to stitch your top and bottom ground planes together; the higher-frequency the board, the more of these you want

don't connect traces to pads at angles; connect them going straight out and *then* angle
