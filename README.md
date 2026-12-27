# fulfillment-shipping-api

> [!IMPORTANT]
> **The application was not built from the new specs.** `main` is the current spec, and `website-docs/2026-12` the original one.
>
> Which code corresponds to which tag of the specs is in the README of each service: [fulfillment-shipping-service-java](https://github.com/arcadia-editions/fulfillment-shipping-service-java).

AsyncAPI-first service repository for the Arcadia Editions fulfillment contracts.

The latest release is [`release/service-all/v0.3.0`](https://github.com/arcadia-editions/fulfillment-shipping-api/tree/release/service-all/v0.3.0); the microservice was built from [`release/service-all/v0.2.0`](https://github.com/arcadia-editions/fulfillment-shipping-api/tree/release/service-all/v0.2.0).

The use cases and event models of its domain are in [fulfillment-domain](https://github.com/arcadia-editions/fulfillment-domain).

## Contents

- [SUMMARY.md](./SUMMARY.md): bounded context description, scope, and main domain elements
- [CHANGELOG.md](./CHANGELOG.md): documentation change history for this repository
- [domain-model.zdl](./domain-model.zdl): source of truth for the fulfillment aggregate, lifecycle, commands, and events
- [asyncapi.yml](./asyncapi.yml): AsyncAPI contract generated from the ZDL model
- [openapi.yml](./openapi.yml): HTTP API contract generated from the ZDL model
- [avro/](./avro/): Avro event schemas referenced by the AsyncAPI document
