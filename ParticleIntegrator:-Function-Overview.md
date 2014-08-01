This list of functions should give an overview of what each function in the Particle Integrator code is doing and which arguments they take and return.

## main

**Returns:** int
* 0: Success
* 1: Input error
* 2: Output or processing error

**Arguments:** 
* int argc, char *argv[]: Input arguments via command line.

**What it does:**
* Print some basic information about the version and platform
* Check for command line input arguments
* Read configuration
* Read particles from input file
* Print configuration and particle information
* Update progress.txt with a progress value (between 0 and 1)
* Check for particles that have already been coomputed
* Loop over particles
 * Check if particle has already been completed
 * Check if particle has already been processed but is incomplete
 * Set initial state
 * Create output file
 * Integrate particle
 * Write the particle number to the already-done file and update progress.txt
 * Note if the particle is an encounter particle (if enabled)
* Return computation time (if enabled)
* Convert output to binary (if enabled)
* Deallocate arrays

**Internal function calls:**
* _printinfo()_
* _read_configuration(&config_data)_
* _calc_pInfo(&config_data)_
* _particle_in_file(p, already_done_path)_
* _particle_incomplete(particle_path, nstate)_
* _printpdata(init, nstate)_
* _RungeKutta4(&config_data, nstate, statefile)_ or _RungeKutta76(&config_data, nstate, statefile)_
* _convert_results_into_binary(&config_data, particles_count, multiplication_factor, already_done_path, encounter_path)_

**In file:**
SourceCode.c

## particle_in_file

**Returns:** bool
* true: Particle is in file
* false: Particle is not in file

**Arguments:** 
* int p: Particle number
* char path[]: File path to check for particle

**What it does:**
* Checks if the particle number appears somewhere in the given file.

**In file:**
SourceCode.c

## particle_incomplete

**Returns:** bool
* true: Particle computation is incomplete
* false: Particle computation is not imcomplete

**Arguments:** 
* char particle_path[]: Particle path to check
* SpiceDouble *nstate: 

**What it does:**
* Checks if the particle has already been processed but is incomplete (i.e. if there is more than one line in the result file)
* Returns the newest state from the file as *nstate
* Removes the newest state from the output file (because it will be rewritten before the integration starts)
* Restarts the integration if the file can't be read

**In file:**
SourceCode.c

## handler (static)

**Returns:** int
* 0: Unknown section/name, error
* 1: Success

**Arguments:** 
* void* user: configuration struct
* const char* section: Ini file section
* const char* name: Ini variable name
* const char* value: Return value (value of that variable)

**What it does:**
* Part of the inih library reading the configuration.ini file. 
* This function checks a pair of a section and variable name and returns the value that this variable has in the file.

**In file:**
SourceCode.c

## read_configuration

**Returns:** int
* 0: Success
* 1: Out of memory
* 2: Error (specific error will be printed, probably a missing value)

**Arguments:** 
* configuration_values *config_data: Configuratin data struct

**What it does:**
* Set default values for configuration values
* Allocate memory for char arrays
* Call the configuration parser
* Convert every returned value to a useful format and put it into config_data
* Free memory

**In file:**
SourceCode.c

## convert_results_into_binary

**Returns:** int
* 0: Success
* 1: Problem with the binary file creation
* 2: Out of memory or a problem with the particle file

**Arguments:** 
* configuration_values *config_data: Configuration data
* int particles_count: Number of particles
* double *multiplication_factor: Multiplication factor of each particle
* char already_done_path[]: Path of the file containing the list of particles that were already done
* char encounter_path[]: Path of the file containing the list of particles that had encounters

**What it does:**
* Allocate memory for result array
* Set the header for the result file
* Read all the particles and save the in the results array
 * Check if the particle should not be saved because it doesn't represent an encounter (if enabled)
* Save the result array as a binary file and delete the text files
* Free memory

**In file:**
SourceCode.c

## printinfo

**Returns:** void (nothing)

**Arguments:** 
none

**What it does:**
* Print the name of the application
* Print the version number
* Print the platform for which the application was compiled
* For debug builds: Print the CMake flags

**In file:**
SourceCode.c

## RungeKutta4

