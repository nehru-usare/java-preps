# 05. KAFKA (Hands-on & Architecture)

## 05.01. Explain Apache Kafka Architecture conceptually.
**Concept Summary:** A distributed, partitioned, replicated commit log service. Unlike a traditional Message Queue (RabbitMQ), Kafka stores data on disk for a configurable period, allowing multiple "Consumers" to read the same data at their own pace.

**Detailed Answer:**
1. **Producer:** Sends messages (records) to specific Topics.
2. **Broker:** A single Kafka server. A cluster has many brokers for high availability.
3. **Topic:** A logical name for a stream of records (e.g., orders).
4. **Partition:** Topics are divided into partitions for horizontal scaling. Each partition is an ordered, immutable sequence of records.
5. **Consumer:** Reads messages from topics. Consumers are part of a "Consumer Group".

**Internal Working:**
Kafka uses a "Zero-Copy" mechanism. It doesn't copy data from the disk buffer to the application buffer then back to the socket buffer. Instead, it tells the OS to send data directly from the disk cache to the network card. This is why Kafka is incredibly fast—it can handle millions of messages per second on a single machine.

**Real-Time Project Example / Production Challenges:**
In our E-commerce app, our OrderService produces a message to the order-created topic. We have 5 different consumers (Inventory, Payment, Shipping, Notification, Analytics) all reading from the same topic. This decoupled our architecture completely—adding a new "Loyalty Point" service was as simple as adding a new consumer without touching the OrderService.

---

## 05.02. What are Kafka Partitions and why do we need them?
**Concept Summary:** Partitions allow a single topic to be split across multiple brokers, providing both parallelism (multiple consumers reading at once) and massive storage capacity.

**Detailed Answer:**
A single broker has a limit on how many messages it can handle. By partitioning a topic into 10 parts, we can spread those 10 parts across 5 different brokers. Each partition is an independent append-only log. 

**Internal Working:**
When a producer sends a message, it uses a "Partitioning Strategy".
1. **If a Key is provided:** Kafka hashes the key and always sends the same key to the same partition. This guarantees **Ordering** at the partition level.
2. **If no Key is provided:** Kafka uses a Round-Robin (or Sticky Partitioning) strategy to spread the load evenly.

**Real-Time Project Example:**
For our "Stock Price" topic, we use the StockSymbol as the Message Key. This ensures that all updates for "AAPL" always go to the same partition, so the consumer sees the price updates in the exact same order they were produced.

**Production Challenges:**
**Skewed Partitions.** If one key (e.g., a "Big Customer") has 100x more traffic than others, one partition will be slammed while others stay idle. We solved this by using a more granular key (e.g., customerId_orderDate) to distribute the load more evenly.

---

## 05.03. Explain Consumer Groups and the Rebalance mechanism.
**Concept Summary:** A Consumer Group allows a group of consumers to divide the work of reading from a topic. Each partition is assigned to exactly one consumer in the group.

**Detailed Answer:**
If a topic has 10 partitions and a consumer group has 2 consumers, each consumer will read from 5 partitions. If you add 8 more consumers, each will read from 1 partition. If you add an 11th consumer, it will sit idle. 

**Internal Working:**
When a consumer joins or leaves a group (e.g., because a Pod crashed), a **Rebalance** occurs. The "Group Coordinator" (a specific Kafka Broker) pauses all consumers, re-assigns the partitions, and tells everyone to start reading again.

**Production Challenges:**
**Stop-the-World Rebalances.** During a rebalance, no messages are processed. If your consumers are constantly crashing or falling behind, rebalances can cause massive latency spikes. 
**Solution:** We tuned our session.timeout.ms and heartbeat.interval.ms to distinguish between a temporary network glitch and a real crash, reducing the number of unnecessary rebalances.

---

## 05.04. Retention Policy: How long does Kafka keep data?
**Concept Summary:** Unlike a standard MQ that deletes data once it's consumed, Kafka keeps every message based on a time or size limit.

