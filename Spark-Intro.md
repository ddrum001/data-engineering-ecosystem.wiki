# Introduction

Spark is a general computation engine that uses distributed memory to perform fault-tolerant computations with a cluster.  Even though Spark is relatively new, it’s one of the hottest open-source technologies at the moment and has begun to surpass Hadoop’s MapReduce model.  This is partly because Spark’s Resilient Distributed Dataset (RDD) model can do everything the MapReduce paradigm can, and more.  In addition, Spark can perform iterative computations at scale, which opens up the possibility of performing machine learning algorithms (with the Spark MLlib tool) much, much quicker than with Hadoop alone.

# Dependencies
AWS Instances - minimum t2.medium due to memory usage
Hadoop 2.4 or higher

# Setup Spark standalone
Spark will be installed on the master and all the workers. The workers will be then configured by modifying the spark-env.sh on the master node.

Run the following on the master and all workers by SSH-ing into each node:

<pre>
Install java-development-kit and scala
<b>master-worker-node</b>$ sudo apt-get update
<b>master-worker-node</b>$ sudo apt-get install openjdk-7-jdk scala

Install sbt
<b>master-worker-node</b>$ wget https://dl.bintray.com/sbt/debian/sbt-0.13.7.deb -P ~/Downloads
<b>master-worker-node</b>$ sudo dpkg -i ~/Downloads/sbt-0.13.7.deb
<b>master-worker-node</b>$ sudo apt-get install sbt

Install Spark
<b>master-worker-node</b>$ wget http://apache.mirrors.tds.net/spark/spark-1.6.1/spark-1.6.1-bin-hadoop2.6.tgz -P ~/Downloads
<b>master-worker-node</b>$ sudo tar zxvf ~/Downloads/spark-1.6.1-bin-hadoop2.6.tgz -C /usr/local
<b>master-worker-node</b>$ sudo mv /usr/local/spark-1.6.1-bin-hadoop2.6 /usr/local/spark
<b>master-worker-node</b>$ sudo chown -R ubuntu /usr/local/spark

Set the SPARK_HOME environment variable and add to PATH in .profile
<b>master-worker-node</b>$ sudo nano ~/.profile
Add the following to ~/.profile and source it

export SPARK_HOME=/usr/local/spark
export PATH=$PATH:$SPARK_HOME/bin

<b>master-worker-node</b>$ . ~/.profile

Set the Java path for spark-env
<b>master-worker-node</b>$ cp $SPARK_HOME/conf/spark-env.sh.template $SPARK_HOME/conf/spark-env.sh

<b>master-worker-node</b>$ sudo nano $SPARK_HOME/conf/spark-env.sh
Add the following to the spark-env.sh

export JAVA_HOME=/usr
export SPARK_PUBLIC_DNS="&lt;<b>public-dns</b>&gt;"
export SPARK_WORKER_CORES=$(echo $(nproc)*3 | bc)

## Configure worker nodes on master
SSH into the master node and run the following:

SSH into master node
<b>localhost</b>$ ssh -i ~/.ssh/personal_aws.pem ubuntu@master-public-dns

Create a workers file under $SPARK_HOME/conf
<b>master-node</b>$ touch $SPARK_HOME/conf/workers

Add each worker’s public dns to the workers configuration file
<b>master-node</b>$ echo &lt;<b>worker-public-dns</b>&gt; | cat >> $SPARK_HOME/conf/workers

Start Spark on master
<b>master-node</b>$ $SPARK_HOME/sbin/start-all.sh
</pre>

You can check if your standalone cluster is up and running by checking the WebUI at `master-public-dns:8080`. The webpage should look like the following. Be sure the number of workers available matches what you expect. The example below is a cluster of 4 nodes with 3 acting as workers.
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/spark_intro/spark_master_ui.png)

