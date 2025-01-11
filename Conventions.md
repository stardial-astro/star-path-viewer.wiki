1. Risings and Settings

When defining the rising and setting of a star, the effect of atmospheric refraction is usually accounted for. In `Skyfield`, they count "[34 arcminutes of atmospheric refraction at the horizon](https://rhodesmill.org/skyfield/almanac.html#risings-and-settings)." In this application, the atmosphere model used in computing the rising and setting times is the same as in calculating the star’s apparent positions.

2. Sunset and Sunrise

We follow the conventions as on [this site](https://aa.usno.navy.mil/faq/RST_defs): “For computational purposes, sunrise or sunset is defined to occur when … the center of the Sun is geometrically 50 arcminutes below a horizontal plane. … The 50-arcminute geometric depression of the Sun's center used for the computations is obtained by adding the average apparent radius of the Sun (16 arcminutes) to the average amount of atmospheric refraction at the horizon (34 arcminutes).”
