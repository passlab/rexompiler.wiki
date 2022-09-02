
## Sync and merge methods: 
The approach is by merging a latest rexompiler branch to the ROSE/develop branch, then manually
fix files that have conflicts. This is normally done in two steps of two commits: the first commit deletes those files that
we do not use for creating REX compiler, and adds new files for REX. The
second commit modify the files that are conflict and need to be resolved.

### Steps (09/01/2022)
 1. Fetch both rexompiler/dev and rose-compiler/rose/develop branch, and checkout rose-compiler/rose/develop branch as develop branch
 2. `git rm` those folders that are obviously deleted for rexompiler:

          git rm -rf projects python solaris-includes winspecific install-staging scripts/lc scripts/spack scripts/tup tutorial/binaryAnalysis tutorial/intelPin/ tests/smoke/specimens/binary tests/nonsmoke/specimens/binary tests/nonsmoke/functional/CompileTests/experimental_ada_tests tests/nonsmoke/functional/CompileTests/UPC_tests tests/nonsmoke/functional/CompileTests/experimental_jovial_tests tests/nonsmoke/functional/CompileTests/vxworks_tests tests/nonsmoke/functional/CompileTests/x10_tests tests/nonsmoke/functional/roseTests/roseHPCToolkitTests tutorial/TAU_INCLUDE_DIR tutorial/roseHPCT tests/nonsmoke/functional/CompileTests/FailSafe_tests tests/nonsmoke/functional/CompileTests/experimental_cobol_tests tests/nonsmoke/functional/CompileTests/experimental_csharp_tests tests/nonsmoke/functional/CompileTests/experimental_matlab_tests

          git rm -rf src/frontend/ECJ_ROSE_Connection src/frontend/DLX src/frontend/BinaryFormats src/frontend/Disassemblers src/midend/KLT/ src/midend/MDCG src/midend/MFB src/backend/asmUnparser src/frontend/Experimental_OpenFortranParser_ROSE_Connection src/midend/programAnalysis/annotationLanguageParser src/frontend/Experimental_Flang_ROSE_Connection 

          git rm -rf src/3rdPartyLibraries/aterm-bundle-2.2.tar.gz src/3rdPartyLibraries/experimental-cobol-parser src/3rdPartyLibraries/experimental-cplusplus-parser src/3rdPartyLibraries/experimental-fortran-parser src/3rdPartyLibraries/experimental-jovial-parser src/3rdPartyLibraries/qrose src/3rdPartyLibraries/POET src/3rdPartyLibraries/java-parser  src/roseIndependentSupport

          git rm -rf src/ROSETTA/src/x10 src/roseAPI src/roseExtensions/failSafe src/roseExtensions/qtWidgets src/roseExtensions/roseHPCToolkit src/roseExtensions/dataStructureTraversal

          find . -name BinaryAnalysis -exec git rm -rf {} \;
          find . -name "*Java*" -type d -exec git rm -rf {} \;
          find . -name "*Python*" -type d -exec git rm -rf {} \;
          find . -name "*PHP*" -type d -exec git rm -rf {} \;
          find . -name "*Ada*" -type d -exec git rm -rf {} \;
          find . -name "*Jovial*" -type d -exec git rm -rf {} \;
          find . -name "*X10*" -type d -exec git rm -rf {} \;
          find . -name "*Cobol*" -type d -exec git rm -rf {} \;
          find . -name "*Csharp*" -type d -exec git rm -rf {} \;
          find . -name "*Matlab*" -type d -exec git rm -rf {} \;
 3. `git rm` files that are not needed. This step needs to be careful. You have to first use `find` command to list the file with specific string in the file name, and then check to make sure they are the files that need to be removed. If you are not sure whether a file should be removed or not, do not remove. The following `find git rm` command pair need to be executed with care, and you must check to make sure you are remove the right files. 
          
          find . -name *Binary* -ls
          git rm -rf src/Rose/BinaryAnalysis.h src/ROSETTA/Grammar/BinaryInstruction.code

          find . -name *Binary* -ls
          git rm -rf tutorial/binary* config/support-binary.m4 .gitlab-binary-analysis.yml src/ROSETTA/src/binaryInstruction.C

          find . -name *Ada* -ls
          git rm -rf src/frontend/SageIII/sageInterface/sageInterfaceAda.C src/frontend/SageIII/sageInterface/sageInterfaceAda.h 
      
          find . -name "*Tup*" -exec git rm -rf {} \;

## Sync Logs: 
2021, October 28: https://github.com/passlab/rexompiler/commit/c63cdfe79ab762c1b8a2ac572fba404bc4df843f
