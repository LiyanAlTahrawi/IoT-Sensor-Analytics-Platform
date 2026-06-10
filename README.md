# IoT Sensor Data System – Setup & Usage Guide

## 1. Prerequisites

| Tool | Version |
|------|---------|
| Docker | ≥ 24 |
| Docker Compose | ≥ 2.20 |

---

## 2. Project Structure

```
iot-system/
├── docker-compose.yml
├── flask_app/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
├── sensor/
│   ├── Dockerfile
│   └── sensor.py
└── hadoop/
    ├── Dockerfile
    ├── run_job.py
    ├── mapper/
    │   └── mapper.py
    └── reducer/
        └── reducer.py
```

---

## 3. Starting the System

```bash
# Build and start Flask + all 5 sensors
docker-compose up --build -d

# View logs
docker-compose logs -f
```

Sensors will begin sending data to the Flask API automatically after a 5-second startup delay.

---

## 4. Flask API Endpoints

All endpoints are available at `http://localhost:5000`.

### 4.1 Store a measurement
```
GET /store?sensor_id=1&latitude=59.33&longitude=18.07&sensor_type=Temperature+Sensor&value=21.5&timestamp=2025-03-10+12:00:00
```
| Parameter | Description |
|-----------|-------------|
| sensor_id | Unique integer sensor ID |
| latitude | Sensor latitude |
| longitude | Sensor longitude |
| sensor_type | One of the recognised type names (see §6) |
| value | Numeric measurement value |
| timestamp | UTC datetime in `YYYY-MM-DD HH:MM:SS` format |

Returns `200 OK` on success.

---

### 4.2 Retrieve sensor data (HTML)
```
GET /retrieve?sensor_id=1&start_time=2025-03-10+00:00:00&end_time=2025-03-10+23:59:59
```
Returns an HTML page with measurements grouped by sensor type in chronological order.

---

### 4.3 Fetch data as plain text
```
GET /fetch?type=Temperature+Sensor
```
Downloads a tab-separated text file with columns:  
`sensor_id`, `latitude`, `longitude`, `timestamp`, `value`

This file is used as input for the Hadoop aggregation job.

---

### 4.4 Add a new sensor type *(Grade 4)*
```
GET /add_type?type_name=Humidity+Sensor&unit=%25RH
```
Adds a new sensor type to the database.

---

### 4.5 Delete a sensor type *(Grade 4)*
```
GET /delete_type?type_name=Humidity+Sensor
```
Deletes the sensor type **and all associated measurements** from the database.

---

## 5. Running the Hadoop Aggregation Job

The Hadoop container is in the `hadoop` Compose profile and must be triggered manually.

```bash
# Run with default env vars (from docker-compose.yml)
docker-compose --profile hadoop run --rm hadoop

# Override parameters at runtime
docker-compose --profile hadoop run --rm \
  -e SENSOR_TYPE="Pressure Sensor" \
  -e FILTER_LAT=55.0 \
  -e FILTER_LON=10.0 \
  -e FILTER_DIST=300 \
  hadoop
```

### Environment variables for aggregation

| Variable | Description | Example |
|----------|-------------|---------|
| SENSOR_TYPE | Sensor type to aggregate | `Temperature Sensor` |
| FLASK_URL | Flask base URL | `http://flask:5000` |
| FILTER_LAT | Centre point latitude X | `59.0` |
| FILTER_LON | Centre point longitude Y | `15.0` |
| FILTER_DIST | Radius D in kilometres | `500` |

### Sample output
```
=== Aggregation Results ===
count   47
min     -3.2100
max     44.8700
avg     21.3456

  Sensor type : Temperature Sensor
  Centre point: (59.0, 15.0)
  Radius      : 500 km
```

---

## 6. Recognised Sensor Types

| Type name | Unit |
|-----------|------|
| Temperature Sensor | °C |
| Pressure Sensor | hPa |
| Air Quality Sensor | PM10 |
| CO2 Sensor | ppm |

Additional types can be added at runtime via `/add_type`.

---

## 7. Adding More Sensors

To add an extra sensor, add a new service to `docker-compose.yml`:

```yaml
  sensor_6:
    build: ./sensor
    container_name: sensor_6
    depends_on:
      flask:
        condition: service_healthy
    environment:
      SENSOR_ID:   "6"
      LATITUDE:    "51.5074"
      LONGITUDE:   "-0.1278"
      SENSOR_TYPE: "CO2 Sensor"
      FLASK_URL:   "http://flask:5000"
      INTERVAL:    "10"
    networks:
      - iot_net
    restart: unless-stopped
```

Then run `docker-compose up -d sensor_6`.

---

## 8. Database Schema

```
sensor_types (type_id PK, type_name UNIQUE, unit)
sensors      (sensor_id PK, latitude, longitude)
measurements (meas_id PK, sensor_id FK, type_id FK, timestamp, value)
              UNIQUE(sensor_id, type_id, timestamp)
              ON DELETE CASCADE on both FKs
```

---

## 9. Stopping the System

```bash
docker-compose down          # stop and remove containers
docker-compose down -v       # also remove the database volume
```

---

## 10. Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                        Docker network: iot_net                     │
│                                                                    │
│  ┌──────────┐  HTTP GET /store   ┌──────────────────────────────┐  │
│  │ sensor_1 │──────────────────▶ │                              │  │
│  ├──────────┤                    │        Flask (port 5000)     │  │
│  │ sensor_2 │──────────────────▶ │                              │  │
│  ├──────────┤                    │  /store   /retrieve /fetch   │  │
│  │ sensor_3 │──────────────────▶ │  /add_type  /delete_type     │  │
│  ├──────────┤                    │              │               │  │
│  │ sensor_4 │──────────────────▶ │              ▼               │  │
│  ├──────────┤                    │         SQLite DB            │  │
│  │ sensor_5 │──────────────────▶ │      (shared volume)        │  │
│  └──────────┘                    └──────────────┬───────────────┘  │
│                                                 │ /fetch (plaintext)│
│                                                 ▼                  │
│                                  ┌──────────────────────────────┐  │
│                                  │  Hadoop container            │  │
│                                  │                              │  │
│                                  │  run_job.py                  │  │
│                                  │    → mapper.py (filter)      │  │
│                                  │    → sort                    │  │
│                                  │    → reducer.py (min/max/avg)│  │
│                                  └──────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```
