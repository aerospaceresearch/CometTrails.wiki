1. Make a copy of the <code>Test</code> directory on github.

2. Follow the instruction on how to Compile the application on your platform or use a pre-compiled executable.

3. Copy the executable (_`PIntegrator`_ or _`PIntegrator.exe`_ depending on your platform) to this directory.

4. Include the three required SPICE generic kernels (see 'kernels_generic.txt') to the folder structure in the <code>generic kernels</code> subdirectory. These can be downloaded [from the SPICE website](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/) (linked [here](http://naif.jpl.nasa.gov/naif/data_generic.html)). They are:
 * `lsk/naif0010.tls`
 * `spk/planets/de430.bsp`
 * `pck/de-403-masses.tpc`

5. Change the [[configuration|ParticleIntegrator: Configuration]] and the [[input|ParticleIntegrator: Input]] as desired.

6. Run the executable, preferably from a command window.