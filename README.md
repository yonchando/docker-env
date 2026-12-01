# This is just docker-compose for development environment

## Usage

Copy env
`cp .env.example .env`

run container
`docker-compose up`

### Services

- Database
- Observer tool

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
