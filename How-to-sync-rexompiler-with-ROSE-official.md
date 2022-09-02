
## Sync and merge methods: 
The approach is by merging a latest rexompiler branch to the ROSE/develop branch, then manually
fix files that have conflicts. This is normally done in two steps of two commits: the first commit deletes those files that
we do not use for creating REX compiler, and adds new files for REX. The
second commit modify the files that are conflict and need to be resolved.

### Steps (09/01/2022)
 1. Fetch both rexompiler/dev and rose-compiler/rose/develop branch, and checkout rose-compiler/rose/develop branch as develop branch
 2. `git rm` those folders that are obviously deleted for rexompiler:

          git rm -rf projects python solaris-includes winspecific tutorial/binaryAnalysis tests/smoke/specimens/binary tests/nonsmoke/specimens/binary

          git rm -rf src/frontend/ECJ_ROSE_Connection src/frontend/DLX src/frontend/BinaryFormats src/frontend/Disassemblers src/midend/KLT/ src/midend/MDCG src/midend/MFB src/backend/asmUnparser

          git rm -rf src/3rdPartyLibraries/aterm-bundle-2.2.tar.gz src/3rdPartyLibraries/experimental-cobol-parser src/3rdPartyLibraries/experimental-cplusplus-parser src/3rdPartyLibraries/experimental-fortran-parser src/3rdPartyLibraries/experimental-jovial-parser src/3rdPartyLibraries/qrose

          git rm -rf src/ROSETTA/src/x10 src/roseAPI src/roseExtensions/failSafe src/roseExtensions/qtWidgets src/roseExtensions/roseHPCToolkit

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

## Sync Logs: 
2021, October 28: https://github.com/passlab/rexompiler/commit/c63cdfe79ab762c1b8a2ac572fba404bc4df843f
