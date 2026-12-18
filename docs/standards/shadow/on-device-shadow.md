---
doc_id: 01a2892c-1baf-72c9-bc8c-bce6dbf48db1
kg_domain: data
kg_secondary_domains: []
kg_node_types:
- CodingStandard
kg_id_prefix: data.on-device
owners:
- data-platform-team
stewards: []
audience: developer
risk_tier: high
applies_to:
  platform_layer:
  - CLIENT_EXPERIENCE
  target_platform: any
status: active
last_reviewed: 2026-Q4
supersedes: []
---

# On-Device Data

### Migrate the local schema forward from every supported release

```rule
id: data.on-device.forward-migrations-across-window
title: Migrate the local schema forward from every supported release
severity: required
statement: The client migrates its local schema forward to the current version from every schema version shipped in a release inside the app's supported-version window — every release shipped in the last 12 months and, at minimum, the current release and the two releases before it (N-2), whichever is more — and a migration test starts from each of those versions. Dropping and re-creating the database is allowed only for tables that hold a cache the client can fetch again. A database whose schema version is newer than the running release understands, after a downgrade or a restore, is detected when it is opened and recovered, never opened in a way that corrupts it.
rationale: Users skip releases, so the release that meets an old database is rarely the one after it. A migration chain that was only ever tested one step at a time breaks for the user who jumps several versions, and a destructive fallback silently deletes the drafts and unsynced changes that exist only on that device. Downgrades happen through backup restores, test builds and managed devices; opening a newer schema with older code writes rows the newer release cannot read.
applies_to:
  platform_layer:
  - CLIENT_EXPERIENCE
  target_platform: any
automation_status: manual
evidence_scope: repo
evidence_required: The migration code for the local database and its tests, showing a starting fixture for each schema version shipped inside the window, destructive re-creation limited to cache tables, and the check for a newer schema version at open.
examples:
- A Room database with exported schemas and a MigrationTestHelper test that opens a fixture from each schema version in the window and migrates it to the current one.
- A GRDB DatabaseMigrator whose test suite migrates a database file captured from each supported release.
- On open, a client finds user_version higher than its own, keeps the file, and resyncs from the server into a fresh cache database.
counter_examples:
- fallbackToDestructiveMigration() on a database that holds unsynced user edits.
- Migration tests that only step from the previous release to the current one.
```

The client migrates its local schema forward to the current version from every schema version shipped in a release inside the app's supported-version window — every release shipped in the last 12 months and, at minimum, the current release and the two releases before it (N-2), whichever is more — and a migration test starts from each of those versions. Dropping and re-creating the database is allowed only for tables that hold a cache the client can fetch again. A database whose schema version is newer than the running release understands, after a downgrade or a restore, is detected when it is opened and recovered, never opened in a way that corrupts it.

#### Rationale

Users skip releases, so the release that meets an old database is rarely the one after it. A migration chain that was only ever tested one step at a time breaks for the user who jumps several versions, and a destructive fallback silently deletes the drafts and unsynced changes that exist only on that device. Downgrades happen through backup restores, test builds and managed devices; opening a newer schema with older code writes rows the newer release cannot read.
