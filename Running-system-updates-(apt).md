## live-gateways-X
Both live-gateways are used in the DNS so there will be downtime while rebooting. But that is usually very fast (less than 30 seconds). Upgrade and reboot one machine first and then wait a few hours before doing the second to make sure the upgraded one works properly.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`

## live-dockerswarm-X
- Change haproxy state to MAINT
  - This will stop all traffic to the proxy on that machine
- `docker node update --availability drain live-dockerswarm-1`
  - Services will migrate to other nodes. Ensure cluster is stable before proceeding
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
- Ensure the machine starts and is back in the swarm: `docker node ls`
- `docker node update --availability active live-dockerswarm-1`
- Change haproxy state to READY

## live-solrcloud-X

