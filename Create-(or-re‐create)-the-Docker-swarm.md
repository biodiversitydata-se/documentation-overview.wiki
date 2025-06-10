These steps can be followed to re-create (or create from scratch) the Docker swarm.

## Preparations


## Tear-down
* Run `docker stack rm [stack]` on all stacks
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
* Run `docker swarm join-token manager`
* Run `docker swarm join` on the nodes that are going to be managers (using the token from the previous command)
* Run `docker swarm join-token worker`
* Run `docker swarm join` on the nodes that are going to be workers (using the token from the previous command)
* Confirm with `docker node ls` on all managers
* Run `docker node update --label-add type=solrcloud [node]` for all nodes that run the Solrcloud

## Deploy apps

## Aftermath