# Table of Contents
1. [Introduction](#introduction)
2. [Requirements](#requirements)
3. [Dependencies](#dependencies)
4. [Clone Camus](#clone-camus)
5. [Configure Camus](#configure-camus)
6. [Run Camus](#run-camus)

# Introduction
Camus is a tool built by Linkedin which is essentially a distributed consumer running a MapReduce job underneath to consume messages from Kafka and save them to HDFS. It includes the following features and [more](https://github.com/confluentinc/camus):

* Automatic discovery of topics
* Avro schema management / In progress
* Date partitioning

Camus is great for the Kafka->HDFS pipeline as it keeps a track of the last offset consumed for a topic and also allows to whitelist and blacklist topics so that one can consume only a subset of topics. Moreover, it also compresses the data before saving it to HDFS which saves space by an order of magnitude. Camus is very easy to set up and is worth the time spent. You can read more about it [here](https://github.com/confluentinc/camus).

# Requirements
```
Zookeeper, Kafka, Hadoop
```
# Dependencies
Camus jar is built with maven. If you don’t have maven installed, Install it on the node you would be setting up Camus on.
<pre>
<b>node</b>:~$ sudo apt-get install maven
</pre>

# Clone Camus
This must be done on Hadoop namenode.

We will clone Camus and build the jar with maven. We will install Camus in `/usr/local`.
<pre>
<b>node</b>:~$ cd /usr/local/
<b>node</b>:~$ sudo git clone https://github.com/linkedin/camus.git
<b>node</b>:~$ sudo chown -R ubuntu camus
<b>node</b>:~$ cd ./camus/
<b>node</b>:~$ mvn clean package
</pre>

# Configure Camus
Here we set up the HDFS path and configure the Kafka broker ports
<pre>
<b>node</b>:~$ cd /usr/local/camus/camus-example/src/main/resources/
<b>node</b>:~$ vim camus.properties
<blockquote><b>
Change bolded italic text in 
/usr/local/camus/camus-example/src/main/resources/camus.properties
</b></blockquote>
############################################################################
…
…
…

# final top-level data output directory, sub-directory will be dynamically created for each topic pulled

etl.destination.path=<b><i>hdfs://<HDFS-namenode-public-dns>:9000/camus/topics </i></b>

# HDFS location where you want to keep execution files, i.e. offsets, error logs, and count files

etl.execution.base.path=<b><i>hdfs://<HDFS-namenode-public-dns>:9000/camus/exec </i></b>

# where completed Camus job output directories are kept, usually a sub-dir in the base.path

etl.execution.history.path=<b><i>hdfs://<HDFS-namenode-public-dns>:9000/camus/exec/history </i></b>
…
…
<blockquote><b>
Comment the following line
</blockquote></b>
#<b>camus.message.decoder.class=com.linkedin.camus.etl.kafka.coders.LatestSchemaKafkaAvroMessageDecoder</b>

<blockquote><b>
Add the following two lines 
</blockquote></b>
<b><i>camus.message.decoder.class=com.linkedin.camus.etl.kafka.coders.JsonStringMessageDecoder </i></b>

<b><i>etl.record.writer.provider.class=com.linkedin.camus.etl.kafka.common.StringRecordWriterProvider </i></b>
…
…
…
<b><i>kafka.brokers= </i></b>
<blockquote><b>
add a list of kafka broker node addresses with the kafka port.
e.g. kafka.brokers=&lt;public_dns_1&gt;:9092,&lt;public_dns_1&gt;:9092,&lt;public_dns_1&gt;:9092:9092 
No spaces between the commas or ‘=’ sign
</blockquote></b>
…
…
…
etl.output.codec=<b><i>gzip</i></b>
</pre>
After the configuration file is set, we need to have the camus jar and log4j.xml in hadoop’s path.
<pre>
<b>node</b>:~$ cp /usr/local/camus/camus-example/target/camus-example-0.1.0-SNAPSHOT-shaded.jar /usr/local/hadoop/etc/hadoop/
<b>node</b>:~$ cp /usr/local/camus/camus-example/src/main/resources/log4j.xml /usr/local/hadoop/etc/hadoop
</pre>
Now Camus is configured to consume messages from Kafka brokers. We can specify topics which should be ignored and the topics which should consume messages as follows:
<pre>
<blockquote><b>
You can black-list and white-list topics by specifying topic names in the following two lines in the /usr/local/camus/camus-example/src/main/resources/camus.properties file
</blockquote></b>
kafka.blacklist.topics=blacklist-topic1,blacklist-topic2
kafka.whitelist.topics=whitelist-topic1,whitelist-topic2
</pre>

# Run Camus
You first need to change the path to where the camus jar is and then submit the camus jar as a hadoop job.
<pre>
<b>node</b>:~$ cd /usr/local/hadoop/etc/hadoop/
<b>node</b>:~$ hadoop jar camus-example-0.1.0-SNAPSHOT-shaded.jar com.linkedin.camus.etl.kafka.CamusJob -P /usr/local/camus/camus-example/src/main/resources/camus.properties
</pre>
Copy the above two commands in a file and save it as a shell script and then you can execute that shell script from anywhere which means you can run camus from any directory.