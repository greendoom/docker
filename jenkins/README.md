# <center> JENKINS server commands</center>

## 1. Start docker compose in background (execute from the directory with docker compose yaml):

```console
docker-compose up -d
```
## 2. Stop docker compose:

```console
docker-compose down
```

## 3. Delete docker compose:
```console
docker-compose rm
```
## 4. Delete all unused images (including not dangling):
```console
docker image prune -a
```
## 5. Show resources statistics:
```console
docker stats
```
## 6. Show logs of service "jenkins":
```console
docker-compose logs -f jenkins
```

## Additional:
Add google mirror for docker images:

https://cloud.google.com/artifact-registry/docs/pull-cached-dockerhub-images#cli