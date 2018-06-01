## Description
**Kafka** is a distributed streaming platform developed by **Apache**, which focuses on the **publisher/subscriber** design pattern for **message** processing and data **synchronization** in microservices architectures.

## Why Kafka?
It simplifies the process of implementing **sender** and **receiver** logic by using **KafkaTemplate** for submission and **@KafkaListener** for retrieval, with very minimal configuration.

## Installation
**Kafka** needs **ZooKeeper**'s cluster environment in order to function, there are three ways to install it and start it up:
1) Linux stand-alone installation: [Kafka Linux](http://kafka.apache.org/quickstart)
2) EC2 specific installation: [Kafka EC2](https://blog.knoldus.com/2017/04/19/installing-and-running-kafka-on-aws-instance-centos/) -> _The one that we are currently using_
3) Within Docker: [Kafka Docker](https://hub.docker.com/r/wurstmeister/kafka/)

### Optional Installation Knowledge
+ **Note:** the Kafka server configuration is located in a file called **~/kafka_2.11-1.1.0/config/server.properties**.
+ **Modifications** in *server.properties*: `advertised.listeners=PLAINTEXT://kafka-ec2-dns:9092`
+ **Logs location**: `~/kafka-logs` and `~/zookeeper-logs` (these are both **files**, not folders)
+ **Startup ZooKeeper**: `nohup ~/kafka_2.11-1.1.0/bin/zookeeper-server-start.sh ~/kafka_2.11-1.1.0/config/zookeeper.properties > ~/zookeeper-logs &`
+ **Startup Kafka**: `nohup ~/kafka_2.11-1.1.0/bin/kafka-server-start.sh ~/kafka_2.11-1.1.0/config/server.properties > ~/kafka-logs &`. This is important if the Kafka broker goes down, to confirm it's not running: `netstat -tulpn`, if there is no process listening to port `9092`, the broker is down.
+ For more commands like **creating** a topic, **deleting** a topic, **checking** if a topic exists, refer to the Kafka documentation.

## Instance Location
Only trainers have access to the Broker location and keys, this location shouldn't be shared lightly and it should be only used for development purposes.

+ Once you have the location, set up in your machine an environment variable called: **KAFKA_URL**
+ The environment variable should have: **trainer-provided-location:9092**

## Sender Configuration
There is already predefined configuration for the Sender's on the Kafka framework, however, there is one crucial configuration needed in the application.properties or application.yml of each sender of the architecture:

Kafka Broker Location: `spring.kafka.bootstrap-servers=${KAFKA_URL}`

## UUID
The UUID is only used when sending messages to a clone of the same service so that a message is not processed by the sender of the message. Reference batch implementation of batch.register.t, batch.update.t, batch.delete.t of sender and receiver. See:

* [Gambit Batch Service - Sender](https://github.com/revalution/gambit-batch-service/blob/staging/src/main/java/com/revature/gambit/messaging/Sender.java) 
* [Gambit Batch Service - Receiver](https://github.com/revalution/gambit-batch-service/blob/staging/src/main/java/com/revature/gambit/messaging/Receiver.java)

## Sender Logic
```
@Component
public class Sender {

	private static Logger logger = Logger.getLogger(Sender.class);
	
	private static final ObjectMapper mapper = new ObjectMapper();
	
	@Autowired
	private KafkaTemplate<String, String> template;
	
	public void send(String topic, Object payload) {
		logger.info("Sending payload for topic: " + topic);
		try {
			template.send(topic, mapper.writeValueAsString(payload));
		} catch (Exception e) {
			logger.error("Couldn't stringify POJO in sender.", e);
		}
	}
}
```
+ **KafkaTemplate** already has pre-configured data within, like the default **Serializer** which is String for both the key and the value of the message, and the broker location that we configured.
+ The **Sender** object should be injected in any **Service** bean that needs to send messages.
+ There is no need for more than one sender method since we can **marshal** everything into a **JSON**.
+ If the **topic** doesn't exist in the Broker, **Spring Kafka** will create it for us automatically.

## Receiver Configuration
Besides the Broker location, the receivers need some additional configuration, like the group-id which should be the name of our environment -> **gambit**, and the offset-reset strategy -> **earliest** (so we can subscribe to old unread messages).

Kafka Broker Location: `spring.kafka.bootstrap-servers=${KAFKA_URL}`
Group id: `spring.kafka.consumer.group-id=gambit`
Offset stategy: `spring.kafka.consumer.auto-offset-reset=earliest`

## Receiver Logic
```
@Component
public class Receiver {
	
	private static Logger logger = Logger.getLogger(Receiver.class);
	
	private static final ObjectMapper mapper = new ObjectMapper();
	
	@Autowired
	private UserService userService;
	
	@KafkaListener(topics = TOPIC_REGISTER_USER) 
	public void register(ConsumerRecord<String, String> record) {
		logger.info("Registering user: " +  record.value());
		try {
			userService.registerUser(mapper.readValue(record.value(), User.class));
		} catch (Exception e) {
			logger.error("Couldn't desirialize object while receiving payload.", e);
		}
	}
}
```

+ There should be a **@KafkaListener** for each kind of topic.
+ This is not the only approach that could be taken, but you can inject the services needed to perform those operations here in the *Receiver*.

## Best Practices
+ **Topics** can be located in a **properties file** of a config server if set-up [use @KafkaListener("${property.name}) for this approach], or, they can be static final Strings in a separate **utility class** if config server is not available.
+ Name of the topics should be: `nameOfService.operation` (e.g.: user.create, user.update, user.delete, batch.create, etc.)
+ Do **not** use dashes for the name of the topics since they can create issues in the Broker.
## Current Gambit Messages
Teams should modify this section by adding the current available messages being sent for each service.

### user-service
**sending to:**
* user.register.t
* user.update.t
* user.delete.t
* user.promote.t
* trainer.register.t
* trainer.update.t
* trainer.delete.t
* trainee.register.t
* trainee.update.t
* trainee.delete.t

**receiving from:**
* batch.delete.t

### batch-service
**sending to:**
* batch.register.t
* batch.update.t
* batch.delete.t
* batch.uuid.t

**receiving from:**
* all sending topics
* trainee.register.t
* trainee.update.t
* trainee.delete.t
* note.register.t
* note.update.t
* note.delete.t

### gambit-skills-service

Incomplete implementation can be found at the branch: [feature-kafka-and-logging](https://github.com/revalution/gambit-skills-service/tree/feature-kafka-and-logging/src/main/java/com/revature/gambit/skill/messaging) in the messages folder.

Needs to be updated with the new tests found in the staging branch of [gambit-batch-service](https://github.com/revalution/gambit-batch-service/tree/staging).

**needs sending and receiving**
* skill.register.t
* skill.update.t
* skill.delete.t
* skill.uuid.t
* skilltype.register.t
* skilltype.update.t
* skilltype.delete.t

**receiving from:**
* bucket.create.id.t


### gambit-question-bucket-service
**sending to:**
* bucket.create.id.t






