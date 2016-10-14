# Presto

Table of Contents

1. [Introduction](#introduction)

2. [Requirements](#requirements)

3. [Dependencies](#dependencies)

4. [Install Presto](#install)

5. [Configure Presto](#configure)

6. [Starting Presto](#start)

7. [Presto Command Line Interface (CLI)](#cli)

8. [Checking Presto nodes](#nodes)

9. [Presto Example](#example)

10. [Requirements](#requirements2)

11. [Create a table in Cassandra](#cassandra)

12. [Create a table in Hive](#hive)


<a name="introduction"/>
### Introduction

Presto is a distributed SQL query engine designed to query large data sets distributed over one or more heterogeneous data sources. It is a tool designed to efficiently query vast amounts of data using distributed queries. If you work with terabytes or petabytes of data, you are likely using tools that interact with Hadoop and HDFS. Presto was designed as an alternative to tools that query HDFS using pipelines of MapReduce jobs such as Hive or Pig, but Presto is not limited to accessing HDFS. Presto can be and has been extended to operate over different kinds of data sources including traditional relational databases and other data sources such as Cassandra. <b>Presto also allows you to perform a join on tables from different data sources and it is all done in memory.</b>

Presto was designed to handle data warehousing and analytics: data analysis, aggregating large amounts of data and producing reports. These workloads are often classified as Online Analytical Processing (OLAP).

<a name="requirements"/>
### Requirements

* Java 8

<a name="dependencies"/>
### Dependencies

Latest Presto version requires Java 8. If Java 8 is not installed on all the machines, install it as follows

<pre>
<b>node:</b>~$ sudo add-apt-repository ppa:webupd8team/java -y 
<b>node:</b>~$ sudo apt-get update 
<b>node:</b>~$ sudo apt-get install oracle-java8-installer
</pre>

<a name="install"/>
### Install Presto

This installation process needs to be executed on all nodes you want to setup your Presto cluster on.

<pre>
<b>node:</b>~$ wget https://repo1.maven.org/maven2/com/facebook/presto/presto-server/0.115/presto-server-0.115.tar.gz -P ~/Downloads
<b>node:</b>~$ sudo tar zxvf ~/Downloads/presto-server-* -C /usr/local
<b>node:</b>~$ sudo mv /usr/local/presto-server-* /usr/local/presto

<b>Set the PRESTO_HOME environment variable and add to PATH in .profile</b>

<b>node:</b>~$ nano ~/.profile
<b>Add the following for the Presto environment variables</b>

export PRESTO_HOME=/usr/local/presto
export PATH=$PATH:$PRESTO_HOME/bin

<b>node:</b>~$ . ~/.profile
</pre>

Presto needs a data directory for storing logs, local metadata, etc. It is recommended creating a data directory outside of the installation directory, which allows it to be easily preserved when upgrading Presto.

<pre>
<b>node:</b>~$ mkdir -p /var/presto/data
</pre>


<a name="configure"/>
### Configure Presto

Create an etc directory inside the installation directory. This will hold the following configuration:
* Node Properties: environmental configuration specific to each node
* JVM Config: command line options for the Java Virtual Machine
* Config Properties: configuration for the Presto server
* Catalog Properties: configuration for [Connectors](https://prestodb.io/docs/current/connector.html) (data sources)

#### Node Properties

The node properties file, etc/node.properties, contains configuration specific to each node. A node is a single installed instance of Presto on a machine. The following is a minimal etc/node.properties:

<pre>
<b>node:</b>~$ mkdir $PRESTO_HOME/etc
<b>node:</b>~$ nano $PRESTO_HOME/etc/node.properties

<b>Add the following to the node.properties file</b>

node.environment=production # All nodes in a cluster have the same environment
node.data-dir=/var/presto/data # Presto stores logs and other data here

<b>Also, every node has a unique id. So, let’s generate one and add it to node.properties</b>

<b>node:</b>~$ TEMPUID=$(uuidgen)
<b>node:</b>~$ echo node.id=$TEMPUID >> $PRESTO_HOME/etc/node.properties
</pre>

#### JVM Config

The JVM config file, etc/jvm.config, contains a list of command line options used for launching the Java Virtual Machine.

<pre>
<b>node:</b>~$ nano $PRESTO_HOME/etc/jvm.config

Add the following to the jvm.config file

-server
-Xmx16G
-XX:+UseG1GC
-XX:+UseGCOverheadLimit
-XX:+ExplicitGCInvokesConcurrent
-XX:+HeapDumpOnOutOfMemoryError
-XX:OnOutOfMemoryError=kill -9 %p
</pre>

#### Config Properties

The config properties file, etc/config.properties, contains the configuration for the Presto server. Every Presto server can function as both a coordinator and a worker, but dedicating a single machine to only perform coordination work provides the best performance on larger clusters.

For the node you choose to be the coordinator, configure it as follows

<pre>
<b>coordinator-node:</b>~$ nano $PRESTO_HOME/etc/config.properties

<b>Add the following to the config.properties file</b>

coordinator=true
node-scheduler.include-coordinator=false
http-server.http.port=8080
task.max-memory=1GB
query.max-memory=50GB
query.max-memory-per-node=1GB
discovery-server.enabled=true
discovery.uri=http://example.net:8080
</pre>

For all other worker nodes, configure all of them as follows

<pre>
<b>worker-node</b>:~$ nano $PRESTO_HOME/etc/config.properties

<b>Add the following to the config.properties file</b>

coordinator=false
http-server.http.port=8080
task.max-memory=1GB
query.max-memory=50GB
query.max-memory-per-node=1GB
discovery.uri=http://example.net:8080
</pre>

Next, create log.properties in etc as follows. This should be done on both coordinator and worker nodes.

<pre>
<b>node:</b>~$ nano $PRESTO_HOME/etc/log.properties

<b>Add the following to the log.properties file</b>

com.facebook.presto=DEBUG
</pre>

#### Catalog Properties

Presto accesses data via connectors, which are mounted in catalogs. The connector provides all of the schemas and tables inside of the catalog. For example, the Hive connector maps each Hive database to a schema, so if the Hive connector is mounted as the hive catalog, and Hive contains a table clicks in database web, that table would be accessed in Presto as hive.web.clicks. Let’s mount Hive, Cassandra and jmx connectors as follows:

This should be done on both coordinator and worker nodes.

<pre>
<b>node:</b>~$ mkdir $PRESTO_HOME/etc/catalog
<b>node:</b>~$ nano $PRESTO_HOME/etc/catalog/jmx.properties

<b>Add the following to the jmx.properties file</b>

connector.name=jmx

<b>node:</b>~$ nano $PRESTO_HOME/etc/catalog/cassandra.properties

<b>Add the following to the cassandra.properties file</b>

connector.name=cassandra
cassandra.contact-points=<b>&lt;public-ip&gt;</b> # Public IP of at least one of the cassandra nodes

<b>node:</b>~$ nano $PRESTO_HOME/etc/catalog/hive.properties

<b>Add the following to the hive.properties file</b>

connector.name=hive-hadoop2
hive.metastore.uri=thrift://<b>&lt;private-ip&gt;</b>:9083 # private IP of the node where hive is installed. It should be the same as hadoop’s namenode.
</pre>


<a name="start"/>
### Starting Presto

This should be done on all the nodes you have your Presto cluster on.

<pre>
<b>node:</b>~$ sudo $PRESTO_HOME/bin/launcher run &
</pre>

You can check the Web UI on <b>coordinator-node-public-dns:8080</b>. It would look like this:

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Presto_images/presto1.png)

To stop presto on any node, do the following:

<pre>
<b>node:</b>~$ sudo $PRESTO_HOME/bin/launcher stop
</pre>


<a name="cli"/>
### Presto Command Line Interface (CLI)

Install this only on the coordinator node. However, it can be installed on any node (any node which doesn’t even have Presto installed) and you would just have to point it to your coordinator node. 

For installing CLI on the coordinator/worker node.

<pre>
<b>node:</b>~$ wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.115/presto-cli-0.115-executable.jar
<b>node:</b>~$ mv presto-cli-0.115-executable.jar $PRESTO_HOME/presto_cli
<b>node:</b>~$ chmod +x presto_cli

<b>Let’s start the CLI</b>

<b>node:</b>~$ $PRESTO_HOME/presto_cli --server localhost:8080 --catalog hive --schema default 
# this will connect to the hive default database. You can also connect to a Cassandra keyspace as follows

<b>node:</b>~$ $PRESTO_HOME/presto_cli --server localhost:8080 --catalog cassandra --schema keyspace-name 
</pre>

<b>At this point, don’t worry about how to use presto. There is a dev on how to use it, referenced at the end of this dev.</b>

If you are installing the CLI on a node other than your coordinator node, do as follows:

<pre>
<b>node:</b>~$ wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.115/presto-cli-0.115-executable.jar
<b>node:</b>~$ mv presto-cli-0.115-executable.jar /usr/local/presto_cli
<b>node:</b>~$ chmod +x presto_cli

<b>Let’s start the CLI</b>

<b>node:</b>~$ /usr/local/presto_cli --server <b>&lt;coordinator-node-private-ip&gt;</b>:8080 --catalog hive --schema default 
# this will connect to the hive default database. You can also connect to a Cassandra keyspace as follows

<b>node:</b>~$ /usr/local/presto_cli --server <b>&lt;coordinator-node-private-ip&gt;</b>:8080 --catalog cassandra --schema keyspace-name 
</pre>


<a name="nodes"/>
### Checking Presto nodes

Execute the following query on the node you have CLI installed on to see all nodes in the Presto Cluster.

<pre>
<b>First start the CLI</b>

<b>node:</b>~$ /usr/local/presto_cli --server localhost:8080 --catalog hive --schema default 

<b>node:</b>~$ SELECt * FROM system.runtime.nodes;
</pre>

You should see the coordinator node and all the worker nodes.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Presto_images/presto2.png)

Your Presto cluster is ready to be used. Refer to Presto Example Dev for how to use Presto to query data from Hive and Cassandra.

If you are curious, read this blog about [Presto architecture](https://www.facebook.com/notes/facebook-engineering/presto-interacting-with-petabytes-of-data-at-facebook/10151786197628920/?_rdr=p).


<a name="example"/>
### Presto Example

In this example we will query tables in Hive and Cassandra from Presto.

<a name="requirements"/>
### Requirements
* Hive
* Cassandra


<a name="cassandra"/>
### Create a table in Cassandra

This could be done on any node in the Cassandra cluster.

<pre>
<b>node:</b>~$ cqlsh

<b>cqlsh&gt;</b> CREATE KEYSPACE presto WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 3};
<b>cqlsh&gt;</b> USE insight;
<b>cqlsh:presto&gt;</b> CREATE TABLE user_purchases (user_id INT, item TEXT, quanity INT, amount FLOAT, place TEXT, PRIMARY KEY (user_id));
<b>cqlsh:presto&gt;</b> INSERT INTO user_purchases (user_id, item, quanity, amount, place) VALUES (1, 'Shirt', 2, 3050.50, 'New York');
<b>cqlsh:presto&gt;</b> INSERT INTO user_purchases (user_id, item, quanity, amount, place) VALUES (2, 'Shoes', 3, 8140.60, 'Palo Alto');
<b>cqlsh:presto&gt;</b> INSERT INTO user_purchases (user_id, item, quanity, amount, place) VALUES (3, 'Mobile Phone', 1, 18300.00, 'San Francisco');
<b>cqlsh:presto&gt;</b> INSERT INTO user_purchases (user_id, item, quanity, amount, place) VALUES (4, 'Laptop', 1, 40140.60, 'New York');

<b>Check the table contents</b>

<b>cqlsh:insight&gt;</b> SELECT * FROM user_purchases;
</pre>

It would look as follows:

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Presto_images/presto3.png)


<a name="hive"/>
### Create a table in Hive

We will create a CSV file and populate it with some data. This should be done on the Hadoop namenode.

<pre>
<b>node:</b>~$ nano user_info.csv

<b>Add the following lines to the CSV file</b>

1,Steven,Smith,24,42000,Male
2,Pawan,Lathwal,24,30000,Male
3,Mariya,Gilbert,25,44000,Female
4,Taylor,Lockwood,24,41000,Male
5,Sanjiv,Singh,25,51000,Male

<b>node:</b>~$ hdfs dfs -mkdir /data
<b>node:</b>~$ hdfs dfs -copyFromLocal user_info.csv /data
</pre>

Start Hive on the namenode.

<pre>
<b>namenode:</b>~$ hive
<b>hive&gt;</b> create external table user_info2 (id INT, fname STRING, lname STRING, age INT, salary INT, gender STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
<b>hive&gt;</b> LOAD DATA INPATH '/data/user_info.csv' INTO TABLE user_info;

<b>Check the table contents</b>

<b>hive&gt;</b> SELECT * FROM user_info;
</pre>

It would look as follows:

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Presto_images/presto4.png)

Note that the Hive metastore should be started as Presto connects to the Hive metastore to read all the data. Start Hive metastore using the following command:

<pre>
<b>namenode:</b>~$ hive --service metastore
</pre>

Now, let’s start Presto CLI on the node you installed Presto CLI on.

<pre>
<b>node:</b>~$ $PRESTO_HOME/presto_cli --server localhost:8080 --catalog cassandra --schema presto

<b>You can check the Cassandra table</b>

<b>presto:presto&gt;</b> SHOW TABLES;

<b>You can also check the table contents</b>

<b>presto:presto&gt;</b> SELECT * FROM user_purchases;

<b>You can also check the Hive table contents</b>

<b>presto:presto&gt;</b> SELECT * FROM hive.default.user_info;
</pre>

You can think of having these two tables in the same database. Now, let’s write a query which executes a join on these two tables

<pre>
<b>presto:presto&gt;</b> SELECT fname, lname, age, item, place FROM user_purchases join hive.default.user_info on hive.default.user_info.id = user_id;
</pre>

And the results would look as follows:

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Presto_images/presto5.png)

Presto can perform joins on tables from multiple data sources and all the computation is done in memory, which makes it really powerful and useful for ad hoc queries. 

