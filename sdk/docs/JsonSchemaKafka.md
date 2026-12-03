

# JsonSchemaKafka


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**groupShareMaxGroups** | **Integer** | The maximum number of share groups allowed on the broker. |  [optional] |
|**saslOauthbearerExpectedAudience** | **String** | The (optional) comma-delimited setting for the broker to use to verify that the JWT was issued for one of the expected audiences. |  [optional] |
|**logMessageTimestampBeforeMaxMs** | **Integer** | The maximum difference allowed between the timestamp when a broker receives a message and the timestamp specified in the message. If message.timestamp.type&#x3D;CreateTime, a message will be rejected if the difference in timestamp exceeds this threshold. Applies only for messages with timestamps earlier than the broker&#39;s timestamp. (Default: 9223372036854775807 (Long.MAX_VALUE)) |  [optional] |
|**logMessageTimestampAfterMaxMs** | **Integer** | The maximum difference allowed between the timestamp when a broker receives a message and the timestamp specified in the message. If message.timestamp.type&#x3D;CreateTime, a message will be rejected if the difference in timestamp exceeds this threshold. Applies only for messages with timestamps later than the broker&#39;s timestamp. (Default: 9223372036854775807 (Long.MAX_VALUE)) |  [optional] |
|**groupMaxSessionTimeoutMs** | **Integer** | The maximum allowed session timeout for registered consumers. Longer timeouts give consumers more time to process messages in between heartbeats at the cost of a longer time to detect failures. |  [optional] |
|**logFlushIntervalMessages** | **Integer** | The number of messages accumulated on a log partition before messages are flushed to disk |  [optional] |
|**saslOauthbearerJwksEndpointUrl** | **String** | OIDC JWKS endpoint URL. By setting this the SASL SSL OAuth2/OIDC authentication is enabled. See also other options for SASL OAuth2/OIDC.  |  [optional] |
|**includeDenials** | **Boolean** | Whether to include denied authorization attempts in the audit log. |  [optional] |
|**maxConnectionsPerIp** | **Integer** | The maximum number of connections allowed from each ip address (defaults to 2147483647). |  [optional] |
|**saslOauthbearerExpectedIssuer** | **String** | Optional setting for the broker to use to verify that the JWT was created by the expected issuer. |  [optional] |
|**logIndexSizeMaxBytes** | **Integer** | The maximum size in bytes of the offset index |  [optional] |
|**autoCreateTopicsEnable** | **Boolean** | Enable auto creation of topics |  [optional] |
|**logIndexIntervalBytes** | **Integer** | The interval with which Kafka adds an entry to the offset index |  [optional] |
|**groupConsumerHeartbeatIntervalMs** | **Integer** | The heartbeat interval given to the members of a consumer group using the consumer rebalance protocol. Must be between group.consumer.min.heartbeat.interval.ms and group.consumer.max.heartbeat.interval.ms, and lower than group.consumer.session.timeout.ms. (Default: 5000 ms (5 seconds)) Requires Kafka 4.0 or later. |  [optional] |
|**recordType** | [**RecordTypeEnum**](#RecordTypeEnum) | user_operations records individual Kafka API calls (produce, fetch, etc.). user_activity records higher-level user actions. |  [optional] |
|**replicaFetchMaxBytes** | **Integer** | The number of bytes of messages to attempt to fetch for each partition (defaults to 1048576). This is not an absolute maximum, if the first record batch in the first non-empty partition of the fetch is larger than this value, the record batch will still be returned to ensure that progress can be made. |  [optional] |
|**groupConsumerMinSessionTimeoutMs** | **Integer** | The minimum session timeout allowed for consumer group members using the consumer rebalance protocol. Must not be greater than group.consumer.max.session.timeout.ms. (Default: 45000 ms (45 seconds)) Requires Kafka 4.0 or later. |  [optional] |
|**numPartitions** | **Integer** | Number of partitions for autocreated topics |  [optional] |
|**transactionStateLogSegmentBytes** | **Integer** | The transaction topic segment bytes should be kept relatively small in order to facilitate faster log compaction and cache loads (defaults to 104857600 (100 mebibytes)). |  [optional] |
|**replicaFetchResponseMaxBytes** | **Integer** | Maximum bytes expected for the entire fetch response (defaults to 10485760). Records are fetched in batches, and if the first record batch in the first non-empty partition of the fetch is larger than this value, the record batch will still be returned to ensure that progress can be made. As such, this is not an absolute maximum. |  [optional] |
|**logMessageTimestampType** | [**LogMessageTimestampTypeEnum**](#LogMessageTimestampTypeEnum) | Define whether the timestamp in the message is message create time or log append time. |  [optional] |
|**groupShareDeliveryCountLimit** | **Integer** | The maximum delivery attempts for a share-group record. |  [optional] |
|**aggregationPeriodSec** | **Integer** | Aggregation period in seconds over which audit log entries are batched before being emitted. |  [optional] |
|**connectionsMaxIdleMs** | **Integer** | Idle connections timeout: the server socket processor threads close the connections that idle for longer than this. |  [optional] |
|**logFlushIntervalMs** | **Integer** | The maximum time in ms that a message in any topic is kept in memory before flushed to disk. If not set, the value in log.flush.scheduler.interval.ms is used |  [optional] |
|**groupConsumerSessionTimeoutMs** | **Integer** | The timeout used to detect consumer group member failures when using the consumer rebalance protocol. Must be between group.consumer.min.session.timeout.ms and group.consumer.max.session.timeout.ms. (Default: 45000 ms (45 seconds)) Requires Kafka 4.0 or later. |  [optional] |
|**logPreallocate** | **Boolean** | Should pre allocate file when create new segment? |  [optional] |
|**logSegmentDeleteDelayMs** | **Integer** | The amount of time to wait before deleting a file from the filesystem |  [optional] |
|**messageMaxBytes** | **Integer** | The maximum size of message that the server can receive. |  [optional] |
|**groupSharePartitionMaxRecordLocks** | **Integer** | The maximum number of record locks allowed per share group partition. |  [optional] |
|**groupShareMinSessionTimeoutMs** | **Integer** | The minimum session timeout allowed for share group members. |  [optional] |
|**groupShareMaxSize** | **Integer** | The maximum number of members allowed in a share group. |  [optional] |
|**groupInitialRebalanceDelayMs** | **Integer** | The amount of time, in milliseconds, the group coordinator will wait for more consumers to join a new group before performing the first rebalance. A longer delay means potentially fewer rebalances, but increases the time until processing begins. The default value for this is 3 seconds. During development and testing it might be desirable to set this to 0 in order to not delay test execution time. |  [optional] |
|**logLocalRetentionBytes** | **Integer** | The maximum size of local log segments that can grow for a partition before it gets eligible for deletion. If set to -2, the value of log.retention.bytes is used. The effective value should always be less than or equal to log.retention.bytes value. |  [optional] |
|**logRollJitterMs** | **Integer** | The maximum jitter to subtract from logRollTimeMillis (in milliseconds). If not set, the value in log.roll.jitter.hours is used |  [optional] |
|**transactionRemoveExpiredTransactionCleanupIntervalMs** | **Integer** | The interval at which to remove transactions that have expired due to transactional.id.expiration.ms passing (defaults to 3600000 (1 hour)). |  [optional] |
|**saslOauthbearerAllowUnverifiedIssuer** | **Boolean** | Accept tokens whatever their issuer when sasl_oauthbearer_expected_issuer is not set. Either this or sasl_oauthbearer_expected_issuer is required when sasl_oauthbearer_jwks_endpoint_url is set. Apache Kafka only has this option from version 4.4: before that, the issuer is not verified unless sasl_oauthbearer_expected_issuer is set (Default: false). |  [optional] |
|**transactionPartitionVerificationEnable** | **Boolean** | Enable verification that checks that the partition has been added to the transaction before writing transactional records to the partition |  [optional] |
|**groupShareHeartbeatIntervalMs** | **Integer** | The heartbeat interval used by share group members. |  [optional] |
|**groupConsumerMaxSessionTimeoutMs** | **Integer** | The maximum session timeout allowed for consumer group members using the consumer rebalance protocol. Must not be less than group.consumer.min.session.timeout.ms. (Default: 60000 ms (60 seconds)) Requires Kafka 4.0 or later. |  [optional] |
|**defaultReplicationFactor** | **Integer** | Replication factor for autocreated topics |  [optional] |
|**logRollMs** | **Integer** | The maximum time before a new log segment is rolled out (in milliseconds). |  [optional] |
|**groupShareRecordLockDurationMs** | **Integer** | The duration for which a fetched share-group record is locked. |  [optional] |
|**producerPurgatoryPurgeIntervalRequests** | **Integer** | The purge interval (in number of requests) of the producer request purgatory(defaults to 1000). |  [optional] |
|**groupShareMaxHeartbeatIntervalMs** | **Integer** | The maximum heartbeat interval allowed for share group members. |  [optional] |
|**logRetentionBytes** | **Integer** | The maximum size of the log before deleting messages |  [optional] |
|**minInsyncReplicas** | **Integer** | When a producer sets acks to &#39;all&#39; (or &#39;-1&#39;), min.insync.replicas specifies the minimum number of replicas that must acknowledge a write for the write to be considered successful. |  [optional] |
|**groupBy** | [**GroupByEnum**](#GroupByEnum) | Group audit log entries by user or by user and IP address. Only valid when record_type is user_operations. |  [optional] |
|**groupShareMinHeartbeatIntervalMs** | **Integer** | The minimum heartbeat interval allowed for share group members. |  [optional] |
|**compressionType** | [**CompressionTypeEnum**](#CompressionTypeEnum) | Specify the final compression type for a given topic. This configuration accepts the standard compression codecs (&#39;gzip&#39;, &#39;snappy&#39;, &#39;lz4&#39;, &#39;zstd&#39;). It additionally accepts &#39;uncompressed&#39; which is equivalent to no compression; and &#39;producer&#39; which means retain the original compression codec set by the producer. |  [optional] |
|**groupConsumerMaxHeartbeatIntervalMs** | **Integer** | The maximum heartbeat interval allowed for consumer group members using the consumer rebalance protocol. Must not be less than group.consumer.min.heartbeat.interval.ms. (Default: 15000 ms (15 seconds)) Requires Kafka 4.0 or later. |  [optional] |
|**groupShareSessionTimeoutMs** | **Integer** | The timeout used to detect share group member failures. |  [optional] |
|**logMessageTimestampDifferenceMaxMs** | **Integer** | The maximum difference allowed between the timestamp when a broker receives a message and the timestamp specified in the message |  [optional] |
|**logLocalRetentionMs** | **Integer** | The number of milliseconds to keep the local log segments before it gets eligible for deletion. If set to -2, the value of log.retention.ms is used. The effective value should always be less than or equal to log.retention.ms value. |  [optional] |
|**logMessageDownconversionEnable** | **Boolean** | This configuration controls whether down-conversion of message formats is enabled to satisfy consume requests.  |  [optional] |
|**saslOauthbearerSubClaimName** | **String** | Name of the scope from which to extract the subject claim from the JWT. Defaults to sub. |  [optional] |
|**maxIncrementalFetchSessionCacheSlots** | **Integer** | The maximum number of incremental fetch sessions that the broker will maintain. |  [optional] |
|**groupShareMaxSessionTimeoutMs** | **Integer** | The maximum session timeout allowed for share group members. |  [optional] |
|**logRetentionHours** | **Integer** | The number of hours to keep a log file before deleting it |  [optional] |
|**saslOauthbearerAllowUnverifiedAudience** | **Boolean** | Accept tokens whatever their audience when sasl_oauthbearer_expected_audience is not set. Either this or sasl_oauthbearer_expected_audience is required when sasl_oauthbearer_jwks_endpoint_url is set. Apache Kafka only has this option from version 4.4: before that, the audience is not verified unless sasl_oauthbearer_expected_audience is set (Default: false). |  [optional] |
|**groupCoordinatorRebalanceProtocols** | [**GroupCoordinatorRebalanceProtocolsEnum**](#GroupCoordinatorRebalanceProtocolsEnum) | The enabled consumer group rebalance protocols. Use consumer, classic, share, streams to enable Kafka share groups. |  [optional] |
|**groupMinSessionTimeoutMs** | **Integer** | The minimum allowed session timeout for registered consumers. Longer timeouts give consumers more time to process messages in between heartbeats at the cost of a longer time to detect failures. |  [optional] |
|**socketRequestMaxBytes** | **Integer** | The maximum number of bytes in a socket request (defaults to 104857600). |  [optional] |
|**groupShareMaxRecordLockDurationMs** | **Integer** | The maximum record lock duration allowed for share groups. |  [optional] |
|**groupShareMinRecordLockDurationMs** | **Integer** | The minimum record lock duration allowed for share groups. |  [optional] |
|**logSegmentBytes** | **Integer** | The maximum size of a single log file |  [optional] |
|**logCleanupAndCompaction** | [**ConfigureLogCleanerForTopicCompaction**](ConfigureLogCleanerForTopicCompaction.md) |  |  [optional] |
|**offsetsRetentionMinutes** | **Integer** | Log retention window in minutes for offsets topic |  [optional] |
|**logRetentionMs** | **Integer** | The number of milliseconds to keep a log file before deleting it (in milliseconds), If not set, the value in log.retention.minutes is used. If set to -1, no time limit is applied. |  [optional] |
|**groupConsumerMinHeartbeatIntervalMs** | **Integer** | The minimum heartbeat interval allowed for consumer group members using the consumer rebalance protocol. Must not be greater than group.consumer.max.heartbeat.interval.ms. (Default: 5000 ms (5 seconds)) Requires Kafka 4.0 or later. |  [optional] |



## Enum: RecordTypeEnum

| Name | Value |
|---- | -----|
| ACTIVITY | &quot;user_activity&quot; |
| OPERATIONS | &quot;user_operations&quot; |



## Enum: LogMessageTimestampTypeEnum

| Name | Value |
|---- | -----|
| CREATETIME | &quot;CreateTime&quot; |
| LOGAPPENDTIME | &quot;LogAppendTime&quot; |



## Enum: GroupByEnum

| Name | Value |
|---- | -----|
| USER | &quot;user&quot; |
| USER_AND_IP | &quot;user_and_ip&quot; |



## Enum: CompressionTypeEnum

| Name | Value |
|---- | -----|
| GZIP | &quot;gzip&quot; |
| SNAPPY | &quot;snappy&quot; |
| LZ4 | &quot;lz4&quot; |
| ZSTD | &quot;zstd&quot; |
| UNCOMPRESSED | &quot;uncompressed&quot; |
| PRODUCER | &quot;producer&quot; |



## Enum: GroupCoordinatorRebalanceProtocolsEnum

| Name | Value |
|---- | -----|
| CLASSIC | &quot;classic&quot; |
| CLASSIC_CONSUMER | &quot;classic,consumer&quot; |
| CLASSIC_SHARE | &quot;classic,share&quot; |
| CLASSIC_STREAMS | &quot;classic,streams&quot; |
| CLASSIC_CONSUMER_SHARE | &quot;classic,consumer,share&quot; |
| CLASSIC_CONSUMER_STREAMS | &quot;classic,consumer,streams&quot; |
| CLASSIC_CONSUMER_SHARE_STREAMS | &quot;classic,consumer,share,streams&quot; |



