# OpenRiti Platform Provisioner

**Community proposal · Draft for discussion**

Can Crossplane reproduce an OpenRiti environment and help operators recover when an installation fails? This project starts with a working single-cluster Azure deployment that uses PostgreSQL and Key Vault. The first prototype will test how much of that deployment Crossplane can automate.

This repository currently contains the design and experiment plan. There are no installable manifests yet.

## Who it's for

- **Platform engineers** need to reproduce cloud services and OpenRiti planes from version-controlled configuration.
- **SREs and cluster administrators** need to identify failed dependencies, retry safely and protect persistent data during upgrades and teardown.
- **OpenRiti contributors** need isolated environments to test installation changes and compare topologies.

## Proposed architecture

Engineers submit configuration through kubectl or GitOps. Crossplane runs on a separate management cluster. A dedicated UI and Rancher integration are outside the initial scope.

```mermaid
flowchart TD
    Input["kubectl or GitOps"] --> CP["Crossplane on a management cluster"]
    CP --> Azure["Azure provider"]
    CP --> Deploy["Helm and Kubernetes providers"]
    Azure -->|Provision| AKS["AKS cluster"]
    Azure -->|Provision| Services["Azure Database for PostgreSQL and Key Vault"]
    Deploy -->|Install and configure| OR["OpenRiti planes on AKS"]
    AKS -->|Hosts| OR
    OR -->|Database and secret access| Services
```

The key design question is whether an operator can replace an installation while retaining its database and vault. We'll compare a single platform resource with separate infrastructure and installation resources. We'll test existing providers for cluster access, secret delivery and plane registration before considering a custom controller.

## Milestones

| Milestone | Evidence of completion |
| --- | --- |
| 1. [Assess feasibility](docs/feasibility.md) | Map dependencies in the reference deployment, identify provider gaps and compare resource models. |
| 2. Reproduce the Azure deployment | Provision fresh AKS, PostgreSQL and Key Vault resources, install OpenRiti and reach a sample workload over HTTPS. Record manual steps. |
| 3. Test lifecycle operations | Rotate a credential, resume an interrupted installation without duplicating resources and verify database retention during teardown. |
| 4. Evaluate a hybrid topology | Register a data plane on a second AKS cluster, deploy a workload there and document which configuration carried over. |

We'll consider other clouds after validating the Azure design.

## Get involved

Start with the [feasibility checklist](docs/feasibility.md) and [contribution guide](CONTRIBUTING.md). Design feedback and reproducible experiments are welcome.

## References

- [OpenRiti deployment topologies](https://openriti.dev/docs/platform-engineer-guide/deployment-topology/)
- [Crossplane composite resources](https://docs.crossplane.io/latest/composition/composite-resources/)
