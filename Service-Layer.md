# Introduction
The service layer is meant to provide a layer of separation between the context callers and the set of operations available in the service layer. A context caller could be a Apex Trigger, Lightning Web Component Controller, a Rest Service, Batch Apex, an Email Handler, etc. The service layer contains the application's business logic. The implementation of an applications business logic should not be implemented in a context caller, it should be implemented in the service layer. The code in the service layer should not be tied to a specific context caller. 

Each object should have their own set of Service layer classes. Three Apex classes that will represent a single implementation for the service layer. For example, the Apex classes related to the service layer for Account would be AccountsService, AccountsServiceImpl, and IAccountsService.

# Naming Conventions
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

## Method Parameters
Have the name focus on what the parameter represents. When a Map is the parameter type, a good convention would be to include something about the key and the value of the map in the name, somethingABySomethingB. For sets, keep it simple, accountIds, productNames, etc. With consitent naming, a developer can now easily recognize a parameter is a map or a set without either being specified in the name.

### Examples
* Map<Id, Account> accountById;
* Map<String, Product> productByName;
* Set<Id> accountIds;
* Set<String> productNames;

When designing methods on the service layer, consider using list or set parameters by default. This will help promote the bulkification of code throughout the application. We want to avoid loops calling the service level methods. There are exceptions and not all service methods need to accept a set or list of parameters. Instances were it is more complex and costly to bulkified a method should be avoided.


# Inner Classes
Inner classes can occasionally be used to represent parameter data that is only relevant to the service class. When naming an inner class, be sure not to repeat the parent class name. You will have to reference the inner class by doing ParentClass.InnerClass anyways, so it's best not to repeat it.

# Security
It is best to have all Service classes run in user mode. This can be opted out of if needed. It's best to have the lowest level of permission be the default, use the `with sharing` keywords in the class definition to implement this.

# Example
Given the following method that belongs to a lightning web controller Apex class (improve example in future):
```
    /**
     * @description Return the last ten accounts that were modified by the current logged in user.
     * @return  `List<Account>`
     */
    @AuraEnabled
    public static List<Account> getAccountWithContactsList()
    {
        List<Account> accountsWithContacts = [SELECT Id, Name, (SELECT Id, FirstName, LastName FROM Contacts)
            FROM Account WHERE LastModifiedById = :UserInfo.getUserId() ORDER BY LastModifiedDate DESC LIMIT 10];

        for (Account account : accountsWithContacts)
        {
            for (Contact contact : account.Contacts)
            {
                contact.FirstName = Account.Name + ' ' + contact.FirstName;
            }
        }
        return accountsWithContacts;
    }
}
```

This controller class should be broken up to separate the logic into a service class and eventually domain and selector classes as well. May look something like the following:
```
public with sharing class AccountsServiceImpl implements IAccountsService
{
    public List<Account> updateContactsWithAccountName()
    {
        List<Account> accountsWithContacts = AccountsSelector.newInstance()
            .selectByLastModifiedIdWithContacts(userIds, amount);

        for (Account account : accountsWithContacts)
        {
            for (Contact contact : account.Contacts)
            {
                contact.FirstName = Account.Name + ' ' + contact.FirstName;
            }
        }

        return accountsWithContacts;
    }
}
```

Notice the name of this file is AccountsServiceImpl and that it implements the IAccountsService interface. The class we will use to call methods in the AccountsServiceImpl will be the AccountsService class. See the below example for both files:

```
public with sharing class AccountsService
{
    
    public static List<Account> retrieveAndUpdateContactsByAccounts(Set<Id> userIds, Integer amount)
    {
        return service().retrieveAndUpdateContactsByAccounts(userIds, amount);
    }
    
    private static IAccountsService service()
    {
        return (IAccountsService) Application.Service.newInstance(IAccountsService.class);
    }
}
```

```
public interface IAccountsService 
{
    List<Account> retrieveAndUpdateContactsByAccounts(Set<Id> userIds, Integer amount);
}
```

The lightning web component controller would then call the service method like the following:
```
    @AuraEnabled
    public static List<Account> getAccountWithContactsList()
    {
        return AccountsService.retrieveAndUpdateContactsByAccounts(new Set<Id>{UserInfo.getUserId()}, 10);
    }
```
Notice there is a private static method called service() in the AccountsService class. In it, there is a reference to the Application class. The Application class is where you specify what Domain, Selector and Service classes are available in the application. The Application class will use it's respective Factory method in the fflib_Application class. The below code will enable the AccountsService class in the application.

```
// Configure and create the ServiceFactory for this Application
public static final fflib_Application.ServiceFactory Service = 
	new fflib_Application.ServiceFactory( 
		new Map<Type, Type> {
				IAccountsService.class => AccountsServiceImpl.class
				IOpportunitiesService.class => OpportunitiesServiceImpl.class,
				IInvoicingService.class => InvoicingServiceImpl.class
			});
```
Full example of an Application class can be found [here](https://github.com/cdelfattore/apex-enterprise-patterns/blob/master/force-app/main/default/classes/Application.cls).

This example will be improved in the future. The point is to provide an example of removing the logic from a context caller. In this example the context caller is the lightning web component controller. AccountsService is a separate class that instantiates new instances of the AccountsServiceImpl class, and methods in the AccountsServiceImpl class.