**Detailed Answer:**
1. **Time-Based:** log.retention.hours=168 (7 days). 
2. **Size-Based:** log.retention.bytes=1073741824 (1GB).
3. **Log Compaction:** Keeps only the **latest value** for a specific key (explained in 05.05).

**Real-Time Project Example:**
In our "Analytics Pipeline", we set the retention to 48 hours. This gives us enough time to fix our analytics service if it crashes over the weekend without losing any data. Once the service is fixed, it "catches up" by reading the old messages still stored in Kafka.

**Production Challenges:**
Running out of Disk Space! We once had a producer start sending massive 1MB messages instead of 1KB. Our disk filled up in 2 hours, crashing the entire broker.
**Best Practice:** Always have "Retention Bytes" set at the topic level to prevent a single buggy producer from crashing the whole hardware partition.

---

## 05.05. What is Log Compaction?
**Concept Summary:** A specialized retention policy where Kafka only keeps the most recent message for a given key, discarding older versions during periodic cleanup.

**Detailed Answer:**
Imagine a user-address topic. If user 123 changes their address 10 times, we don't care about the 9 old addresses. We only care about the current one. Compaction ensures that the log stays small and efficient.

**Internal Working:**
Kafka's "Cleaner" thread runs in the background. It scans the log and removes "Stale" records whose keys appear later in the same log.

**Real-Time Project Example / Best Practices:**
We use Log Compaction for our "Product Price" topic. When we need to "Warm Up" a new microservice cache, the service reads the compressed topic from the beginning. It gets the current price of every single product in the catalog very quickly, without reading millions of historical price changes.

---

## 05.06. Explain "Exactly-Once" Semantics (EOS) in Kafka.
**Concept Summary:** Ensuring that even if a producer retries or a consumer crashes, the message is processed and saved exactly once.

**Detailed Answer:**
Kafka supports three modes:
1. **At-Most-Once:** Message might be lost but never duplicated.
2. **At-Least-Once (Default):** Message won't be lost but might be duplicated.
3. **Exactly-Once:** Requires an "Idempotent Producer" and "Transactional API". 

**Internal Working:**
The "Idempotent Producer" assigns a unique sequence number to every message. If the Broker receives the same sequence number twice (due to a retry), it simply rejects it. Transactions (Read-Process-Write) allow a consumer to read from one topic and write to another atomically.

**Production Challenges:**
EOS adds a 10-20% latency overhead. We only enable it for our "Financial Ledger" services where a double-entry is a catastrophe. For our "Logging" services, we stick to "At-Least-Once" for maximum speed.

**Code Example:**
`java
// Spring Boot Property
spring:
  kafka:
    producer:
      acks: all
      retries: 2147483647
      properties:
        enable.idempotence: true
`

---

## 05.07. Replication Factor and In-Sync Replicas (ISR).
**Concept Summary:** How Kafka handles the failure of an entire broker without losing data.

**Detailed Answer:**
- **Replication Factor (RF):** If RF=3, every message is stored on 3 different brokers.
- **Leader:** The single broker that handles all reads and writes for a partition.
- **Follower:** Brokers that replicate data from the leader.
- **ISR:** The subset of followers that are "In-Sync" (current) with the leader.

**Internal Working:**
When a producer sends a message with cks=all, the leader waits until all ISRs have written the message to their disks before sending a "Success" to the producer. If a leader crashes, an ISR is automatically elected as the new leader.

**Real-Time Project Example / Production Challenges:**
We once had a network lag where all followers fell out of ISR. Since our producer was set to cks=all, it stopped being able to send messages entirely. 
**Solution:** We tuned min.insync.replicas=2 for a RF=3 topic. This means even if one follower is down, we can still produce data safely, but if two go down, we stop (prioritizing durability over availability).

---

## 05.08. What is a "Tombstone" in Kafka?
**Concept Summary:** A specialized message used in Log Compaction to signal that a key has been deleted.

