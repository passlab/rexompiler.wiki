## Simplifying ROSE

It is now very complicated for the purpose of just an OpenMP C/C++/Fortran compiler. We will need to understand the following details before
removing code
* ROSE_INITIALIZATION
* Sawyer messaging and Diagnosis related, do we really need this complicated mechanisms?
* AST::IO for load and merge AST from ast files. 
* sqlit database support
* Plugin support
* Which libraries of boost are needed, can we replace it with standard C/C++


#### NOTES
1. SgProject::SgProject is defined in ROSETTA in [src/ROSETTA/src/support.C]() and [src/ROSETTA/Grammar/Support.code]()