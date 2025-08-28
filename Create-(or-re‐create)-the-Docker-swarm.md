These steps can be followed to re-create (or create from scratch) the Docker swarm.

## Preparations
* In HAProxy, put all proxies except one in `maint`state. This will make it easier when starting the up the stacks.

## Tear-down
* Run `docker stack rm [stack]` on all stacks (in this suggested order)
  - analytics
  - regions
  - dashboard
  - collectory
  - image-service
  - spatial-hub
  - spatial-service
  - ala-bie-hub
  - bie-index
  - ala-hub
  - biocache-service
  - sds
  - sensitive-data-service
  - logger
  - data-quality-filter-service
  - namematching-service
  - specieslist-webapp
  - ala-cas-5
  - userdetails
  - apikey
  - solrcloud
  - api-docs
  - web
  - wordpress
  - static
  - bioatlas
  - matomo
  - proxy

* Confirm with `docker stack ls`/`docker service ls`
* Run `docker swarm leave` on all worker nodes
* Run `docker node demote [node]` for all manager nodes except one
* Run `docker swarm leave` on all the above previous manager nodes
* The swarm should now be a single node swarm, confirm with `docker node ls` (the old nodes may still be present in the list marked as *Down*).
* Run `docker swarm leave --force` on the last remaining node

## Reset
* At this point is could be a good idea to run `sudo systemctl restart docker.service` on all nodes

## Create
* Run `docker swarm init --advertise-addr [ip]`
* Run `docker network create -d overlay --attachable basnet`
* Run `docker swarm update --task-history-limit 3`
* Run `docker swarm join-token manager`
* Run `docker swarm join` on the nodes that are going to be managers (using the token from the previous command)
* Run `docker swarm join-token worker`
* Run `docker swarm join` on the nodes that are going to be workers (using the token from the previous command)
* Confirm with `docker node ls` on all managers
* Run `docker node update --label-add type=solrcloud [node]` for all nodes that run the Solrcloud

## Deploy apps
* Remove config files from `/data/apps/proxy/conf.d` on all manager nodes
  ```
  cd /data/apps/proxy/conf.d
  sudo mkdir tmp
  sudo mv *.conf tmp/
  ```
* On the manager node that is still in `ready`-state in HAProxy, put back the _catch-all.conf
  ```
  cd /data/apps/proxy/conf.d/tmp
  sudo mv _catch-all.conf ..
  ```
* Deploy the proxy stack and verify that it starts
* Deploy the following stacks
  - api-docs
  - web
  - wordpress
  - static
  - bioatlas
  - matomo
  - solrcloud
* Restore proxy config and reload nginx
  ```
  sudo mv api.conf web.conf biodiversitydata.conf docs.conf tools.conf static.conf matomo.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```
* Deploy the following stacks
  - ala-cas-5
  - userdetails
  - apikey
* Restore proxy config and reload nginx
  ```
  sudo mv auth.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```
* Deploy the following stacks
  - logger
  - data-quality-filter-service
  - namematching-service
  - specieslist-webapp
* Restore proxy config and reload nginx
  ```
  sudo mv logger.conf data-quality-service.conf namematching.conf lists.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```
* Deploy the following stacks
  - biocache-service
  - ala-hub
  - sds
  - sensitive-data-service
* Restore proxy config and reload nginx
  ```
  sudo mv records.conf sds.conf sensitive.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```
* Deploy the following stacks
  - collectory
  - spatial-service
  - spatial-hub
  - bie-index
  - ala-bie-hub
  - image-service
  - regions
  - dashboard
* Restore proxy config and reload nginx
  ```
  sudo mv *.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```

## Aftermath
* Restore proxy config and reload nginx on managers in `maint`-state
  ```
  sudo mv *.conf ..
  docker exec -it proxy_proxy.XXX nginx -s reload
  ```
* Put them back in `ready`-state in HAProxy