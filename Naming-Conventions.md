# Service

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
