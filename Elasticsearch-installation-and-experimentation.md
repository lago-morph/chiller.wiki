# Docker Compose
Used the instructions [here](https://www.elastic.co/guide/en/elasticsearch/reference/8.17/docker.html#docker-compose-file).  Some of the instructions were off.  This was done on a Win 11 machine in PowerShell.

```
Invoke-WebRequest https://raw.githubusercontent.com/elastic/elasticsearch/refs/heads/8.17/docs/reference/setup/install/docker/.env -OutFile .env
Invoke-WebRequest https://raw.githubusercontent.com/elastic/elasticsearch/refs/heads/8.17/docs/reference/setup/install/docker/docker-compose.yml -OutFile docker-compose.yml
```

Key items in `.env` file
```
ELASTIC_PASSWORD=password
KIBANA_PASSWORD=password
STACK_VERSION=8.17.0
ES_PORT=127.0.0.1:9200
```
Make sure Docker Desktop is running, otherwise Docker CLI arguments on Windows don't work.

```
docker-compose up -d
```
