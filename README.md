# Local Elasticsearch

This directory contains the Docker configuration to run a local Elasticsearch instance. It includes an initialization profile to copy data from a remote Elasticsearch instance (e.g., Bonsai).

## Prerequisites

*   Docker
*   Docker Compose

## Setup

1.  **Environment Variables**:
    Copy `.env.example` to `.env` and configure the variables.
    ```bash
    cp .env.example .env
    ```
    *   `ELASTIC_REMOTE_INPUT_URL`: The full URL of the source Elasticsearch instance, including credentials (e.g., `https://user:pass@host:port`).
    *   `ELASTIC_LOCAL_OUTPUT_URL`: The URL of the local Elasticsearch instance (usually `http://elasticsearch:9200` for inter-container communication).
    *   `ELASTIC_VERSION`: The Elasticsearch version to use (e.g., `7.17.21`).

## Usage

### 1. Start Elasticsearch (Normal Usage)
To start the local Elasticsearch instance in the background:

```bash
docker compose up -d
```

Access the instance at `http://localhost:9200`.

### 2. Initialize/Reset Data (Copy from Remote)
To start Elasticsearch **and** copy data from the remote source defined in `.env`:

```bash
docker compose --profile init up --build
```

*   This runs an ephemeral `elastic-init` container that fetches the list of indices from the remote source and uses `elasticdump` to copy mappings and data for each index.
*   Once the copy is complete, the `elastic-init` container will exit, but `elasticsearch` will keep running.

### 3. Stop
To stop the containers:

```bash
docker compose down
```

## Troubleshooting

*   **Connection Refused**: Ensure the remote URL in `.env` is correct and accessible.
*   **No Data Copied**: Check the logs of the `elastic-init` container during the init process.
