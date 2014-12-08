# Lizard Configuration 

_Subject to change_

> The current configuration system for lizard is experimental
> and will change in the future.


A Project Lizard configuration consist of a global description of the system
(servers, functions running on each server), which can be broken into several
files, and a per-machine deploy configuration.

All example assume the follow prefix declarations:

```
base            <urn:lizard:>
prefix :        <urn:lizard:> 
prefix lizard:  <urn:lizard:ns#> 

prefix fuseki:  <http://jena.apache.org/fuseki#> 
prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> 
prefix tdb:     <http://jena.hpl.hp.com/2008/tdb#> 
prefix ja:      <http://jena.hpl.hp.com/2005/11/Assembler#> 
```

The following example consists of two indexes (POS, PSO), which with two shards,
and a node service, implemented by two node servers.


## Datasets
```
[] ja:loadClass "lizard.Lizard" .
lizard:Dataset rdfs:subClassOf  ja:RDFDataset .

<#dataset> rdf:type lizard:Dataset ;
    :indexes ( <#index1> <#index2> ) ;
    :nodetable <#node> ;
    .
```

## Node Servers

```
# 1 service, 2 servers.
<#node>     a   :NodeService ;
    :name      "Node" ;
    :servers  ( <#node-1> <#node-2> ) ;
    .

# 2 servers, each with one segment.
<#node-1>  a :NodeServer ;
    :name       "ServerNode1" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4011 ; 
    :data       "N1" ;
    .

<#node-2>  a :NodeServer ;
    :name       "ServerNode2" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4013 ; 
    :data       "N2" ;
    .

```

## Index Servers

```
# 2 services, POS and PSO
# 2 shard, 2 servers per shard

<#index1> rdf:type :IndexService ;
    :name          "IndexPOS" ;
    :indexOrder    "POS" ;
    :servers       ( <#index-11> <#index-12> ) ;
    .

<#index2> rdf:type :IndexService ;
    :name          "IndexPSO" ;
    :indexOrder    "PSO" ;
    :servers  ( <#index-21> <#index-22> ) ;
    .

# 4 servers
<#index-11>  a  :IndexServer ;
    :name       "ServerIndex11" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4012 ; 
    :data       "I11" ;
    .

<#index-12>  a  :IndexServer ;
    :name       "ServerIndex12" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4014 ; 
    :data       "I12" ;
    .

<#index-21>  a  :IndexServer ;
    :name       "ServerIndex21" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4016 ; 
    :data       "I21" ;
    .

<#index-22>  a  :IndexServer ;
    :name       "ServerIndex22" ;
    :hostname   "<i>machine DNS name</i>" ;
    :port       4018 ; 
    :data       "I22" ;
    .
```

## Deployment

To deploy, the system takes the global configuration and a description of
the particular machine,

```
# Run node-1, index-11 and index-21 here
<#node-1> a :NodeServer ;
    :name       "Node-1" ;
    :port       4011 ; 
    :data     	"N1" ;
    .

# Index-1
<#index-11>  a  :IndexServer ;
    :name       "Index-11" ;
    :port       4012 ; 
    :data     	"I11" ;
    .

# Index-2
<#index-21>  a  :IndexServer ;
    :name       "Index-21" ;
    :port       4016 ; 
    :data     	"I21" ;
     .
```
