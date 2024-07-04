When working on a project, there are several branches:
main - protected branch, corresponds to most recent release of code.  Can only be modified by github release process and CD(eployment) process
release-a.b.c - branch for the projected upcoming release, must go through pull request and CI/CD(elivery) process for code to be merged
feature releases - anything not named main or release-* - ephemeral, deleted after merging

any push or pull request into a release-a.b.c triggers the CI/CD cycle
a merge from a release branch into the main branch must be accompanied by a github release, and main must then be tagged with the release version
If there are multiple concurrent releases being worked on, then it is a good idea for a "later" release to merge in changes from main as the earlier releases come out

A github draft release creates a system test environment based on the release branch.  Somehow need to get this automatically updated as code merged into release branch.
A github final release automatically deploys into production.

```mermaid
---
title: Example CI/CD
---
gitGraph
   commit tag: "0.9.0"
   branch release-1.0.0
   checkout release-1.0.0
   commit
   branch my-feature-1
   branch my-feature-2
   checkout my-feature-1
   commit
   commit
   checkout my-feature-2
   commit
   checkout release-1.0.0
   merge my-feature-2 tag: "RC-1.0.0-1"
   checkout my-feature-1
   merge release-1.0.0
   commit
   checkout release-1.0.0
   merge my-feature-1 tag: "RC-1.0.0-2"
   commit
   checkout main
   merge release-1.0.0 tag: "1.0.0"
   commit
   commit
```
