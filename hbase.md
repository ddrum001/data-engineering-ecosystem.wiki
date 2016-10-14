# HBase Dev

### Table of Contents
1. [Requirements](#requirements)

2. [Install HBase on all nodes](#install)

3. [Configure HBase on all Nodes](#configure)

4. [Start HBase on the Cluster](#start)

  4.1. [Starting Zookeeper on all nodes](#start_all)
  
  4.2. [Starting HDFS on all nodes, from the Master Node](#start_all)
  
  4.3. [Starting HBase](#start_hbase)
  
5. [Using HBase](#using)


<a name="requirements"/>
## Requirements

* At least 4 EC2 Instances (see [AWS Intro](aws))
* Hadoop Intro
* Zookeeper


<a name="install"/>
## Install HBase on all nodes
Install the latest stable version of HBase on each node in your Hadoop cluster, including the Master and the RegionServers (i.e. workers).

<pre>
<b>all-nodes:</b>~$ wget http://apache.mirrors.pair.com/hbase/stable/hbase-1.1.2-bin.tar.gz -P ~/Downloads
<b>all-nodes:</b>~$ sudo tar zxvf ~/Downloads/hbase*.gz -C /usr/local
<b>all-nodes:</b>~$ sudo mv /usr/local/hbase* /usr/local/hbase
</pre>

Add the following environment variables to the `~/.profile`

<pre>
export HBASE_HOME=/usr/local/hbase
export PATH=$PATH:$HBASE_HOME/bin
</pre>

Be sure to source the profile

<pre>
<b>all-nodes:</b>~$. ~/.profile
</pre>


<a name="configure"/>
## Configure HBase on all Nodes

Edit the `/usr/local/hbase/conf/hbase-site.xml` file on all the nodes 

<pre>
<b>all-nodes:</b>~$ sudo nano /usr/local/hbase/conf/hbase-site.xml
</pre>

Change the bolded text to match your setup

<pre>
&lt;configuration&gt;
  &lt;property&gt;
    &lt;name&gt;hbase.rootdir&lt;/name&gt;
    &lt;value&gt;hdfs://<b>master-public-dns:9000</b>/hbase&lt;/value&gt;
  &lt;/property&gt;
  &lt;property&gt;
    &lt;name&gt;hbase.cluster.distributed&lt;/name&gt;
    &lt;value&gt;true&lt;/value&gt;
  &lt;/property&gt;
  &lt;property&gt;
    &lt;name&gt;hbase.zookeeper.quorum&lt;/name&gt;
	&lt;value&gt;<b>zookeeper1-private-DNS,zookeeper2-private-DNS,zookeeper3-private-DNS,zookeeper4-private-DNS</b>&lt;/value&gt;
  &lt;/property&gt;
&lt;/configuration&gt;
</pre>

For example, this last property might read:
<pre>
&lt;value&gt;ip-172-31-17-115.ec2.internal,ip-172-31-17-114.ec2.internal,ip-172-31-17-113.ec2.internal,ip-172-31-17-112.ec2.internal&lt;/value&gt;
</pre>

Edit the `/usr/local/hbase/conf/hbase-env.sh` file on all the nodes 

<pre>
<b>all-nodes:</b>~$ sudo nano /usr/local/hbase/conf/hbase-env.sh
</pre>

Find the line below and remove the # to uncomment.  Change it to /usr

<pre>
# The java implementation to use.  Java 1.7+ required.
export JAVA_HOME=<b>/usr</b>
</pre>

Find the line below and remove the # to uncomment.  Change it to false so that HBase doesn’t manage Zookeeper (otherwise Zookeeper will stop when HBase stops)

<pre>
# Tell HBase whether it should manage it's own instance of Zookeeper or not.
export HBASE_MANAGES_ZK=<b>false</b>
</pre>

Edit the `/usr/local/hbase/conf/regionservers` file on all the nodes 

<pre>
<b>all-nodes:</b>~$ sudo nano /usr/local/hbase/conf/regionservers
</pre>

Remove the localhost and replace it with the private DNS of ONLY the worker nodes. For example:

<pre>
ip-172-31-17-114.ec2.internal
ip-172-31-17-113.ec2.internal
ip-172-31-17-112.ec2.internal
</pre>

Edit the `/usr/local/hbase/conf/backup-masters` file on all the nodes 

<pre>
<b>all-nodes:</b>~$ sudo nano /usr/local/hbase/conf/backup-masters
</pre>

Remove the localhost and replace it with the private DNS of any worker nodes.  These will take over if the master becomes unavailable. For example:

<pre>
ip-172-31-17-114.ec2.internal
</pre>

Change ownership of the HBase directory on all nodes

<pre>
<b>all-nodes:</b>~$ sudo chown -R ubuntu $HBASE_HOME
</pre>


<a name="start"/>
## Start HBase on the Cluster

<a name="start_all"/>
### Starting Zookeeper on all nodes

Prior to starting HBase, make sure that Zookeeper is running correctly as described in the Zookeeper Dev, which you can check with:

<pre>
<b>all-nodes:</b>~$ echo srvr | nc localhost 2181
</pre>

If you don’t see an output, start Zookeeper with:

<pre>
<b>all-nodes:</b>~$ sudo /usr/local/zookeeper/bin/zkServer.sh start
</pre>

<a name="start_master"/>
### Starting HDFS on all nodes, from the Master Node

You’ll also need HDFS started, which you can check <b>from the Master node</b>:

<pre>
master-node:~$ hdfs dfs -ls /
</pre>

If you don’t see an output, start HDFS with:
<pre>
master-node:~$ sudo $HADOOP_HOME/sbin/start-dfs.sh
</pre>

<a name="start_hbase"/>
### Starting HBase

<pre>
master-node:~$ sudo $HBASE_HOME/bin/start-hbase.sh
</pre>

You can go to <b>namenode-public-dns</b>:16010 in your browser to check if it’s working

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/hbase/hbase1.png)

<a name="using"/>
## Using HBase
Begin using the shell by going thru the examples [here](http://hbase.apache.org/book.html#shell_exercises).