# Word Count problem with the spark-shell REPL on the master node
## Make example text file and load it onto HDFS
<pre>
<b>master-node</b>$ mkdir ~/spark-examples
<b>master-node</b>$ nano ~/spark-examples/test.txt
</pre>
and insert the following text:
```
Alice sits drowsily by a riverbank, bored by the book her older sister reads to her.
Out of nowhere, a White Rabbit runs past her, fretting that he will be late.
The Rabbit pulls a watch out of his waistcoat pocket
and runs across the field and down a hole.
```
We can now copy this onto HDFS so all the worker nodes can access the file. If the user folder has not been created yet, please make it on HDFS
<pre>
<b>master-node</b>$ hdfs dfs -mkdir /user
<b>master-node</b>$ hdfs dfs -copyFromLocal ~/spark-examples/test.txt /user/test.txt
</pre>
## Start the Spark shell
Run the following to start the REPL. master-hostname refers to the hostname of your master node. You can find the hostname of your master node with the following command.
<pre>
<b>master-node</b>$ hostname
ip-172-31-8-228
</pre>
<pre>
<b>master-node</b>$ $SPARK_HOME/bin/spark-shell --master spark://master-hostname:7077
</pre>
or if you want to use PySpark
<pre>
<b>master-node</b>$ $SPARK_HOME/bin/pyspark --master spark://master-hostname:7077
</pre>

You should see an output with the Spark ASCII art and ending with the scala> or >>> prompt.  
Note: The Spark REPL interprets file paths from the directory that you launched from, which is why we changed to the HOME(a.k.a. ~) directory before launching.  If you’re in a different directory, modify the file path accordingly or use CTRL + d to exit, change directories and launch the REPL again.  However, keep in mind that all values and variables are lost when you restart the REPL.

You can also go to `master-public-dns:4040` and check to see that you have the expected number of executors while running the Spark shell
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/spark_intro/spark_executors_ui.png)

We can now write WordCount in Scala or Python by executing three concise commands:
```
scala> val file = sc.textFile("hdfs://<public_dns>:9000/user/test.txt")
scala> val counts = file.flatMap(line => line.split(" "))
   .map(word => (word, 1))
   .reduceByKey(_ + _)
scala> counts.collect().mkString("\n")
```
or if you want to use PySpark
```
>>> file = sc.textFile("hdfs://<public_dns>:9000/user/test.txt")
>>> counts = file.flatMap(lambda line: line.split(" "))\
           .map(lambda word: (word, 1))\
           .reduceByKey(lambda a, b: a + b)
>>> res = counts.collect()
>>> for val in res:
>>>     print val
```

The first line simply loads the text file into a value named file using the special sc object, which stands for SparkContext and is used for interacting with the file system, similar to Hadoop’s Context class.  

The second command creates a value named counts that creates the key-value pairs for the word count; this is where all the logic is.  For each line, it makes a map and flattens it (i.e. turns a list of lists into one “flat list” of all the words) with words being split up by a space.  Each word in the list is then mapped to the corresponding key-value pair [i.e. (Rabbit, 1)] and then summed up by keys in an anonymous function (a.k.a. lambdas).  Part of the reason that this code is so concise is the functional programming style, but don’t worry about that now if you’re unfamiliar with it.

You may have noticed that reading the file in and performing the flatmap on the RDD was fairly fast to execute. Spark actually perform lazy evaluations which means it will not actually compute the output until a specific action is performed. Most of the functions in Spark can be classified as either a transformation or an action. When you pipe transformations together, such as flatmap and reduce, you are in fact creating a Directed Acyclic Graph (DAG) for the tasks to be performed. It is only when you call a function such as saveAsTextFile or collect that Spark will perform the full operation and send the data through the DAG. The purpose for this is that Spark will do its best to optimize this DAG for performance.

Your output should look like the following:

Scala ************* Python *************

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/spark_intro/scala_output.png) ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/spark_intro/python_output.png)        

Note that you can track this job using the WebUI at `master-public-dns:4040`
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/spark_intro/spark_jobs_ui.png)

You can enter CTRL + C to exit the REPL.
