# OpenRiti Platform Provisioner

OpenRiti Platform Provisioner explores how Crossplane can automate OpenRiti deployments. The first target is a single Azure Kubernetes Service (AKS) cluster with PostgreSQL and Key Vault.

**Status** — The [project proposal](docs/proposal.md) is open for discussion. This repository contains the design and experiment plan. There are no installable manifests yet.

## Current focus

Can an operator replace an OpenRiti installation while keeping its database and vault intact? The [Azure feasibility checklist](docs/feasibility.md) outlines how to test this with two different Crossplane resource models.

## Contributing

Review the [open issues](https://github.com/Yohansenanayake/openriti-provisioner/issues) and [contribution guide](CONTRIBUTING.md). To help with the first milestone, share a deployment dependency or provider limitation in [issue #1](https://github.com/Yohansenanayake/openriti-provisioner/issues/1).
