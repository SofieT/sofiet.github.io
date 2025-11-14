---
layout: post
title:  "Hive vs Iceberg Tables in AWS Athena"
date:   2024-05-10 11:00:36 +0100
---

When working with AWS Athena and dbt, the choice between Hive and Iceberg table formats has a significant impact on the performance, reliability, and flexibility of your data workflows.

Hive tables rely on the Hive metastore and store data in column-oriented formats like Parquet. They are widely compatible but lack transactional capabilities. This means that updates, deletes, or schema changes require rewriting entire partitions, which can slow down pipelines and introduce operational friction.

Iceberg tables, on the other hand, use an advanced transactional metadata layer. While the underlying Parquet data remains unchanged, Iceberg maintains a transaction log that supports ACID workflows, time-travel queries, and schema evolution. This makes it far more robust for modern analytics use cases.

In practice, dbt on Athena defaults to Hive, but switching to Iceberg can eliminate issues like table locking during dbt runs, while also improving resilience and auditability. For teams building scalable, high-quality analytics platforms, Iceberg offers clear advantages—especially when data volume grows or frequent schema changes are required.

In short:
If you need transactional safety, schema evolution, or smoother operations with dbt, Iceberg is the better choice.
If your data is mostly append-only and doesn’t require updates or deletes, Hive may still be perfectly sufficient.

Find the full blog [here][link-datashift].

[link-datashift]:https://www.datashift.eu/blog/hive-vs-iceberg-tables-in-aws-athena