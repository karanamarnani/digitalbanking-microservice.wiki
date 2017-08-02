Service Registry

Each service exposed needs to be documented along with the deployed context information. The services should be registered onto a registry to decouple the service URLs with the service usage. The service must be treated as an attached resource not requiring code changes.

Database Auto-Creation

Database should also be treated as an attached resource. The application once deployed needs to be able to create the schema/ tables if not already present in the target database.

Database configuration

Database JDBC config/ datasource configs should be auto-configurable in a PaaS platform.

UI and service binding

UI should be isolated from changes in the service URLs.

SCM Strategy

Each microservice needs to be managed in a seperate repository. Please see wiki page on SCM Strategy for details.