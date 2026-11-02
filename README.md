# Portafuse GitOps

Desired Kubernetes deployment configuration for Portafuse.

## Directories

- applications: Argo CD application definitions
- charts/portafuse: Application Helm chart
- environments/dev: Development values
- environments/prod: Production values

Deployment manifests will be added during the EKS deployment stage.
Store secret references here, never plaintext secret values.
