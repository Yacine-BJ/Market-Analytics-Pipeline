# Market Analytics Pipeline

<img src="docs/assets/banner.svg" alt="Market Analytics Pipeline: stock prices from an API to a live dashboard" width="100%">

A streaming pipeline that collects stock prices, averages them with Spark and shows them in Grafana. Everything runs in Docker Compose.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg">
  <img src="docs/assets/architecture-light.svg" alt="Polygon.io to Kafka to Spark to MySQL to Grafana" width="100%">
</picture>

1. **Collect:** `polygon_producer.py` requests 5-minute bars for AAPL, TSLA, GOOGL, MSFT and AMZN from Polygon.io. It repeats every 5 minutes, 7 times.
2. **Buffer:** each bar is a JSON message in the `polygon` Kafka topic.
3. **Process:** `spark_processor.py` reads the topic with Structured Streaming and averages open, high, low and close per symbol in 1-minute windows, with a 1-minute watermark.
4. **Store:** each micro-batch is added to the `stock_moving_averages` table in MySQL.
5. **Show:** Grafana queries MySQL for the dashboards.

## Results

**Grafana dashboard**

<img src="https://github.com/user-attachments/assets/a43c59c4-3e71-4c27-946b-1145c7ac9aba" alt="Grafana dashboard of stock price averages" width="100%">

<details>
<summary>Kafka, Spark and MySQL screenshots</summary>

**Kafka topic**

<img src="https://github.com/user-attachments/assets/4dbb37a4-f603-4fcd-a074-83e7c9263c4f" alt="Kafka topic with price messages" width="100%">

**Spark jobs**

<img src="https://github.com/user-attachments/assets/0bc060a0-3867-4cae-b992-440787893fed" alt="Spark jobs" width="100%">

**MySQL table**

<img src="https://github.com/user-attachments/assets/583a4aac-fcde-481a-b8e0-c0c4f4422741" alt="MySQL table of averages" width="100%">

</details>

## Quick start

You need Docker and a Polygon.io API key.

```bash
cp .env.example .env        # then set POLYGON_API_KEY
docker compose up -d
```

Open Jupyter at `localhost:8888`. In `ateliers/sparknotebook`, run `polygon_producer.py` and `spark_processor.py` in separate terminals. The producer needs the `confluent-kafka` package.

| Service | Address |
|---|---|
| Jupyter | `localhost:8888` |
| Kafka UI | `localhost:8081` |
| Grafana | `localhost:3000` |
| MySQL | `localhost:3306` |

## Limits

- The Compose file uses `bitnami/kafka:latest`, which is no longer on Docker Hub, so Kafka needs another image before the stack will start.
- Bars cover 5 minutes, so a 1-minute window normally holds a single bar per symbol.
- Each request covers the last three days and results are appended, so the table can hold repeated windows.
- The passwords in the Compose file are for local use only.
