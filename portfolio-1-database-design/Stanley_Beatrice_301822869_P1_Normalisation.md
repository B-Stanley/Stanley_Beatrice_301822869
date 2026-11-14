# Beanne Fleet Logistics & EV Energy Network — normalisation

The example uses the saved sample records. The full set of fields is in the design and schema.

## Starting grouped records

| customer_id | vehicles records (list) |
| --- | --- |
| 1001 | [2001] |
| 1002 | [2002] |


The record IDs are grouped in a list. In 1NF, each record has its own row and each cell holds one value.

## 1NF: one value per cell

| vehicles.vehicle_id | vehicles.customer_id | vehicles.vin | customers.customer_id | customers.account_ref |
| --- | --- | --- | --- | --- |
| 2001 | 1001 | SYNTHVIN000000001 | 1001 | ACCT-1001 |
| 2002 | 1002 | SYNTHVIN000000002 | 1002 | ACCT-1002 |

Key: vehicle_id.

## 2NF: depend on the whole key

The declared candidate keys do not introduce a partial dependency here, so the 1NF rows stay unchanged at this step.

## vehicles_example

| vehicles.vehicle_id | vehicles.customer_id | vehicles.vin | customers.customer_id | customers.account_ref |
| --- | --- | --- | --- | --- |
| 2001 | 1001 | SYNTHVIN000000001 | 1001 | ACCT-1001 |
| 2002 | 1002 | SYNTHVIN000000002 | 1002 | ACCT-1002 |

## 3NF: store each entity’s details once

The entity keys determine their own descriptions. Related records keep foreign keys rather than repeating those descriptions.

## customers

| customer_id | account_ref | display_name |
| --- | --- | --- |
| 1001 | ACCT-1001 | Avery Chen |
| 1002 | ACCT-1002 | Jordan Lee |

## vehicles

| vehicle_id | customer_id | vin | model | battery_kwh |
| --- | --- | --- | --- | --- |
| 2001 | 1001 | SYNTHVIN000000001 | Eon Compact | 58.5 |
| 2002 | 1002 | SYNTHVIN000000002 | Eon Touring | 72 |

## stations

| station_id | station_code | location | connector_count | max_kw |
| --- | --- | --- | --- | --- |
| 3001 | STN-1001 | North Depot | 4 | 150 |
| 3002 | STN-1002 | South Depot | 2 | 50 |

## charging_sessions

| session_id | vehicle_id | station_id | started_at | ended_at | energy_kwh | amount | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4001 | 2001 | 3001 | 2026-11-14T09:00:00+00:00 | NULL | 12.4 | 4.96 | active |
| 4002 | 2002 | 3002 | 2026-11-13T10:00:00+00:00 | 2026-11-13T10:30:00+00:00 | 8 | 3.2 | completed |

## Dependencies

- customers: (customer_id) → account_ref, display_name
- vehicles: (vehicle_id) → customer_id, vin, model, battery_kwh
- stations: (station_id) → station_code, location, connector_count, max_kw
- charging_sessions: (session_id) → vehicle_id, station_id, started_at, ended_at, energy_kwh, amount, status

Joining the decomposed sample tables reproduces the original 2 example rows. The design assumes the declared keys describe the relevant business dependencies.