**Returns:** int
* 0: Success
* 1: Out of memory/no Sun configured.

**Arguments:** 
* configuration_values *config_data: All configuration values
* SpiceDouble *nstate: State vector to begin with
* FILE *statefile: File to print the output into

**What it does:**
* Allocate memory for the body states at three different times
* Until the final time is reached, repeat:
 * Initialize the initial state vectors of bodies and the particle
 * Do first integration step
 * Set dynamic step size
 * Start saving if it's time
 * Perform step saving rate optimization (if enabled)
 * End integration on time (reduce time step size) (if enabled)
 * Get the body positions with spice
 * Do the second to fourth integration step
 * Update the resulting state vector of the particle
 * Save the state to the file if appropriate
* Print last state to the file
* Free memory

**Internal function calls:**
* _get_body_state(config_data, j, &nstate[6], &body_end)_
* _calc_accel(config_data, dir_SSB, &body_pre, k_acc_1, initVel, 0.0)_
* _calc_save_factor(config_data, dir_SSB, &body_pre, k_acc_1, initVel, 0.0)_
* _get_body_state(config_data, j, &nextInitTime, &body_end)_
* _calc_accel(config_data, dir_SSB, &body_mid, k_acc_2, initVel, dt2)_
* _calc_accel(config_data, dir_SSB, &body_mid, k_acc_3, initVel, dt2)_
* _calc_accel(config_data, dir_SSB, &body_end, k_acc_4, initVel, dt)_
* _printpdata(statefile, nstate)_

**In file:**
Integrators/RungeKutta4.h

## RungeKutta76

**Returns:** int
* 0: Success
* 1: Out of memory/no Sun configured.

**Arguments:** 
* configuration_values *config_data: All configuration values
* SpiceDouble *nstate: State vector to begin with
* FILE *statefile: File to print the output into

**What it does:**
* Allocate memory for the body states at 9 different times
* Get initial body states
* Allocate memory for the interpolation of the body states
* Until the final time is reached, repeat:
 * Initialize the initial state vectors of bodies and the particle
 * Do first integration step
 * Set dynamic step size
 * Start saving if it's time
 * Perform step saving rate optimization (if enabled)
 * Do until the error is low enough
  * &nbsp;&nbsp;&nbsp;End integration on time (reduce time step size) (if enabled)
  * &nbsp;&nbsp;&nbsp;Calculate the intermediate time intervals
  * &nbsp;&nbsp;&nbsp;Interpolate and get body positions for all necessary times
  * &nbsp;&nbsp;&nbsp;Do the second to ninth integration step
  * &nbsp;&nbsp;&nbsp;Calculate the error of the integration step
 * Update the resulting state vector of the particle
 * Save the state to the file if appropriate
* Print last state to the file
* Free memory

The similarity of this layout to the layout of the RK4 method is intentional and reduces the probability of introducing bugs in either of them during changes.

**Internal function calls:**
* _get_body_state(config_data, j, &nstate[6], &body[8])_
* _interp_body_states_malloc(config_data, &body_c)_
* _calc_accel(config_data, dir_SSB, &body[1], f[0], initVel, 0.)_
* _calc_save_factor(config_data, dir_SSB, &body[1], f[0], initVel, 0.)_
* _precompute_dtime_powers(config_data, &dtp, dtime)_
* _get_body_state(config_data, j, &time[8], &body[8])_
* _interp_body_states(config_data, &body, &body_c, dtime, &dtp, h, j)_
* _get_body_state(config_data, j, &time[m], &body[m])_
* _calc_accel(config_data, dir_SSB, &body[2], f[1], initVel, dtime[2] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[3], f[2], initVel, dtime[3] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[4], f[3], initVel, dtime[4] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[5], f[4], initVel, dtime[5] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[6], f[5], initVel, dtime[6] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[7], f[6], initVel, dtime[7] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[8], f[7], initVel, dtime[8] - dtime[1])_
* _calc_accel(config_data, dir_SSB, &body[8], f[8], initVel, dtime[8] - dtime[1])_
* _printpdata(statefile, nstate)_
* _interp_body_states_free(config_data, &body_c)_

**In file:**
Integrators/RungeKutta76.h