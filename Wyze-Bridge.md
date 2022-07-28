docker-compose sample for wyze bridge
```clike 
version: '2.4'
services:
    wyze-bridge:
        container_name: wyze-bridge
        restart: unless-stopped
        image: mrlt8/wyze-bridge:latest
        ports:
            - 1935:1935 # RTMP
            - 8554:8554 # RTSP
            - 8888:8888 # HLS
            - 5000:5000 # WEB-UI
        environment:
            - WYZE_EMAIL=email@email.com
            - WYZE_PASSWORD=password 
            - QUALITY_FRONT_DOORBELL=HD120
            - QUALITY=HD120
```