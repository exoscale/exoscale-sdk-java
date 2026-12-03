

# JsonSchemaSchemaRegistry


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**leaderEligibility** | **Boolean** | If true, Karapace / Schema Registry on the service nodes can participate in leader election. It might be needed to disable this when the schemas topic is replicated to a secondary cluster and Karapace / Schema Registry there must not participate in leader election. Defaults to &#x60;true&#x60;. |  [optional] |
|**retriableErrorsSilenced** | **Boolean** | If enabled, kafka errors which can be retried or custom errors specified for the service will not be raised, instead, a warning log is emitted. This will denoise issue tracking systems, i.e. sentry. Defaults to &#x60;true&#x60;. |  [optional] |
|**saslOauthbearerAuthenticationEnabled** | **Boolean** | If enabled, the Schema Registry validates OAuth 2.0/OIDC JWT bearer tokens. Requires &#x60;sasl_oauthbearer_jwks_endpoint_url&#x60;, &#x60;sasl_oauthbearer_expected_issuer&#x60;, and &#x60;sasl_oauthbearer_expected_audience&#x60; under &#x60;kafka&#x60;. Defaults to &#x60;false&#x60;. |  [optional] |
|**saslOauthbearerAuthorizationEnabled** | **Boolean** | If enabled, the Schema Registry enforces role-based authorization using the JWT roles claim. It also enables &#x60;sasl_oauthbearer_authentication_enabled&#x60; if it isn&#39;t already enabled. Authorization requires authentication. Defaults to &#x60;false&#x60;. |  [optional] |
|**saslOauthbearerMethodRoles** | **String** | Maps HTTP methods to allowed roles. Use a JSON object with &#x60;GET&#x60;, &#x60;POST&#x60;, &#x60;PUT&#x60;, and &#x60;DELETE&#x60; keys mapped to arrays of roles. Role names use the &#x60;karapace.&#x60; prefix. Example: &#x60;{\&quot;GET\&quot;: [\&quot;karapace.schema:read\&quot;], \&quot;POST\&quot;: [], \&quot;PUT\&quot;: [], \&quot;DELETE\&quot;: []}&#x60;. |  [optional] |
|**saslOauthbearerRolesClaimPath** | **String** | The JSON path the Schema Registry uses to find the roles claim in the JWT. Defaults to &#x60;resource_access.karapace.roles&#x60;. |  [optional] |
|**schemaReaderStrictMode** | **Boolean** | If enabled, causes the Karapace schema-registry service to shutdown when there are invalid schema records in the &#x60;_schemas&#x60; topic. Defaults to &#x60;false&#x60;. |  [optional] |
|**topicName** | **String** | The durable single partition topic that acts as the durable log for the data. This topic must be compacted to avoid losing data due to retention policy. Please note that changing this configuration in an existing Schema Registry / Karapace setup leads to previous schemas being inaccessible, data encoded with them potentially unreadable and schema ID sequence put out of order. It&#39;s only possible to do the switch while Schema Registry / Karapace is disabled. Defaults to &#x60;_schemas&#x60;. |  [optional] |



