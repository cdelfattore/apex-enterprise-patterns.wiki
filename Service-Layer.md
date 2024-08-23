# Introduction
The service layer is meant to provide a layer of separation between the context callers and the set of operations available in the service layer. A context caller could be Apex Triggers, Lightning Web Component Controllers, Rest Services, Batch Apex, Email Handlers, etc. The service layer contains the application's business logic. The implementation of an applications business logic should not be implemented in a context caller, it should be implemented in the service layer. The code in the service layer should not be tied to a specific context caller.

## Naming Conventions
[Service class naming conventions can be found here.](https://github.com/cdelfattore/apex-enterprise-patterns/wiki/Naming-Conventions#service)

## Key Point
* When designing methods on the service layer, consider using list parameters by default. This will help promote the bulkification of code throughout the application. We want to avoid loops calling the service level methods.

### Example