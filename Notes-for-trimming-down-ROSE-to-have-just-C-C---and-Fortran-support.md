ROSE supports several programming languages, such as PHP, Python, Java, X10, binary analysis. Our first step is to trim down ROSE source tree to include only sources for C/C++ and Fortran. We focus on the core source tree first (those in src folder). 
1. Make a full `build`/`configure`/`make` of the source tree with C/C++/Fortran/CUDA/OpenCL language support. The logs files for each of the three steps are recorded to understand the workflow of each building steps and their dependencies. 
2. The pruning starts with removing the those sources folder that are not needed from the building process. Sources files and folder are not removed at this point, and we only need to modify `Makefile.am`. After go though those Makefile.am in src folder, lots of building target and environment settings that are used for supporting non-C/C++/Fortran languages are removed. Target and environment settings for several folders in Makefile.am building are removed as well, particularly those under `3rdPartyLibraries`, `roseAPI`, `roseExtensions`, `roseIndependentSupport`, `roseSupport`, and `uti`. Setting for building those sources that are used by Qing Yi's work are completely removed. Building logs for both a full building and the pruned building are in `rose-building-logs` folder, including:

	* [rose-full-build.out](rose-building-logs/rose-full-build.out) build terminal output
	* [rose-full-config.log](rose-building-logs/rose-full-config.log) This is saved by configure script
	* [rose-full-configure.out](rose-building-logs/rose-full-configure.out) This is the terminal output of configure script
	* [rose-full-make.out](rose-building-logs/rose-full-make.out) make terminal output

         ---

	* [rose-build.out](rose-building-logs/rose-build.out) build terminal output
	* [rose-config.log](rose-building-logs/rose-config.log) This is saved by configure script
	* [rose-configure.out](rose-building-logs/rose-configure.out) This is the terminal output of configure script
	* [rose-make.out](rose-building-logs/rose-make.out) make terminal output

1. After inspecting the two make output, we found out that at least the following binary analysis are also needed to link with others to create librose.so. (like this: `diff -u 'cat rose-make.out | grep CXXLD' 'cat rose-make.out | grep CXXLD'`)

	* CXXLD    libroseDisassemblers.la
	* CXXLD    libroseBinaryFormats.la
	* CXXLD    libroseBinaryLoader.la
	* CXXLD    libPartitioner.la
	* CXXLD    libbinaryMidend.la

So those lib needs to put back to the build systems in order to generate the correct librose.so. At this stage, we want our pruning pass ROSE test and then we will move on to the next step of removing the dependencies of those binary analysis lib. Removing those lib will most likely involve code changes to at least `ROSETTA/Grammar/Node.code#L1-L200` that has lots of code for SgAsm*. 

	