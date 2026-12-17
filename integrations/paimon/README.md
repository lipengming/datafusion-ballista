# Ballista Paimon Integration

This crate adds Apache Paimon table reads to Ballista without changing the
DataFusion 56 dependency used by this repository.

## Compatibility decision

The upstream `paimon-datafusion` integration currently depends on DataFusion
55.2.0. A `TableProvider` compiled against DataFusion 55 is a different Rust
trait type from the DataFusion 56 `TableProvider`; it cannot be registered
directly in a DataFusion 56 session. This crate therefore depends on the
Paimon Rust reader (`paimon`) and implements the DataFusion-facing adapter
against DataFusion 56.

The Paimon dependency is pinned to an immutable upstream commit so that
changes to Paimon's default branch cannot silently change the adapter's
dependency graph. Upgrade that pin deliberately after checking its reader API
and Arrow compatibility.

## Intended architecture

- **Reader boundary:** use Paimon's native `Table`, snapshot, manifest,
  predicate, and file-I/O abstractions. Do not fork the storage reader.
- **DataFusion adapter:** implement a DataFusion 56 `TableProvider` and
  physical scan. Preserve projection and predicate pushdown where the Paimon
  reader supports them.
- **Version boundary:** serialize stable Paimon table/snapshot descriptors,
  not Rust trait objects or a DataFusion 55 plan. Reconstruct the scan on each
  Ballista worker using the same pinned reader and storage configuration.
- **Ballista integration:** register logical/physical extension codecs and
  provide scheduler/executor setup helpers behind optional features.
- **Catalog boundary:** initially resolve tables on the planning side; avoid
  requiring every executor to contact the catalog. Snapshot identity must be
  fixed when the distributed plan is created.

## Delivery milestones

1. **Compatibility and crate boundary** (started): isolated crate, pinned
   Paimon reader, DataFusion 56 dependency, and versioning decision.
2. **Local DataFusion reads:** port the minimal read path from upstream's
   `paimon-datafusion` adapter: schema conversion, `TableProvider`,
   projection, partition pruning, and scan execution. Add local table tests.
3. **Ballista plan transport:** define versioned serializable scan descriptors
   and logical/physical extension codecs. Verify plan round-tripping.
4. **Worker reconstruction:** add executor setup and storage/FileIO
   reconstruction; test a distributed query against a Paimon warehouse.
5. **Catalog and operations:** add catalog integration, examples, docs, and
   CI for the isolated crate.

## Current scope

Milestone 1 is the initial implementation in this commit. The table provider,
scan, codecs, and runtime registration are not yet implemented. The crate is
kept separate from the root workspace so the adapter can evolve independently
of Ballista's DataFusion upgrade cadence.
