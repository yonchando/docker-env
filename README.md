# This is just docker-compose for development environment

## Usage

Copy env
`cp .env.example .env`

run container
`docker-compose up`

### Services

- Database
- Observer tool

#### Default (`docker-compose.yaml`)

| Service               | URL                      |
| --------------------- | ------------------------ |
| Postgres              | `localhost:5432`         |
| OpenSearch            | <http://localhost:9200>  |
| OpenSearch Dashboards | <http://localhost:5601>  |
| Jaeger                | <http://localhost:16686> |
| OpenTelemetry         | `localhost:4317` (gRPC), `localhost:4318` (HTTP) |

Jaeger traces and OpenTelemetry logs are stored in OpenSearch. OpenSearch has no
login or TLS, so it is only published on `127.0.0.1`. Do not use it in production.

#### Optional (`optional-compose.yaml`)

Elasticsearch (<https://localhost:9201>) and Kibana (<http://localhost:5602>) are
started only when needed:

```sh
docker compose -f optional-compose.yaml up -d es01 kibana
```

Both files share one project, so do not use `--remove-orphans`: it deletes the
containers that belong to the other file.

### Dockerfile

Dockerfile to build image for php application with nginx, php-fpm with supervisor

- COPY any file to `"$PHP_INI_DIR/conf.d"` directory for php config
- COPY any supervisor to `/etc/supervisor/conf.d` directory for process like queue:work

### Elasticsearch

- The `setup` service generates TLS certs into `elastic-search/certs` (git-ignored) and exits; `es01` starts after it.
- Elasticsearch is served over HTTPS on `ES_PORT`; log in as `elastic` / `ELASTIC_PASSWORD`.

```sh
curl --cacert elastic-search/certs/ca/ca.crt -u elastic:$ELASTIC_PASSWORD https://localhost:9200
```
