# PiHole

## Docker

[Running Pi-hole in Docker is Remarkably Easy!](https://codeopolis.com/posts/running-pi-hole-in-docker-is-remarkably-easy/)

```bash
docker volume create pihole
docker volume create dnsmasq

docker run \
  --name=pihole \
  -e TZ=America/New_York \
  -e WEBPASSWORD=YOURPASS \
  -e SERVERIP=YOUR.SERVER.IP \
  -v pihole:/etc/pihole \
  -v dnsmasq:/etc/dnsmasq.d \
  -p 80:80 \
  -p 53:53/tcp \
  -p 53:53/udp \
  --restart=unless-stopped \
pihole/pihole
```