## Hacks and Tricks

The HAMShield is a very powerful starting point for creating new ways to communicate. You can also improve on a lot of old ways! While this guide may show you some of the interworkings of the shield and its library, you must realize that any physical modifications to the shield is also choice to void our shield warranty. If modifications are done improperly, you may inadvertently lift a pad, damage a critical IC, or interfere with other radio bands. ***You have been warned.***

#### Disabling Band Restrictions

For those in jurisdictions allowing different frequencies than United States, FCC Auxiliary or other regulatory license holders, RF anechoic chambers, dummy loads and perhaps those in international jurisdictions, it may become handy to disable the band restrictions. Otherwise, the library is specifically written to prevent accidental transmission.

This can be done by issuing the simple method .dangerMode() in your sketch. As the name implies, this mode is dangerous if used improperly. The .safeMode() method can re-enable the restrictions.






