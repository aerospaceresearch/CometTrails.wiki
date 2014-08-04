This is a list of steps required to set up a build environment for the Particle Integrator and build it. They require that you have a local copy of the sources stored locally.

<ul>
	<li>
		<strong>Install the required packages.</strong> They are: <code>build-essential</code>, <code>cmake</code>
	</li>
	<li>
		<strong>Download <i>cspice</i></strong>. 
		Pick the version that you need depending on whether you want to build for x86 or x64 <a href="http://naif.jpl.nasa.gov/naif/toolkit_C.html">here</a>. 
		The download also contains the source in case you want to re-build it yourself.<br />
		Unpack everything into <code>.../CometTrails/Particle_Integrator/Code/cspice/</code>.
	</li>
	<li>
		Inside of the <code>Code</code>-Directory, <strong>run <code>cmake . </code></strong>.<br />
		If there are no error messages, <strong>compile and link</strong> the project by typing <strong><code>make</code></strong>.
	</li>
	<li>
		<strong>Find the executable and copy it to your working directory.</strong> 
		By default (unless you tell CMake to place it elsewhere), it will be located at <code>.../CometTrails/Particle_Integrator/Code</code>.
	</li>
</ul>

To adjust the setup before compilation, have a look at the [[CMake options|ParticleIntegrator: CMake Options]].