**Detailed Answer:**
In a compacted topic, how do you delete a key? If you just stop sending messages for that key, the old value stays incompaction forever. To delete, the producer sends a message with the Key and a 
ull payload. This is called a tombstone.

**Internal Working:**
The "Cleaner" thread sees the null payload. It removes all previous versions of the key. After a configurable period (delete.retention.ms), the tombstone itself is also deleted, entirely purging the key from the topic.

**Real-Time Project Example:**
When a user deletes their account, we publish a tombstone message to the users topic. Our "Marketing" and "Auth" services see the null value and remove that user from their local caches instantly.

---

## 05.09. Kafka Producer Acks: 0, 1, and 'all'.
**Concept Summary:** Defines how many brokers must acknowledge a message before the producer considers it "Sent".

**Detailed Answer:**
1. **acks=0:** Producer doesn't wait for any ack. Fast but highly likely to lose data.
2. **acks=1 (Default):** Producer waits only for the **Leader** to acknowledge. If the leader crashes before replicating to followers, data is lost.
3. **acks=all (or -1):** Producer waits for the **Leader + all ISRs**. Most secure but slightly slower.

**Production Challenges:**
Using cks=1 caused us to lose data during a Kubernetes node restart. We switched to cks=all for our primary transactional streams. To mitigate the latency, we increased our uffer.memory and atch.size to allow the producer to send larger chunks of data at once.

---

## 05.10. Explain Message Key vs Value internally.
**Concept Summary:** A Kafka record consists of a Key, a Value, a Timestamp, and optional Headers. 

**Detailed Answer:**
The **Value** is your actual business data (usually JSON or Avro). The **Key** is used for two specific purposes:
1. **Partitioning:** (Explained in 05.02) Ensuring related messages go to the same consumer in order.
2. **Log Compaction:** (Explained in 05.05) Using the key as the identifier for the "latest version" check.

**Real-Time Project Example:**
In our TransactionHistory topic, the ccountId is the Key, and the full JSON transaction is the Value. This allows our banking dashboard to pull all transactions for one account in the exact order they happened, without needing to sort them in the UI.

---

## 05.11. Consumer Offsets: Manual vs Automatic Commits.
**Concept Summary:** An "Offset" is a simple integer representing the unique position of a record within a partition. Kafka uses offsets to track which messages a consumer has already read.

**Detailed Answer:**
1. **Auto-Commit (enable.auto.commit=true):** The consumer automatically sends the latest offset to Kafka every 5 seconds. This is simple but risky—if the consumer crashes after committing but before processing, data is lost.
2. **Manual Commit (enable.auto.commit=false):** The developer explicitly calls cknowledgment.acknowledge() only AFTER the business logic is successfully finished. This is the enterprise standard for data reliability.

**Internal Working:**
Kafka stores these offsets in a specialized internal topic called __consumer_offsets. When a consumer restarts, it asks Kafka: "Where did I leave off for this partition?", and Kafka gives it the last committed offset.

**Real-Time Project Example / Best Practices:**
In our FinanceService, we strictly use **Manual Commits**. We wrap our DB save logic in a @Transactional block. Only if the DB transaction succeeds do we call the Kafka commit. This ensures we never "skip" processing a financial record due to an auto-commit glitch.

**Code Example:**
`java
@KafkaListener(topics = "payments", groupId = "finance-group")
public void listen(ConsumerRecord<String, String> record, Acknowledgment ack) {
    processPayment(record.value());
    ack.acknowledge(); // Manual commit after success
}
`

---

## 05.12. Kafka Connect: What it is and why we use it.
**Concept Summary:** A specialized tool for streaming data between Kafka and other external systems (Databases, Elasticsearch, S3) without writing custom producer/consumer code.

**Detailed Answer:**
1. **Source Connectors:** Ingest data from a DB (using CDC like Debezium) into Kafka.
2. **Sink Connectors:** Export data from Kafka into a DB (like Snowflake or BigQuery).
Instead of writing a Spring Boot app with while(true) loops, you simply define a JSON configuration file and deploy it to the Kafka Connect cluster.

