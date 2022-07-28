Docker-compose for scrypted

```clike
version: "3.5"

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        volumes:
            - ~/.scrypted/volume:/server/volume
        logging:
            driver: "json-file"
            options:
                max-size: "10m"
                max-file: "10"

 
```

Scrypted is now running at: [https://localhost:10443/](https://localhost:10443/)
```clike
   # watchtower manages auto updates. this is optional.
    watchtower:
        image: containrrr/watchtower
        restart: unless-stopped
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
        # check for updates once an hour (interval is in seconds)
        command: --interval 3600 --cleanup
```