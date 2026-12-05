# Maya completion roadmap

This roadmap separates code that exists in the v0.16.2 package from capabilities that still need runtime proof or implementation.

## Gate 0 — Repository integrity

- [ ] Import v0.16.2 source tree to a feature branch.
- [ ] Verify the imported tree against the supplied archive.
- [ ] Confirm no secret or personal data is tracked.
- [ ] Review package manifests, migrations and workflow permissions.
- [ ] Open a pull request; do not force-push or replace main history.

## Gate 1 — Backend and database

- [ ] Run the complete backend test suite.
- [ ] Run all migrations from an empty PostgreSQL 16 database.
- [ ] Verify tenant isolation and row-level security with cross-tenant negative tests.
- [ ] Verify audit-log immutability and approval boundaries.
- [ ] Test Emergency Stop before worker claim, during processing and before external effects.
- [ ] Verify backups and a restore procedure.

## Gate 2 — Execution isolation and workforce

- [ ] Deploy a separate sandbox runner; do not mount the host Docker socket into the API container.
- [ ] Verify network denial, resource limits, pinned images, cleanup and timeout behavior.
- [ ] Give each specialist an explicit identity/configuration, budget and permission scope.
- [ ] Verify persistent memory is tenant-scoped, bounded and treated as untrusted input.
- [ ] Add worker crash recovery, lease expiry and idempotency tests.

## Gate 3 — Digital operations

- [ ] Build website edit → test → preview → owner approval → deploy → health check pipeline.
- [ ] Verify rollback against a known-good release.
- [ ] Implement provider OAuth refresh safely.
- [ ] Test social publishing against provider test accounts.
- [ ] Keep production publishing owner-invoked until explicit policy and test coverage allow otherwise.

## Gate 4 — Virtual HQ and desktop

- [ ] Implement event-driven avatar state and pathfinding.
- [ ] Add meeting/room occupancy and camera viewpoints without implying physical surveillance.
- [ ] Verify reduced-motion and low-resource fallback.
- [ ] Build MSI/EXE on Windows CI.
- [ ] Test installation, upgrade, uninstall and data preservation on Windows 10.

## Release rule

A workflow file, adapter or UI control is not proof that the connected system works. Mark each item complete only after its acceptance test passes in the target runtime. Production deployment, social publishing, payments and destructive operations require explicit owner authorization.
