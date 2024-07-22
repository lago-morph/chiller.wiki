- Broadly following the Hasicorp [GKE tutorial](https://developer.hashicorp.com/terraform/tutorials/kubernetes/gke)
  - Also used [another tutorial](https://devopscube.com/setup-kubernetes-cluster-google-cloud/) on devopscube 
  - Terraform's Google Cloud provider [GKE documentation](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster)
  - The gcloud [CLI cheat sheet](https://cloud.google.com/sdk/docs/cheatsheet) was very helpful
- Start with the [tutorial files](https://github.com/hashicorp/learn-terraform-provision-gke-cluster) from Hashicorp.
- Created a project (chiller-load-test) using the gcloud [manage resources console](https://console.cloud.google.com/cloud-resource-manager?hl=en).
- Chose the e2-medium instance to use.  2 vCPU, 4GB memory.
- I *should* create a service account with [gcloud iam service-accounts create](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/create) and [gcloud iam service-accounts keys create](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/create).  I will get things working with my admin account, then modify later.  I would never do this with a read gcloud account - but I'm doing a tutorial (and modifying for other uses) on a free-tier account without billing activated, so my security posture can be a little relaxed.
- Enabled three APIs on the project.  Compute Engine, Kubernetes Engine, and Service Usage.  A bunch of other APIs I guess were enabled by default (can see them [here](https://console.cloud.google.com/apis/dashboard?project=chiller-load-test))

