# Introduction
The service layer is meant to provide a layer of separation between the context callers and the set of operations available in the service layer. A context caller could be a Apex Trigger, Lightning Web Component Controller, a Rest Service, Batch Apex, an Email Handler, etc. The service layer contains the application's business logic. The implementation of an applications business logic should not be implemented in a context caller, it should be implemented in the service layer. The code in the service layer should not be tied to a specific context caller. 

Each object should have their own set of Service layer classes. Three Apex classes that will represent a single implementation for the service layer. For example, the Apex classes related to the service layer for Account would be AccountsService, AccountsServiceImpl, and IAccountsService.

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
public static List<Account> getAccountList()
{
     return AccountsService.updateContactsWithAccountName();
}
```
This example will be improved in the future. The point is to provide an example of removing the logic from a context caller. In this example the context caller is the lightning web component controller. AccountsService is a separate class that instantiates new instances of the AccountsServiceImpl class, and methods in the AccountsServiceImpl class.

## Naming Conventions
[Service class naming conventions can be found here.](https://github.com/cdelfattore/apex-enterprise-patterns/wiki/Naming-Conventions#service)

## Key Point
* When designing methods on the service layer, consider using list parameters by default. This will help promote the bulkification of code throughout the application. We want to avoid loops calling the service level methods.

### Example
See the below Service class, notice a set of userIds is being used. This service class will call the implemented method int he AccountsServiceImpl class.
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

## Inner Classes
Inner classes can occasionally be used to represent parameter data that is only relevant to the service class. When naming an inner class, be sure not to repeat the parent class name. You will have to call the inner class by doing ParentClass.InnerClass anyways, so it's best not to repeat it.