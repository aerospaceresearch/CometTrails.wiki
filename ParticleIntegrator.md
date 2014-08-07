The ParticleIntegrator is a command line tool to simulate the motion of interplanetary particles in the solar system. It numerically simulates the trajectory of a particle using the its initial position and velocity at a given time, and the positions of the planets (via NASA NAIF SPICE).

Forces and effects that are taken into account during this simulation include:
* Gravity (Sun and planets)
* Solar radiation pressure
* Solar wind drag
* Poynting-Roberston drag
* Effects of general relativity (Sun only)

The application is optimised for running on the Constellation distributed computing platform. It can therefore resume after being interrupted and can run on Linux and Windows platforms without any additional libraries.

### Further reading:

Building on

* [[Linux|Building ParticleIntegrator on Linux]]
* [[Windows|Building ParticleIntegrator on Windows]]

Usage

* [[Setup|ParticleIntegrator: Setup]]
* [[Configuration|ParticleIntegrator: Configuration]]
* [[Input|ParticleIntegrator: Input]]
* [[Output|ParticleIntegrator: Output]]

Code

* [[Style|ParticleIntegrator: Code Style]]
* [[Function overview|ParticleIntegrator: Function Overview]]
* [[File overview|ParticleIntegrator: File Overview]]
* [[Units|ParticleIntegrator: Units]]
* [[Physics|ParticleIntegrator: Physics]]
* [[CMake options|ParticleIntegrator: CMake Options]]