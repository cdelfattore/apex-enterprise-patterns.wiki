# Domain
* 
*

# Selector
## Class
* Use the plural form of the object name (Accounts, Contact, Opportunities, etc.).
* End the class name with the "Selector" suffix.

### Examples
* AccountsSelector
* ContactsSelector
* OpportunitiesSelector

## Method



# Service
## Class
* End the class name with the "Service" suffix.
* When creating a service class for an object, use the plural form of the object.
* The actual name of the service class can be pretty much anything, but is typically a major module or significant object in the application.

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

# Method Parameters
Have the name focus on what the parameter represents. When a Map is the parameter type, a good convention would be to include something about the key and the value of the map in the name, somethingABySomethingB. For sets, keep it simple, accountIds, productNames, etc. With consitent naming, a developer can now easily recognize a parameter is a map or a set without either being specified in the name.

### Examples
* Map<Id, Account> accountById;
* Map<String, Product> productByName;
* Set<Id> accountIds;
* Set<String> productNames;