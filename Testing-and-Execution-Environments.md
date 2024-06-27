Types of testing and the environments required

dev or github single VM back-end unit testing (local db) - unit
use pyunit with testing simulation

dev or github single VM front-end unit testing (api mocked) - unit
use pyunit with testing simulation

dev or github single VM integration testing (fe, be, separate SQL, on VM) - end-to-end integration testing
use built-in exec environment
use separate process for DB (postgres)

single-vm github hosted mini-kube k8s integration testing - k8s deployment (helm charts, application secrets)
gunicorn for flask, nginx for reverse proxy
github actions variables for application secrets
kapitan for configuration management (what alternatives are there? kpt?)

container images, vm images
packer
vagrant
docker

EC2 unmanaged k8s deployment (terraform, external secrets (e.g., AWS), dynamic secrets - tokens/certs for authn)
EKS - load testing - horizontal scaling
EKS - chaos testing - resilience
EKS - man-in-the-middle security testing (network policies, authz policies, TLS, service mesh)
Open Policy Agent, Istio (maybe), Authnz (maybe)

EKS - poduction support testing - observability, logging, OAuth providers
fluentd for logging
Prometheus for observability

EKS - deployment testing - upgrade to live system, backups, recovery, rollback, batch maintenance (e.g., dealing with inactive users, archiving data)
EKS - production (not necessarily "the" production, just one set up that way)
