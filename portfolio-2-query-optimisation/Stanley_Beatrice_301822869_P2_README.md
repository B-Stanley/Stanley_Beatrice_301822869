# Beanne Fleet Logistics & EV Energy Network — SQL queries

## 1. Show related charging_sessions, vehicles, customers, stations records (up to 20).

```sql
SELECT t0."session_id" AS "charging_sessions_session_id",
       t0."started_at" AS "charging_sessions_started_at",
       t1."vehicle_id" AS "vehicles_vehicle_id",
       t1."vin" AS "vehicles_vin",
       t2."customer_id" AS "customers_customer_id",
       t2."account_ref" AS "customers_account_ref",
       t3."station_id" AS "stations_station_id",
       t3."station_code" AS "stations_station_code"
FROM portfolio."charging_sessions" t0
JOIN portfolio."vehicles" t1 ON t0."vehicle_id" = t1."vehicle_id"
JOIN portfolio."customers" t2 ON t1."customer_id" = t2."customer_id"
JOIN portfolio."stations" t3 ON t0."station_id" = t3."station_id"
ORDER BY t0."session_id", t1."vehicle_id", t2."customer_id", t3."station_id"
LIMIT 20;
```

| charging_sessions_session_id | charging_sessions_started_at | vehicles_vehicle_id | vehicles_vin | customers_customer_id | customers_account_ref | stations_station_id | stations_station_code |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4001 | 2026-11-14T09:00:00+00:00 | 2001 | SYNTHVIN000000001 | 1001 | ACCT-1001 | 3001 | STN-1001 |
| 4002 | 2026-11-13T10:00:00+00:00 | 2002 | SYNTHVIN000000002 | 1002 | ACCT-1002 | 3002 | STN-1002 |

## 2. Find charging_sessions records where started_at matches "2026-11-14T09:00:00+00:00" (up to 20).

```sql
SELECT * FROM portfolio."charging_sessions"
WHERE "started_at" IS NOT DISTINCT FROM '2026-11-14T09:00:00+00:00'
ORDER BY "session_id"
LIMIT 20;
```

| session_id | vehicle_id | station_id | started_at | ended_at | energy_kwh | amount | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4001 | 2001 | 3001 | 2026-11-14T09:00:00+00:00 | NULL | 12.4 | 4.96 | active |

## 3. Count charging_sessions records for each vehicle_id (up to 20 groups).

```sql
SELECT "vehicle_id", count(*) AS record_count
FROM portfolio."charging_sessions"
GROUP BY "vehicle_id"
ORDER BY record_count DESC, "vehicle_id" NULLS LAST
LIMIT 20;
```

| vehicle_id | record_count |
| --- | --- |
| 2001 | 1 |
| 2002 | 1 |


## Index comparison

| Phase | Median (ms) | Three runs (ms) | Plan nodes | Buffer hits |
| --- | --- | --- | --- | --- |
| Before index | 1.208 | 1.172, 1.237, 1.208 | Sort → Seq Scan | 139 |
| After index | 0.209 | 0.21, 0.209, 0.197 | Sort → Bitmap Heap Scan → Bitmap Index Scan | 30 |

The median execution time changed from 1.208 ms to 0.209 ms. The measured plan used p2_filter_idx. The results matched in both phases. An index adds storage and write-maintenance costs; timings depend on the selected lookup and environment.

## Execution plans

### Before index, run 1

```text
Sort (actual time=1.148..1.15 rows=25 loops=1)
  Seq Scan on charging_sessions (actual time=0.015..1.116 rows=25 loops=1)
Planning Time: 0.311 ms
Execution Time: 1.172 ms
```

### Before index, run 2

```text
Sort (actual time=1.211..1.213 rows=25 loops=1)
  Seq Scan on charging_sessions (actual time=0.016..1.177 rows=25 loops=1)
Planning Time: 0.323 ms
Execution Time: 1.237 ms
```

### Before index, run 3

```text
Sort (actual time=1.183..1.185 rows=25 loops=1)
  Seq Scan on charging_sessions (actual time=0.016..1.148 rows=25 loops=1)
Planning Time: 0.322 ms
Execution Time: 1.208 ms
```

### After index, run 1

```text
Sort (actual time=0.155..0.157 rows=25 loops=1)
  Bitmap Heap Scan on charging_sessions (actual time=0.031..0.118 rows=25 loops=1)
    Bitmap Index Scan using p2_filter_idx (actual time=0.016..0.016 rows=25 loops=1)
Planning Time: 0.531 ms
Execution Time: 0.21 ms
```

### After index, run 2

```text
Sort (actual time=0.153..0.155 rows=25 loops=1)
  Bitmap Heap Scan on charging_sessions (actual time=0.032..0.117 rows=25 loops=1)
    Bitmap Index Scan using p2_filter_idx (actual time=0.016..0.017 rows=25 loops=1)
Planning Time: 0.531 ms
Execution Time: 0.209 ms
```

### After index, run 3

```text
Sort (actual time=0.142..0.144 rows=25 loops=1)
  Bitmap Heap Scan on charging_sessions (actual time=0.029..0.108 rows=25 loops=1)
    Bitmap Index Scan using p2_filter_idx (actual time=0.015..0.015 rows=25 loops=1)
Planning Time: 0.511 ms
Execution Time: 0.197 ms
```

## Reproduce

Use a fresh database with the Portfolio 1 schema and sample data. Run Stanley_Beatrice_301822869_P2_Queries.sql, then Stanley_Beatrice_301822869_P2_Optimisation.sql. The optimisation script creates a separate performance table and runs EXPLAIN (ANALYZE, BUFFERS).

[Query screenshot](screenshots/Stanley_Beatrice_301822869_P2_QueryResults.png) · [Index comparison](screenshots/Stanley_Beatrice_301822869_P2_IndexComparison.png)

## References

- [PostgreSQL — EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)

