This is a list of steps required to set up a build environment for the Particle Integrator and build it. They require that you have a local copy of the sources stored locally.

### Basic Build instructions

<ul>
	<li>
		<strong>Install <i>Visual Studio 2013</i></strong> or <i>Visual Studio Express</i> and a corresponding compiler for x64-platforms 
		(<a href="http://msdn.microsoft.com/en-us/library/9yb4317s(v=vs.120).aspx">more information here</a>).
	</li>
	<li>
		<strong>Install <i>CMake</i></strong>, you can get the source or binaries on the <a href="http://www.cmake.org/cmake/resources/software.html">CMake website</a>.
	</li>
	<li>
		<strong>Download <i>cspice</i></strong>. 
		Pick the version that you need depending on whether you want to build for x86 or x64 <a href="http://naif.jpl.nasa.gov/naif/toolkit_C.html">here</a>. 
		The download also contains the source in case you want to re-build it yourself.<br />
		Unpack it into <code>.../CometTrails/Particle_Integrator/Code/cspice/</code>
	</li>
	<li>
		<strong>Start CMake.</strong><br />
		Then enter the following information:<br /><ul>
		<li><code>Where is the source code:</code> Fill in the location of <code>.../CometTrails/Particle_Integrator/Code</code></li>
		<li><code>Where to build the binaries:</code> Fill in the location of <code>.../CometTrails/Particle_Integrator/Code/CMake</code></li></ul><br />
		<strong>Press "configure".</strong> Select the compiler that you want to use, ideally <i>Visual Studio 12 Win64</i> (if you downloaded the 64bit version of cspice).<br />
		<strong>Press "generate".</strong>
	</li>
	<li>
		<strong>Open the Visual Studio project.</strong> You will find it inside of <code>.../CometTrails/Particle_Integrator/Code/CMake</code>, named <code>ALL_BUILD.vcxproj</code>.
	</li>
	<li>
		<strong>Select your desired build configuration.</strong> 
		To use the application, select <code>Release</code>, for profiling you should use <code>RelWithDebInfo</code> and to investigate crashes, building <code>Debug</code> is usually the most helpful option.
		The configuration can be selected using the dropdown menu in the top bar of Visual Studio.
	</li>
	<li>
		<strong>Build the application.</strong> To do this, either press <code>Ctrl + Shift + B</code> or go to <code>Build</code> > <code>Build Solution</code>.
	</li>
	<li>
		<strong>Find the executable and copy it to your working directory.</strong> 
		It will be located inside of a subdirectory of <code>.../CometTrails/Particle_Integrator/Code/CMake</code> with the name of your selected configuration, 
		for example at <code>.../CometTrails/Particle_Integrator/Code/CMake/Release/PIntegrator.exe</code>.
	</li>
</ul>

To adjust the setup before compilation, have a look at the [[CMake options|ParticleIntegrator: CMake Options]].

### Optional: Statically linked libraries

With the setup above, a few Microsoft libraries are linked dynamically. This means that on computers where _Microsoft Visual Studio 2013_ is not installed (and neither are the [[Visual C++ Redistributable Packages for Visual Studio 2013|http://www.microsoft.com/en-us/download/details.aspx?id=40784]]), the program will only run if you include a few dlls in the application folder. Those are:

- <code>msvcp120.dll</code>
- <code>msvcr120.dll</code>
- <code>vcomp120.dll</code>

This should not be a problem, but if you want to avoid including these or installing the Redistributable Packages, you can also use statically linked libraries. To do this, activate the <code>LinkStatic</code>-Option in the CMake configuration. Additionally, you also need to re-built the spice libraries (before building your main project) and also use static linking there, otherwise, your build process will fail due to non-matching library behaviour.

To re-built cspice with statically linked libraries (and be able to use the CMake-option LinkStatic), do the following:

- go to <code>ParticleIntegrator/Coe/cspice(64 or 32)/src/cspice/mkproduct.bat</code>
- replace both occurences of "<code>set cl= /c</code>" with "<code>set cl= /c **/MT**</code>".
- go to <code>ParticleIntegrator/Coe/cspice(64 or 32)/src/csupport/mkproduct.bat</code>
- replace one occurence of "<code>set cl= /c</code>" with "<code>set cl= /c **/MT**</code>".
- open the _VS2013 x64 Native Tools Command Prompt_ (or the _VS2013 x86_ one if you are building a 32bit application)
- run <code>ParticleIntegrator/Coe/cspice(64 or 32)/makeall.bat</code>

This will take some time. Afterwards, the files in /lib/ should have been replaced and building the main project should work.