Things that are critical to check during DR (and have been fucked up in the past)!

Before shipping:
* Are your ICs are powered by and connected to the right rail?
* If you interfacing CMOS logic components with TTL logic components, are you doing so with a special pull-ups or intermediate diodes ([http://www.rfwireless-world.com/Terminology/TTL-and-CMOS-IC-interfacing.html](http://www.rfwireless-world.com/Terminology/TTL-and-CMOS-IC-interfacing.html))?
* Are you bypassing the input supply to your major ICs?
* Are your ICs pins and/or connectors pins actually connected to microcontroller I/O or are they incomplete traces?
* Did you talk to your favorite MechE/enclosures lead to discuss (1) stable mounting and connector placement? (2) whether your board will fit in the desired spot and whether you got your board dimensions correct? Will your board interfere with fasteners or inserts that your favorite MechE didn't put into CAD?


Optional but quite helpful
* Add testpoints for power and programming -- useful in debugging.
* For LPC11C14 programming, a 6-pin header -- useful to double check FTDI faults.
* 