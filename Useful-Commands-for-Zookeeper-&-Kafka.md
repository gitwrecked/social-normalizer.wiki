Console producer create message

`$ ./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic twitter-messages`  

Console consumer/producer startup  

`$ ./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-producer --zookeeper localhost:2181`  
`$ ./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test-producer` 


Check topics in Kafka  

`$ ./bin/kafka-topics.sh --list --zookeeper localhost:2181`  
`$ ./bin/kafka-topics.sh --create --topic parsedPayloadStream --zookeeper localhost:2181 --partitions 1 --replication-factor 1`

Start up commands for local instance  

`$ ./bin/kafka-server-start.sh config/server.properties`  
`$ ./bin/zookeeper-server-start.sh config/zookeeper.properties`  
`$ ./bin/zookeeper-server-stop.sh`
