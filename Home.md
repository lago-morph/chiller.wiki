Welcome to the wiki for brainstorming about Let's Watch.

Let's Watch is a "toy" project for the husband and wife team of J and M to learn about modern cloud-based application architecture based on microservices.

J is a system administrator making a transition to cloud-native runtime environments.  M is a C# programmer wanting to learn more about .NET v8, the Blazor web page framework, and using containers for application deployment.

Together we will build a small application that allows our friends and family to list the movies and TV shows they are interested in watching, with the goal of finding others in the group that may want to watch them together.

J's goals are:
- In general, create an idealized cloud-native, K8s-based development and execution environment using modern tools
- Learn [Terraform](https://www.terraform.io/) for infrastructure deployment for dev, test, and prod environments.  Objective is an immutable infrastructure, so *avoid* tools like Ansible and prefer rebuilding the infrastructure (VM images and containers) rather than updating underlying software
- Learn about CI/CD with [GitHub Actions](https://docs.github.com/en/actions) (with a possible venture into [Argo CD](https://argoproj.github.io/cd/))
- Learn how to create [Helm](https://helm.sh/) charts for packaging applications to deploy software on a Kubernetes cluster (both for CI tests and production deployments)
- Learn to use [Packer](https://www.packer.io/) for creating VM images from distribution install media and [Vagrant](https://www.vagrantup.com/) for customizing them (mostly to de-mystify the idea of base images/containers that are magically supplied by others)
- Learn to use [Vault](https://www.hashicorp.com/products/vault) for secrets management (because it is important to separate management of secrets from code)
- Explore various ways of managing security policy outside of code (e.g., [JSON Web Tokens](https://en.wikipedia.org/wiki/JSON_Web_Token), [Istio](https://istio.io/latest/about/service-mesh/) service mesh for hardening intra-cluster security in k8s, maybe [Open Policy Agent](https://github.com/open-policy-agent/opa) or [Keycloak](https://github.com/keycloak/keycloak) for policy management and user permissions)
- [Microcks](https://microcks.io/) for helping with automated integration tests during CI, [https://swagger.io/](Swagger) for defining service API
- Become comfortable with at least one cloud provider using their free tier (probably AWS or Google)