**Internal Working:**
Kafka Connect is a separate cluster from the Kafka Brokers. It handles the parallelism, error handling, and state management of the "Connectors" automatically.

**Real-Time Project Example:**
We use the **Debezium MySQL Connector** to stream all changes from our user database into a Kafka topic. This allows our "Profile Service" and "Rewards Service" to stay in sync with the main SQL DB in real-time without the main app ever knowing about it.

---

## 05.13. What are Kafka Headers?
**Concept Summary:** Metadata key-value pairs attached to a Kafka record, separate from the main payload (Value).

**Detailed Answer:**
Headers allow you to pass routing information or tracing metadata without polluting your business JSON objects. Common uses include:
1. **Sleuth/Zipkin Trace IDs:** For distributed tracing.
2. **Schema Version:** To tell the consumer which Avro schema version to use.
3. **Environment:** Tagging messages as prod or staging.

**Internal Working:**
Headers are stored in the record metadata. Consumers can read headers without full deserialization of the main Value, which is very fast.

**Real-Time Project Example:**
In our project, we use a Header called X-Source-System to identify which microservice produced the message. This allows our central "Auditor Service" to route messages to different storage locations based only on the header.

**Code Example:**
`java
// Producing with Header
ProducerRecord<String, String> record = new ProducerRecord<>("topic", "key", "value");
record.headers().add("correlation-id", UUID.randomUUID().toString().getBytes());
kafkaTemplate.send(record);
`

---

## 05.14. Handling Large Messages in Kafka.
**Concept Summary:** Kafka is optimized for small messages (1KB - 100KB). Sending 5MB or 10MB messages will crash your brokers or cause massive garbage collection pauses.

**Detailed Answer:**
How to handle large files/images? 
1. **Increase Limits:** (Worst practice) Increase max.request.size and message.max.bytes. This will bloat your disk and slow your cluster.
2. **Claim Check Pattern:** (Best practice) Upload the 10MB file to AWS S3. Then, produce a tiny 1KB Kafka message containing the **S3 URL**. The consumer reads the URL from Kafka and downloads the file from S3 directly.

**Production Challenges:**
We once had a dev try to send base64-encoded PDF files directly through Kafka. Our broker CPU spiked to 100% due to the sheer volume of data being moved. We implemented the **Claim Check Pattern**, which solved the latency issue and made our Kafka cluster stable again.

---

## 05.15. Kafka Streams vs Standard Consumer API.
**Concept Summary:** A lightweight Java library for building real-time stream processing applications (stateful transformations, joins, windowing) directly within your Spring Boot app.

**Detailed Answer:**
1. **Standard Consumer:** Just reads and processes messages one-by-one. It is stateless.
2. **Kafka Streams:** Allows you to count events over time ("How many logins in the last 5 minutes?"), join two streams, or aggregate data into a "KTable" (a local state store).

**Internal Working:**
Kafka Streams uses **RocksDB** (an embedded DB) on the local disk to store state. It automatically backs up this state to a "Changelog" topic in the Kafka Broker for high availability.

**Real-Time Project Example:**
In our "Fraud Detection" module, we use Kafka Streams to calculate the "Velocity" of transactions. If a user tries to pay 10 times in 1 minute, Kafka Streams identifies this windowing pattern in real-time and produces an alert to our "Security" topic.

---

## 05.16. Error Handling: Dead Letter Queues (DLQ) in Kafka.
**Concept Summary:** A separate topic where "bad" messages (e.g., failed JSON parsing, DB down) are sent so the main consumer can continue processing the rest of the stream.

**Detailed Answer:**
If a message causes an exception, we don't want to stop the whole consumer (which would block millions of' orders). Instead, we catch the exception, send the original message to a topic called order-service-dlq, and commit the original offset.

