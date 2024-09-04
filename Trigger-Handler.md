# Introduction
Apex enterprise design patterns handles trigger logic differently than a basic apex trigger handler. A basic trigger handler framework that I have seen used is calling static methods in a trigger handler class, using trigger context variables to specify when certain methods should run and static variables to prevent recursion. Apex enterprise design patterns will have developers extend the [fflib_SObjectDomain](https://cdelfattore.github.io/documentation/fflib-common/fflib_SObjectDomain.html) virtual class and override methods that represent the different trigger events.

# Virtual Classes
The virtual class to extend for a trigger handler is the [fflib_SObjectDomain](https://cdelfattore.github.io/documentation/fflib-common/fflib_SObjectDomain.html) class.


[fflib_SObjectDomain](https://cdelfattore.github.io/documentation/fflib-common/fflib_SObjectDomain.html)