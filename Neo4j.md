Native graph databases provide a flexible and efficient way to store and query complex graph relations.
The tutorial below was executed on an Ubuntu Server 14.04 LTS.

Table of Contents

1. [Requirements](#requirements)

2. [Installation](#install)

3. [Web interface](#web)

4. [Cpyher](#cypher)

  4.1. [Load data](#load)

  4.2. [Example query](#query)


<a name="requirements"/>
### Requirements

* Java8

<a name="install"/>
### Installation

SSH into the node
<pre>
localhost$ ssh -i ~/.ssh/personal-aws.pem ubuntu@namenode-public-dns
</pre>

##### Install Java

<pre>
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo add-apt-repository ppa:webupd8team/java
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update && sudo apt-get install oracle-java7-installer
ubuntu@<b>&lt;public-ip&gt;</b>:~$ java -version 
java version "1.7.0_80"
Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
Java HotSpot(TM) 64-Bit Server VM (build 24.80-b11, mixed mode)
</pre>

##### Install Neo4j 3.0 Community Edition

<pre>
ubuntu@<b>&lt;public-ip&gt;</b>:~$ wget -O - http://debian.neo4j.org/neotechnology.gpg.key >> key.pgp
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-key add key.pgp
ubuntu@<b>&lt;public-ip&gt;</b>:~$ echo 'deb http://debian.neo4j.org/repo stable/' | sudo tee -a /etc/apt/sources.list.d/neo4j.list > /dev/null
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update && sudo apt-get install neo4j
</pre>

##### Modify some settings

Edit <b>/etc/security/limits.conf</b> and add these two lines:

<pre>
root   soft    nofile  40000
root   hard    nofile  40000
neo4j   soft    nofile  40000
neo4j   hard    nofile  40000
</pre>

Edit <b>/etc/pam.d/su</b> and uncomment the following line:

<pre>session    required   pam_limits.so</pre>

Edit <b>/etc/neo4j/neo4j.conf</b> and uncomment the following line:

<pre>dbms.connector.http.address=0.0.0.0:7474</pre>

Restart the machine:

<pre>ubuntu@<b>&lt;public-ip&gt;</b>:/$ sudo reboot</pre>

SSH back and restart Neo4j:

<pre>ubuntu@<b>&lt;public-ip&gt;</b>:/$ sudo /usr/bin/neo4j restart</pre>


<a name="web"/>
### Web interface

Open <b>&lt;public-ip&gt;:7474/browser/</b> in a borwser.

If you connect to Neo4j for the first time, you’re asked to change the password for the default user account “neo4j/neo4j”.

You can type commands into the command line on the top.
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Neo4j_images/neo1.png)


<a name="cypher"/>
### Cpyher

Neo4j's query language allows us to describe and query complex graph relations.

<a name="load"/>
#### Load data from a CSV file

Create the file <b>friendships.csv</b> and add the following lines to it:
<pre>
1,2
1,3
1,4
2,3
5,6
6,7
7,5
</pre>

Create the import folder and copy this csv file there.

<pre>
sudo mkdir /usr/share/neo4j/import
</pre>

#### 1. Via web interface

  For up to medium sized files we can use the web interface to import the graph. Copy the following code to Neo4j's command line:

  <pre>
  LOAD CSV FROM 'file:///friendships.csv' AS line
  MERGE (n:person {user_id : line[0]})
  WITH line, n
  MERGE (m:person {user_id : line[1]})
  WITH m,n
  MERGE (n)-[:FRIEND]-(m);
  </pre>

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Neo4j_images/neo2.png)

  Click on the Database icon on the left and then on the Node labels to visualize the graph.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Neo4j_images/neo3.png)


#### 2. Via command line




<a name="query"/>
#### Example query

As an example let's calculate the shortes path distance between 2 users.

Type the following to Neo4j's command line:

<pre>
MATCH (u1:person { user_id: "1"}),(u2: person { user_id: "4" }),
p = shortestPath((u1)-[*..150]-(u2)) RETURN length(p) as length
</pre>


