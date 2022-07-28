docker-compose for rpi monitor - a tool that lets you monitor the raspi from inside the docker container
```clike
version: '3'
services:
  rpi-monitor:
    image: michaelmiklis/rpi-monitor:latest
    container_name: rpi-monitor
    volumes:
      - /opt/vc:/opt/vc
      - /boot:/boot
      - /sys:/dockerhost/sys:ro
      - /etc:/dockerhost/etc:ro
      - /proc:/dockerhost/proc:ro
      - /usr/lib:/dockerhost/usr/lib:ro
    devices:
      - "/dev/vchiq:/dev/vchiq" 
      - "/dev/vcsm-cma:/dev/vcsm-cma"  
    restart: unless-stopped
    ports:
      - 8840:8888
```