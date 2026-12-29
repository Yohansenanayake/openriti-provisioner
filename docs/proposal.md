# OpenRiti Platform Provisioner

**Community project proposal · Draft for discussion**

Deploying OpenRiti involves coordinating cloud infrastructure, database access, secrets, Helm releases and plane registration. When a team repeats that work for another environment, it must also reproduce the dependencies between those steps.

This project proposes to investigate how much of that work can be automated with Crossplane. An existing single-cluster Azure deployment with PostgreSQL and Key Vault provides a working reference for the first prototype.

## Intended users

| User | What they need |
| --- | --- |
| Platform engineers setting up OpenRiti | Reproduce a working environment without manually configuring each cloud service and OpenRiti plane. |
| SREs and cluster administrators | Identify failed dependencies, retry changes safely and protect persistent data during upgrades or teardown. |
| OpenRiti contributors | Create isolated environments to test installation changes and compare deployment topologies. |

## Main goals

- **Make deployments repeatable.** Capture infrastructure requirements, installation steps and configuration in version control.
- **Simplify maintenance.** Expose what failed and why, and allow operators to recover without rebuilding healthy resources.
- **Support different topologies.** Start with one Azure cluster and evaluate which parts can be reused when a data plane moves to a second cluster.

## Proposed architecture

The prototype would run Crossplane on a separate management cluster. Engineers would submit configuration through `kubectl` or GitOps. The initial scope excludes a dedicated UI and Rancher integration.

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

**The resource model is open.** The prototype should compare a single platform resource with separate resources for infrastructure and OpenRiti installations. A key test is whether an operator can replace an installation while retaining its database and vault. The team should also verify whether existing providers can coordinate cluster access, secret delivery and plane registration before introducing custom controller code.

## Proposed milestones

| Milestone | Evidence of completion |
| --- | --- |
| 1. [Assess feasibility](feasibility.md) | Map dependencies in the reference deployment, identify provider gaps and compare resource models. |
| 2. Reproduce the Azure deployment | Provision fresh AKS, PostgreSQL and Key Vault resources, install OpenRiti and reach a sample workload over HTTPS. Record manual steps. |
| 3. Test lifecycle operations | Rotate a credential, resume an interrupted installation without duplicating resources and verify database retention during teardown. |
| 4. Evaluate a hybrid topology | Register a data plane on a second AKS cluster, deploy a workload there and document which configuration carried over. |

We'll consider other clouds after validating the Azure design.

## References

- [OpenRiti deployment topologies](https://openriti.dev/docs/platform-engineer-guide/deployment-topology/)
- [Crossplane composite resources](https://docs.crossplane.io/latest/composition/composite-resources/)
