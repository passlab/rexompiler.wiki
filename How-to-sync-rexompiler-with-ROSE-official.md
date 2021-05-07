
## Sync and merge methods: 
The approach is by merging a latest rexompiler branch to the ROSE/develop branch, then manually
fix files that have conflicts. This is normally done in two steps of two commits: the first commit deletes those files that
we do not use for creating REX compiler, and adds new files for REX. The
second commit modify the files that are conflict and need to be resolved.

## Sync Logs: 
2021, October 28: https://github.com/passlab/rexompiler/commit/c63cdfe79ab762c1b8a2ac572fba404bc4df843f
