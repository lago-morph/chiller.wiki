- Broadly following the Hashicorp [GKE tutorial](https://developer.hashicorp.com/terraform/tutorials/kubernetes/gke)
  - Also used [another tutorial](https://devopscube.com/setup-kubernetes-cluster-google-cloud/) on devopscube 
  - Terraform's Google Cloud provider [GKE documentation](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster)
  - The gcloud [CLI cheat sheet](https://cloud.google.com/sdk/docs/cheatsheet) was very helpful
- Start with the [tutorial files](https://github.com/hashicorp/learn-terraform-provision-gke-cluster) from Hashicorp.
- Created a project (chiller-load-test) using the gcloud [manage resources console](https://console.cloud.google.com/cloud-resource-manager?hl=en).
- Chose the e2-medium instance to use.  2 vCPU, 4GB memory.
- I *should* create a service account with [gcloud iam service-accounts create](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/create) and [gcloud iam service-accounts keys create](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/create).  I will get things working with my admin account, then modify later.  I would never do this with a read gcloud account - but I'm doing a tutorial (and modifying for other uses) on a free-tier account without billing activated, so my security posture can be a little relaxed.
- Enabled three APIs on the project.  Compute Engine, Kubernetes Engine, and Service Usage.  A bunch of other APIs I guess were enabled by default (can see them [here](https://console.cloud.google.com/apis/dashboard?project=chiller-load-test))
- Set the gcloud project (and quota-project) with `gcloud config set project chiller-load-test` and `gcloud auth application-default set-quota-project chiller-load-test`.
- `terraform apply` to set up initial GKE cluster.  This takes a while (10 minutes)
  - Had do edit gke.tf to set the proper version prefix for the Kubernetes version.  It looks like Google considers Kubernetes 1.29.x to be "stable", and you have to go to the "rapid" release channel to get 1.30.x.  I'll stick to 1.29.x for now, as there are no particular features I need from 1.30.
  - Had to add a variable, "zone".  I want a zonal cluster (all nodes in one gcloud zone), but some resources are based on regions.  So add another tf variable for this
- I need to import credentials so I can use `kubectl` on my local machine.  This also demonstrates using the terraform outputs as inputs to another command, which I quite like.  
  - First, the terraform outputs have to be modified to add the zone variable that I defined above.  Do that and run `terraform apply` again (won't take 10 minutes this time I hope)
  - Then, use the modified (using zone instead of region) command from the tutorial, run `gcloud container clusters get-credentials $(terraform output -raw kubernetes_cluster_name) --zone $(terraform output -raw zone)`


