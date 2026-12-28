## Version `v4.1.0` (IN PROGRESS)
* Integration with Apache APISIX: gateway self-registration via `folio-integration-apisix`, selected by `APIGW_TYPE`
  (`kong` default, `apisix`); APISIX Admin API key via `APIGW_API_KEY` (MGRENTITLE-173)
* Allow interface to be both provided and require / optional in the same module descriptor (MGRAPPS-99)
* Upgrade dependencies for Kafka 4.2 compatibility in mgr-applications (MGRAPPS-110)
* Application-scoped sidecar bootstrap: ingress and egress module-bootstrap endpoints (EUREKA-899)
* Switch Kong integration test container to folioci/folio-kong image (APPPOCTOOL-37)
* Remove Kong gateway route management (discovery-driven service/route synchronization and tenant checks via entitlement events); module self-registration in Kong remains (MGRAPPS-108)
* Generalize API Gateway configuration to `application.apigw.*` properties and `APIGW_*` environment variables; legacy
  `application.kong.*` properties and `KONG_*` variables keep working, are reported with a `WARN` at startup and are
  planned for removal in the `Vetch` release (EUREKA-887)
* **Breaking:** Remove "Okapi integration" mode. `OKAPI_INTEGRATION_ENABLED`, `OKAPI_URL` and
  `MOD_AUTHTOKEN_URL` are no longer supported, module/discovery descriptors are no longer pushed to
  an Okapi gateway, and mod-authtoken security mode is no longer reachable. The `okapi.*`
  subPermissions were dropped from the module descriptor (MGRAPPS-55)
* POST /applications/validate-interfaces (mgr-applications) is impractical for incremental app registration (MGRAPPS-123)
* Add dependency-scoped validation for application descriptors using `scopeApplicationId` (MGRAPPS-101)
* Honor `preRelease` flag on Dependency in `POST validate-descriptors` API (MGRAPPS-103)
* Allow module-less virtual application descriptors in mgr-applications (MGRAPPS-109)
* Declare the discovery event (`mgr-applications.module.discovery.v1`) in `producesEvents` in the module
  descriptor and validate the descriptor for `app-mgr-services` bundling; mgr-applications consumes no Kafka
  events, so `consumesEvents` is not declared (MGRAPPS-130)
* `POST /modules/discovery` is now a batch upsert: existing discoveries are updated or left unchanged instead of failing with 409 (MGRAPPS-122)
* Optimize egress module bootstrap: read provider routing data without loading module descriptors and return deterministic results (MGRAPPS-127)
* Add `DeployConfig.json` to mgr-applications (ADR-0013 Configuration Management) (MGRAPPS-120)
* Publish module descriptor to Module Descriptor Registry (MGRAPPS-137)
* Remove references to usage regular keyword using tenant keyword for applications scope (EUREKA-938)
* Handle brief connectivity interruptions during Postgres reboots (EUREKA-935)
* Add `coreEntitlement` application descriptor property (boolean, default `false`) to the application descriptor schema (EUREKA-941)

---

## Version `v4.0.0` (16.04.2026)
* Provide "System User required" attribute as part of module bootstrap data (MGRAPPS-54)
* Introduce optional application dependencies (MGRAPPS-57)
* Adjust APIs in support of generator plugin application descriptor verification (MGRAPPS-58)
* Introduce configuration for FSSP (APPPOCTOOL-59)
* Update interface integrity validation logic for interfaces (MGRAPPS-59)
* Use SECURE\_STORE\_ENV, not ENV, for secure store key (MGRAPPS-72)
* mgr-applications FAR mode semver dependency validation fails with SNAPSHOT version ranges(MGRAPPS-68)
* Fix test for tenant header Kong route expression updated in application-poc-tools (APPPOCTOOL-64)
* FAR mode OOM crash due to excessive memory consumption during validation (MGRAPPS-67)
* Consume entitlement Kafka events for Kong route mgmt (MGRAPPS-70)
* Add support for custom Keycloak base URL for JWKS endpoint, new environment variable `KC_JWKS_BASE_URL` (MODSIDECAR-148)
* Review and clean up logs in mgr-apllications (MGRAPPS-84)
* Allow discovery information to be specified for UI modules (MGRAPPS-92)
* Add API endpoint: Get Application Discovery By Query (MGRAPPS-98)
* Migrate CI from Jenkins to GitHub Actions Maven central workflow (MGRAPPS-96)
* Upgrade module to SpringBoot4.0 and Spring7.0 (MGRAPPS-102)
* Migrate Kafka producer integration to `folio-kafka-producer` and move topic config to `application.kafka.producer` following applications-poc-tools Kafka module split (APPPOCTOOL-85)
* Add `cleanup` endpoint for unused Applications (MGRAPPS-100)