**Production Challenges / Best Practices:**
Never put "infinite retries" on a consumer without a DLQ. If a message is truly "poisonous" (e.g., invalid JSON), it will fail forever, blocking your pipeline.
**Solution:** We use Spring Kafka's DeadLetterPublishingRecoverer. After 3 retries, the message is automatically moved to the DLQ. We have a separate "DLQ Monitor" worker that alerts us on Slack when a message lands there.

**Code Example:**
`java
@Bean
public ConcurrentKafkaListenerContainerFactory kafkaListenerContainerFactory(
        DefaultErrorHandler errorHandler) {
    factory.setCommonErrorHandler(errorHandler);
    return factory;
}
`

---

## 05.17. What is Schema Registry and Avro?
**Concept Summary:** A centralized repository for managing the structure (Schema) of your Kafka messages to prevent "breaking changes" between producers and consumers.

**Detailed Answer:**
JSON is "flexible" which is bad for high-scale microservices. If a Producer renames a field, 10 Consumers will crash.
**Avro** is a binary format that requires a Schema. The **Schema Registry** stores the versions of these schemas. The Producer sends the "Schema ID" in the message header. The Consumer fetches the schema from the registry once and uses it to decode the binary data.

**Internal Working:**
Avro is much smaller than JSON because it doesn't store field names in every message—only the data values. This saves massive network bandwidth and disk space.

**Real-Time Project Example / Best Practices:**
In our project, we strictly use **Avro and Schema Registry** for all core transactional topics. We have a "Compatibility Mode" set to BACKWARD. This ensures that a Producer can never publish a message that breaks existing Consumers.

---

## 05.18. Producer Compression: GZIP vs Snappy vs LZ4.
**Concept Summary:** Compressing the data on the producer side before sending it over the network to save bandwidth and storage.

**Detailed Answer:**
1. **GZIP:** Best compression ratio but highest CPU cost.
2. **Snappy (Google):** Great balance between speed and compression. Kafka's default recommendation.
3. **LZ4:** Fastest compression with good ratios. 

**Production Challenges:**
Don't compress at the Broker level; it wastes Broker CPU. Always compress at the **Producer level**.
We switched from raw JSON to Snappy compression, and our network egress costs from AWS dropped by 45% because our Kafka payload size shrank by nearly half.

**Code Example:**
`yaml
spring:
  kafka:
    producer:
      compression-type: snappy
`

---

## 05.19. Kafka Broker Disk Performance: Zero Copy & OS Page Cache.
**Concept Summary:** Why Kafka is fast despite being a disk-based system.

**Detailed Answer:**
Kafka doesn't manage its own cache; it relies on the **Linux Page Cache**. When a producer writes data, it goes into the OS memory (RAM). If a consumer is "hot" (reading current data), it reads directly from the RAM buffer without the disk head ever moving.
**Zero Copy:** Kafka uses the sendfile() syscall to move data directly from the page cache to the Network Socket.

**Production Challenges:**
If your consumers are very "old" (reading 2-day-old data), Kafka will have to hit the physical Disk (Page Cache Miss). This can slow down the entire broker cluster. 
**Best Practice:** Always monitor your "Consumer Lag" and ensure your consumers are keeping up to stay in the fast "Page Cache" path.

---

## 05.20. Explain "Consumer Lag" and how to monitor it.
**Concept Summary:** The difference between the latest offset produced in Kafka and the offset currently being read by the consumer.

**Detailed Answer:**
A lag of 0 means the consumer is caught up. A lag of 1,000,000 means your app is "behind" and users are waiting for their orders or notifications.

**Production Challenges:**
How to monitor? 
1. **Kafka Lag Exporter:** Exports lag metrics to Prometheus/Grafana.
2. **Cruise Control:** Automatically rebalances partitions if a broker is overwhelmed.

**Real-Time Project Example:**
During a flash sale, our NotificationService lag hit 500,000. Users weren't getting their "Order Confirmed" emails for 20 minutes. We immediately scaled the number of Pods for the notification service from 2 to 10. Since the topic had 12 partitions, the 10 pods rebalanced and cleared the lag in under 2 minutes.


