---
name: Release
about: Coordinate a provisioner release.
title: "Release: v<MAJOR>.<MINOR>.<PATCH>"
labels: "Type/Release"
---

## Preparation

- [ ] Identify the target commit and review changes since the previous release.
- [ ] Record tested OpenRiti, Kubernetes, Crossplane and provider versions.
- [ ] Document breaking changes, migration steps and rollback options.

## Verification

- [ ] Verify a fresh installation and sample workload over HTTPS.
- [ ] Test upgrade and recovery in a disposable environment.
- [ ] Confirm installation teardown preserves the database and vault.
- [ ] Clean up test resources and record any limitations.

## Publication

- [ ] Review release notes and installation instructions.
- [ ] Publish the tag and GitHub release, then link the release here.
