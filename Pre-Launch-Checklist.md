Things that are critical to check during PCB DR (and have been fucked up in the past)!

Before shipping:
* Are your ICs are powered by and connected to the right rail?
* If you interfacing CMOS logic components with TTL logic components, are you doing so with the [requisite special intermediate pull-ups?](http://www.rfwireless-world.com/Terminology/TTL-and-CMOS-IC-interfacing.html)?
* Are you bypassing the input supply to your major ICs? Are these caps neighboring the input supply pin?
* Are your ICs pins and/or connectors pins actually connected to microcontroller I/O or are they incomplete traces?
* Did you talk to your favorite MechE/enclosures lead to discuss (1) stable mounting and connector placement? (2) whether your board will fit in the desired spot and whether you got your board dimensions correct? Will your board interfere with fasteners or inserts that your favorite MechE didn't put into CAD?
    * Do you need mounting holes? Usually 4 bolts in the corners are good enough. Nothing smaller than 6-32 bolt. Leave generous clearance between the mounting hole and traces (>0.60"). ALWAYS USE A LOOSE FIT.
    * Is your board grounded to the enclosure or isolated? Are you mounting holes correspondingly grounded?
* Did you look at your board in Altium's 3D view? Are the connectors in the right orientation!? Is there enough clearance between the connectors and components and enclosure to fit stubby human fingers around the connectors?
* Did you size your trace widths correctly? You should know the high current paths on your board (e.g. contactor lines).
* Did you think about thermals for switching elements or passives on high current paths on your board? You should be calculating the expected dissipation of any power converters, power FETs, or down-regulators to determine if you need a heatsink.
* Have you thought about expected current consumption from GPIO to off-board components (will voltage sag because of increased draw?) Is it worth it to put in a line-driver?
* Are all your components 0603 (imperial) or larger in size? If not, is there a very good reason why not?
* Did you create a bill of materials that has Digikey/Mouser #'s for each component? Are all your target parts in stock? Did you submit order requests [here](https://docs.google.com/forms/d/e/1FAIpQLScvQwd5rPFFwmdeZNxjpPJPVgQcO7kjXc-5nZvS5xHbqbcpkQ/viewform)?
* Did you order the panel mount *and* corresponding cable connectors? Did you order the crimps that need to go into each of these connectors?
* Are you ordering time-critical boards from Chinese boardhouses during Chinese New Year?
* Are your transformers polluting your ground plane with noise?
* Have you looked up layout guidelines on the datasheets of your ICs? Have you followed them?
* If you have an LCD, is it oriented in the correct fashion?
* If using Molex connectors, are you using micro-fits? (as of writing, the team uses micro-fits as opposed to ultra/mini-fits for standardization)
* Do you have high frequency signals? Keep trace lengths short for HF, because line inductance matters a lot for HF. Keep caps as close to their target nodes as possible, and clump caps on the top and bottom of the board to keep trace lengths small.
* Do you have reverse polarity and over-voltage protection on your board? Consider using a combination of Zener's and NFET's and protection ICs like this [the LT4356](http://www.linear.com/product/LT4356-1).

Optional but quite helpful
* Add testpoints for power and programming -- useful in debugging.
* For LPC11C14 programming, add a 6-pin header -- useful to double check FTDI faults, and very useful as a back-up programming interface.
* Have you reached out to Linear Tech/Analog/etc. to sponsor your expensive ICs or connectors (>$50)?

Elliot's Very Helpful Hints:
* 