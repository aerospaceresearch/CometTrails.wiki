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