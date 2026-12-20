# Flask + MySQL + Redis on Docker Compose

A small Flask API containerised with Docker Compose, wired to a MySQL database and a Redis
cache, with a few GitHub Actions workflows for building and shipping it. Built as a lab for
container networking, service-to-service configuration and CI.

## What the app does

| Route | Behaviour |
| --- | --- |
| `GET /` | returns a welcome JSON message |
| `GET /redis` | writes a key to Redis and reads it back |
| `GET /mysql` | opens a connection to MySQL and runs `SELECT 1` |

The app runs on Flask's development server on port 6000 inside the container. `app.py` reads its
connection settings from environment variables: `REDIS_HOST`, `REDIS_PORT`, `MYSQL_HOST`,
`MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`.

## Layout

```
app.py                  # Flask app with the three routes
Dockerfile              # python:3.10-slim, installs requirements.txt, CMD python app.py
docker-compose.yml      # flask_app, mysql_server, redis_server
requirements.txt        # flask, redis, mysql-connector-python, python-dotenv, werkzeug
env                     # MySQL credentials and app settings for local use
script.sh               # small shell script used by one of the CI practice workflows
.github/workflows/      # five workflows: image build+push, compose build, shell, matrix, artifacts
```

## Services

| Service | Image / build | Ports |
| --- | --- | --- |
| `flask_app` | built from `Dockerfile` | `8080:6000` |
| `mysql_server` | `mysql:5.7` | `3307:3306` |
| `redis_server` | `redis:alpine` | not published |

Only the Flask service is reachable from the host; MySQL is published on 3307 for inspection and
Redis stays on the Compose network.

## Run it

```bash
cp env .env          # Compose reads .env for the MYSQL_* variables
docker compose up --build
```

Then, in another terminal:

```bash
curl localhost:8080/
curl localhost:8080/redis
curl localhost:8080/mysql
```

Stop it with `docker compose down`.

## Configuration, and three things to know before you run it

The `env` file holds the MySQL credentials and is meant for local use only; it is committed
because nothing here is sensitive beyond a throwaway local database. Compose interpolates those
values into `mysql_server` and into the `DATABASE_URL` / `REDIS_URL` strings it sets on
`flask_app`.

Three gaps in the current setup are worth knowing about:

1. **Hostnames.** `app.py` falls back to `redis` and `mysql` when `REDIS_HOST` / `MYSQL_HOST` are
   unset, but the Compose services are named `redis_server` and `mysql_server`. Until those two
   variables are passed to the container, `/redis` and `/mysql` return an error. Add them under
   `flask_app.environment` in `docker-compose.yml`:

   ```yaml
   REDIS_HOST: redis_server
   MYSQL_HOST: mysql_server
   MYSQL_USER: ${MYSQL_USER}
   MYSQL_PASSWORD: ${MYSQL_PASSWORD}
   MYSQL_DATABASE: ${MYSQL_DATABASE}
   ```

2. **Unused connection strings.** The `DATABASE_URL` and `REDIS_URL` variables Compose sets are
   not read by `app.py`, which uses `mysql-connector-python` and `redis-py` directly rather than
   SQLAlchemy or a URL parser.

3. **`.env` vs `env`.** `python-dotenv` loads a file called `.env`, and the repo ships one called
   `env`, so `load_dotenv()` finds nothing inside the image. `cp env .env` at the repo root is
   what makes Compose work; the container still needs the variables from point 1.

## CI workflows

- `dockerlogin.yml` builds the image and pushes it to Docker Hub as `20150748/solar-system:latest`
  on push to `main`, using the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets.
- `first-workflow.yml` validates the Compose file with `docker compose config`, then builds and
  starts the stack on the runner.
- `sec-workflow.yml` is a three-job pipeline that installs `cowsay`, generates a file, uploads it
  as an artifact, and has later jobs download it again.
- `frist.yml` checks out the repo and runs `script.sh`.
- `matrixstrategy.yaml` runs a matrix over three runner images and two Node versions.

## Limits

- Flask's development server is used directly; a WSGI server such as gunicorn would be the
  production choice.
- MySQL 5.7 is pinned in the Compose file and is past end of life; 8.x is the current line.
- No healthchecks or `depends_on` conditions, so `flask_app` can start before MySQL is ready and
  the first `/mysql` request may fail; retry it or add a healthcheck.
