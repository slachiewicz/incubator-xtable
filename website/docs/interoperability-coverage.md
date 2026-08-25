---
sidebar_position: 2
title: "Interoperability coverage"
---

# Interoperability coverage

XTable's job is to make a table written by one engine readable by another. This page records
which of those paths have been verified against real systems, how they were verified, and where
the gaps are. It is a testing reference, not a feature list — for what XTable supports, see
[Features and Limitations](/docs/features-and-limitations).

## Why an independent reader is the only useful oracle

A conversion that succeeds is not the same as a conversion that is correct. XTable can report
`Sync is successful`, write a well-formed target table, and still produce different query
results from the source — see the deletion-vector row below, where a converted table returns
rows that were deleted from the source.

Neither XTable's own log nor a reader from the same lineage will catch that. A meaningful check
needs a reader that shares no code with the writer:

| Format | Reference implementation | Independent readers |
|---|---|---|
| Delta | delta-spark (JVM) | delta-kernel-rs (Rust, used by DuckDB and delta-rs), Delta Kernel Java, Trino |
| Iceberg | iceberg-java | PyIceberg, iceberg-rust, DuckDB, Trino |
| Hudi | hudi-spark (JVM) | hudi-rs (Rust), Trino |

DuckDB is a convenient starting point because it reads both Delta and Iceberg, so a single
engine can compare a source table against its converted target with neither side being XTable.

## Verified

Measured 22 August 2026 against live cloud storage. Source tables written by delta-spark 3.2.0;
Iceberg output read by DuckDB 1.4.5 (delta-kernel-rs and DuckDB's Iceberg reader) and PyIceberg.

| Path | Storage | Result |
|---|---|---|
| Delta → Iceberg | S3 (`s3a://`) | Row counts and value checksums identical to source |
| Delta → Iceberg | ADLS Gen2 (`abfss://`) | Sync verified; readable |
| Delta → Iceberg | GCS (`gs://`) | Sync verified; readable |
| Iceberg → Delta | S3 | Sync verified |
| Delta → Iceberg, deletion vectors enabled | local | **Diverges — see below** |

Storage backend made almost no difference to behaviour or timing: across a 26× difference in
network round-trip, total sync time for a small table moved by about 2 seconds, because roughly
90% of a small sync is JVM and Spark startup.

## Known divergence: deletion vectors

A Delta table with `delta.enableDeletionVectors = true`, converted to Iceberg, returns deleted
rows to Iceberg readers. The sync reports success and logs nothing.

```
delta_scan   -> 900 rows
iceberg_scan -> 1000 rows      the 100 deleted rows are still readable
```

This is the known limitation tracked in [#339](https://github.com/apache/incubator-xtable/issues/339)
and its sub-issues; [rfc-2](https://github.com/apache/incubator-xtable/pull/634) specifies the
intended conversion. [#657](https://github.com/apache/incubator-xtable/issues/657) covers making
the failure loud rather than silent.

## Not covered

Ordered roughly by how likely each is to be hiding a defect.

**Hudi has no independent reader coverage at all.** DuckDB cannot read Hudi, so every check
above is Delta and Iceberg only. Trino or hudi-rs would close this.

**Writers other than delta-spark.** Every source table tested was written by delta-spark 3.2.0.
Databricks, Fabric, delta-rs and Snowflake all write valid but differently shaped metadata —
column mapping, checkpoint conventions, log retention, deletion vectors, timestamp encodings.
Metadata variation is where converters break, and none of it is exercised.

**Concurrency.** XTable commits Iceberg through `HadoopTables`, which relies on
`version-hint.text`. That is not atomic on object storage, so two concurrent syncs, or a sync
racing another writer, may lose an update. Untested.

**Incremental sync across log expiry.** If the last synced commit has been vacuumed away, it is
unverified whether XTable detects this and falls back to a snapshot or produces a corrupt
incremental.

**Schema evolution across the incremental boundary.** Add, drop, rename and type-widen, then
sync incrementally, then confirm field IDs stayed stable. If IDs drift, readers silently
mis-map columns — right column names, wrong values.

**Catalog-managed tables.** All checks used the HadoopTables layout, where metadata sits beside
the data. Conversions registered in Polaris, Nessie, Lakekeeper, Glue or Unity Catalog are
unverified.

**Round-trip fidelity.** Delta → Iceberg → Delta, compared against the original for schema,
partitioning, statistics and row count.

**Type and partition edge cases.** Timestamps with and without zone, decimals at precision
boundaries, nested structs, maps and arrays, nulls in partition columns.

**Platform integrations are documented but unverified.** The [Fabric](/docs/fabric) and
[Unity Catalog](/docs/unity-catalog) guides are tutorials requiring an account; neither runs in
CI, so nothing in the project proves those integrations still work.

## Checking a conversion yourself

Any check that reads the converted table with something other than XTable is worth more than one
that does not. The minimum useful form, using DuckDB because it reads both formats:

```sql
INSTALL delta; LOAD delta;
INSTALL iceberg; LOAD iceberg;
SET unsafe_enable_version_guessing = true;

SELECT count(*) FROM delta_scan('/path/to/table');
SELECT count(*) FROM iceberg_scan('/path/to/table/metadata/v3.metadata.json');
```

If the counts agree, compare values rather than stopping there — an order-independent checksum
over the shared columns will catch reordering and type-coercion differences that a count will
not. If they disagree, `EXCEPT` in both directions names the rows each side is missing.
