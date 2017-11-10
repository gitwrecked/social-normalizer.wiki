Startup local dev instance of Zookeeper, then Kafka

I used **homebrew** to install both, so currently executing out of the Cellar  

`$ cd /usr/local/Cellar/kafka/0.10.0.0/libexec`  
`$ ./bin/zookeeper-server-start.sh config/zookeeper.properties`  
`$ ./bin/kafka-server-start.sh config/server.properties`  

Import this project into IDE, and run the mock producer:  
**MockTwitterStreamProducer**

Check the console to see if messages are being sent to kafka

If so
