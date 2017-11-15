Schematic and final board layout TODOs: 
 * Replace inductor with 0603 surface mount ferrite ball inductor (DONE)  
 * Replace processor with decided alternative (u6 package, Andrew okay'd it) (DONE)  
 * Fix routing (hand route, thicker power lines, bottom ground plane, use vias)
 * Other Andrew feedback:  
   * Schematic  
     * CRITICAL  
       * UNRESOLVED ERC ERROR. (easy to resolve, just replace the ground) (DONE)  
     * Major  
       * Unapproved ERC warnings.  (DONE)  
       * The STM32 won't do USB without a crystal, I think?  (Don't need it, get rid of flags or add 0 resistor) (DONE)  
     * Minor  
       * Put a frame around it.  (DONE)  
       * That's not a standard SWD connector. (10 pin jtag connection? work's with stlink and the janky chinese knock off) (DONE)   
   * Layout
     * CRITICAL
       * **Power traces are WAY too thin. (50mil is normal)**
       * **Need team # and version # of board on silk screen (TPLACE)**
     * Major
       * **Was this board autorouted? Don't do that!**
       * **No ground plane on the bottom layer? No stitching vias?**
       * Move your bypass caps as close in to the IC as you can.  (DONE)  
 * Max's List
   * Add stuff for the LCD screen (16 pin male header) (DONE)  