## live-gateways-X
Both live-gateways are used in the DNS so there will be downtime while rebooting. But that is usually very fast (less than 30 seconds). Upgrade and reboot one machine first and then wait a few hours before doing the second to make sure the upgraded one works properly.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`

## live-dockerswarm-X
It's recommended to update the swarm leader last so that the leader only has to change once. Also, it's best to not restart the leader while it actually is the leader. Avoiding this can be achieved by demoting the leader (so that another node becomes leader) and then promoting it again. It's important to wait a minute or so between these commands and also before actually restarting the node.
- [on swarm manager]: `docker node demote live-dockerswarm-X`
- [on swarm manager]: `docker node promote live-dockerswarm-X`

Proceed with:
- Change haproxy state to MAINT
  - This will stop all traffic to the proxy on that machine
- [on swarm manager]: `docker node update --availability drain live-dockerswarm-X`
  - Services will migrate to other nodes. Ensure cluster is stable before proceeding.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
- Ensure the machine starts and is back in the swarm: [on swarm manager]: `docker node ls`
- [on swarm manager]: `docker node update --availability active live-dockerswarm-X`
  - The proxy service (nginx) will start automatically
  - Other services will not move back automatically. If the swarm needs to be rebalanced you can do so by restarting specific services (`docker service update --force [name]`)
- Change haproxy state to READY

## live-solrcloud-X
- [on swarm manager]: `docker node update --availability drain live-solrcloud-X`
  - Solr and Zookeeper will go down since they are tied to a specific node. The Solr cloud will still work fine on two nodes.
  - Other services will migrate to other nodes. Ensure cluster is stable before proceeding.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
- Ensure the machine starts and is back in the swarm [on swarm manager]: `docker node ls`
- [on swarm manager]: `docker node update --availability active live-solrcloud-X`
  - Solr and Zookeeper will start automatically
  - Other services will not move back automatically
- You may need to rebalance the collection leaders with this command: `curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=REBALANCELEADERS&collection=biocache"` 

## live-nfsserver-1
All swarm services that use the NFS on live-nfsserver-1 should be stopped when the server is rebooted. There are scripts in _/data/apps/utils/maintenance_ on the swarm managers for stopping and starting these services.
- (Optional) Pause alerts in Grafana
- `sudo apt update`
- [on swarm manager]:
    1. `./stop-services.sh`
    1. `./stop-dbs.sh`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
- [on swarm manager]:
    1. Verify that the mounts are working
       ```
       cat /data_nfs/docker-volumes/data_matomo/index.php
       sudo ls -l /data_nfs_slow/docker-volumes/data_image-service/0/0/0/1/16c90341-b560-47dc-a0bd-b43842ab1000
       ```
    1. `./start-dbs.sh`
    1. `./start-services-1.sh`
    1. `./start-services-2.sh`
    1. `./start-services-3.sh`
    1. `./start-services-4.sh`

## live-asvportal-1
ASV Portal will be down while rebooting.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`

## live-mail-1
Mailserver will be down while rebooting.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`

## live-monitor-1
Monitoring and analytics stacks will be down while rebooting.
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`

## live-pipelines-X
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo reboot`
