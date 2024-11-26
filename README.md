# Real-Time Twitter Hashtag Analytics with Kafka and Spark

This project streams hashtag data from a CSV file into Kafka and consumes it with Spark Structured Streaming to visualize hashtag co-occurrence and top hashtags in near real time.

## Project Structure

- `kafka_producer.ipynb`: Reads tweets from CSV and publishes messages to Kafka.
- `spark_consumer.ipynb`: Consumes Kafka stream, computes hashtag co-occurrence, and renders live visualizations.
- `dataset/twitter_dataset_with_hashtags.csv`: Input dataset.
- `Commands.txt`: Quick local Kafka service commands.

## Architecture

1. Producer reads CSV rows and sends messages in the format:
   - `Timestamp|Text|Hashtags`
2. Kafka topic buffers the message stream.
3. Spark reads from Kafka topic and:
   - Parses timestamp, text, and hashtags.
   - Builds hashtag co-occurrence pairs.
   - Updates a NetworkX graph and top-hashtag bar chart.

## Prerequisites

Install and run the following:

1. Java 8+ (required by Kafka and Spark)
2. Apache Kafka + ZooKeeper (or a Kafka-compatible local setup)
3. Python 3.9+
4. Jupyter Notebook or VS Code with Jupyter extension

## Python Setup

Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Kafka Setup

Start ZooKeeper and Kafka broker before running notebooks.

Example default broker endpoint used in this project:

- `localhost:9092`

Topic used:

- `hashtags_analysis`

If needed, create topic manually:

```bash
kafka-topics --create --topic hashtags_analysis --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

## How To Run

1. Start ZooKeeper and Kafka broker.
2. Open and run all cells in `spark_consumer.ipynb` first.
3. Open and run all cells in `kafka_producer.ipynb`.
4. Verify producer path is correct:
   - `stream_data('dataset/twitter_dataset_with_hashtags.csv')`
5. Watch the real-time graph updates.

## Output Graph Preview

Below is an example graph snapshot from the Spark consumer visualization:

![Live hashtag co-occurrence graph](assets/live-graph.png)

## Notes

- This is a local, real-time demo pipeline.
- Spark package coordinates are set in `spark_consumer.ipynb` via `PYSPARK_SUBMIT_ARGS`.
- If Kafka/Spark versions differ, update package coordinates accordingly.

## Troubleshooting

- `NoBrokersAvailable`:
  - Ensure Kafka is running on `localhost:9092`.
- `FileNotFoundError` in producer:
  - Use `dataset/twitter_dataset_with_hashtags.csv` as the path.
- No graph updates:
  - Confirm consumer is started before producer and topic names match.
