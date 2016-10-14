# Spark Streaming Dev

Table of Contents

1. [Introduction](#introduction)

2. [Requirements](#requirements)

3. [Setting up the Kafka Interface](#kafka)

4. [Setting up Spark Streaming](#setupspark)

  4.1. [Setup your spark streaming directory](#setupdir)

  4.2. [Compile and submit job to Spark](#sparkjob)


<a name="introduction"/>
### Introduction

Spark Streaming brings Spark’s language-integrated API to stream processing, letting you write streaming jobs the same way you write batch jobs. It supports Java, Scala and Python. In this example, we will use Spark Streaming  and consume messages from Kafka in a distributed manner. 

<a name="requirements"/>
### Requirements
* AWS Cluster (4 Nodes)
* Spark
* HDFS
* Kafka

<a name="kafka"/>
### Setting up the Kafka Interface

Please go through the Kafka - Advanced DEV to create a topic with multiple (4) partitions and also have 8 threads from your local computer act as producers to the Kafka topic broker. 

Next we will read in each of these partitions in parallel into a Spark Streaming job and compute the average price and total volume for each source in the last 2 seconds.

<a name="setupspark"/>
### Setting up Spark Streaming

<a name="setupdir"/>
#### Setup your spark streaming directory

Create a folder for you project called stream-example. Your directory structure should look like the following.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Spark_streaming_images/ss1.png)

Let’s start with the build.sbt at the top level which will be used to build the Spark Streaming application. Place the following dependencies in the <b>build.sbt</b> file
<pre>
name := "price_data"

version := "1.0"

scalaVersion := "2.10.4"

libraryDependencies ++= Seq(
"org.apache.spark" %% "spark-core" % "1.3.0" % "provided",
"org.apache.spark" %% "spark-sql" % "1.3.0" % "provided",
"org.apache.spark" % "spark-streaming_2.10" % "1.3.0" % "provided",
"org.apache.spark" % "spark-streaming-kafka_2.10" % "1.3.0"
)

mergeStrategy in assembly := {
  case m if m.toLowerCase.endsWith("manifest.mf")          => MergeStrategy.discard
  case m if m.toLowerCase.matches("meta-inf.*\\.sf$")      => MergeStrategy.discard
  case "log4j.properties"                                  => MergeStrategy.discard
  case m if m.toLowerCase.startsWith("meta-inf/services/") => MergeStrategy.filterDistinctLines
  case "reference.conf"                                    => MergeStrategy.concat
  case _                                                   => MergeStrategy.first
}
</pre>


Since we will be using Kafka as our data stream, we must bring this in as a dependency using sbt assembly. Place the following into the <b>project/plugins.sbt</b> file
<pre>
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "0.12.0")
</pre>

Let’s now create the source file under the <b>src/main/scala</b> named <b>price_data.scala</b>. This file will compute the average price and total volume traded in the last 2 seconds for each data source by streaming data from the 4 Kafka partitions. Place the following into <b>price_data.scala</b>

```scala
import kafka.serializer.StringDecoder

import org.apache.spark.streaming._
import org.apache.spark.streaming.kafka._
import org.apache.spark.SparkConf
import org.apache.spark.rdd.RDD
import org.apache.spark.SparkContext
import org.apache.spark.sql._

object PriceDataStreaming {
  def main(args: Array[String]) {

    val brokers = "ec2-52-26-67-62.us-west-2.compute.amazonaws.com:9092"
    val topics = "price_data_part4"
    val topicsSet = topics.split(",").toSet

    // Create context with 2 second batch interval
    val sparkConf = new SparkConf().setAppName("price_data")
    val ssc = new StreamingContext(sparkConf, Seconds(2))

    // Create direct kafka stream with brokers and topics
    val kafkaParams = Map[String, String]("metadata.broker.list" -> brokers)
    val messages = KafkaUtils.createDirectStream[String, String, StringDecoder, StringDecoder](ssc, kafkaParams, topicsSet)

    // Get the lines and show results
    messages.foreachRDD { rdd =>

        val sqlContext = SQLContextSingleton.getInstance(rdd.sparkContext)
        import sqlContext.implicits._

        val lines = rdd.map(_._2)
        val ticksDF = lines.map( x => {
                                  val tokens = x.split(";")
                                  Tick(tokens(0), tokens(2).toDouble, tokens(3).toInt)}).toDF()
        val ticks_per_source_DF = ticksDF.groupBy("source")
                                .agg("price" -> "avg", "volume" -> "sum")
                                .orderBy("source")

        ticks_per_source_DF.show()
    }

    // Start the computation
    ssc.start()
    ssc.awaitTermination()
  }
}

case class Tick(source: String, price: Double, volume: Int)

/** Lazily instantiated singleton instance of SQLContext */
object SQLContextSingleton {

  @transient  private var instance: SQLContext = _

  def getInstance(sparkContext: SparkContext): SQLContext = {
    if (instance == null) {
      instance = new SQLContext(sparkContext)
    }
    instance
  }
}
```
<a name="sparkjob"/>
#### Compile and submit job to Spark

We can now build the project by calling the following from the top of the project directory and bring in the Kafka dependencies. This will create a jar containing the Kafka dependencies under the target/scala_2.10 folder

<pre>
master-node:~/stream-example$ sbt assembly
</pre>

Lastly we can build the project with the remaining dependencies with the following
<pre>
master-node:~/stream-example$ sbt package
</pre>

The project can then be submitted to Spark with the following
<pre>
master-node:~/stream-example$ spark-submit --class <name_from_build.sbt> --master spark://<hostname_or_first_part_of_private_DNS>:7077 --jars target/scala-2.10/price_data-assembly-1.0.jar target/scala-2.10/price_data_2.10-1.0.jar

e.g.
master-node:~/stream-example$ spark-submit --class PriceDataStreaming --master spark://ip-171-20-36-249:7077 --jars target/scala-2.10/price_data-assembly-1.0.jar target/scala-2.10/price_data_2.10-1.0.jar
</pre>

After some initialization you should start seeing results being computed and print to screen every 2 seconds.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Spark_streaming_images/ss2.png)
