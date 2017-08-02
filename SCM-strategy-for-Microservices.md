Repository SCM strategy for Microservices

The recommended approach for microservices deployment will be to maintain every microservice as a seperate repository in version control. This will help in the following ways

Isolate changes to each microservice and hence isolate build and deployment cycles at a microservice level
Ability to define individual pipelines for each microservice
Maintain separation of code
Isolate implementation (where each microservice implementation architecture could potentially be different)
Let individual teams focus on the functionality of their microservice