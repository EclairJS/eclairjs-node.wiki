Many of the examples provided for Apache Spark have been replicated in EclairJS. The table below provides a catalog of these examples for easy navigation and cross-reference.

| Library   | EclairJS-Node | EclairJS-Nashorn | Apache Spark |
| ---       | ---           | ---              | ---          |
| Core      |
| | | [] () | [] () |
| SQL       |
| | | [sparkjdbc] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/sql/sparkjdbc.js) | [] () |
| | | [sparksql] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/sql/sparksql.js) | [JavaSparkSQL] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/sql/JavaSparkSQL.java) |
| Streaming |
|           |               | [direct_kafka_word_count] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/direct_kafka_word_count.js) | [JavaDirectKafkaWordCount] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/streaming/JavaDirectKafkaWordCount.java) |
|           |               | [kafka_word_count] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/kafka_word_count.js) | [JavaKafkaWordCount] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/streaming/JavaKafkaWordCount.java) |
|           |               | [network_word_count] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/network_word_count.js) | [JavaNetworkWordCount] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/streaming/JavaNetworkWordCount.java) |
|           |               | [queue_count] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/queue_count.js) | [JavaQueueStream] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/streaming/JavaQueueStream.java) |
|           |               | [recoverable_network_word_count] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/recoverable_network_word_count.js) | [JavaRecoverableNetworkWordCount] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/streaming/JavaRecoverableNetworkWordCount.java) |
|           |               | [twitter_popular_tags] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/streaming/twitter_popular_tags.js) |              |
| ml     |
| | | [word2vec_example] (https://github.com/EclairJS/eclairjs-nashorn/blob/master/examples/ml/word2vec_example.js) | [JavaWord2VecExample] (https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/ml/JavaWord2VecExample.java) |
| mllib     |
| | | [] () | [] () |