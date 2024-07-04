When working on a project, there are several branches:
main - protected branch, corresponds to most recent release of code.  Can only be modified by github release process and CD(eployment) process
release-a.b.c - branch for the projected upcoming release, must go through pull request and CI/CD(elivery) process for code to be merged
feature releases - anything not named main or release-* - ephemeral, deleted after merging

any push or pull request into a release-a.b.c triggers the CI/CD cycle
a merge from a release branch into the main branch must be accompanied by a github release, and main must then be tagged with the release version
If there are multiple concurrent releases being worked on, then it is a good idea for a "later" release to merge in changes from main as the earlier releases come out

A github draft release creates a system test environment based on the release branch.  Somehow need to get this automatically updated as code merged into release branch.
A github final release automatically deploys into production.


## Example
We start by creating branch release-1.0.0 from main.  We update the readme and some other files, and commit it as a starting point for development.

### Development commences
Two different developers are working on features for this release.  Then branch off the release branch, and start making changes


```mermaid
---
config:
  gitGraph:
    parallelCommits: true
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   branch my-feature-2
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout my-feature-2
   commit id: "[3] bf42"
   commit id: "[4] 7128"
```

### Feature merged into release branch
One of the developers finishes their feature, and issues a pull request into the release branch.  This triggers the CI process through integration testing and package/container creation.  If those checks are good, and the pull request is approved, it is merged into the release branch and the feature branch is deleted.  The CD artifacts are then published with the tags assigned to this merge, including a "latest" tag.

```mermaid
---
config:
  gitGraph:
    parallelCommits: true
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   branch my-feature-2
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout my-feature-2
   commit id: "[3] bf42"
   commit id: "[4] 7128"
   checkout release-1.0.0
   merge my-feature-2 tag: "RC-1.0.0-123 and LATEST" id: "PULL F1"
```

### The my-feature-2 branch is now deleted


```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout release-1.0.0
   commit tag: "RC-1.0.0-123 and LATEST" id: "PULL F1"
```

### Continued development
If needed, the other developer merges the updated release branch into their feature branch and continues working.



```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout release-1.0.0
   commit tag: "RC-1.0.0-123 and LATEST" id: "PULL F1"
   checkout my-feature-1
   merge release-1.0.0
   commit id: "[5] d3d6"
```



### Second feature merged
The process repeats for the other feature.  A pull request is started, the CI process runs, and if the PR is approved, it is merged.  CD artifacts are then released, and the new artifacts take over the tag "latest" on the branch.



```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout release-1.0.0
   commit tag: "RC-1.0.0-123" id: "PULL F1"
   checkout my-feature-1
   merge release-1.0.0
   commit id: "[5] d3d6"
   checkout release-1.0.0
   merge my-feature-1 tag: "RC-1.0.0-654 and LATEST" id: "PULL F2"
```
### The feature-1 branch can now be deleted

```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   commit tag: "RC-1.0.0-123" id: "PULL F1"
   commit tag: "RC-1.0.0-654 and LATEST" id: "PULL F2"
```

### On-demand system test environment
At any time, a github action can be triggered to do deployment testing into a system testing environment (into brand new, install past version then upgrade, brand new with load testing).

### Pull request into main
A pull request is created into main using the tag for a release candidate.  This triggers deployment tests (into new environment, install previous version then upgrade, brand new with load testing) which must pass before the pull request can be approved.

### The release is finalized
The pull request into main is approved, triggering automatic deployment into production.  If the automatic deployment fails, it is rolled back, an issue is created, and the merge is rolled back.  If automatic deployment succeeds, the release branch is deleted.

```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   commit tag: "RC-1.0.0-123" id: "PULL F1"
   commit tag: "RC-1.0.0-654 and LATEST" id: "PULL F2"
   checkout main
   merge release-1.0.0 tag: "1.0.0" type: HIGHLIGHT id: "RELEASE 1.0.0"
```

### The release-1.0.0 branch can now be deleted

```mermaid
---
config:
  gitGraph:
    parallelCommits: false
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   commit tag: "1.0.0" type: HIGHLIGHT id: "RELEASE 1.0.0"
```


### Full process with all branches

```mermaid
---
config:
  gitGraph:
    parallelCommits: true
---
gitGraph
   commit tag: "0.9.0" id: "[0] 3f9c"
   branch release-1.0.0
   checkout release-1.0.0
   commit id: "[1] f4bd"
   branch my-feature-1
   branch my-feature-2
   checkout my-feature-1
   commit id: "[2] 12bc"
   checkout my-feature-2
   commit id: "[3] bf42"
   commit id: "[4] 7128"
   checkout release-1.0.0
   merge my-feature-2 tag: "RC-1.0.0-123" id: "PULL F1"
   checkout my-feature-1
   merge release-1.0.0
   commit id: "[5] d3d6"
   checkout release-1.0.0
   merge my-feature-1 tag: "RC-1.0.0-654 and LATEST" id: "PULL F2"
   checkout main
   merge release-1.0.0 tag: "1.0.0" type: HIGHLIGHT id: "RELEASE 1.0.0"
```
