# Introduction
The service layer is meant to provide a layer of separation between the context callers and the set of operations available in the service layer. A context caller could be Apex Triggers, Lightning Web Component Controllers, Rest Services, Batch Apex, Email Handlers, etc. The service layer contains the application's business logic. The implementation of an applications business logic should not be implemented in a context caller, it should be implemented in the service layer. The code in the service layer should not be tied to a specific context caller.

# Naming Conventions

## Class
* End the class name with the Service suffix. This allows developers to find them easily.
* The actual name of the Service class can be pretty much anything, but is typically a major module or significant object in the application.

### Bad Examples
* UtilService
* AccountsHelper
* BatchApexService
* CalcOpportunityProbService

### Good Examples
* AccountsService
* OpportunitiesService
* CommonService

## Method
Method names should ideally relate to or use the terms expressed in the application's end user vocabulary. A method name should not be named in a way that ties the method to the context in which the method was called. The service method is not concerned in the way it was called, the method name should not reflect that.

### Bad Examples
* AccountsService.handleScheduler
* OpportunitiesService.mergeQuickActionClicked
* ProductsService.dailyBatchUpdate

### Good Examples
* AccountsService.inactivateAccounts
* OpportunitiesService.changeOwner
* ProductsService.changeProductFamily
