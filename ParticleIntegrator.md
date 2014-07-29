The ParticleIntegrator is a command line tool to simulate the motion of interplanetary particles in the solar system. Using the positions of the planets (via spice) and an initial position vector, velocity vector and point in time of a particle as inputs, it numerically simulates where this particle will travel.

Forces and effects that are taken into account during this simulation include:
* Gravity (Sun and planets)
* Solar radiation pressure
* Solar wind drag
* Poynting-Roberston drag
* Effects of general relativity (Sun only)

The application is optimized for running on the Constellation distributed computing platform. It can therefore resume after being interrupted and can run on Linux and Windows platforms without any additional libraries.