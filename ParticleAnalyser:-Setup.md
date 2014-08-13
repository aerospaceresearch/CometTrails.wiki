To run the [[ParticleAnalyser|ParticleAnalyser]], you need to first set up the corresponding directory structure and download some spice data for the application to have the necessary information about the solar system.

1. Make a copy of the <code>Particle_Analyser/Test</code> directory on github. It provides the folder structure to put in the required SPICE kernels.

2. Follow the instruction on how to compile the application on your platform ([[Linux|Building ParticleAnalyser on Linux]] / [[Windows|Building ParticleAnalyser on Windows]])

3. Copy the executable (_`PAnalyser`_ or _`PAnalyser.exe`_, depending on your platform) to this directory.

4. Add the three required SPICE generic kernels (see 'kernels_generic.txt') to the folder structure in the <code>generic kernels</code> subdirectory. These can be downloaded [from the SPICE website](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/) (also linked [here](http://naif.jpl.nasa.gov/naif/data_generic.html)). They are:
 * `lsk/naif0010.tls`
 * `spk/planets/de430.bsp`
 * `pck/de-403-masses.tpc`
 *  optionally: If you want to compute nodes in the orbital plane of an object that is not a planet, or if you want to compute coordinates relative to that object, you have to provide the an ephemeris kernel (SPK) for that object. Put the kernel file into `spk/` and put the directory path in 'kernels_spk.txt' analogous to 'kernels_generic.txt'.)


5. Run the executable from a command window (e.g. from Matlab) using [[these|ParticleIntegrator: Input]] input arguments.