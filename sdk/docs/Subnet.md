

# Subnet

Subnet

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**description** | **String** |  |  [optional] |
|**labels** | **Map&lt;String, String&gt;** |  |  [optional] |
|**ipv6Block** | **String** | [BETA] Subnet ipv6 CIDR, empty string if the subnet has no IPv6 block |  [optional] |
|**name** | **String** |  |  [optional] |
|**ipv4Block** | **String** | Subnet ipv4 CIDR, empty string if the subnet has no IPv4 block |  [optional] |
|**addressfamily** | [**AddressfamilyEnum**](#AddressfamilyEnum) | Whether the subnet supports IPv4 and/or IPv6. &#x60;inet6&#x60; and &#x60;dual&#x60; are in private beta |  [optional] |
|**addressSpace** | [**AddressSpaceEnum**](#AddressSpaceEnum) | Whether the subnet is private or public |  [optional] |
|**instances** | [**List&lt;SubnetInstancesInner&gt;**](SubnetInstancesInner.md) | Instances attached to the subnet |  [optional] |
|**id** | **UUID** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |



## Enum: AddressfamilyEnum

| Name | Value |
|---- | -----|
| INET4 | &quot;inet4&quot; |
| DUAL | &quot;dual&quot; |
| INET6 | &quot;inet6&quot; |



## Enum: AddressSpaceEnum

| Name | Value |
|---- | -----|
| PRIVATE | &quot;private&quot; |



