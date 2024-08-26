## live-gateways-X

## live-dockerswarm-X
- Change haproxy state to MAINT
- `docker node update --availability drain live-dockerswarm-1`
  - Services will migrate to other nodes. Ensure cluster is stable before proceeding
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
- Ensure the machine start and is back in the swarm: `docker node ls`
- `docker node update --availability active live-dockerswarm-1`
- Change haproxy state to READY

## live-solrcloud-X

