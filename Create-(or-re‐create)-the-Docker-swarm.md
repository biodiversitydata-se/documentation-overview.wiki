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

## Deploy apps

## Aftermath