

# CreateInstanceRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**applicationConsistentSnapshotEnabled** | **Boolean** | Enable application-consistent snapshot for the instance |  [optional] |
|**antiAffinityGroups** | [**Set&lt;AntiAffinityGroupRef&gt;**](AntiAffinityGroupRef.md) | Instance Anti-affinity Groups |  [optional] |
|**publicIpAssignment** | **PublicIpAssignment** |  |  [optional] |
|**labels** | **Map&lt;String, String&gt;** |  |  [optional] |
|**autoStart** | **Boolean** | Start Instance on creation (default: true) |  [optional] |
|**securityGroups** | [**Set&lt;SecurityGroupRef&gt;**](SecurityGroupRef.md) | Instance Security Groups |  [optional] |
|**name** | **String** | Instance name, used as the hostname (RFC 1123) |  [optional] |
|**instanceType** | [**InstanceTypeRef**](InstanceTypeRef.md) |  |  |
|**template** | [**TemplateRef**](TemplateRef.md) |  |  |
|**securebootEnabled** | **Boolean** | Enable secure boot |  [optional] |
|**sshKey** | [**SshKeyRef**](SshKeyRef.md) |  |  [optional] |
|**userData** | **String** | Instance Cloud-init user-data (base64 encoded) |  [optional] |
|**tpmEnabled** | **Boolean** | Enable Trusted Platform Module (TPM) |  [optional] |
|**deployTarget** | [**DeployTargetRef**](DeployTargetRef.md) |  |  [optional] |
|**ipv6Enabled** | **Boolean** | Enable IPv6. DEPRECATED: use &#x60;public-ip-assignment&#x60;. |  [optional] |
|**vpc** | [**CreateInstanceRequestVpc**](CreateInstanceRequestVpc.md) |  |  [optional] |
|**diskSize** | **Long** | Instance disk size in GiB |  |
|**ipForwarding** | **Boolean** | Whether the instance can act as a router in a VPC network |  [optional] |
|**sshKeys** | [**Set&lt;SshKeyRef&gt;**](SshKeyRef.md) | Instance SSH Keys |  [optional] |



