## 2024-07-25
Got prometheus + grafana running on minikube.  It was really easy because of the amazing project called [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus/).  It was almost embarrassingly-simple to set up (at least for initial operation).
```
# clone the git repository 
git clone https://github.com/prometheus-operator/kube-prometheus/ kube-prometheus
cd kube-prometheus

# Start a 1.28 version of k8s with minikube with some specific command-line arguments
minikube delete && minikube start --kubernetes-version=v1.28.0 --memory=5g --bootstrapper=kubeadm --extra-config=kubelet.authentication-token-webhook=true --extra-config=kubelet.authorization-mode=Webhook --extra-config=scheduler.bind-address=0.0.0.0 --extra-config=controller-manager.bind-address=0.0.0.0
# Apply the manifests in a couple of steps to avoid race conditions during startup
kubectl apply --server-side -f manifests/setup
kubectl wait \
	--for condition=Established \
	--all CustomResourceDefinition \
	--namespace=monitoring
kubectl apply -f manifests/
```
Now, in 3 different terminals (or do it in background if you don't care if status messages are interleaved) set up port forwarding.  The address is the external address of my VM so I can use the web browser on my Windows laptop.
```
# grafana username/password is admin/admin
kubectl port-forward -n monitoring --address=192.168.88.130 svc/grafana 3000
kubectl -n monitoring port-forward --address=192.168.88.130 svc/alertmanager-main 9093
kubectl port-forward -n monitoring --address=192.168.88.130 svc/prometheus-k8s 9090
```

    - Note, used 1.28 because the compatibility matrix stopped there.  Will check out 1.29 and maybe 1.30 later.  GKE considers 1.29 the stable release, but you can specify 1.28 too, so if there are compatibility issues either I'll fix them (and contribute changes back to project) or I'll just sit at 1.28

## 2024-07-24
- Took a few hours to get a docker image that runs the selenium scripted tests.  Was not as straightforward as it could have been
  - Started with an Ubuntu image.  Unfortunately, Ubuntu's standard images for chrome-browser use their "snap" feature, which does not play well inside a docker container.  Didn't want to mess with other people's contributed packages.
  - Tried using the selenium/standalone-chrome image.  It had chromium and chromedriver installed in non-standard places.  I struggled some with the Selenium docs to try to point to the right place, and just got frustrated.
  - Turned to debian as an alternative and that finally got me there.  Built the image from debian:bookworm, installed chromium and chrome-driver.  It didn't work initially because the session was running as root.  Google helped me find the arguments `--disable-sandbox` and `--disable-dev-shm-usage`.  Adding these to the chrome options (and changing the browser path from `/usr/bin/chromium-browser` to `/usr/bin/chromium` fixed it all up and it works now.
- Tomorrow I'll start getting Prometheus + Grafana working so I can watch the application with simulated load
- I also want to figure out how to use the Google container registry (gcr.io) instead of the GitHub one (ghcr.io) for build artifacts.  [This documentation](https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling) should help.
- Once I get this working I'll go back to the issue with automatically tagging things in the release* and main branches when a pull request is merged.  Just needed to get away from working with github Actions for a few days since they are so frustrating to debug due to the time it takes for them to run

## 2024-07-23
- Broke out the Selenium scripting into some classes, one for the session with Selenium, one for a session with the application
- Got the tests running both with my Linux machine chromedriver installation and with a docker image `selenium/standalone-chrome` that listens on port 4444 for remote web driver calls
- Want to build an image that includes my tests that I can just drop into a kubernetes install and have it run continuously

## 2024-07-22
- Working on terraform script to create GKE cluster, install app with helm chart, install prometheus and grafana, run load test, then tear everything down.  Taking more detailed notes on [this wiki page](https://github.com/lago-morph/chiller/wiki/Terraform-and-GKE).
  - Useful blog posts 
    - [How to Set Up Prometheus Monitoring on Kubernetes Cluster](https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/)
    - [How To Setup Kube State Metrics on Kubernetes](https://devopscube.com/setup-kube-state-metrics/)
    - [Kubernetes monitoring with Prometheus](https://sysdig.com/blog/kubernetes-monitoring-prometheus/)
  - Github repository for [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus), a set of config files to do something similar, a bit dated
- For later, the [collection of tutorials](https://developer.hashicorp.com/terraform/tutorials/certification-associate-tutorials-003) at Hashicorp recommended for their certification, plus an additional set of [resources to study](https://developer.hashicorp.com/terraform/tutorials/certification-003/associate-study-003) also from Hashicorp
- Also for later, a blog post about [deploying a Kubernetes cluster with Vagrant](https://devopscube.com/kubernetes-cluster-vagrant/).  That's something I explored early on but didn't end up pursuing.  

## 2024-07-21
- Got build and test Action to run on pull request from anything into release* branch and from release* into main.  Lots of fighting with git and dealing with branches getting out of sync between remote and local git repositories.  Turned out it was because I was using squash merges, and that confused things mightily.  Especially when I squash merged main into my release branch.  Learned that I should have used rebase, rather than a merge.
- Trying to figure out tagging and how to automatically tag a release or release candidate.  Haven't quite figured that out yet, especially in regards to having the docker container tagged properly.
  - One approach is to have an Action create a tag when a pull request is merged.  Then another action that, when a tag is created, to build the relevant docker images (again...) with the tag that is assigned.
  - Another approach is for the build_and_test Action to somehow add the hash used to tag the in-progress images created for integration testing.  Then when the pull request is merged, an Action grabs that hash, and adds the appropriate tag to the already-built-and-uploaded images in ghcr.
  - there is a field in the [PullRequest object](https://docs.github.com/en/graphql/reference/objects#pullrequest) called [StatusCheckRollup](https://docs.github.com/en/graphql/reference/objects#statuscheckrollup).  I think I can get the hash of the head commit from this, which should be the hash used to tag the docker images in ghcr.  Going to have to learn more about the GitHub CLI and graphQL to explore this in more depth.
  - I may be able to get this using the WebHook payload object for a [pull request, event closed](https://docs.github.com/en/webhooks/webhook-events-and-payloads?actionType=closed#pull_request).  If the "merged" field is true in the payload, that means the merge was successful on closure (another value means closed without merging).  In the payload, the pull_request.head.sha *may* have the information I need to find the hash used to label the already-built docker containers.  The REST API for a [pull request](https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28) seems to have the same information.  
  - Tried `gh api repos/{owner}/{repo}/pulls/4 | jq . | grep sha | less` from the command line, none of the sha fields matched the builds.  May have to get the IDs of the check runs and go in from there.
  - Looks like when you create a pull request, GitHub behind the scenes creates a merge commit for the purposes of doing things like making sure the merge doesn't have conflicts and (importantly for us) to run the github Actions on.  This commit hash is not referenced anywhere I can easily find.  It is likely I could suss it out by snaking through the check run objects, but that is just... ugh.  May need to just write the hash as a comment into the pull request (which is just a special kind of issue) with some identifying tag or name or something.  Stupid.  Or I can create my own tag, but that also has to be shared somehow.  Also stupid.
  - Ok, will do this.  If the browser test (last of the check runs) passes, will put a comment in the PR with the tag used for the images (e.g., "sha-6181709c58eaa2140249e93b15eef1eb99851c63").  Then when the pull request is closed, will run an action that checks to ensure that merged is true, then if it is fine, create the appropriate github tag on the release branch.  Then go back and look at all comments in reverse datetime order, and the latest one to match the right string (sha-*) I'll say that is the tag that is used in ghcr, and do the things necessary on ghcr to re-tag the images to match the tag I just created on the branch.
- Try making the docker images used in the Actions a bit more optimized - pre-installing selenium and chromium in the browser test image, pre-installing the python packages needed as dependencies in the python runners.
  - Ugh, it looks like I can't do this without creating self-hosted GitHub runners.  I could sort of do this with Dagger.  Will look into that later.
- Created new directory in github repo, "load".  Created some classes to make it easier to navigate the web application with Selenium.  Will be able to use these classes for both load testing and refactoring the browser test currently in the frontend directory.
- TODO for deployment testing
  - build a docker image with load test program (maybe running multiple instances per container, parameterized by an environment variable)
  - look at liveness probes for the Helm config (specifically the postgres instance) so that I can do an automated test there
  - in the templates/test directory of the Helm chart create a load testing pod, run it a specific number of times, verify no errors (logs?)
  - create tf script to instantiate GKE cluster, install Helm chart, check for success of Helm test pod, then tear down and get test log to me somehow
  - create github Action that takes the above tf script, and triggers it on demand using the containers associated with the latest tag in the branch (for release* only)
- TODO for CI
  - Figure out how to, on pull-request merge, automatically create tag in github branch and apply that tag to docker containers built for that pull request.  This is needed both for release* branches and main (though the tag names will be different)
- TODO for load testing
  - Figure out how to extract basic metrics from Prometheus on minikube
  - Figure out how to install Prometheus using tf on a GKE cluster
  - Write tf script that deploys app to new GKE cluster, instantiates n load generators, grabs statistics, then tears it down while delivering test report at end
## 2024-07-19
- Spent a few days starting to write up the blog posts and my job search.  Trying to find a job is soul-crushing.  There has to be a better way.
- Also did some Terraform tutorials.  Did a bunch related to deploying Docker.  Going to do the ones for AWS or GCP now.  Haven't decided which, maybe both.
  - Ended up doing GCP.  Easier than I thought.  Learned a lot.

## 2024-07-15
- Got the shingles vaccine on Friday (7/12).  It clobbered me for a few days.  Back now though.
- Interesting things I ran across today
  - [Oh My zsh](https://github.com/ohmyzsh/ohmyzsh/wiki) - zsh with a bunch of plugins pre-installed
  - [pew](https://github.com/pew-org/pew) - command line tool to manage python virtual environments (much less clunky than the default venv module)
- Need to start writing this stuff up.  Outline for first set of blog posts
  - First post to introduce toy application and basic CI.  Scenario is moving from single developer to multiple developers.  Key points:
    - This series is to demonstrate basic CI/CD - will not address cloud networking, TLS, security hardening (images, external security, intra-cluster security), monitoring/log management, database migration, database scaling, application features (this is a toy), in-depth helm or terraform, managed kubernetes (EKS, GKS, AKS), more advanced use of k8s, application resiliency (chaos engineering), SRE concepts beyond basic SLO
    - Necessity of scripted unit, integration, and system tests
    - Necessity of dev platform for onboarding new developers
    - Protected main and release* branches in git - brief intro to gitops, github recommended flow
    - What is CI/CD(elivery), what tools broadly are available, and that we will use Github Actions
      - There are [many ways](https://martinfowler.com/articles/branching-patterns.html) to do this - we are using one as an example
      - Branching strategy less complicated than [git flow](https://nvie.com/posts/a-successful-git-branching-model/), but has a bit more nuance than [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) ([another explanation of GitHub Flow](https://scottchacon.com/2011/08/31/github-flow/))
    - Use of pull request creation to hook in checks of unit, integration, and system tests
    - Use of pull request approval to build and push tagged version of containers
  - Second post focus on basic CD(elivery) with Helm
    - Helm chart for deploying application
    - Testing chart using testing template on local minikube environment (manual)
    - Automate testing of helm chart and deployment in github action
    - Unit test of helm chart
  - Third post focus on building and tearing down cloud environment
    - Introduce basic terraform script of AWS instance running minikube, use terraform to deploy chart (no publicly-accessible network yet)
    - Manually triggered github Action, if test fails issue created, when issue closed environment automatically torn down
    - Unit test of terraform script
    - Deployment test added
  - Fourth post on simulating many users
    - Create user stimulus "app" as subchart
    - Introduce monitoring and metrics with Prometheus
    - Introduce idea of SLOs and using them to "score" the success of a release
    - Load test added
  - Fifth post on CD(eployment)
    - Section on helm charts for upgrades vs. new installs
    - Use of canary (rolling) deployment while monitoring SLOs
    - Rollback of helm chart deployment
    - Upgrade test added (most recent tagged release in main vs. most recent tagged release candidate in release branch)
  - Sixth post to pull all together
    - Run deployment, load, and upgrade tests as part of creating pull request into main branch
    - Deployment into production environment as part of approving pull request into main branch
    - Summary of CI/CD steps from this and previous posts
    - Possible areas to look at next (refer back to list of things not covered from first post)
- Follow-up series - security
  - Important things I won't cover (but will mention as being important) - trusted base images, application-specific security, code scanning, development standards/best practices, cloud security
  - Basic admin best practices (quote all k8s values, sanitize db queries, sanitize HTML special characters)
  - Namespaces and k8s network policies
  - Basic secrets management with Github Actions variables and k8s secrets (refer to Vault but don't talk about it)
  - OPA for application-level security administration
  - k8s RBAC - infrastructure (terraform, helm) accounts, service accounts
  - Running containers as non-root user
  - Service mesh and mTLS (and how this relates to the above individual practices)

## Tasks to incorporate somewhere
- Update local dev env instructions to remove the old details.  I've added the new Make-based commands, but they are interspersed with all the old cruft.
- Slightly (not too much) enhance the selenium browser tests so they also explore some expected error cases, not just the main successful use case.

## 2024-07-11
- Looked at a few k8s-IoT related things
  - [KubeEdge](https://kubeedge.io/) framework used to connect IoT edge to k8s - used for some huge projects in China, CNCF project
  - [k3s](https://docs.k3s.io/), [MicroK8s](https://microk8s.io/docs) two distributions, can hook up nodes using these to regular k8s clusters 
  - [An article](https://overcast.blog/building-a-kubernetes-native-iot-edge-computing-platform-839ebf7606cd) about hooking up resource-constrained nodes to k8s clusters and installing Istio, Prometheus, Grafana, Fluentd, Elasticsearch, and Kibana 
  - [Shifu](https://github.com/Edgenesis/shifu?tab=readme-ov-file) - a framework where edge nodes connect directly to embedded hardware
- Ran across an [article](https://cloudrumble.net/blog/building-pipelines-dagger) that introduced [Dagger](https://docs.dagger.io/).  Dagger is a way of doing CI/CD pipelines using a docker image on your local workstation (to test them), then easily integrating the same actions into something like GitHub Actions.  Debugging Actions is excruciating because you might have to wait 5 minutes to find out you have a small typo somewhere.
- [viddy](https://github.com/sachaos/viddy), a nicer, more modern tool to "watch" command-line tools
- [k9s](https://github.com/derailed/k9s) - a terminal-based combination monitoring and control panel for k8s cluster 
- [kdash](https://github.com/kdash-rs/kdash) - a terminal-based UI for monitoring a k8s cluster - not sure where the distinction is yet between k9s and kdash
- [kubectl-tree](https://github.com/ahmetb/kubectl-tree?tab=readme-ov-file) a plugin for kubectl that shows things like deployments with their dependent replicasets and pods
- [mirrord](https://github.com/metalbear-co/mirrord) and an [article](https://itnext.io/why-fast-feedback-loops-matter-when-working-with-kubernetes-58b8d2cb8e8e) describing it - run local applications in the context of a remote k8s cluster
- [Hatch](https://hatch.pypa.io/latest/) a CLI for managing python projects (build, test, etc.)
- [Cookiecutter](https://cookiecutter.readthedocs.io/en/stable/) essentially a templating language for Python projects - lots and lots of templates on Github)
- [ttl.sh](https://ttl.sh/) - an anonymous place to store WIP docker images for up to 24 hours - anonymous, no login required
- [just](https://just.systems/man/en/chapter_1.html) - an alternative to Make for working with scripts and command lines, rather than the build orientation that Make has
- [Starship](https://starship.rs/) - a sophisticated prompt for a command line shell that sort of tracks your state in a way that is very compelling to me

## 2024-07-10
- Got helm file working for a clean install with database in the postgres image
  - Still need to add template/tests to ensure install successful
  - Still need to handle upgrade (not database) vs. fresh install
- Discovered the Cloud Posse [SweetOps](https://docs.cloudposse.com/category/fundamentals/) methodology and code.  A lot of things to think about there.
- Ran across an old post about [a manager's schedule vs. a maker's schedule](https://www.paulgraham.com/makersschedule.html).  Very interesting.

Possible next steps
- Application
  - Simulated test users for loading application
- Helm
  - Finish helm chart by adding tests and making it work for an upgrade (not a database-changing upgrade)
  - Figure out how to properly build helm chart (or change db creation approach so it isn't necessary).  It needs to grab schema.sql somehow and needs to install specific image tags depending on what it is being used for (maybe that is an override of the values.yaml file when needed?)
  - Figure out how to build and test helm chart with Github Action and store it in ghcr
  - Learn more about [Helmfile](https://github.com/helmfile/helmfile)
- Terraform
  - Start learning Terraform
  - Get to point where I can deploy a minikube image on GCE and deploy helm file, run helm test, then tear down environment
  - Look at frameworks for Terraform like [Atmos](https://atmos.tools/introduction/) or [Terraspace](https://terraspace.cloud/)
- Documentation
  - Clean up the local Linux dev environment documentation (it has been simplified with the Makefile in the root of the repository)
- Github repo setup
  - Implement protected main and release branches and associated restrictions
  - Integrate the build and test (at least) action into this structure
- Other learning
  - Golang
  - Istio and [Kiali](https://kiali.io/) (GUI)
  - Prometheus
  - Packer/Vagrant
  - Google Cloud basics
  - Argo/CD
  - [Kargo](https://kargo.akuity.io/) (promoting artifacts through different environments)
  - [cert-manager](https://cert-manager.io/)

## 2024-07-09
- Got app running under minikube on linux VM
  - The manifests I used are in /helm/proto.  Create the secret and configmap first, then the rest can be created en-masse.  I put a Makefile with some shortcut commands in that directory just so I could build and tear down the prototype quickly (`make create-all`, `make delete-all`, `make port-forward`, `make test-curl`).
  - To test with browser had to port forward.  Forwarding to 8080 gave strange results - I think there is another docker container running outside of minikube that was confusing things.  Ended up doing `kubectl port-forward service/chiller-frontend --address=192.168.88.130 8081:80`.  That address is the external IP of the VM, so I was able to just point my normal chrome browser at `192.168.88.130:8081/` and browse through the application!
  - Initializing the postgres database was a bit tricky.  But it turns out that if you just put an *.sql file in a certain directory in the image, it will run it, as long as the data directory is empty.  It will be ignored if you hook it up to an existing database (non-empty db files directory), which is exactly the behavior we want.  I created a configmap with the schema.sql file and mounted it into the pod in the right place.  Trying to figure out how to get this into the helm file - will need to have a "build" step I guess where it copies the right version of schema.sql from the api/chiller_api/db directory into the helm chart directory.
  - I could not for the life of me figure out how to get it to pull images from my local docker cache.  I ended up pulling versions with commit hash tags from ghcr.io.  I guess this is OK, as in testing this is how I will do it anyway ("latest" doesn't make much sense for non-production code).
- I need to create a docker image to run the Selenium tests.  Then I can simulate some users.
- Built the api-deployment.yaml template in Helm.  It seems to generate OK.  The rest should be very fast.

## 2024-07-08
- Binge-read the Helm documentation.  Have a pretty good handle on what I need to do there.  It is pretty straightforward.
- [Avionix](https://github.com/zbrookle/avionix?tab=readme-ov-file) is a way of building Helm charts using python.  The advantage is that you can use inheritance to minimize duplication for large projects.  Not necessary for this project, but something to know about for the future.
- Found [helmfile](https://github.com/helmfile/helmfile).  helmfile is a declarative way of stating which helm charts should be installed on a cluster.  Because it works off a single config file, that file can be in git and version controlled.  I will try using this.
- An alternative to helmfile is the [helm chart provider](https://github.com/hashicorp/terraform-provider-helm) for Terraform.  helmfile looks simple to use for development of GH Actions, but long term managing the helm deployments using Terraform might be easier.  I don't know now, will figure it out later.
- Found out you can use any Open Container Interface (OCI) registry to store basically anything.  ghcr is an OCI-compliant registry.  Specifically, it [can be used](https://helm.sh/docs/topics/registries/) for helm charts.
- Opened my [first ever pull request](https://github.com/helmfile/helmfile/pull/1618) for a typo in the README.md file for helmfile.  Exciting!
- Found a GitHub Action [for deploying Minikube](https://github.com/medyagh/setup-minikube).  It also includes building images, so that might shortcut some of the current process with my build and test.
- Created a Makefile in the repository root that automates most of the repetitive developer actions.  There is no dependency analysis here - it is just using Make as a convenient packager for small scripts.  It includes building python packages, docker images, starting and stopping images, initializing the postgres DB schema, and running unit, integration, and browser tests.  Added references to commands in dev environment page.  Need to remove the old stuff though.
- Fixed directory structure wiki page.  It was showing the "new" structure that we agreed on several weeks ago.  But then Marta hasn't worked on the .NET stuff and I haven't migrated the file structure.  So now it has the current structure and the planned structure once we add .NET components into the mix.

## 2024-07-07
- Got most of build and test Action written and lightly tested
  - Manually invoked, so doesn't trigger (or merge release branch into feature branch for testing)
  - Nothing for helm charts
  - Nothing for terraform scripts
- I really don't like that I can't organize actions into subdirectories.  It is very annoying.  I have to have a naming standard for the scripts to organize them, and they are just shown as one long list.  Ugh.
- Marta asked why a pull request into a release branch has to be approved.  Good question, maybe just automatically approve them if build and test action works
- Next up is basic helm chart for new install
- After that a terraform script that spins up a single VM on GCE, installs minikube, deploys the helm chart and runs some tests to make sure it was successful

## 2024-07-06
- Started building Github Actions
  - Main runner that calls others
  - Build all python packages
  - Unit test api services including verifying sql schema
  - Unit test frontend
  - Build api service docker container and upload to ghcr.io
- Still TODO for first iteration (got too late to finish)
  - Integration test api services
  - Integration test frontend with api services
  - Browser test entire system

## 2024-07-05
- Experimented with free tiers of both AWS and Google Compute Engine.  Unfortunately, the free tier instances available on both cannot run minikube, which is what I really need it for right now.  Also the managed Kubernetes services are not part of the free tier on each.  However, Google gives a $300 credit for new users, AND does not charge your credit card if you exceed the $300 (you have to tell them that you are ready to use it as a paid account first).  I was nervous about going to a plan where we actually pay for usage, because I am worried that if there is a bug in my code we could rack up a big bill without intending to.  So long story short, we will use GCE for this project to take advantage of the free credit.
- Also looked at helm charts and what it will take to make one.  Looks like a bit of a learning curve, but not terrible.  Will get to that.

## 2024-07-04
Thinking about how to do CI/CD with actions.  One way as I mentioned below is to have multiple repositories.  The other way is to do it through push/pull-request actions with a path attribute.  Or releases with a branch with wildcard + release.  In the end, here is what I want to happen.
- When anything in the chiller_api branch is changed, run unit and integration tests on chiller_api.  This also takes care of changes to chiller_api/db/schema.sql as we will test that works as part of the integration test.
- When anything in chiller_sdk or chiller_frontend is changed, run unit and integration tests on chiller_frontend.  This should happen after any workflows triggered by the previous condition.
- Only allow chiller-api.yaml changes to come into main with an approved pull request, no push.  This allows the manual process of incorporating the changes (via code gen into a branch then merge to pick up changes) for chiller_sdk and chiller_api.
Maybe need to have several stages.

What is CI/CD in my project?
- CI is doing unit and integration testing of all components when pushed into a "protected" branch
- Unit testing is testing of the code in the component being worked on, with isolation (if desired) from other components in the system.  For instance, we *should* unit test the services by mocking out all the database queries.  Then how do we unit test the queries?
  - Unit testing the database consists of running the schema.sql file against a database container with an empty database directory with psql and doing some test sql queries with psql
  - Unit testing the api service will be done with a live connection to a database.  This is mostly because it would be more painful to mock out the database calls than it is to just spin up a database container, as that comes as an outside component.
  - Unit testing the frontend will have the calls to the sdk functions mocked out (with monkeypatch).
  - Unit testing the SDK generated code is not currently done, and won't be done until the code generator fails me in a way that I think it is necessary
  - Unit testing the chiller_api.yaml OpenAPI spec is done by running the code gen for the sdk and the services and it running without error
  - Unit testing of helm chart is ??
  - Unit testing of deployment script is ??
- Integration testing is looking at code that is at least "one step" away.
  - Integration testing the database is done during unit testing of the api service, so is not an extra step
  - Integration testing the api service is done by calling it using the SDK-generated functions
  - Integration testing the frontend is done by calling it from python with a live service, then also testing it from a browser using Selenium
  - Integration testing of the SDK is done implicitly by the integration tests of the api service and of the frontend
  - Integration testing of the chiller_api.yaml file is done implicitly by using the code generated by it and having the integration tests of the api service and the frontend pass
  - Integration of helm chart is ??
  - Integration testing of deployment script is ??
- CD(elivery) is doing packaging and deployment testing of containers, python packages, helm charts, and documentation
- CD(eployment) is doing deployments into system test environment (automatically) and into production (when release is finalized)

This is the draft of the actual process, which is in the Wiki under CI/CD design.  Also did initial design of the github actions there.

- Also created deployment diagrams to augment instructions in the local linux dev environment page in the wiki.

## 2024-07-03
- Fixed the bug with using chiller-api:8080 as the CHILLER_HOST.  Turns out that if there is a port at the end, the generated sdk code won't properly resolve the hostname.  Fixed by using port 80 for the chiller_api service.
- Got a single browser test running with Selenium.  It is in the browser_tests directory in chiller_frontend.
- Figured out how I'm going to handle releases and such.  Will use feature branches, release version target branches, pull requests into main. 
 Will create several new repositories, one for each package to make automating the unit and integration tests a lot easier.
  - chiller-api-def - for the OpenAPI 3 spec file for the api
  - chiller-sdk-python - for the sdk files.  Move the sdk integration tests into chiller-api-python
  - chiller-api-python - python implementation of the api services
  - chiller-frontend-python - front-end implemented in python
  - chiller-helm - helm chart for chiller deployment - automated deployment testing on k8s on minikube and on cloud service
  - chiller-deploy - terraform development, used by helm testing, home for input files defining a deployment used to customize helm chart generation, manually triggered GH actions for pushing to cloud

## 2024-07-02
- Figured out how to run PostgreSQL in a container, generate a secret password, etc.
- Started to modify the chiller_api component to use PostgreSQL instead of SQLite3.  Got schema modified, modified the SQL queries.  Still need to get the database connections working and adding/dropping temporary database instances during unit testing.  No testing done yet.
- Got database working
- Got docker container for chiller_api working
- Docker container for chiller_frontend works if I pass a CHILLER_HOST value that is numeric, e.g., CHILLER_HOST=172.19.0.3:8080.  But if I use a docker container name, it doesn't work.  So  CHILLER_HOST='chiller-api:8080' doesn't work.  If I exec into the running chiller-frontend container, I can do things like `curl chiller-api:8080/movies/list/1` and I get the expected response.  Bizarre.  This works:  curl $CHILLER_HOST/movies/list/1.  echo $CHILLER_HOST gives chiller-api:8080.  This behavior happens with both flask dev server and gunicorn.  It is something in the chiller_api_client processing somewhere.
- Idea before going to bed - listen on port 80 in the chiller_api service, and give a hostname without a port in the CHILLER_HOST variable.  Maybe it won't be an issue to look up the host if it doesn't have the port glommed on to the end of it.


## 2024-07-01
- Created python packages and tested them for chiller_api, chiller_api_client, and chiller_frontend.  Updated the dev env wiki page to document how they are created and how to test the package installs properly.
- Created a basic GitHub action which packages all three components and uploads them to temporary storage (have to go into the github action run record and get the zip file).

## 2024-06-30
- Got frontend integration tests working.  Now service unit tests, sdk integration tests, and frontend unit and integration tests are all working.

## 2024-06-29
Brainstorming tasks and next steps
- [x] automated integration test for frontend (start with logic from SDK integration test)
- come up with automated component intended to provide load from simulated users (integrates with frontend at http request level)
  - Some tool possibilities - [JMeter](https://jmeter.apache.org/) (resource-heavy Java tool with lots of features), [Taurus](https://gettaurus.org/) tests defined using yaml, [k6](https://k6.io/) uses JavaScript for test definition, [Locust](https://locust.io/) which uses python to define test scripts - "known for its simplicity", Wrk uses Lua, command-line focused, vegeta uses Go, command-line focus, [Selenium](https://www.selenium.dev/) 
  - [Here is a nice list with good pros/cons](https://www.loadview-testing.com/blog/best-open-source-load-testing-tools/)
- add separate database component (for now manage access secrets in very very insecure way)
  - postgres or mysql docker container
  - appropriate scripts for initializing db
- document application in form of PPT presentation - intended to be start of tutorial/documentation for portfolio application
- packaging for application (sdk, service, frontend)
  - [x] set up package creation procedure make sure versions are rational
  - set up way of hosting packages once built (e.g., github pages)
- figure out procedure for executing already-written tests using github actions - don't tie it to repo events yet, just manually-triggered
- figure out secrets management for DB (probably use github action variable)
- figure out and test k8s deployment process
  - generating various k8s configurations
  - packaging as a helm chart and test with minikube

## 2024-06-28
Current status:
- backend services unit tested
- SDK code integration tested with services
- frontend code written and unit tested
- documented [[Linux local development platform | Linux local development platform]]
- started working on defining artifacts and execution environments (currently in [[Testing and Execution Environments|Testing and Execution Environments]] - needs to be refactored)

Have been working but not updating this page.  Copying stuff I've done from past entry.
- [x] create and get running real unit tests for API layer 
  - lean on Flask [tutorial section on unit tests](https://flask.palletsprojects.com/en/3.0.x/tutorial/tests/)
  - use local .ini files for data storage
- [ ] ~~Write real unit tests for SDK~~
  - The SDK code is generated by swagger codegen.  I haven't touched the code, and will only do unit tests if I find bugs and have to fix them.
- [x] Create SDK integration tests that work with live API code (requires environment variable to specify API URL root)
- [x] Document local development platform
  - run in directory parallel to git working directory
  - Do I want to try to use codespaces?
  - Document the codegen process somewhere other than this blog


## 2024-06-24.02
Added a flow diagram to the wiki page on application design.  Using [Mermaid](https://mermaid.js.org/syntax/flowchart.html), which is integrated into the GitHub wiki rendering software.

Goals for today:
- [x] Run chiller_api spec through OpenAPI linter to see if there are simple changes to make now before really getting into things
  - It seems that there are a few [problems](https://ratemyopenapi.com/report/c9fda67a-49a4-4849-8b87-7bdbe50509c1) after running it through [RateMyOpenAPI](https://ratemyopenapi.com/)
    1. I do not specify a server for my API.  Not quite sure how I should do that, as the API will be private and not accessible from outside the cluster the application is deployed to.  Maybe this has another use?
    2. I am using path arguments during a POST operation (/movies/add).  I should change the schema for the POST to be a compound document that includes both a user object and a movie object.  But I'm not going to do that right now.
    3. There is no default security defined.  This will get filled out later, when I add OAuth for user authentication, and JWT + [Open Policy Agent](https://github.com/open-policy-agent/opa) for user authorization within the application
- [x] Get python-flask code generated for the API layer into github repo
  - [x] get repo checked out and set up authentication tokens
  - [x] make sure unit tests run (with nothing in them)
  - I had to do several things:
    1. Edit requirements.txt so the connection package would be less than 3.0.  First line changed to connexion >= 2.6.0, < 3.0
    2. Both chiller_api/\_\_init\_\_.py and chiller_api/controllers/\_\_init\_\_.py had null characters and nothing else.  Had to delete those
    3. Ensure flask testing version ==0.8.1 in requirements.txt
    4. Ensure jsonschema < 4.18 (forced deprication of one of the methods)
    5. Found a bug in the code generation.  I used "UserID" as a parameter for the movies api calls.  In generating the code in the api controller, it changes that to "user_id".  In generating code for the test cases, it leaves it as "UserID" in one place, and changes it to "user_id" in another.
- [x] Generate Python SDK from openapi spec and get into git repo
  - [x] Make sure SDK unit tests work (with nothing in them)
  - These just worked first time.  I guess the python code generator is maintained more than the python-flask one.
- [x] Decide on and document repository directory structure

## 2024-06-24.01
Some fun tools I want to investigate (all from the [OpenAPI Tools](https://openapi.tools/) site)
- [Mayhem](https://www.mayhem.security/api-security) takes an OpenAPI spec file and generates a stream of randomly-generated API calls.  I guess this is for fuzz testing the API.  Can use it to get some nice sample transactions for unit testing I suppose.  Exercises error handing and validation.
- [RateMyOpenAPI](https://ratemyopenapi.com/) I guess evaluates the API file?
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) generates Go servers and clients from an OpenAPI spec
- [Huma](https://huma.rocks/) a Go microframework
- [Fuego](https://go-fuego.github.io/fuego/docs/) another Go framework

## 2024-06-23
While Marta is working on updating her knowledge on creating micro services with C#, I am going to create a very minimal web application using Python and Flask.

First, I created an OpenAPI 3 definition of the API we will use.  This was kind of an adventure because I was simultaneously learning the [OpenAPI spec](https://swagger.io/specification/) and trying to figure out how to use different graphical editors.  I browsed through [the list here](https://openapi.tools/#gui-editors) and used the first one I could understand and seemed to provide valid output.  I ended up doing a lot of work using a free account at [APIGit](https://apigit.com/) ([link to private repository](https://app.apigit.com/repository/jonathan/chiller)).  Unfortunately I can't make a free repository public.  Going forward I'll probably just edit the OpenAPI spec by hand and verify it using the online Swagger editor.  The online swagger doesn't do a very good job of creating new OpenAPI spec.  However it works well for finding errors in an already-written spec and telling you how to fix them.  There are a couple of versions.  [This is the stable version](https://editor.swagger.io/), and [this is the "next" version](https://editor-next.swagger.io/).  I used the stable version today, but may play around with the other one.  If I actually do much work with OpenAPI I will find a better solution than copying and pasting into various online editors.  I'll probably also convert it to JSON, since I hate the errors that come with a space being in the wrong place in yaml.

After cleaning the code up that came out of APIGit, I used the [Swagger code generator (V3)](https://github.com/swagger-api/swagger-codegen/tree/3.0.0) to generate server stubs for python-flask.  For future reference the full command line I used was
```
docker run --rm -v ${PWD}:/local swaggerapi/swagger-codegen-cli-v3 generate \
    -i https://raw.githubusercontent.com/lago-morph/chiller/main/chiller_api.yaml \
    -l python-flask \
    -o /local/out2/python-flask \
    -DpackageName=chiller_api
```
That exact command line may not work going forward because I'll probably move the OpenAPI reference file, and convert it to JSON.  So the -i argument will change.

This seemed to do a pretty good job of generating basic stubs - now I just need to figure out how to get it to run locally, make appropriate unit tests (that will fail), then fill in the guts of the program.  For now I'll just store the data in some .ini files created locally to the api controllers.  Want to get it working on my local machine before I think about deployment in other environments.  Will add a MySQL (or something) data store that will be accessed via a network call later.

The next step would be to write the pages that serve as the front end.  I'll probably just adapt the Flask [tutorial application](https://flask.palletsprojects.com/en/3.0.x/tutorial/) (and its [unit tests](https://flask.palletsprojects.com/en/3.0.x/tutorial/tests/)) for that, and use a python client SDK generated from swagger codegen.  It takes care of all the conversions between Python and JSON for the front end.