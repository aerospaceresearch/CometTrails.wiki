Some settings are set not through the configuration but already before compilation and are therefore handled through CMake options. This has the benefit that the code can be optimized based on the options, for example if a certain effect like Poynting-Robertson drag is not needed and the formulae associated with that don't have to be computed at all.

All of these options are defined in `CMakeLists.txt` where all the other setup of the build environment is happening, too.

Here is a list and short explanation of the options available there:

## For All Platforms

### WTIMING

This option, disabled by default, measures the time it takes to compute all the particles (excluding the time for converting the output to binary format) and prints it out into the command window. It also removes the file containing all the particle numbers that have been computed already so that during testing, you don't have to delete this file before running the application again.

### WSTEPINFO

This prints a summary of the integration steps and step sizes into the command window after every particle and is useful for debugging and testing. It is also disabled by default because it produces a lot of output.

### PRD

This enables the simulation of the [[Poynting-Robertson Drag|ParticleIntegrator: Physics#Poynting-Robertson Drag]]. It's active by default since this effect can be significant.

### SWD

This enables the simulation of the [[solar wind drag|ParticleIntegrator: Physics#Solar Wind Drag]]. It's active by default since this effect can be significant and computing it takes almost no additional time if PRD is enabled.

### Relativity

This enables the simulation of the [[effects of general relativity|ParticleIntegrator: Physics#Effects of General Relativity]]. It's active by default since this effect can be significant.

### SaveRateOpt

This, enabled by default, increases the number of steps that are saved when a particle comes close to a planet. This helps if the results are later interpolated using kepler orbits that ignore planets. More precise adjustments can be done through the configuration.

## Windows-only Options

### LinkStatic

This, disabled by default, should link all libraries statically. It only works if cspice is also compiled with this flag (which it isn't by default) and can be a bit tricky. The better option is always to ensure that you have the [Visual C++ Redistributable Packages for Visual Studio 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40784) are installed if you compile with VS 2013.

See also: [[Statically linked libraries|Building-ParticleIntegrator-on-Windows#optional-statically-linked-libraries]]

### CHKMEMLEAK

This just runs `_CrtDumpMemoryLeaks();` once at the end of the main functions and includes the libraries that are necessary. It's disabled by default.