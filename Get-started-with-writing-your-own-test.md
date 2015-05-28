Writing your own configuration file is really easy with Andes Test Client (ATC).

In this article we'll go through a common set of use cases of performance testing and how you would configure ATC for that.

## Single publisher

#### Queue Publisher
First of all we'll write a test configuration to publish 100 messages to a queue named _TestQueue_

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

queue_publishers:
  - queue_name: testQueue
    message_count: 100

```

`initial_context_factory`, `connection_factory_name_prefix`, `connection_factory_name`, `client_id` and `virtualhost_name` are configurations that are needed for the underlying AMQP client. And these are pretty standard and you can copy them as it is. 

And we have defined the `username`, `password`, `hostname`, `port` values in global scope. And the created publisher uses these values. If we want to override them we can define the attribute at publisher scope. This will override the global attribute and the publisher will use the publisher scope attribute.   

Other values are statistic reporting related global scoped values that you don't need to worry at this moment. More details on attributes and their scopes can be found at [configuration attributes in detail](https://github.com/Asitha/andes-test-client/wiki/Configuration-attributes-in-detail) page.

And under **queue_publishers** we can specify publishers for a queue. and the attributes under publishers are pretty much self explanatory. If we want a topic publisher we can use the **topic_publishers** tag in place of **queue_publishers**.

#### Topic publisher

Configuration for a topic publisher is as follows. Here we are creating a topic publisher, publishing 100 messages to the topic _games.football.sriLanka_

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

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

username: admin
password: admin
hostname: localhost
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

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
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

queue_publishers:
  - queue_name: testQueue1
    message_count: 100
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
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

queue_publishers:
  - queue_name: testQueue
    message_count: 100

queue_subscribers:
  - queue_name: testQueue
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
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

topic_publishers:
  - queue_name: games.football.sriLanka
    message_count: 100
    parallel_threads: 2

durable_subscribers:
  - queue_name: games.football.sriLanka
    message_count: 200
    sub_id: mySubscription
    unsubscribe_on_finish: true

```

Note that we have the attribute **sub_id** and **unsubscribe_on_finish** attributes here. For durable subscriptions sub_id, for subscription id, attribute is mandatory. If Unsubscribe_on_finish is not present it will default to false. Hence the subscriber will disconnect at the end of test.

## Transactional publishing

To publish messages in a transactional manner you can use the following configuration.

```
initial_context_factory: org.wso2.andes.jndi.PropertiesFileInitialContextFactory
connection_factory_name_prefix: connectionfactory
connection_factory_name: andesConnectionfactory

client_id: carbon
virtualhost_name: carbon

username: admin
password: admin
hostname: localhost
port: 5672
print_per_messages: 1000

console_report_enable: true
console_report_update_interval_seconds: 120

jmx_report_enable: false

csv_report_enable: true
csv_report_update_interval_seconds: 1

csv_gauges_update_interval_milis: 1000

queue_publishers:
  - queue_name: testQueue
    message_count: 100
    transaction_enable: true
    transaction_batch_size: 100
    failover_params: failover='roundrobin'&brokerlist='tcp://192.168.1.33:5672?connectdelay='1000'&connecttimeout='3000'&retries='1';tcp://192.168.1.33:5673?connectdelay='1000'&connecttimeout='3000'&retries='1''

queue_subscribers:
  - queue_name: testQueue
    port: 5672
    message_count: 100
```

Additions here are the `transaction_enable`, `failover_params` and `transaction_batch_size` attributes. 

By setting `transaction_enable` to `true` the publisher will publish messages in a transaction. 

If we set the `transaction_batch_size` we inform the publisher to batch messages in a transaction before committing. This is the maximum batch size of a commit. This can be a lesser value. Underneath client uses Disruptor to batch and commit messages to the broker.  

`failover_params` can also be defined if you are trying a transaction based publishing in a failover scenario. This is the same failover param string used in underlying Andes client.

For more details on the attributes see the [Configuration attributes in detail](https://github.com/Asitha/andes-test-client/wiki/Configuration-attributes-in-detail) page