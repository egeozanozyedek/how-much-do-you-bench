---
name: live-data-changes
description: Use for schema migrations and loaders that modify existing tables or persistent data files.
---

Treat existing data as live. CSVs, seeds and git may lack manual edits. Take a consistent snapshot in a private temporary directory (use a database backup or close writers and checkpoint before copying). Keep it read-only. Test on a separate disposable copy. Check actual target paths before running scripts. Never reload or seed live data to test.

Prefer ALTER TABLE in place. CREATE TABLE AS can lose keys, constraints and defaults. Inspect the target schema and dependencies. Change only requested fields. Add columns, backfill, validate, then remove obsolete fields only if required. When splitting text, preserve remaining separators and check round trips.

Make each step restartable. Check schema, types and data before skipping work. An existing column does not prove a backfill finished. Prefer a transaction. If DuckDB rejects combined ALTERs at commit, reproduce on a copy first. Use separate commits only for restartable steps when atomicity is not required.

Run twice on the test copy. Compare with the untouched snapshot using compact SQL: counts, key sets, null-safe comparisons (IS DISTINCT FROM) for unchanged values, expected transformations and constraints. Without unique keys compare both directions with EXCEPT ALL. Report counts and a few mismatches only. Verify again after applying the requested migration.

Update related loaders and DDL as needed. Test fresh creation and loading on an empty temporary database.
