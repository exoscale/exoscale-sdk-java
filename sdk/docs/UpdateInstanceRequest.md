

# UpdateInstanceRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | Instance name, used as the hostname (RFC 1123) |  [optional] |
|**userData** | **String** | Instance Cloud-init user-data (base64 encoded) |  [optional] |
|**publicIpAssignment** | **PublicIpAssignment** |  |  [optional] |
|**labels** | **Map&lt;String, String&gt;** |  |  [optional] |
|**applicationConsistentSnapshotEnabled** | **Boolean** | Enable/Disable Application Consistent Snapshot for Instance |  [optional] |



