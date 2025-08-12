The SolrCloud runs in Docker swarm on the three nodes *live-solrcloud-[1-3]*.

## Admin interface
Set up SSH tunnel from local machine to SolrCloud:
```
ssh -L 8973:127.0.0.1:8973 live-solrcloud-1
```
You can then access the admin interface from `http://localhost:8973`.

## Useful commands
These commands can be run from any node in the Docker swarm. See [api documentation](https://solr.apache.org/guide/8_11/collections-api.html) for details.

Modify collection properties:
```
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=MODIFYCOLLECTION&collection=biocache&replicationFactor=2&maxShardsPerNode=2"
```

Add replicas:
```
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICA&collection=biocache&shard=shard1&node=live-solrcloud-2:8973_solr"
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICA&collection=biocache&shard=shard2&node=live-solrcloud-1:8973_solr"
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICA&collection=biocache&shard=shard3&node=live-solrcloud-3:8973_solr"
```

Delete replica (can be used if index gets corrupted):
```
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=DELETEREPLICA&collection=biocache&shard=shard1&replica=core_node3&onlyIfDown=true"
```

Set preferred leader:
```
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICAPROP&shard=shard1&collection=biocache&replica=core_node14&property=preferredLeader&property.value=true"
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICAPROP&shard=shard2&collection=biocache&replica=core_node5&property=preferredLeader&property.value=true"
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=ADDREPLICAPROP&shard=shard3&collection=biocache&replica=core_node6&property=preferredLeader&property.value=true"
```

Rebalance leaders:
```
curl -X POST "http://live-solrcloud-1:8973/solr/admin/collections?action=REBALANCELEADERS&collection=biocache"
```
