## Things that are removed
roseHPCToolkitTests, HPCToolkit-related, FailSafe-related

under roseExtension:
   failSafe \
   sqlite3x \
   dataStructureTraversal \
   highLevelGrammar \
   roseHPCToolkit \
   qtWidgets

Aterm, QTlibs, FLang, COBOL, SQLITE3/MYSQL, roseSupport/utility_functionsImpl.C, src/roseIndependentSupport, qrose, libroseSqlite3xConnection(?)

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

### Commits related to the pruning
1. https://github.com/passlab/rexompiler/commit/f7c367a06a342be25aca8e635b52cbebdf534571
1. https://github.com/passlab/rexompiler/commit/bb013f926c2a1fc1e02f28cd14106b24c2efc332
1. https://github.com/passlab/rexompiler/commit/ac451be7a78fa3b5ae14b5535bfebc058ece029f
1. https://github.com/passlab/rexompiler/commit/ad0b5c38c18f6c17ea46ad58b96e256303a69737
1. https://github.com/passlab/rexompiler/commit/ecdf47dec24ab3d755387a91ae67bf550ecc7e56
1. https://github.com/passlab/rexompiler/commit/25bd7347a2236a73f36a83da788361c7542c13ed
1. https://github.com/passlab/rexompiler/commit/be2e65f4b31e512cc7be0b49c1f06ed14ac0f287
1. https://github.com/passlab/rexompiler/commit/149de56063fbcc3c0083a28d57e5343f2c3dbdfa
1. https://github.com/passlab/rexompiler/commit/6e6d4b99f63ba11bc95c475edf4299e2318c1804
1. https://github.com/passlab/rexompiler/commit/e4561c5b621bbe6e7c6c811b737c968b53b21aaa
1. https://github.com/passlab/rexompiler/commit/023b24aa48cde49cd72f576b1f4d73c6ec948747
1. https://github.com/passlab/rexompiler/commit/c12eae2572af58f4524e5305c0c385f8289becf3
1. https://github.com/passlab/rexompiler/commit/709a3a42c52f8744f2674ecb0c50c51197db59a2



	