---

## 05.21. Explain Kafka Producer Batching (linger.ms and atch.size).
**Concept Summary:** Grouping messages together into a single network packet to improve throughput and reduce CPU overhead on the broker.

**Detailed Answer:**
By default, a producer sends a message as soon as it's ready. If you produce 1,000 messages per second, that's 1,000 network calls. 
1. **atch.size:** Max memory (in bytes) to buffer for a single partition.
2. **linger.ms:** How long to wait (e.g., 20ms) for more messages to arrive before sending the current batch.

**Internal Working:**
If either the batch size is reached OR the linger time expires, the producer sends the data. This "Coalescing" of messages reduces the number of headers being sent over the network, drastically improving performance.

**Real-Time Project Example / Production Challenges:**
We had a high-throughput logging service where each message was only 200 bytes. Our network latency was high. We set linger.ms=50 and atch.size=32768. This allowed the producer to "Wait" for up to 50ms to fill a 32KB packet. Our network utilization dropped by 70% while our throughput tripled.

---

## 05.22. Difference between Kafka and RabbitMQ.
**Concept Summary:** Choosing the right messaging tool based on the use case.

**Detailed Answer:**
- **RabbitMQ (Traditional MQ):** Smart Broker / Dumb Consumer. It tracks if a message is delivered and deletes it immediately. Great for complex routing (Exchanges) and task queues.
- **Kafka (Streaming Platform):** Dumb Broker / Smart Consumer. Kafka just appends to a log; the consumer tracks its own "Offset". Great for high-throughput, event-sourcing, and replaying old data.

**Real-Time Project Example / Best Practices:**
If you need a "Work Queue" where exactly one worker handles an email, **RabbitMQ** is easier. If you need a "Timeline of Events" where 5 different services read the same history at different speeds, **Kafka** is mandatory.

---

## 05.23. What are Sticky Partitions?
**Concept Summary:** An optimization to Kafka's default partitioning strategy introduced in newer versions (2.4+) to improve batching efficiency when no key is provided.

**Detailed Answer:**
In older versions, "Round-Robin" was used for keyless messages. This meant if you sent 5 messages, they went to 5 different partitions. This made batching impossible because each batch only had 1 message. 
**Sticky Partitioner** sends a "sticky" burst of messages to ONE partition until the atch.size is full, and only then switches to the next partition.

**Internal Working / Production Challenges:**
This improves throughput by 10-15% and reduces CPU usage because network packets are full. We upgraded our Kafka clients to the latest version specifically to take advantage of this without changing any code.

---

## 05.24. Explain Kafka Controller and its role.
**Concept Summary:** A specialized broker in the cluster responsible for managing partition leadership and replicas.

**Detailed Answer:**
In a cluster of 10 brokers, one is elected as the "Controller". It is the "Brain". If a broker crashes, the Controller:
1. Detects the failure.
2. Identifies all affected partitions where the dead broker was the Leader.
3. Automatically elects new Leaders from the In-Sync Replicas (ISR).
4. Broadcasts the new metadata to all other brokers so producers/consumers know where to go.

**Production Challenges:**
**Controller Failover.** If the Controller itself crashes, a new one must be elected. During this 1-2 second window, no new topics can be created and no leader elections can happen. We use Zookeeper (or KRaft in newer versions) to handle this failover election.

---

## 05.25. Dealing with "Poison Pill" messages.
**Concept Summary:** A message that is corrupted or malformed, causing the consumer to crash every time it tries to read it.

**Detailed Answer:**
If a message reaches the consumer and the JSON parser fails, the consumer crashes. Kafka retries. The consumer crashes again. This is a "Poison Pill" that halts your entire pipeline.

**Real-Time Project Example / Best Practices:**
We solved this by using a **DeserializationErrorHandler**. Instead of crashing, the error handler logs the bad message, sends it to a dead-letter-topic, and returns a "Null" or "Empty" object to the consumer so it can proceed to the next offset.

