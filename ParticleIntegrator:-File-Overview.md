This should give you an overview of what files are located in the `Code` directory and where to find which part of the application if you want to change things.

* **Serveral .md files throughout the directories** — These are mostly redundant to what you can find here int he wiki, but they help you place the right files in the right places and give a few helpful instructions.

## Code

* **SourceCode.c** — This contains the **main function** and most of the **functions that are used across the application** and not just within the integrators. It also contains the definitions for cross-platform compatibility.
* **PI_types.h** — Contains the three large structs. Especially the **configuration_values** struct is used almost in every function and contains all the important data that isn't constantly changing or only needed in one single function. The configuration_readout struct is only used when reading the configuration and the dtimepowers struct is only used in the fifth order interpolation of body states.
* **CMakeLists.txt** — Contains the information that CMake needs to build either a makefile or a Visual Studio project including all the build flags and libraries.
* **PIConfig.h.in** — This file serves as a connection between the C code and CMake versions, making sure they can be read from within the main code. A config.h is generated from this file.
* **README.md** — Some basic information and a changelog.

### Inih

This folder contains the [Inih](https://code.google.com/p/inih/) library:
* **ini.c**
* **ini.h**
* **LICENSE.txt** — License file for this library.
* **CMakeLists.txt** — Build setup for this library.

### Integrators

* **IntegEnv.h** — This file contains all the functions that are used by the two integrators.
* **RungeKutta4.h** — This contains only the function RungeKutta4()
* **RungeKutta76.h** — This contains only the function RungeKutta76()

### cspice32

This is the place to put the 32 bit version of cspice. CMake will chose the right one automatically based on the platform you compile for (so this can stay empty if you only build for 64 bit).

### cspice64

This is the place to put the 64 bit version of cspice. CMake will chose the right one automatically based on the platform you compile for (so this can stay empty if you only build for 32 bit).

### resources

* **comet.ico** — The application icon.
* **pintegrator.rc** — The file that tells Visual Studio to use previously mentioned icon.