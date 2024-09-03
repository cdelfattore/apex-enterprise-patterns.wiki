# Introduction
Unit of work will maintain a list of objects that are being created, edited and deleted and coordinates the writing of the changes to the database.

# Getting Started
To implement a new instance of unit of work:
```
fflib_ISObjectUnitOfWork uow = Application.UnitOfWork.newInstance();
```

Use only one unit of work instance throughout the scope of a service method. If multiple service methods are called, pass the unit of work instance as a parameter to other service methods.

[Show example of passing uow as argument]
```

```

# Available Methods

Some of the more used methods will be the following:
```
fflib_ISobjectUnitOfWork.registerNew(...); //Create a new record
fflib_ISobjectUnitOfWork.registerDirty(...); //Update a record
fflib_ISobjectUnitOfWork.registerDeleted(...); //Delete a record
fflib_ISobjectUnitOfWork.commitWork();
```

[Complete list of methods in the fflib_ISObjectUnitOfWork interface.](https://cdelfattore.github.io/documentation/fflib-common/fflib_ISObjectUnitOfWork.html)

# Application class

Objects in the application file need to be listed in dependency order. In the below example you can see that Account is first and Opportunity is after. This is because the Opportunity has an AccountId field and depends on the Account object.
```
	// Configure and create the UnitOfWorkFactory for this Application
	public static final fflib_Application.UnitOfWorkFactory UnitOfWork = 
		new fflib_Application.UnitOfWorkFactory(
				new List<SObjectType> {
					Account.SObjectType,
					Invoice__c.SObjectType,
					InvoiceLine__c.SObjectType,
					Opportunity.SObjectType,
					Product2.SObjectType,
					PricebookEntry.SObjectType,
					OpportunityLineItem.SObjectTypeS
                });
```

# Full example
