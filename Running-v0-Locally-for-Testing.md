## Prerequisites

Install the following:

1. [apache-flink@1.3.2](https://flink.apache.org/)
1. [kafka@0.10.0.0](https://kafka.apache.org/)
1. [zookeeper@3.4.10](https://zookeeper.apache.org/)

### OR

On Mac, if you have homebrew installed:
```
$ brew install kafka apache-flink zookeeper
```  

Also, optionally [Kafka Tool](http://www.kafkatool.com/) for a visual representation of kafka topics/messages.  

Install the `social-cdm` jar to your local maven repo:  
```
$ git clone https://github.com/gitwrecked/social-cdm.git
$ cd social-cdm
$ ./gradlew publishToMavenLocal 
```  

Verify it was installed properly by checking your m2 repo for the new jar at  
`.m2/repository/com/gitwrecked/social/social-cdm/0.0.1-SNAPSHOT`   

**OR** attempt to build the social-normalizer project by running the following command:
```
$ ./gradlew jar
```  

---
## Steps  

1. Startup local dev instance of Zookeeper, then Kafka

1. I used **homebrew** to install both, so currently executing out of the Cellar.  
```
$ cd /usr/local/Cellar/kafka/0.10.0.0/libexec
$ ./bin/zookeeper-server-start.sh config/zookeeper.properties
$ ./bin/kafka-server-start.sh config/server.properties
```  

1. Create the necessary topics ahead of time:  
```
$ ./bin/kafka-topics.sh --create --topic twitter-message-stream --zookeeper localhost:2181 --partitions 1 --replication-factor 1
$ ./bin/kafka-topics.sh --create --topic normalized-message-stream --zookeeper localhost:2181 --partitions 1 --replication-factor 1
```

1. Import this project into an IDE, and run the mock producer class:  
`MockTwitterStreamProducer`

1. Check the console to see if messages are being created.

1. Run the `TwitterStreamNormalizer` class. Check the console to see if messages are being parsed and normalized. Check Kafka, verify `twitter-message-stream` and `normalized-message-stream` topics are being populated.

1. If everything looks good so far, stop the `TwitterStreamNormalizer` process.

1. Now its time to deploy the normalized to **flink**.

1. Start your local flink instance, mine is also located in Cellar:  
```
$ cd /usr/local/Cellar/apache-flink/1.3.2/libexec
$ ./bin/start-local.sh
```

1. Go to [http://localhost:8081/](http://localhost:8081/) to view the flink dashboard. 

1. Select **Submit a new Job** and find the jar on your local machine. If you have not generated it, run `./gradlew jar` from the root of the `social-normalizer` project. A fat jar will be built in the `build/libs` directory.

1. Select upload, and once uploaded, checkmark it. You'll now see an option to submit a job.

1. Specify the following and submit:  
```
Entry Class:com.gitwrecked.social.TwitterMessageStreamNormalizer
Parallelism:1
```

1. Now go to the running jobs tab and select your job, you'll see a graph with something like:
`source -> parse -> normalize -> sink`

1. Click the box, and you should now see tabs underneath the graph. Select task metrics and enable the following useful metrics:  
 `twitterMessageStream.numRecordsOut`  
 `normalizedMessageStream.numRecordsIn`  

1. At this point if `MockTwitterStreamProducer` is not running, execute the process again.  

1. You should be able to see data coming into flink, and you can verify by checking the metrics and by checking the `twitter-message-stream` and `normalized-message-stream` topics in `kafkatool`.   

\~_Documentation still in Progress_\~  