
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