**Code Example:**
`java
// Spring Kafka configuration
@Bean
public ConsumerFactory<String, Object> consumerFactory() {
    return new DefaultKafkaConsumerFactory<>(
        config, new StringDeserializer(), 
        new ErrorHandlingDeserializer<>(new JsonDeserializer<>())
    );
}
`

---

## 05.26. What is the role of Zookeeper in Kafka?
**Concept Summary:** Historically, Zookeeper was the "External Manager" for Kafka clusters. It is being phased out in favour of **KRaft**.

**Detailed Answer:**
Zookeeper handled:
1. **Broker Registration:** Storing active broker IPs.
2. **Topic Configuration:** Storing replication factors and partition counts.
3. **Controller Election:** Choosing the master broker.
4. **ACLs:** Storing security permissions.

**Internal Working / Production Challenges:**
Zookeeper was a bottleneck and a point of failure for large clusters (500+ brokers). Maintaining two separate distributed systems (Kafka + Zookeeper) was a DevOps nightmare. The newer **KRaft (Kafka Raft)** protocol stores this metadata directly inside a special Kafka topic, making the system self-contained and much faster at leader elections.

---

## 05.27. Explain Kafka Connect "Distributed Mode" vs "Standalone Mode".
**Concept Summary:** Scaling your data ingestion/egress pipelines safely.

**Detailed Answer:**
1. **Standalone:** Runs on a single machine. If it crashes, all your connectors stop. Only used for local testing.
2. **Distributed:** Runs on a cluster of machines. If one node crashes, the "Connect Master" rebalances the connectors onto other healthy nodes. It is highly available and scales horizontally.

**Real-Time Project Example:**
In production, we run Kafka Connect in **Distributed Mode** on Kubernetes. We have 3 replicas. This allows us to sync data from our MySQL DB to Elasticsearch across 50 different tables simultaneously with high reliability.

---

## 05.28. Kafka Producer Retries and 'Duplicate Messages'.
**Concept Summary:** How the producer handles temporary network timeouts.

**Detailed Answer:**
If a producer sends a message and doesn't get an ACK from the broker within equest.timeout.ms, it will retry up to etries=MAX_INT.

**Production Challenges:**
A retry might cause a duplicate. If the Broker saved the message but the ACK was lost on the network, the Producer will send it again. 
**Solution:** We always enable **enable.idempotence=true**. This ensures the broker detects the duplicate sequence number and ignores the retry's data, guaranteeing Exactly-Once production.

---

## 05.29. Rebalance Latency and the "Incremental Cooperative Rebalance".
**Concept Summary:** A modern optimization to the rebalance algorithm introduced to reduce downtime during consumer group changes.

**Detailed Answer:**
In older versions, every rebalance was "Eager" (Stop-all-consumers). For large groups with 50 partitions, this caused a 10-second processing halt. 
The newer **Incremental Cooperative Rebalance** only pauses the specific partitions that are being moved. Most consumers keep working through the rebalance, reducing system "jolt".

**Best Practices:**
We strictly enforce using Kafka Client version 2.4+ in all our Java microservices to ensure we take advantage of this non-blocking rebalance logic.

---

## 05.30. In-Sync Replicas (ISR) and 'min.insync.replicas'.
**Concept Summary:** Configuring the balance between "High Availability" and "Data Safety".

**Detailed Answer:**
If a topic has eplication.factor=3, but min.insync.replicas=2, Kafka will only allow writes if AT LEAST 2 brokers are healthy and in-sync. 
If 2 brokers crash, and only 1 is left, the Producer with cks=all will receive a NotEnoughReplicasException. This ensures that your data is never stored on just one "at-risk" broker.

**Real-Time Project Example / Production Challenges:**
We use RF=3, min.insync=2 for our payments. During a maintenance window, we rebooted 2 brokers at once by mistake. Our producers stopped working. This was the **correct** behavior—we'd rather stop the system than risk losing a payment record if the last remaining broker also failed.
