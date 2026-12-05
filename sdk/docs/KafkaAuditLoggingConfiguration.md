

# KafkaAuditLoggingConfiguration

Enable Kafka audit logging by providing this object. Removing it disables the feature. Enabling, updating, or disabling audit logging causes a rolling restart of all Kafka brokers.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**recordType** | [**RecordTypeEnum**](#RecordTypeEnum) | user_operations records individual Kafka API calls (produce, fetch, etc.). user_activity records higher-level user actions. |  [optional] |
|**aggregationPeriodSec** | **Integer** | Aggregation period in seconds over which audit log entries are batched before being emitted. |  [optional] |
|**includeDenials** | **Boolean** | Whether to include denied authorization attempts in the audit log. |  [optional] |
|**groupBy** | [**GroupByEnum**](#GroupByEnum) | Group audit log entries by user or by user and IP address. Only valid when record_type is user_operations. |  [optional] |



## Enum: RecordTypeEnum

| Name | Value |
|---- | -----|
| ACTIVITY | &quot;user_activity&quot; |
| OPERATIONS | &quot;user_operations&quot; |



## Enum: GroupByEnum

| Name | Value |
|---- | -----|
| USER | &quot;user&quot; |
| USER_AND_IP | &quot;user_and_ip&quot; |



