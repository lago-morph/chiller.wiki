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
Then go [http://localhost:5601/](http://localhost:5601/) here.

And whoa there is a lot there.  I think I need to do some more reading before doing too much experimentation.

# Elastic Cloud on Kubernetes
There is also a method to deploy using an operator on Kubernetes.  [This](https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-eck.html) is the documentation for how to do that.