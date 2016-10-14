##Introduction

Before we begin, it’s important to roughly understand the three components of Hadoop:

1. Hadoop Distributed File System (HDFS) is a distributed file system based off Google File System (GFS) that splits files into “blocks” and stores them redundantly on several relatively cheap machines, known as DataNodes.  Access to these DataNodes is coordinated by a relatively high-quality machine, known as a NameNode.  

1. Hadoop MapReduce (based off Google MapReduce) is a paradigm for distributed computing that splits computations across several machines.  In the Map task, each machine in the cluster calculates a user-defined function on a subset of the input data.  The outputted data of the Map task is shuffled around the cluster of machines to be grouped or aggregated in the Reduce task.

1. YARN (unofficially Yet Another Resource Negotiator) is a new feature in Hadoop 2.0 (released in 2013) that manages resources and job scheduling, much like an operating system.  This is an important improvement, especially in productions with multiple applications and users, but we won’t focus on this for now.


## Spin up AWS Instances

t2.micro instances should be sufficient to start playing with HDFS and MapReduce. The current setup uses the Ubuntu Server 14.04 LTS (HVM), SSD Volume Type. Be sure to terminate the instances if you want AWS to keep more free credits for the month. For practice you can try spinning up 4 nodes, treating one as the namenode(master) and the remaining three as datanodes.

## Setup passwordless SSH

The namenode of the Hadoop cluster must be able to communicate with the datanodes without requiring a password.


## Copy AWS pem-key from localhost to namenode

