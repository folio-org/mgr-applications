# mgr-applications

Copyright (C) 2022-2022 The Open Library Foundation

This software is distributed under the terms of the Apache License,
Version 2.0. See the file "[LICENSE](LICENSE)" for more information.

## Table of contents

* [Introduction](#introduction)
* [Compiling](#compiling)
* [Running It](#running-it)
* [Environment Variables](#environment-variables)
  * [Deprecated environment variables](#deprecated-environment-variables)
  * [SSL Configuration environment variables](#ssl-configuration-environment-variables)
  * [Secure storage environment variables](#secure-storage-environment-variables)
    * [AWS-SSM](#aws-ssm)
    * [Vault](#vault)
    * [Folio Secure Store Proxy (FSSP)](#folio-secure-store-proxy-fssp)
* [Keycloak Integration](#keycloak-integration)
  * [Import Keycloak data on startup](#import-keycloak-data-on-startup)
  * [Keycloak Security](#keycloak-security)
  * [Keycloak specific environment variables](#keycloak-specific-environment-variables)
* [API Gateway Integration](#api-gateway-integration)
  * [Gateway Self-Registration](#gateway-self-registration)
* [Kafka Integration](#kafka-integration)
  * [Events upon discovery changes](#events-upon-discovery-changes)
  * [Naming convention](#naming-convention)
  * [Event structure](#event-structure)
* [Manager Tenant Entitlements Integration](#manager-tenant-entitlements-integration)
* [Folio Application Registry mode](#folio-application-registry-mode)
* [Integration Testing](#integration-testing)

## Introduction

`mgr-applications` provides following functionality:

* Dependency check / platform integrity validation
* (De-)Registration of applications
* Enabling/disabling of an application (including dependencies)
* (Un-)Deployment of an application (optional)
* Application health and availability monitoring

## Compiling

```shell
mvn clean install
```

See that it says `BUILD SUCCESS` near the end.

If you want to skip tests:

```shell
mvn clean install -DskipTests
```

## Running It

Run locally with proper environment variables set (see [Environment variables](#environment-variables) below) on
listening port 8081 (default listening port):

```shell
java -jar target/mgr-applications-*.jar
```

Build the docker container with following script after compilation:

```shell
docker build -t mgr-applications .
```

Test that it runs with:

```shell
docker run \
  --name mgr-applications \
  --link postgres:postgres \
  -e DB_HOST=postgres \
  -e tenant.url=http://mgr-tenants:8081 \
  -e te.url=http://mgr-tenant-entitlements:8081 \
  -p 8081:8081 \
  -d mgr-applications
```

## Environment Variables

| Name                                     | Default value                | Required | Description                                                                                                                                                                                                |
|:-----------------------------------------|:-----------------------------|:--------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DB_HOST                                  | localhost                    |  false   | Postgres hostname                                                                                                                                                                                          |
| DB_PORT                                  | 5432                         |  false   | Postgres port                                                                                                                                                                                              |
| DB_USERNAME                              | postgres                     |  false   | Postgres username                                                                                                                                                                                          |
| DB_PASSWORD                              | postgres                     |  false   | Postgres username password                                                                                                                                                                                 |
| DB_DATABASE                              | okapi_modules                |  false   | Postgres database name                                                                                                                                                                                     |
| DB_CONNECTION_TIMEOUT                    | 30000                        |  false   | Maximum time in milliseconds a caller waits for a connection from the Hikari pool.                                                                                                                         |
| DB_IDLE_TIMEOUT                          | 600000                       |  false   | Maximum time in milliseconds an idle connection stays in the Hikari pool before it is retired.                                                                                                             |
| DB_KEEPALIVE_TIME                        | 0                            |  false   | Interval in milliseconds at which Hikari pings idle connections to keep them alive. `0` disables keepalive.                                                                                                |
| DB_MAX_LIFETIME                          | 1800000                      |  false   | Maximum lifetime in milliseconds of a pooled connection. Connections are retired before this age, so they are re-established after a database restart or failover.                                         |
| DB_VALIDATION_TIMEOUT                    | 5000                         |  false   | Maximum time in milliseconds Hikari waits for a connection validation check.                                                                                                                               |
| DB_MAXPOOLSIZE                           | 10                           |  false   | Maximum number of connections in the Hikari pool.                                                                                                                                                          |
| DB_MINIMUM_IDLE                          | 10                           |  false   | Minimum number of idle connections Hikari keeps in the pool.                                                                                                                                               |
| DB_INITIALIZATION_FAIL_TIMEOUT           | 30000                        |  false   | Time in milliseconds Hikari waits for the first database connection at startup before failing pool initialization.                                                                                         |
| DB_LEAK_DETECTION_THRESHOLD              | 60000                        |  false   | Time in milliseconds after which Hikari logs a warning for a connection that is not returned to the pool.                                                                                                  |
| MODULE_URL                               | http://mgr-applications:8081 |  false   | Module URL (module cannot define url for gateway registration by itself, because it can be under Load Balancer, so this value must be provided manually)                                                   |
| tenant.url                               | -                            |   true   | Tenant URL used to perform HTTP requests by `TenantManagerClient`.                                                                                                                                         |
| APIGW_URL                                | -                            |   true   | API Gateway Admin URL used to perform HTTP requests for self-registration, required.                                                                                                                       |
| kong.url                                 | -                            |  false   | Lowest-precedence system-property fallback for `APIGW_URL`, used by the integration test infrastructure.                                                                                                   |
| APIGW_ENABLED                            | true                         |  false   | Defines if API Gateway integration is enabled or disabled.<br/>If it set to `false` - it will exclude all gateway-related beans from spring context.                                                       |
| APIGW_TYPE                               | kong                         |  false   | Active API Gateway implementation: `kong` or `apisix`. Selects which integration library performs self-registration; `APIGW_URL` and `APIGW_TLS_*` apply to the selected gateway.                          |
| APIGW_API_KEY                            | -                            |  false   | APISIX Admin API key (sent as `X-API-KEY`). Required when `APIGW_TYPE=apisix`; ignored for Kong.                                                                                                           |
| APIGW_CONNECT_TIMEOUT                    | -                            |  false   | Defines the timeout in milliseconds for establishing a connection from the gateway to upstream service. If the value is not provided then gateway defaults are applied.                                    |
| APIGW_READ_TIMEOUT                       | -                            |  false   | Defines the timeout in milliseconds between two successive read operations for transmitting a request from the gateway to the upstream service. If the value is not provided then gateway defaults are applied. |
| APIGW_WRITE_TIMEOUT                      | -                            |  false   | Defines the timeout in milliseconds between two successive write operations for transmitting a request from the gateway to the upstream service. If the value is not provided then gateway defaults are applied. |
| APIGW_RETRIES                            | -                            |  false   | Defines the number of retries to execute upon failure to proxy. If the value is not provided then gateway defaults are applied.                                                                            |
| APIGW_TLS_ENABLED                        | false                        |  false   | Allows to enable/disable TLS connection to the API Gateway.                                                                                                                                                |
| APIGW_TLS_TRUSTSTORE_PATH                | -                            |  false   | Truststore file path for TLS connection to the API Gateway.                                                                                                                                                |
| APIGW_TLS_TRUSTSTORE_PASSWORD            | -                            |  false   | Truststore password for TLS connection to the API Gateway.                                                                                                                                                 |
| APIGW_TLS_TRUSTSTORE_TYPE                | -                            |  false   | Truststore type for TLS connection to the API Gateway.                                                                                                                                                     |
| ENV                                      | folio                        |  false   | The logical name of the deployment (kafka topic prefix), must be unique across all environments using the same shared Kafka/Elasticsearch clusters, `a-z (any case)`, `0-9`, `-`, `_` symbols only allowed |
| KAFKA_HOST                               | kafka                        |  false   | Kafka broker hostname                                                                                                                                                                                       |
| KAFKA_PORT                               | 9092                         |  false   | Kafka broker port                                                                                                                                                                                           |
| KAFKA_SECURITY_PROTOCOL                  | PLAINTEXT                    |  false   | Kafka security protocol                                                                                                                                                                                     |
| KAFKA_SSL_KEYSTORE_LOCATION              | -                            |  false   | Kafka SSL keystore location                                                                                                                                                                                 |
| KAFKA_SSL_KEYSTORE_PASSWORD              | -                            |  false   | Kafka SSL keystore password                                                                                                                                                                                 |
| KAFKA_SSL_TRUSTSTORE_LOCATION            | -                            |  false   | Kafka SSL truststore location                                                                                                                                                                               |
| KAFKA_SSL_TRUSTSTORE_PASSWORD            | -                            |  false   | Kafka SSL truststore password                                                                                                                                                                               |
| KAFKA_DISCOVERY_TOPIC_PARTITIONS         | 1                            |  false   | Amount of partitions for `discovery` topic.                                                                                                                                                                |
| KAFKA_DISCOVERY_TOPIC_REPLICATION_FACTOR | -                            |  false   | Replication factor for `discovery` topic.                                                                                                                                                                  |
| TE_URL                                   | -                            |   true   | Tenant Entitlement URL used to perform HTTP requests by `TenantEntitlementClient`.                                                                                                                         |
| TE_TLS_ENABLED                           | false                        |  false   | Allows to enable/disable TLS connection to mgr-tenant-entitlements module.                                                                                                                                 |
| TE_TLS_TRUSTSTORE_PATH                   | -                            |  false   | Truststore file path for TLS connection to mgr-tenant-entitlements module.                                                                                                                                 |
| TE_TLS_TRUSTSTORE_PASSWORD               | -                            |  false   | Truststore password for TLS connection to mgr-tenant-entitlements module.                                                                                                                                  |
| TE_TLS_TRUSTSTORE_TYPE                   | -                            |  false   | Truststore file type for TLS connection to mgr-tenant-entitlements module.                                                                                                                                 |
| SECURITY_ENABLED                         | true                         |  false   | Allows to enable/disable security. If true and KC_INTEGRATION_ENABLED is also true - the Keycloak will be used as a security provider.                                                                     |
| FAR_MODE                                 | false                        |  false   | Allows to enable Folio Application Registry mode, if FAR mode is enabled, API Gateway integration must be disabled using environment variable `APIGW_ENABLED`.                                             |
| SECURE\_STORE\_ENV                       | folio                        |  false   | First segment of the secure store key, for example `prod` or `test`. Defaults to `folio`. In Ramsons and Sunflower defaults to ENV with fall-back `folio`.                                                 |
| SECRET_STORE_TYPE                        | -                            |   true   | Secure storage type. Supported values: `EPHEMERAL`, `AWS_SSM`, `VAULT`, `FSSP`                                                                                                                             |
| VALIDATION_MODE                          | basic                        |  false   | Validation mode applied during Application Descriptors checking (see POST `/applications/validate` endpoint). Possible values: `none`, `basic`, `onCreate`                                                 |
| MAX_HTTP_REQUEST_HEADER_SIZE             | 200KB                        |   true   | Maximum size of the HTTP request header.                                                                                                                                                                   |
| APIGW_REGISTER_MODULE                    | true                         |  false   | Defines if module must be registered in the API Gateway (it will create for itself service and list of routes from module descriptor)                                                                      |
| ROUTER_PATH_PREFIX                       |                              |  false   | Defines routes prefix to be added to the generated endpoints by OpenAPI generator (`/foo/entites` -> `{{prefix}}/foo/entities`). Required if load balancing group has format like `{{host}}/{{moduleId}}`  |

### Deprecated environment variables

The Kong-specific names below are still functional: each one is used when its replacement is not set.
A `WARN` message is logged at startup for every deprecated name that is in use.
Support for them is planned to be removed in the `Vetch` flower release.

| Deprecated name                | Replacement                     |
|:-------------------------------|:--------------------------------|
| `KONG_INTEGRATION_ENABLED`     | `APIGW_ENABLED`                 |
| `KONG_ADMIN_URL`               | `APIGW_URL`                     |
| `REGISTER_MODULE_IN_KONG`      | `APIGW_REGISTER_MODULE`         |
| `KONG_CONNECT_TIMEOUT`         | `APIGW_CONNECT_TIMEOUT`         |
| `KONG_READ_TIMEOUT`            | `APIGW_READ_TIMEOUT`            |
| `KONG_WRITE_TIMEOUT`           | `APIGW_WRITE_TIMEOUT`           |
| `KONG_RETRIES`                 | `APIGW_RETRIES`                 |
| `KONG_TLS_ENABLED`             | `APIGW_TLS_ENABLED`             |
| `KONG_TLS_TRUSTSTORE_PATH`     | `APIGW_TLS_TRUSTSTORE_PATH`     |
| `KONG_TLS_TRUSTSTORE_PASSWORD` | `APIGW_TLS_TRUSTSTORE_PASSWORD` |
| `KONG_TLS_TRUSTSTORE_TYPE`     | `APIGW_TLS_TRUSTSTORE_TYPE`     |

Configuration properties follow the same rule: every `application.kong.*` property maps 1:1 to the
matching `application.apigw.*` property.

### SSL Configuration environment variables

| Name                          | Default value | Required | Description                                                            |
|:------------------------------|:--------------|:--------:|:-----------------------------------------------------------------------|
| SERVER_PORT                   | 8081          |  false   | Server HTTP port. Should be specified manually in case of SSL enabled. |
| SERVER_SSL_ENABLED            | false         |  false   | Manage server's mode. If `true` then SSL will be enabled.              |
| SERVER_SSL_KEY_STORE          |               |  false   | Path to the keystore.  Mandatory if `SERVER_SSL_ENABLED` is `true`.    |
| SERVER_SSL_KEY_STORE_TYPE     | BCFKS         |  false   | Type of the keystore. By default `BCFKS` value is used.                |
| SERVER_SSL_KEY_STORE_PROVIDER | BCFIPS        |  false   | Provider of the keystore.                                              |
| SERVER_SSL_KEY_STORE_PASSWORD |               |  false   | Password for keystore.                                                 |
| SERVER_SSL_KEY_PASSWORD       |               |  false   | Password for key in keystore.                                          |

### Secure storage environment variables

#### AWS-SSM

Required when `SECRET_STORE_TYPE=AWS_SSM`

| Name                                          | Default value | Description                                                                                                                                                    |
|:----------------------------------------------|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SECRET_STORE_AWS_SSM_REGION                   | -             | The AWS region to pass to the AWS SSM Client Builder. If not set, the AWS Default Region Provider Chain is used to determine which region to use.              |
| SECRET_STORE_AWS_SSM_USE_IAM                  | true          | If true, will rely on the current IAM role for authorization instead of explicitly providing AWS credentials (access_key/secret_key)                           |
| SECRET_STORE_AWS_SSM_ECS_CREDENTIALS_ENDPOINT | -             | The HTTP endpoint to use for retrieving AWS credentials. This is ignored if useIAM is true                                                                     |
| SECRET_STORE_AWS_SSM_ECS_CREDENTIALS_PATH     | -             | The path component of the credentials endpoint URI. This value is appended to the credentials endpoint to form the URI from which credentials can be obtained. |

#### Vault

Required when `SECRET_STORE_TYPE=VAULT`

| Name                                    | Default value | Description                                                                         |
|:----------------------------------------|:--------------|:------------------------------------------------------------------------------------|
| SECRET_STORE_VAULT_TOKEN                | -             | token for accessing vault, may be a root token                                      |
| SECRET_STORE_VAULT_ADDRESS              | -             | the address of your vault                                                           |
| SECRET_STORE_VAULT_ENABLE_SSL           | false         | whether or not to use SSL                                                           |
| SECRET_STORE_VAULT_PEM_FILE_PATH        | -             | the path to an X.509 certificate in unencrypted PEM format, using UTF-8 encoding    |
| SECRET_STORE_VAULT_KEYSTORE_PASSWORD    | -             | the password used to access the JKS keystore (optional)                             |
| SECRET_STORE_VAULT_KEYSTORE_FILE_PATH   | -             | the path to a JKS keystore file containing a client cert and private key            |
| SECRET_STORE_VAULT_TRUSTSTORE_FILE_PATH | -             | the path to a JKS truststore file containing Vault server certs that can be trusted |

#### Folio Secure Store Proxy (FSSP)

Required when `SECRET_STORE_TYPE=FSSP`

| Name                                   | Default value         | Description                                          |
|:---------------------------------------|:----------------------|:-----------------------------------------------------|
| SECRET_STORE_FSSP_ADDRESS              | -                     | The address (URL) of the FSSP service.               |
| SECRET_STORE_FSSP_SECRET_PATH          | secure-store/entries  | The path in FSSP where secrets are stored/retrieved. |
| SECRET_STORE_FSSP_ENABLE_SSL           | false                 | Whether to use SSL when connecting to FSSP.          |
| SECRET_STORE_FSSP_TRUSTSTORE_PATH      | -                     | Path to the truststore file for SSL connections.     |
| SECRET_STORE_FSSP_TRUSTSTORE_FILE_TYPE | -                     | The type of the truststore file (e.g., JKS, PKCS12). |
| SECRET_STORE_FSSP_TRUSTSTORE_PASSWORD  | -                     | The password for the truststore file.                |

## Keycloak Integration

#### Import Keycloak data on startup

As startup, the application creates/updates necessary records in Keycloak from the internal module descriptor:

- Resource server
- Client - with credentials of `KC_CLIENT_ID`, a client secret will be retrieved from the secure store.
- Resources - mapped from descriptor routing entries.
- Permissions - mapped from `requiredPermissions` of routing entries.
- Roles - mapped from permission sets of descriptor.
- Policies - role policies as well as aggregate policies (specific for each resource).

#### Keycloak Security

Keycloak can be used as a security provider. If enabled - application will delegate endpoint permissions evaluation to
Keycloak.
A valid Keycloak JWT token must be passed for accessing secured resources.
The feature is controlled by two env variables `SECURITY_ENABLED` and `KC_INTEGRATION_ENABLED`.

### Keycloak specific environment variables

| Name                              | Default value              |  Required   | Description                                                                                                                                             |
|:----------------------------------|:---------------------------|:-----------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
| KC_URL                            | http://keycloak:8080       |    false    | Keycloak URL used to perform HTTP requests.                                                                                                             |
| KC_INTEGRATION_ENABLED            | true                       |    false    | Defines if Keycloak integration is enabled or <br/>disabled.<br/>If it set to `false` - it will exclude all keycloak-related beans from spring context. |
| KC_IMPORT_ENABLED                 | false                      |    false    | If true - at startup, register/create necessary records in keycloak from the internal module descriptor.                                                |
| KC_ADMIN_CLIENT_ID                | folio-backend-admin-client |    false    | Keycloak client id. Used for register/create necessary records in keycloak from the internal module descriptor.                                         |
| KC_ADMIN_CLIENT_SECRET            | -                          | conditional | Keycloak client secret. Required only if admin username/password are not set.                                                                           |
| KC_ADMIN_USERNAME                 | -                          | conditional | Keycloak admin username. Required only if admin secret is not set.                                                                                      |
| KC_ADMIN_PASSWORD                 | -                          | conditional | Keycloak admin password. Required only if admin secret is not set.                                                                                      |
| KC_ADMIN_GRANT_TYPE               | client_credentials         |    false    | Keycloak admin grant type. Should be set to `password` if username/password are used instead of client secret.                                          |
| KC_CLIENT_ID                      | mgr-applications           |    false    | client id to be imported to Keycloak.                                                                                                                   |
| KC_CLIENT_TLS_ENABLED             | false                      |    false    | Enables TLS for keycloak clients.                                                                                                                       |
| KC_CLIENT_TLS_TRUSTSTORE_PATH     | -                          |    false    | Truststore file path for keycloak clients.                                                                                                              |
| KC_CLIENT_TLS_TRUSTSTORE_PASSWORD | -                          |    false    | Truststore password for keycloak clients.                                                                                                               |
| KC_AUTH_TOKEN_VALIDATE_URI        | false                      |    false    | Defines if validation for JWT must be run to compare configuration URL and token issuer for keycloak.                                                   |
| KC_JWKS_BASE_URL                  |                            |    false    | Custom base URL for JWKS endpoint. If specified, will be used instead of issuer URL from token's iss claim (e.g., http://keycloak:8080).                |
| KC_JWKS_REFRESH_INTERVAL          | 60                         |    false    | Jwks refresh interval for realm JWT parser (in minutes).                                                                                                |
| KC_FORCED_JWKS_REFRESH_INTERVAL   | 60                         |    false    | Forced jwks refresh interval for realm JWT parser (used in signing key rotation, in minutes).                                                           |

## API Gateway Integration

API Gateway integration is implemented using an idempotent approach against the gateway admin API. The active
gateway is selected by `APIGW_TYPE`:

- `kong` (default) — [Kong Admin API](https://docs.konghq.com/gateway/latest/admin-api/) via `folio-integration-kong`
- `apisix` — [APISIX Admin API](https://apisix.apache.org/docs/apisix/admin-api/) via `folio-integration-apisix`;
  requires `APIGW_API_KEY` (sent as `X-API-KEY`), and `APIGW_URL` must point at the Admin API origin
  (e.g. `http://apisix:9180`)

### Gateway Self-Registration

On startup, the module registers itself in the API Gateway as a service with a list of routes defined in its module
descriptor (`descriptors/ModuleDescriptor-template.json`):

- A gateway service is created (or updated if it already exists) with the name equal to the module id (e.g. `mgr-applications-4.0.0`)
- The service URL is taken from the `MODULE_URL` environment variable (the module cannot define the URL for gateway
  registration by itself, because it can be under a Load Balancer, so this value must be provided manually)
- Routes are created for all routing entries from the module descriptor (Kong routes are tagged with the module id;
  APISIX routes carry `module` / `interface` labels)
- Registration is idempotent: on restart, the existing service and routes are updated in place
- Self-registration is controlled by `APIGW_ENABLED` and `APIGW_REGISTER_MODULE` environment variables

To view the registered service and its routes in Kong, use:

```shell
curl -X GET "$APIGW_URL/services"
curl -X GET "$APIGW_URL/services/mgr-applications-4.0.0/routes"
```

In APISIX (module routes are those whose `labels.module` equals the module id):

```shell
curl -H "X-API-KEY: $APIGW_API_KEY" "$APIGW_URL/apisix/admin/services/mgr-applications-4.0.0"
curl -H "X-API-KEY: $APIGW_API_KEY" "$APIGW_URL/apisix/admin/routes?page=1&page_size=100"
```

## Kafka Integration
### Events upon discovery changes
* The application publishes lightweight kafka events when discovery information is registered/updated/removed.
* The topic is being created on application startup.
#### Naming convention
topic naming convention: `{ENV}.discovery`
* `{ENV}` is the value of the `ENV` environment variable (for FSE it's usually the cluster identifier, e.g. "evrk")
#### Event structure
```json
{
  "moduleId": "mod-foo-1.2.3"
}
```
#### Module descriptor declaration
* The module descriptor declares the discovery event under `producesEvents` as the event identifier
  `mgr-applications.module.discovery.v1`. This identifier is not the Kafka topic name,
  it must stay independent of the topic/channel address, so that renaming or sharing a topic
  does not break a declared dependency on the event contract.
  The identifier follows that feedback's `<module>.<resource>.<event-type>.<version>` shape (e.g. its
  `inventory.instance.created.v1` example): module-qualified, dotted, and major-versioned. `DiscoveryPublisher`
  does not distinguish create/update/delete on the wire, so a single event type covers all three.
* mgr-applications no longer consumes the entitlement event (the Kong route management and its entitlement
  listener were removed in MGRAPPS-108), so the descriptor declares no `consumesEvents`.

## Manager Tenant Entitlements Integration

* The application checks if application descriptor exist in mgr-tenant-entitlements before deletion

```shell
curl -XGET "$TE_URL/entitlements?query=applicationId=$applicationId"
```

## Folio Application Registry mode

In this mode, we only need a subset of the component's functionality.
While CRUD operations for application descriptors works as-is,
the integrations with Kafka and mgr-tenant-entitlements are disabled.
Keycloak integration and gateway self-registration are **not** disabled by FAR mode — set `KC_INTEGRATION_ENABLED=false` and `APIGW_ENABLED=false` explicitly if they must be off.
To enable this mode set `FAR_MODE` env variable to `true`.

## Application descriptor dependency validation

`POST /applications/validate-descriptors` supports two validation modes:

- Full-scope mode: omit `scopeApplicationId`. The supplied descriptors and all dependencies resolved from them are
  validated using the existing platform-wide behavior. This is the mode used for platform-level validation.
- Dependency-scoped mode: set `scopeApplicationId` to the ID of an application descriptor included in the request. The
  application manager recursively resolves that application's dependencies and validates only the resulting dependency tree.
  The request may contain descriptors for the complete platform; unrelated descriptors are ignored in this mode.

For example, this request contains an unrelated application, but only `app-orders` and `app-inventory` are validated:

```json
{
  "scopeApplicationId": "app-orders-2.0.0",
  "applicationDescriptors": [
    {
      "id": "app-orders-2.0.0",
      "name": "app-orders",
      "version": "2.0.0",
      "dependencies": [
        {
          "name": "app-inventory",
          "version": ">=2.0.0 <3.0.0",
          "optional": false
        }
      ]
    },
    {
      "id": "app-inventory-2.0.0",
      "name": "app-inventory",
      "version": "2.0.0",
      "dependencies": []
    },
    {
      "id": "another-application-1.0.0",
      "name": "another-application",
      "version": "1.0.0",
      "dependencies": []
    }
  ]
}
```

The validation scope is:

```text
app-orders-2.0.0
└── app-inventory-2.0.0

another-application-1.0.0  (ignored)
```

Use dependency-scoped mode for independently published application updates, especially when a provider and its
consumers are being updated together. Applications with no dependencies can be validated and published first. Omit
the parameter when the entire set of supplied descriptors must be checked as one unit.


## Integration Testing

Integration tests use Testcontainers for PostgreSQL, Kafka and Kong; APISIX integration tests
(`@EnableApisixGateway`) start etcd and Apache APISIX instead of Kong. The following environment variables
let you redirect containers to a private registry or adjust startup behaviour without changing
source code.

| Environment variable                     | Default                         | Description                          |
|:-----------------------------------------|:--------------------------------|:-------------------------------------|
| `TESTCONTAINERS_POSTGRES_IMAGE`          | `postgres:16-alpine`            | PostgreSQL container image           |
| `TESTCONTAINERS_KONG_IMAGE`              | `folioci/folio-kong:latest`     | Kong Gateway container image         |
| `TESTCONTAINERS_KONG_READINESS_TIMEOUT`  | `120`                           | Seconds to wait for Kong startup     |
| `TESTCONTAINERS_APISIX_IMAGE`            | `folioci/folio-apisix:latest`   | APISIX container image (APISIX ITs)  |
| `TESTCONTAINERS_ETCD_IMAGE`              | `quay.io/coreos/etcd:v3.5.21`   | etcd container image (APISIX ITs)    |
| `TESTCONTAINERS_APISIX_READINESS_TIMEOUT` | `120`                          | Seconds to wait for APISIX startup   |

## AI Documentation
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/folio-org/mgr-applications)
