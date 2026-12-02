# [Refreshing a Changed OData Contract](#refreshing-a-changed-odata-contract)

A consumed OData service keeps a copy of the service’s `$metadata` (its
contract), so the project builds without the service running. When the service
changes, for example it gains an entity set or a property, that copy is stale.
Refreshing takes two statements.