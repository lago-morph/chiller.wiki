When working on a project, there are several branches:
main - protected branch, corresponds to most recent release of code.  Can only be modified by github release process and CD(eployment) process
release-a.b.c - branch for the projected upcoming release, must go through pull request and CI/CD(elivery) process for code to be merged
feature releases - anything not named main or release-* - ephemeral, deleted after merging

any push or pull request into a release-a.b.c triggers the CI/CD cycle
a merge from a release branch into the main branch must be accompanied by a github release, and main must then be tagged with the release version
If there are multiple concurrent releases being worked on, then it is a good idea for a "later" release to merge in changes from main as the earlier releases come out

A github draft release creates a system test environment based on the release branch.  Somehow need to get this automatically updated as code merged into release branch.
A github final release automatically deploys into production.
