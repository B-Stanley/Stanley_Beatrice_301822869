# Portfolio 4 — NoSQL and Advanced Data Models

I used MongoDB collection charging_session_events for session_started and meter_reading_recorded events. These are fictional event examples based on charging_sessions, vehicles, customers, stations.

## Document model

| Field | Meaning |
| --- | --- |
| _id | Unique string event ID |
| eventType | One of the two selected case event labels |
| occurredAt | Native BSON Date; sample timestamps are in 2030 |
| source | Original entity, primary key and saved JSON snapshot |
| embedded | Linked record snapshots read with the event |
| references | Keys for linked sources kept outside the embedded snapshots |
| details | Event metadata whose fields vary |

Related vehicles, stations details are stored as snapshots with the event. This makes an event readable in one document. It duplicates some information, and later SQL changes do not automatically update the snapshots. PostgreSQL continues to enforce the relational rules.

## Example document

```javascript
{
    "_id": "event_000001",
    "schemaVersion": 1,
    "simulation": true,
    "eventType": "session_started",
    "occurredAt": ISODate("2030-01-01T10:00:00Z"),
    "source": {
        "entity": "charging_sessions",
        "key": {
            "session_id": 4001
        },
        "snapshot": {
            "session_id": 4001,
            "vehicle_id": 2001,
            "station_id": 3001,
            "started_at": "2026-11-14T09:00:00+00:00",
            "ended_at": null,
            "energy_kwh": 12.4,
            "amount": 4.96,
            "status": "active"
        }
    },
    "embedded": {
        "vehicles": [
            {
                "key": {
                    "vehicle_id": 2001
                },
                "snapshot": {
                    "vehicle_id": 2001,
                    "customer_id": 1001,
                    "vin": "SYNTHVIN000000001",
                    "model": "Eon Compact",
                    "battery_kwh": 58.5
                },
                "via": [
                    "charging_sessions.vehicle_id → vehicles"
                ]
            }
        ],
        "stations": [
            {
                "key": {
                    "station_id": 3001
                },
                "snapshot": {
                    "station_id": 3001,
                    "station_code": "STN-1001",
                    "location": "North Depot",
                    "connector_count": 4,
                    "max_kw": 150
                },
                "via": [
                    "charging_sessions.station_id → stations"
                ]
            }
        ]
    },
    "references": {
        "customers": [
            {
                "key": {
                    "customer_id": 1001
                },
                "via": [
                    "charging_sessions.vehicle_id → vehicles.customer_id → customers"
                ]
            }
        ]
    },
    "details": {
        "channel": "web"
    }
}
```

## Queries and results

| Query | Returned documents |
| --- | --- |
| Find the first sample event type (up to five documents). | 2 |
| Find events for the first source record using nested key fields (up to five). | 2 |
| Find events in the sample time range using a MongoDB Date filter (up to five). | 4 |
| Count documents for each event type. | 2 |

## 1. Find the first sample event type (up to five documents).

```javascript
db.getCollection("charging_session_events").find({"eventType":"session_started"}).sort({_id:1}).limit(5).toArray();
```

Selected fields from the returned documents:

```json
[
  {
    "_id": "event_000001",
    "eventType": "session_started",
    "occurredAt": {
      "$date": "2030-01-01T10:00:00Z"
    },
    "source": {
      "session_id": 4001
    }
  },
  {
    "_id": "event_000003",
    "eventType": "session_started",
    "occurredAt": {
      "$date": "2030-01-01T10:02:00Z"
    },
    "source": {
      "session_id": 4002
    }
  }
]
```

## 2. Find events for the first source record using nested key fields (up to five).

```javascript
db.getCollection("charging_session_events").find({"source.key.session_id":4001}).sort({_id:1}).limit(5).toArray();
```

Selected fields from the returned documents:

```json
[
  {
    "_id": "event_000001",
    "eventType": "session_started",
    "occurredAt": {
      "$date": "2030-01-01T10:00:00Z"
    },
    "source": {
      "session_id": 4001
    }
  },
  {
    "_id": "event_000002",
    "eventType": "meter_reading_recorded",
    "occurredAt": {
      "$date": "2030-01-01T10:01:00Z"
    },
    "source": {
      "session_id": 4001
    }
  }
]
```

## 3. Find events in the sample time range using a MongoDB Date filter (up to five).

```javascript
db.getCollection("charging_session_events").find({"occurredAt":{"$gte":ISODate("2030-01-01T10:00:00Z"), "$lt":ISODate("2030-01-01T11:00:00Z")}}).sort({_id:1}).limit(5).toArray();
```

Selected fields from the returned documents:

```json
[
  {
    "_id": "event_000001",
    "eventType": "session_started",
    "occurredAt": {
      "$date": "2030-01-01T10:00:00Z"
    },
    "source": {
      "session_id": 4001
    }
  },
  {
    "_id": "event_000002",
    "eventType": "meter_reading_recorded",
    "occurredAt": {
      "$date": "2030-01-01T10:01:00Z"
    },
    "source": {
      "session_id": 4001
    }
  },
  {
    "_id": "event_000003",
    "eventType": "session_started",
    "occurredAt": {
      "$date": "2030-01-01T10:02:00Z"
    },
    "source": {
      "session_id": 4002
    }
  },
  {
    "_id": "event_000004",
    "eventType": "meter_reading_recorded",
    "occurredAt": {
      "$date": "2030-01-01T10:03:00Z"
    },
    "source": {
      "session_id": 4002
    }
  }
]
```

## 4. Count documents for each event type.

```javascript
db.getCollection("charging_session_events").aggregate([{"$group":{"_id":"$eventType", "documentCount":{"$sum":1}}}, {"$sort":{"_id":1}}]).toArray();
```

| _id | documentCount |
| --- | --- |
| meter_reading_recorded | 2 |
| session_started | 2 |

## Validation and suitability

MongoDB inserted 4 documents. An invalid date type was rejected with code 121 and a repeated event ID with 11000. The collection still contained 4 valid documents. The compound eventType/occurredAt index supports those access fields; this exercise does not measure its speed.

The details field can vary across event types, while the common fields have a validator. Events can be added as separate documents rather than growing one large history record.

## Run the script

Connect mongosh to a fresh exercise database and run Stanley_Beatrice_301822869_P4_MongoDB.js. It selects portfolio_nosql, creates the collection, inserts the sample documents and displays the query results. [Implementation evidence](screenshots/Stanley_Beatrice_301822869_P4_DocumentsAndQueries.png).

## References

- [MongoDB — data modelling](https://www.mongodb.com/docs/manual/data-modeling/)

