

# CreateSubnetRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | Subnet name, up to 255 characters. Must be unique between the subnet of the parent VPC |  |
|**description** | **String** |  |  [optional] |
|**labels** | **Map&lt;String, String&gt;** |  |  [optional] |
|**addressfamily** | [**AddressfamilyEnum**](#AddressfamilyEnum) | Whether the subnet supports IPv4 and/or IPv6. Only &#x60;inet4&#x60; is generally available; &#x60;inet6&#x60; and &#x60;dual&#x60; are in private beta |  |
|**addressSpace** | [**AddressSpaceEnum**](#AddressSpaceEnum) | Whether the subnet is private or public |  |
|**ipv4Block** | **String** | Subnet ipv4 CIDR. Required for inet4 and dual subnets. Must be in a private range (RFC 1918) and must not overlap with other CIDRs of this VPC |  [optional] |
|**ipv6Block** | **String** | [BETA] Subnet ipv6 CIDR. Required for inet6 and dual subnets. Must be within fd00::/8 (RFC 4193), with a prefix length of at most 64, and must not overlap with other CIDRs of this VPC |  [optional] |



## Enum: AddressfamilyEnum

| Name | Value |
|---- | -----|
| INET6 | &quot;inet6&quot; |
| DUAL | &quot;dual&quot; |
| INET4 | &quot;inet4&quot; |



## Enum: AddressSpaceEnum

| Name | Value |
|---- | -----|
| PRIVATE | &quot;private&quot; |



