# Azure feasibility checklist

The following dependencies are hypotheses to check against the reference deployment. All checks are pending. Record the actual order, provider versions, resource kinds and observed readiness conditions as you verify each step.

| Step | Dependency to verify | Evidence to collect |
| --- | --- | --- |
| Create AKS | Management cluster has Azure permissions and network access | Cluster becomes ready and the management cluster can reach its API |
| Connect providers | Helm and Kubernetes providers receive target cluster access | Both can reconcile a test resource after credentials change |
| Prepare PostgreSQL | Database, roles and network rules allow application access | A pod can connect with the intended role |
| Deliver secrets | Workload identity and vault access are configured | A workload reads a test secret and picks up a rotated value |
| Install planes | Chart prerequisites, database access and secrets are ready | Releases converge after a dependency is temporarily unavailable |
| Register a plane | Control plane is reachable and registration credentials are available | Reconciliation leaves exactly one healthy registration |
| Verify routing | Ingress, DNS and TLS are ready | An HTTPS request returns the expected sample response |

## Compare ownership models

Run the same replacement test for both designs in a disposable environment.

| Candidate | Potential benefit | Question to resolve |
| --- | --- | --- |
| One platform resource | One request describes the environment | Can operators replace only the installation without deleting persistent children? |
| Separate infrastructure and installation resources | Infrastructure can outlive an installation | How does the installation report missing or stale infrastructure references? |

1. Create a test database row and a test vault secret. Record the database and vault identities privately.
2. Interrupt installation before registration completes. Capture the reported failure and retry after restoring the dependency.
3. Check for duplicate resources and registrations. Replace the installation while leaving infrastructure in place.
4. Verify the same database and vault remain, the row is readable and the new installation can access the secret. Confirm HTTPS still works.
5. Document the explicit cleanup procedure separately from installation teardown. Remove disposable resources and verify no unexpected billable resources remain.

## Record a decision

For each gap, link a minimal reproduction, the expected and observed behavior, and any manual workaround. Identify what existing providers can handle before proposing controller code. Recommend a resource model based on retention, failure visibility and recovery effort. Mark untested assumptions explicitly.
