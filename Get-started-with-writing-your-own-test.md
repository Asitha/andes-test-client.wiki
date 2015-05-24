Writing your own configuration file is really easy with Andes Test Client (ATC).

In this article we'll go through a common set of use cases of performance testing and how you would configure ATC for that.

## Single publisher

#### Queue Publisher
First of all we'll write a test configuration to publish 100 messages to a queue named **TestQueue**

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

queue_publishers:
  - queue_name: testQueue
    message_count: 100
    hostname: localhost
    port: 5672
    username: admin
    password: admin
```

`initial_context_factory`, `connection_factory_name_prefix`, `connection_factory_name`, `client_id` and `virtualhost_name` are configurations that are needed for the underlying AMQP client. And these are pretty standard and you can copy them as it is.

And under **queue_publishers** we can specify publishers for a queue. and the attributes under publishers are pretty much self explanatory. If we want a topic publisher we can use the **topic_publishers** tag in place of **queue_publishers**.

#### Topic publisher

Configuration for a topic publisher is as follows. Here we are creating a topic publisher, publishing 100 messages to the topic _**games.football.sriLanka**_

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

topic_publishers:
  - queue_name: games.football.sriLanka
    message_count: 100
    hostname: localhost
    port: 5672
    username: admin
    password: admin
```

Note that it's almost the same except for the **topic_publisher** tag. And the topic name is mentioned under queue_name configuration. (Here we don't have a value like topic_name, instead we are using the queue_name variable)

## Multiple Publishers

We can add multiple publishers in two ways. If we want three publishers with same configuration we can use something like following.

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

queue_publishers:
  - queue_name: testQueue
    message_count: 100
    hostname: localhost
    port: 5672
    username: admin
    password: admin
    parallel_threads: 3
```

In addition to the previous configurations we have introduced a **parallel_threads** attribute here to specify that we need three publishers sending 100 messages each.

If we want multiple publishers publishing to different brokers or with different attributes we have can't rely on the above. In that case we can have to publisher configurations as follows

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost

queue_publishers:
  - queue_name: testQueue1
    message_count: 100
    port: 5672
    parallel_threads: 3

  - queue_name: testQueue2
    message_count: 150
    port: 5673
    parallel_threads: 2

```

Note that we have moved `username`, `password` and `hostname` outside the **queue_publisher** tag. What we have done is we have moved those attributes to the global scope to avoid repetition. We can do that for attributes of scope **global** or **PubSub**. For more details on attribute scope please refer [this article](https://github.com/Asitha/andes-test-client/wiki/Configuration-attributes-in-detail)

##Subscribers

### Queue Subscriber

Following is a configuration with a queue publisher and a queue subscriber

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost

queue_publishers:
  - queue_name: testQueue
    message_count: 100
    port: 5672

queue_subscribers:
  - queue_name: testQueue
    port: 5672
    message_count: 100

```

Similar to publishers we can specify queue and topic subscribers under **queue_subscribers** and **topic_subscribers** tags respectively. 

#### Durable topic subscribers

For durable topic subscribers there is different tag **durable_subscribers** and it is as follows

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost

topic_publishers:
  - queue_name: games.football.sriLanka
    message_count: 100
    port: 5672
    parallel_threads: 2

durable_subscribers:
  - queue_name: games.football.sriLanka
    message_count: 200
    sub_id: mySubscription
    unsubscribe_on_finish: true

```

Note that we have the attribute **sub_id** and **unsubscribe_on_finish** attributes here. For durable subscriptions sub_id, for subscription id, attribute is mandatory. If Unsubscribe_on_finish is not present it will default to false. Hence the subscriber will disconnect at the end of test.

For more details on the attributes see the [Configuration attributes in detail](https://github.com/Asitha/andes-test-client/wiki/Configuration-attributes-in-detail) page