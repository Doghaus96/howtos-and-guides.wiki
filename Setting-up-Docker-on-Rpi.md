```shell
curl -sSL https://get.docker.com | sh
```
```shell
sudo usermod -aG docker pi
```

to use docker compose
```shell
docker-compose up -d
```

[docker-compose](https://docs.linuxserver.io/general/docker-compose)

# notes
In docker-compose.yml ports are listed: 
- HostPort:ContainerPort i.e. 8008:8080