# Beanne Fleet Logistics & EV Energy Network — database design

My case study records customers, vehicles, stations, charging_sessions.

## Users

- Fleet managers
- EV drivers
- Station operators
- System administrators

## Main operations

- Register vehicles
- Track charging sessions, energy consumption, and billing
- Monitor charging stations

## Entities

| Entity | Information stored |
| --- | --- |
| customers | Customer accounts that own fleet vehicles. |
| vehicles | Registered fleet vehicles. Normalization example: customer_id references customers, so account details are stored once in customers instead of repeated for every vehicle. |
| stations | Public charging stations where fleet vehicles may charge. |
| charging_sessions | Charging records linking a vehicle to a station, with session times, energy, amount, and status. |

## customers

| Field | Type | Key | Required |
| --- | --- | --- | --- |
| customer_id | BIGINT | PK | Yes |
| account_ref | TEXT | Unique | Yes |
| display_name | TEXT |  | Yes |
- Unique key: (account_ref).

## vehicles

| Field | Type | Key | Required |
| --- | --- | --- | --- |
| vehicle_id | BIGINT | PK | Yes |
| customer_id | BIGINT | FK | Yes |
| vin | TEXT | Unique | Yes |
| model | TEXT |  | Yes |
| battery_kwh | NUMERIC(18,2) |  | Yes |
- customer_id → customers.customer_id
- Unique key: (vin).

## stations

| Field | Type | Key | Required |
| --- | --- | --- | --- |
| station_id | BIGINT | PK | Yes |
| station_code | TEXT | Unique | Yes |
| location | TEXT |  | Yes |
| connector_count | INTEGER |  | Yes |
| max_kw | NUMERIC(18,2) |  | Yes |
- Unique key: (station_code).

## charging_sessions

| Field | Type | Key | Required |
| --- | --- | --- | --- |
| session_id | BIGINT | PK | Yes |
| vehicle_id | BIGINT | FK | Yes |
| station_id | BIGINT | FK | Yes |
| started_at | TIMESTAMPTZ |  | Yes |
| ended_at | TIMESTAMPTZ |  | No |
| energy_kwh | NUMERIC(18,2) |  | Yes |
| amount | NUMERIC(18,2) |  | Yes |
| status | TEXT |  | Yes |
- vehicle_id → vehicles.vehicle_id
- station_id → stations.station_id

## Relationships and business rules

- Each customer account_ref identifies one customer.
- Each registered vehicle has a distinct VIN.
- Every vehicle references an existing customer account.
- Each charging station has a distinct station_code.
- Charging-session energy_kwh must be zero or greater.
- Every charging session references an existing vehicle.
- Every charging session references an existing station.
- A partial unique rule on vehicle_id where status is active prevents more than one active charging session per vehicle.

## Assumptions

- Each vehicle has exactly one customer account; customers may own multiple vehicles.
- Each charging session records one vehicle and one station. Monetary amounts and energy values are synthetic scalar measurements.
- Each entity has one single-column primary key. Primary-key values are synthetic UUIDs allocated from a globally unique namespace shared across all four entities.
- A session has status active while charging and completed after charging ends; at most one active session is allowed per vehicle.
- Worked normalization example: vehicles references customers through customer_id, while customer account details remain in customers rather than being repeated for each vehicle.
- Separate benchmark plan: generate 25000 synthetic charging_sessions rows, run the same started_at date-range filter before and after creating a B-tree index on started_at, and compare query plans and elapsed time under the same conditions.

