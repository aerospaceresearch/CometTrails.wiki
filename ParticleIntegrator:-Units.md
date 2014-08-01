Almost every part of the Integrator is using the spice unit system for easy interaction with the spice functions. This unit system is equivalent to the SI unit system with the one difference that it measures distances in kilometres instead of metres. 

In many places, the units of variables are noted at the place of declaration, so that many IDEs will show the unit upon mouseover of the variable anywhere in the code.

One exception for this rule is the `calc_pInfo` function, where SI units are used. This does also mean that the Solar luminosity and the particle radius are stored in SI units. If more exceptions exist, they have to be clearly noted within the code at the point where the variable is declared.