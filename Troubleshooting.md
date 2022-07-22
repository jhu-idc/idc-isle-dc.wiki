## Won't start after running `make clean`
```shell
git checkout codebase
```

## Won't start after a test
- Check if the docker-compose.yml is empty, remove it if so.
- Check if there is a .docker-compose.yml file (**leading dot**) and remove it.
- Run `make up` to rebuild the docker-compose.yml file

## Docker
```shell
sudo systemctl restart docker
```

## Docker Reset
**WARNING!!!** This will kill all docker storage and anything container including containers not related to this repo. **EVERYTHING** and I mean literally everything related to Docker. **DO NOT USE ON A PRODUCTION SITE**.
```shell
docker kill $(docker ps -q) ; docker rm $(docker ps -a -q) ; docker rmi $(docker images -q) ; docker system prune --volumes -a -f ; docker network prune -f && docker network create gateway
```
