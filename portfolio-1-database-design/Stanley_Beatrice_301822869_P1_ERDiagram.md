# Beanne Fleet Logistics & EV Energy Network — ER diagram

```mermaid
erDiagram
    direction LR
    customers {
        bigint customer_id PK
        text account_ref UK
        text display_name
    }
    vehicles {
        bigint vehicle_id PK
        bigint customer_id FK
        text vin UK
        text model
        numeric battery_kwh
    }
    stations {
        bigint station_id PK
        text station_code UK
        text location
        integer connector_count
        numeric max_kw
    }
    charging_sessions {
        bigint session_id PK
        bigint vehicle_id FK
        bigint station_id FK
        timestamptz started_at
        timestamptz ended_at "Optional"
        numeric energy_kwh
        numeric amount
        text status
    }
    customers ||--o{ vehicles : "customer_id"
    vehicles ||--o{ charging_sessions : "vehicle_id"
    stations ||--o{ charging_sessions : "station_id"
```

PK identifies a record; FK links to another table; UK marks a single-field unique value. The relationship ends show exactly one, zero or one, or zero or many records. Composite unique keys and conditional rules are listed in the schema and design.

[Diagram image](../images/Stanley_Beatrice_301822869_ERDiagram.png)
