ATC uses `conf/client.yaml` by default to configure test cases. This configuration file contains four scopes for configuration variables. You need to understand them to configure the client. They are

| Scope | Description |
|------| ------------|
| Global | Relevant to the whole test. for instance stat reporting. These values can be put only on top of the configuration. Not under publisher or subscriber configuration|
| PubSub | Common to subscribers and publishers. If put under global level publishers and subscribers will inherit that value unless it is overridden by setting a value at publisher or subscriber level. |
| Publisher | Only publisher related. Can only be used with a publishers |
| Subscriber | Only subscriber related. Can only be used with a subscribers | 

Following are the configurations and their types

| Variable | Scope | Type | Description |
|----------|-------|------|-------------|
| console_report_enable | Global | Boolean | Writes performance statistics to the console if enabled
| console_report_update_interval_seconds | Global | Integer | Time interval (milliseconds) between consecutive console reports 
| csv_report_enable | Global | Boolean | If true performance statistics will be saved in a csv format files in \<ATC_HOME\>/logs/metrics directory
| csv_report_update_interval_seconds | Global | Integer | Tme interval to update the csv files
| csv_gauges_update_interval_milis | Global | Integer | Gauge will calculate messages received and published within this interval. This is a rate per csvGaugeUpdateInterval
|jmx_report_enable | Global | Boolean | Outputs performance statistics through JMX. Through an application like JConsole performance stats can be viewed
|||||
| hostname | PubSub | String | Hostname of the connecting Message Broker
| port | PubSub | Integer | port of the connecting Message Broker node
| username | PubSub | String | username to log into Message Broker 
| password | PubSub | String | password to log into Message Broker
| queue_name | PubSub | String | Queue or topic name to publish or subscribe to
| id | PubSub | String | Unique id to identify each publisher or subscriber. If specifically not given automatically a value is given. *NOTE: if parallel_threads value is set id will get appended a number to make the id unique*
| parallel_threads | PubSub | Integer | Specify how many parallel publishers or subscribers needs to be spawned with the exact configuration. This avoids unwanted repetition of the same configuration to add multiple publishers or subscribers
| message_count | PubSub | Long | Number of messages a publisher should send or the number of messages a subscriber should expect to receive.
|failover_params| PubSub | String | underlying protocol specific failover parameters can be passed using this. example string would be as follows ``` failover='roundrobin'&brokerlist='tcp://10.100.5.94:5672?connectdelay='1000'&connecttimeout='3000'&retries='1';tcp://10.100.5.94:5673?connectdelay='1000'&connecttimeout='3000'&retries='1'' ```
| | | | |
| delay_between_messages | Publisher | Integer | Number of milliseconds delay between consecutive messages published. This can be used to regulate the publishing rate
| transaction_enable | Publisher | Boolean | Transactions publishing get enables with this configuration. Underlying protocol should support transactional publishing to use this feature.
| transaction_batch_size | Publisher | Integer | Maximum batch size of each transaction. Batch size will vary between 0 and *transaction_batch_size* 
||||
| sub_id | Subscriber | String | Subscriptionid for the durable subscribers for topics.
| unsubscribe_on_finish | Subscriber | Boolean | After receiving all messages subscriber will un-subscribe before closing connection. This is valid for durable topic subscriptions