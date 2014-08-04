The model includes the following forces and effects acting on a particle in interplanetary space:

### Newtonian Gravitation

The very straightforward implementation of [Newton's law of universal gravitation](https://en.wikipedia.org/wiki/Newton%27s_law_of_universal_gravitation) accounts for the gravitational attraction of all the planets and the Sun.

### Solar radiation pressure

[Solar radiation pressure](https://en.wikipedia.org/wiki/Radiation_pressure#Solar_radiation_pressure) is the force of photons that are emitted by the sun and push on any object, especially if the particle is small and the ratio between mass and surface area is low. 

The implementation is based on the formula from:

> J. Klacka. ‘Poynting-Robertson effect. I - Equation of motion’. In: Earth Moon and Planets 59 (10/1992), pp. 41–59. doi: [10.1007/BF00056430](http://adsabs.harvard.edu/abs/1992EM%26P...59...41K).

The value of beta is based on the formula in:

> J. A. Burns, P. L. Lamy and S. Soter. ‘Radiation forces on small particles in the solar system’. In: Icarus 40 (10/1979), pp. 1–48. doi: [10.1016/0019-1035(79)90050-2](http://adsabs.harvard.edu/abs/1979Icar...40....1B).

This formula also includes the effect of:

### Poynting-Robertson Drag

[Poynting-Robertson drag](https://en.wikipedia.org/wiki/Poynting%E2%80%93Robertson_effect) is a force on a particle caused by solar radiation in combination with a moving reference frame of the particle in relation to the radiation coming from the sun. It acts against the direction of motion of the particle and therefore reduces the orbital speed of the particle. Because it reduces the orbital energy of a particle constantly, it will eventually cause any particle to fall into the sun that is small and fast enough and has an orbit that is close enough to the sun for this force to cause a sufficiently significant acceleration.

See the section above for the formula that is implemented in the application.

### Solar Wind Drag

Solar wind drag describes the resistance of actual particles emitted by the sun that slows down particles, particularly close to the Sun.

The resulting force on particles is similar to that resulting from PR drag. As described in Kehoe, Murray and Porco [see below, p. 3117], the effect of solar wind drag can therefore be approximated by increasing the factor of the influence of PR drag by 0.35.

> T. J. J. Kehoe, C. D. Murray and C. C. Porco. ‘A Dissipative Mapping Technique for the N-Body Problem Incorporating Radiation Pressure, Poynting-Robertson Drag, and Solar Wind Drag’. In: AJ 126 (12/2003), pp. 3108–3121. doi: [10.1086/379289](http://adsabs.harvard.edu/abs/2003AJ....126.3108K).

### Effects of General Relativity

The [general theory of relativity](https://en.wikipedia.org/wiki/General_relativity) describes that the behaviour of gravity differs slightly from Newton’s law of universal gravitation, where Newton’s theory is a first approximation of general relativity. For the purposes of this simulation, an implementation of the actual effects that are described in general relativity is not necessary. A much simpler approximation of the effects that the theory produces beyond Newton’s law appears to be sufficient given the relatively small influence on orbits with significant distance from the sun. Such an approximation is given by Anderson et al.:

> J. D. Anderson et al. ‘Experimental test of general relativity using time-delay data from Mariner 6 and Mariner 7’. In: ApJ 200 (08/1975), pp. 221–233. doi: [10.1086/153779](http://adsabs.harvard.edu/abs/1975ApJ...200..221A).