## Version `v3.0.0` (12.03.2025)
* Add module permissions to bootstrap API (MGRAPPS-48)
* Upgrade to Java 21. (MGRAPPS-46)
* Remove tenant-specific routes logic (MGRENTITLE-92)
* Return module permissions in module bootstrap info (MGRAPPS-44)
* Not able to entitle applications after routes migration (MGRAPPS-45)
* Reduce number of redundant routes in Kong (MGRAPPS-35)
* Increase version of keycloak-admin-client to v26.0.4 (KEYCLOAK-25)

---

## Version `v2.0.0` (01.11.2024)
* Increase version of keycloak-admin-client to v25.0.6 (KEYCLOAK-24)

---

## Version `v1.4.0` (30.09.2024)
* Use folio-auth-openid library for JWT validation (APPPOCTOOL-28)

---

## Version `v1.3.2` (10.07.2024)
* upgrade kong version (KONG-10)

---

## Version `v1.3.1` (20.06.2024)
* Add KC trust-store-type to application settings
* Unify custom EUREKA related docker images building process - shared lib for kong, keycloak & sidecar (RANCHER-1502)

---

## Version `v1.3.0` (25.05.2024)
* Create a docker file for the mgr-applications module that is based on the FIPS-140-2 compliant base image (ubi9/openjdk-17-runtime) (MGRAPPS-12)
* Secure mgr-applications HTTP end-points with SSL (MGRAPPS-10)
* add HTTPS access to mgr-tenant-entitlements (MGRAPPS-18)
* add HTTPS access to Kong (MGRAPPS-13)

---

## Version `v1.2.0` (16.04.2024)
* desired permission in bootstrap data (MGRAPPS-11)
* adjust test with Keycloak test container (APPPOCTOOL-10)
* Kong timeouts should be extended (KONG-6)

---

## Version `v1.1.0` (28.02.2024)
### Features
* Self-register routes in Kong (MGRAPPS-2)
* Upgrade to Keycloak 23.0.6 (KEYCLOAK-6)
* Implement router prefix for the generated endpoints (MGRAPPS-8)

### Dependencies
* Add `org.folio:folio-integration-kong` `1.3.0`
* Add `org.folio:folio-backend-common` `1.3.0`
* Bump `org.springframework.boot:spring-boot-starter-parent` from `3.2.1` to `3.2.3`
* Bump `org.instancio:instancio-junit` from `3.7.1` to `4.3.2`
* Bump `org.openapitools:openapi-generator-maven-plugin` from `6.4.0` to `7.3.0`
* Bump `org.folio:folio-spring-cql` from `7.2.2` to `8.0.0`
* Bump `com.puppycrawl.tools:checkstyle` from `10.12.7` to `10.13.0`
* Bump `org.folio:cql2pgjson` from `35.0.4` to `35.1.2`
* Bump `org.testcontainers:testcontainers-bom` from `1.19.3` to `1.19.6`
* Bump `io.hypersistence:hypersistence-utils-hibernate-63` from `3.7.0` to `3.7.3`
* Bump `org.folio:folio-security` from `1.0.0` to `1.3.0`
* Bump `org.folio:folio-integration-kafka` from `1.0.0` to `1.3.0`
* Bump `org.folio:folio-backend-testing` from `1.0.0` to `1.3.0`

---

## Version `v1.0.0` (22.01.2024)
### New APIs versions
* Provides `applications v1.0`
* Provides `discoveries v2.0`
* Provides `module-bootstraps v1.0`

### Tech Dept
* Fix maven deploy issue
* Add dependabot to track and upgrade project dependencies
* Use alpine version for postgres docker container in integration tests

### Dependencies
* Bump `org.projectlombok:lombok` from `1.18.26` to `1.18.30`
* Bump `org.springframework.boot:spring-boot-starter-parent` from `3.0.4` to `3.2.1`
* Bump `org.mapstruct:mapstruct` from `1.5.3.Final` to `1.5.5.Final`
* Bump `org.mapstruct:mapstruct-processor` from `1.5.3.Final` to `1.5.5.Final`
* Bump `com.puppycrawl.tools:checkstyle` from `10.12.3` to `10.12.7`
* Bump `org.folio:folio-spring-cql` from `7.0.0` to `7.2.2`
* Bump `io.swagger.core.v3:swagger-annotations` from `2.2.8` to `2.2.20`
