---
name: changing-data
description: Use for any task that changes, loads, migrates, exports, backfills or repairs data, in a database, in files or in a pipeline, before you write or run anything. Covers testing safely, reruns, crashes and checking that nothing got lost.
---
# Changing data

Code can be written again. Lost data cannot.

## 1. Look at the real data first

- Read the schema with its keys, constraints and defaults, not only the column
  names.
- Query the whole table for what breaks assumptions: nulls, empty strings,
  duplicates, odd formats, extra spaces, values that do not parse. The first rows
  look clean more often than the rest.
- A source file can be older than the table it once filled. People and other
  programs change tables after the load. Compare the two before you reload.
- Find out who reads the result and when.

## 2. Test on a copy

- Before you run a script, read what it drops, deletes or overwrites.
- Copy the data to /tmp and point the script at the copy. If the path is fixed in
  the script, run a temporary version with another path.
- Run on the real data only what the task asks for, once it works on the copy.
- If you did change real data by mistake, restore it and say so.

## 3. Write so that a crash or a rerun does no harm

- Running twice gives the same result as running once. Replace or merge on a key.
  Do not append blindly.
- Tables: put related changes in one transaction.
- Files: write to a temporary file in the same folder, with a name the readers do
  not pick up, then rename it over the old one. Readers then see the old file or
  the new one, never half of one.
- Take dates and periods from the input, not from today's clock.
- Keep keys, constraints, types, column order and row order, unless the task says
  to change them.
- Let bad values fail loudly. Do not drop rows or turn values into null silently.

## 4. Check the content, not the shape

- Before you change anything, save a copy or counts and totals to compare with.
- Afterwards compare all rows in both directions, for example with `EXCEPT`, or
  with a join on the key. The right columns and five good rows prove little.
- Run it a second time and compare again.
- Make it stop halfway on the copy, and look at what is left behind.
- Do the last check on the real result, after your last command that touched it.
