Startup local dev instance of Zookeeper, then Kafka

I used **homebrew** to install both, so currently executing out of the Cellar.  

`$ cd /usr/local/Cellar/kafka/0.10.0.0/libexec`  
`$ ./bin/zookeeper-server-start.sh config/zookeeper.properties`  
`$ ./bin/kafka-server-start.sh config/server.properties`  

Create the necessary topics ahead of time:  
`$ ./bin/kafka-topics.sh --create --topic twitter-message-stream --zookeeper localhost:2181 --partitions 1 --replication-factor 1`  
`$ ./bin/kafka-topics.sh --create --topic normalized-message-stream --zookeeper localhost:2181 --partitions 1 --replication-factor 1`  

Import this project into an IDE, and run the mock producer class:  
`MockTwitterStreamProducer`

Check the console to see if messages are being created.

Run the `TwitterStreamNormalizer` class.  
Check the console to see if messages are being parsed and normalized.  
Check Kafka, verify `twitter-message-stream` and `normalized-message-stream` topics are being populated.

If everything looks good so far, now its time to deploy the normalized to **flink**.

\~_Documentation still in Progress_\~  

Useful Flink Metrics:  
+ `twitterMessageStream.numRecordsOut`  
+ `normalizedMessageStream.numRecordsIn`