* replace ~/.ssh/**personal-aws.pem** with your AWS account pem key

* replace **namenode-public-dns** with your namenode public-dns (e.g. ubuntu@ec2-51-141-153-211.us-west-2.compute.amazonaws.com)

<pre>
<b>localhost</b>$ scp -o "StrictHostKeyChecking no" -i ~/.ssh/<b>personal-aws.pem</b> ~/.ssh/<b>personal-aws.pem</b> ubuntu@<b>namenode-public-dns</b>:~/.ssh
</pre>

## SSH into the namenode
<pre>
<b>localhost</b>$ ssh -i ~/.ssh/<b>personal-aws.pem</b> ubuntu@<b>namenode-public-dns</b>
</pre>

## Generate an authorization key for the namenode

<pre>
<b>namenode</b>$ sudo apt-get update
<b>namenode</b>$ sudo apt-get install ssh rsync
<b>namenode</b>$ ssh-keygen -f ~/.ssh/id_rsa -t rsa -P ""
<b>namenode</b>$ sudo cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

<b>Make sure you can successfully perform passwordless ssh by entering:</b>
<b>namenode</b>$ ssh localhost

<b>When prompted to add the host, type yes and then enter</b>

The authenticity of host 'localhost (127.0.0.1)' can't be established. ECDSA key fingerprint is ... Are you sure you want to continue connecting (yes/no)?
</pre>

## Copy the namenode’s id_rsa.pub to the datanodes’ authorized_keys
* This must be done for each datanode by changing the <b>datanode-public-dns</b>

<pre>
<b>namenode</b>$ cat ~/.ssh/id_rsa.pub | ssh -o "StrictHostKeyChecking no" -i ~/.ssh/*.pem ubuntu@<b>datanode-public-dns</b> 'cat >> ~/.ssh/authorized_keys'
</pre>

## Setup Hadoop cluster

Hadoop will be installed on the namenode and all the datanodes. The namenode and datanodes will be configured after the main installation.

Run the following on the **namenode** and all **datanodes** by SSH-ing into each node:

<pre>
Install java-development-kit
<b>name-or-data-node</b>$ sudo apt-get update
<b>name-or-data-node</b>$ sudo apt-get install openjdk-7-jdk

Install Hadoop
<b>name-or-data-node</b>$ wget http://mirror.symnds.com/software/Apache/hadoop/common/hadoop-2.7.1/hadoop-2.7.1.tar.gz -P ~/Downloads
<b>name-or-data-node</b>$ sudo tar zxvf ~/Downloads/hadoop-*.tar.gz -C /usr/local
<b>name-or-data-node</b>$ sudo mv /usr/local/hadoop-* /usr/local/hadoop

Set the JAVA_HOME and HADOOP_HOME environment variables and add to PATH in .profile
<b>name-or-data-node</b>$ nano ~/.profile
Add the following to the end of the file

export JAVA_HOME=/usr
export PATH=$PATH:$JAVA_HOME/bin

export HADOOP_HOME=/usr/local/hadoop
export PATH=$PATH:$HADOOP_HOME/bin

<b>name-or-data-node</b>$ . ~/.profile

Set the Java path for hadoop-env.sh
<b>name-or-data-node</b>$ sudo nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh

Find the line with export JAVA_HOME=${JAVA_HOME} and replace the ${JAVA_HOME} with /usr

e.g.
export JAVA_HOME=/usr

Configure core-site.xml
<b>name-or-data-node</b>$ sudo nano $HADOOP_HOME/etc/hadoop/core-site.xml

Scroll down to the <configuration> tag and add the following between the <configuration> tags

&lt;property&gt; 
   &lt;name>fs.defaultFS&lt;/name&gt;
   &lt;value>hdfs://<b>namenode-public-dns</b>:9000&lt;/value&gt;
&lt;property&gt; 

Be sure to also change the <b>namenode-public-dns</b> to your namenode's AWS public DNS

Configure yarn-site.xml
<b>name-or-data-node</b>$ sudo nano $HADOOP_HOME/etc/hadoop/yarn-site.xml

Scroll down to the <configuration&gt; tag and add the following between the <configuration> tags

&lt;property&gt;
   &lt;name&gt;yarn.nodemanager.aux-services&lt;/name&gt;
   &lt;value&gt;mapreduce_shuffle&lt;/value&gt;
&lt;/property&gt;
   
&lt;property&gt;
   &lt;name&gt;yarn.nodemanager.aux-services.mapreduce.shuffle.class&lt;/name&gt;
   &lt;value&gt;org.apache.hadoop.mapred.ShuffleHandler&lt;/value&gt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;yarn.resourcemanager.resource-tracker.address&lt;/name&gt;
   &lt;value&gt;<b>namenode-public-dns</b>:8025&lt;/value&gt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;yarn.resourcemanager.scheduler.address&lt;/name&gt;
   &lt;value&gt;<b>namenode-public-dns</b>:8030&lt;/value&gt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;yarn.resourcemanager.address&lt;/name&gt;
   &lt;value&gt;<b>namenode-public-dns</b>:8050&lt;/value&gt;
&lt;/property&gt;

Be sure to also change the <b>namenode-public-dns</b> to your namenode's AWS public DNS

Configure mapred-site.xml
First make a mapred-site.xml by copying the mapred-site.xml.template file
name-or-data-node$ sudo cp $HADOOP_HOME/etc/hadoop/mapred-site.xml.template $HADOOP_HOME/etc/hadoop/mapred-site.xml
name-or-data-node$ sudo nano $HADOOP_HOME/etc/hadoop/mapred-site.xml
Scroll down to the <configuration> tag and add the following between the <configuration> tags

&lt;property&gt;
   &lt;name&gt;mapreduce.jobtracker.address&lt;/name&gt;
   &lt;value&gt;<b>name-or-data-node</b>:54311&lt;/value&gt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;mapreduce.framework.name&lt;/name&gt;
   &lt;value&gt;yarn&lt;/value&gt;
&lt;/property&gt;

Be sure to also change the <b>namenode-public-dns</b> to your namenode's AWS public DNS
</pre>

## Configure Namenode

### SSH into the namenode
```
<b>localhost</b>$ ssh -i ~/.ssh/<b>personal-aws.pem</b> ubuntu@<b>namenode-public-dns</b>
```

### Add to hosts
```
<b>namenode</b>$ sudo nano /etc/hosts
```
The namenode and datanodes will be added to this list in the format of the public-dns followed by the node name. If you have 4 nodes in your Hadoop cluster, then 4 extra lines will be added to the file. Refer to the example:

> e.g. If I have a node with
> public-dns: ec2-52-35-169-183.us-west-2.compute.amazonaws.com
> private-dns: ip-172-31-41-149.us-west-2.compute.internal
> 
> the following is what should be added to the /etc/hosts file on the namenode:
> 
> ec2-52-35-169-183.us-west-2.compute.amazonaws.com           ip-172-31-41-149


### Configure hdfs-site.xml
<pre>

<b>namenode</b>$ sudo nano $HADOOP_HOME/etc/hadoop/hdfs-site.xml

Scroll down to the <configuration> tag and add the following between the <configuration> tags

&lt;property&gt;
   &lt;name&gt;dfs.replication&lt;/name&gt;
   &lt;value&gt;3&lt;/value&gt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;dfs.namenode.name.dir&lt;/name&gt;
   &lt;value&gt;file:///usr/local/hadoop/hadoop_data/hdfs/namenode&lt;/value&gt;
&lt;/property&gt;

<b>namenode</b>$ sudo mkdir -p $HADOOP_HOME/hadoop_data/hdfs/namenode

Change ownership of the newly created directory in the Hadoop folder
namenode$ sudo chown -R ubuntu $HADOOP_HOME
</pre>

### Add namenode and datanode names to masters and slaves files
<pre>
<b>namenode</b>$ sudo nano $HADOOP_HOME/etc/hadoop/masters

Add the first part of the namenode’s private DNS

e.g. private-dns: ip-172-31-41-148.us-west-2.compute.internal

ip-172-31-41-148

<b>namenode</b>$ sudo nano $HADOOP_HOME/etc/hadoop/slaves
Delete the localhost and replace with the datanode private DNS names


e.g. If you have 3 datanodes with
private-dns-1: ip-172-31-41-149.us-west-2.compute.internal
private-dns-1: ip-172-31-41-150.us-west-2.compute.internal
private-dns-1: ip-172-31-41-151.us-west-2.compute.internal

you'll add the following:

ip-172-31-41-149
ip-172-31-41-150
ip-172-31-41-151
</pre>

## Configure Datanodes
This must be done on each datanode you have in your Hadoop cluster

### SSH into the datanodes
<pre>
<b>localhost</b>$ ssh -i ~/.ssh/<b>personal-aws.pem</b> ubuntu@<b>datanode-public-dns</b>
</pre>

### Configure hdfs-site.xml
<pre>
<b>datanode</b>$ sudo nano $HADOOP_HOME/etc/hadoop/hdfs-site.xml

Scroll down to the <configuration> tag and add the following between the <configuration> tags

&lt;property&gt;
   &lt;name&gt;dfs.replication&lt;/name&gt;
   &lt;value&gt;3&lt;/value&rt;
&lt;/property&gt;

&lt;property&gt;
   &lt;name&gt;dfs.datanode.data.dir&lt;/name&gt;
   &lt;value&gt;file:///usr/local/hadoop/hadoop_data/hdfs/datanode&lt;/value&gt;
&lt;/property&gt;

<b>datanode</b>$ sudo mkdir -p $HADOOP_HOME/hadoop_data/hdfs/datanode

Change ownership of the newly created directory in the Hadoop folder
<b>datanode</b>$ sudo chown -R ubuntu $HADOOP_HOME
</pre>


## Start Hadoop services

### SSH into the namenode
<pre>
<b>localhost</b>$ ssh -i ~/.ssh/<b>personal-aws.pem</b> ubuntu@<b>namenode-public-dns</b>
</pre>

### Start HDFS
<b>namenode</b>$ hdfs namenode -format
<b>namenode</b>$ $HADOOP_HOME/sbin/start-dfs.sh
When asked “The authenticity of host ‘Some Node’ can’t be established. Are you sure you want to continue connecting (yes/no)?” type yes and press enter. **Even if there is no new prompt, you may need to do this several times - keep typing yes, then enter** since it’s the first time for Hadoop to log into each of the datanodes. 

You can go to **namenode-public-dns**:50070 in your browser to check if all datanodes are online. If the webUI does not display, check to make sure your EC2 instances have security group settings that include All Traffic and not just SSH.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/hdfs/hadoop-webui.png)

### Start YARN
<pre>
<b>namenode</b>$ $HADOOP_HOME/sbin/start-yarn.sh
</pre>

### Start Job History Server
<pre>
<b>namenode</b>$ $HADOOP_HOME/sbin/mr-jobhistory-daemon.sh start historyserver
</pre>

You can check if all the processes are running on the namenode by running
<pre>
<b>namenode</b>$ jps
10595 NameNode
10231 JobHistoryServer
11193 Jps
10944 ResourceManager
10810 SecondaryNamenode
</pre>
## Common HDFS command
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/hdfs/hdfs-common-commands.png)

### Example of working with HDFS
<pre>
# create local dummy file to place on HDFS
<b>namenode</b>$ echo “Hello this will be my first distributed and fault-tolerant data set\!” | cat >> my_file.txt

# list directories from top level of HDFS
<b>namenode</b>$ hdfs dfs -ls /
… should display nothing but the /tmp directory

# create /user directory on HDFS
<b>namenode</b>$ hdfs dfs -mkdir /user
<b>namenode</b>$ hdfs dfs -ls /

Found 2 items
drwxrwx---   - ubuntu supergroup          0 2015-09-13 19:25 /tmp
drwxr-xr-x   - ubuntu supergroup          0 2015-09-13 19:28 /user

# copy local file a few times onto HDFS
<b>namenode</b>$ hdfs dfs -copyFromLocal ~/my_file.txt /user
<b>namenode</b>$ hdfs dfs -copyFromLocal ~/my_file.txt /user/my_file2.txt
<b>namenode</b>$ hdfs dfs -copyFromLocal ~/my_file.txt /user/my_file3.txt

# list files in /user directory
<b>namenode</b>$ hdfs dfs -ls /user

Found 3 items
-rw-r--r--   3 ubuntu supergroup       50 2015-05-06 22:43 /user/my_file.txt
-rw-r--r--   3 ubuntu supergroup       50 2015-05-06 22:43 /user/my_file2.txt
-rw-r--r--   3 ubuntu supergroup       50 2015-05-06 22:43 /user/my_file3.txt

# clear all data and folders on HDFS
<b>namenode</b>$ hdfs dfs -rm /user/my_file*

15/05/06 22:49:06 INFO fs.TrashPolicyDefault: Namenode trash configuration: Deletion interval = 0 minutes, Emptier interval = 0 minutes.
Deleted /user/my_file.txt
15/05/06 22:49:06 INFO fs.TrashPolicyDefault: Namenode trash configuration: Deletion interval = 0 minutes, Emptier interval = 0 minutes.
Deleted /user/my_file2.txt
15/05/06 22:49:06 INFO fs.TrashPolicyDefault: Namenode trash configuration: Deletion interval = 0 minutes, Emptier interval = 0 minutes.
Deleted /user/my_file3.txt

<b>namenode</b>$ hdfs dfs -rmdir /user
</pre>
