## Elasticsearch Intro

##### Table of Contents
1.  [Introduction](#introduction)

2.  [Spin up AWS instances](#spin-up-aws-instances)

3.  [Setup Elasticsearch](#setup-elasticsearch)

4.  [Check status of Elasticsearch cluster](#check-status)

5.  [Example Search with Python Elasticsearch Client](#example-search)

  5.1 [Install Python Elasticsearch Client](#install-python)

  5.2 [Install git and clone the repository](#install-git)

  5.3 [Put the movie_db data onto the Elasticsearch cluster](#movie-db)

  5.4 [Perform a simple search in python](#simple-search)

  5.5 [Additional notes](#additional-notes)

<a name="introduction"/>
## Introduction

Elasticsearch is a distributed NoSQL JSON document database derived from Lucene. Elasticsearch provides a full-text search service and is used quite extensively with websites such as Quora, Github, StackExchange and many more. The The RESTful API provides a simple to use interface with the distributed database allowing simple integration with websites. In this dev-op we will be deploying Elasticsearch on an AWS cluster and perform a simple query.

<a name="spin-up-aws-instances">
## Spin up AWS instances

We would recommend using t2.micro instances with Ubuntu Server 14.04 LTS (HVM), SSD Volume Type and take advantage of Amazon’s Free Tier program. Be sure to terminate the instances when you are finished to prevent AWS charges if you go over the 700 hour limit. For practice you can try spinning up 3 nodes for Elasticsearch.

<a name="setup-elasticsearch"/>
## Setup Elasticsearch 

Elasticsearch will be installed on all nodes with the same configuration.

Run the following on the **all nodes** by SSH-ing into each node:

<pre>
<b>node</b>$ sudo apt-get update

Install java-development-kit
<b>node</b>$ sudo apt-get install openjdk-7-jdk

Install Elasticsearch
<b>node</b>$ wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.5.2.tar.gz -P ~/Downloads
<b>node</b>$ sudo tar -xvf ~/Downloads/elasticsearch-1.5.2.tar.gz -C /usr/local
<b>node</b>$ sudo mv /usr/local/elasticsearch-1.5.2 /usr/local/elasticsearch

Set the ELASTICSEARCH_HOME environment variable and add to PATH in .profile
<b>node</b>$ nano ~/.profile

# Add the following
export ELASTICSEARCH_HOME=/usr/local/elasticsearch
export PATH=$PATH:$ELASTICSEARCH_HOME/bin

<b>node</b>$ source ~/.profile

Install AWS Cloud Plugin for Elasticsearch
<b>node</b>$ sudo $ELASTICSEARCH_HOME/bin/plugin install elasticsearch/elasticsearch-cloud-aws/2.5.0

Configure Elasticsearch for node discovery
<b>node</b>$ sudo nano $ELASTICSEARCH_HOME/config/elasticsearch.yml
</pre>

Change the access_key (AWS access key id), secret_key (AWS secret access key), region (cluster region), and group (security group name) to your AWS settings.
Also change the name of your cluster to be something specific to you (otherwise Elasticsearch will assume all the nodes on your EC2 are yours.)  <b> Warning: BE CAREFUL NOT TO COMMIT THIS SCRIPT TO GITHUB SINCE IT HAS YOUR AWS CREDENTIALS. </b>

<pre>
cloud.aws.access_key: AKIAJVKQLSNIFBFH66EA
cloud.aws.secret_key: d79HExZf1tyy9xl7IPNXogDfdc4lQR92scWQIZ+H
cloud.aws.region: us-west-2

discovery.type: ec2
discovery.ec2.groups: your-security-group
################### Elasticsearch Configuration Example ###################
…
…
cluster.name: my-cluster-name
</pre>

Start Elasticsearch
<pre>
<b>node</b>$ sudo $ELASTICSEARCH_HOME/bin/elasticsearch &
</pre>

<a name="check-status"/>
## Check status of Elasticsearch cluster
You can check to see if all nodes are up and running by executing the following on any of the nodes.

<pre>
<b>node</b>$ curl 'localhost:9200/_cat/health?v'
</pre>

Output should look like the following with a 3 node cluster
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/elasticsearch/es1.png)

You can also list the nodes from your cluster with the following
<pre>
<b>node</b>$ curl 'localhost:9200/_cat/nodes?v'
</pre>
Output should look similar to the following
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/elasticsearch/es2.png)


<a name="example-search"/>
## Example Search with Python Elasticsearch Client
We will be using practice problems and datasets from exploringelasticsearch.com. The tutorial currently is using the popular JSON HTTP API, but we will be going through the exercise using the [python elasticsearch client](https://www.google.com/url?q=https%3A%2F%2Felasticsearch-py.readthedocs.org%2Fen%2Fmaster%2F&sa=D&sntz=1&usg=AFQjCNFPa1A-94IPTczjq_LyeWSvvCO93Q). The following can be executed on any node in the Elasticsearch cluster. 

<a name="install-python"/>
### Install Python Elasticsearch Client
<pre>
<b>node</b>$ sudo apt-get install python-pip
<b>node</b>$ sudo pip install elasticsearch
</pre>

<a name="install-git/>
### Install git and clone the repository
<pre>
<b>node</b>$ sudo apt-get install git
<b>node</b>$ git clone https://github.com/andrewvc/ee-datasets
</pre>

<a name="movie-db"/>
### Put the movie_db data onto the Elasticsearch cluster
<pre>
<b>node</b>$ cd ee-datasets
<b>node</b>$ java -jar elastic-loader.jar http://localhost:9200 datasets/movie_db.eloader
</pre>

<a name="simple-search"/>
### Perform a simple search in python
Here we will simply look for a movie that contains the word CIA in its description field. In the previous step when we loaded the movie_db data, we actually created an index called movie_db in Elasticsearch. 

<pre>
<b>node</b>$ python
>>> from elasticsearch import Elasticsearch
>>> import json
>>> es = Elasticsearch()
>>> result = es.search(index="movie_db", body={'query': {'match': {'description': 'CIA'}}})
>>> print json.dumps(result, indent=2)

{
  "hits": {
    "hits": [
      {
        "_score": 0.067124054,
        "_type": "movie",
        "_id": "3",
        "_source": {
          "description": "A cast of characters challenge society's commonly held view that computer experts are not the beautiful people. Somehow, the CIA is hacked in under 5 minutes.",
          "title": "Swordfish",
          "actors": [
            "John Travolta",
            "Hugh Jackman",
            "Halle Berry"
          ],
          "genre": [
            "Action",
            "Crime"
          ],
          "_id": 3,
          "release_year": 2001
        },
        "_index": "movie_db"
      }
    ],
    "total": 1,
    "max_score": 0.067124054
  },
  "_shards": {
    "successful": 5,
    "failed": 0,
    "total": 5
  },
  "took": 25,
  "timed_out": false
}
</pre>

<a name="additional-notes"/>
### Additional notes
If you are planning to shut down the Elasticsearch nodes you can try the following:

```
# Shutdown local node
$ curl -XPOST 'http://localhost:9200/_cluster/nodes/_local/_shutdown'

# Shutdown all nodes in the cluster
$ curl -XPOST 'http://localhost:9200/_shutdown'
```