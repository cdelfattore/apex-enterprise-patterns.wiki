## Introduction
The Domain layer is a class that represents a standard or custom object. It contains methods that preform actions on the records that belong to the instance of the class.

# Naming Conventions
## Class
* Use the plural form of the object name (Accounts, Contacts, Opportunities, etc.) for the class name.

### Examples
* `Accounts`
* `Contacts`
* `Opportunities`

## Methods
* 

## Full example
```
/**
 * @description Domain class for the Account object.
 * @author cdelfattore
 * @since 2024-05-2024
 * @group Domain
 */
public class Accounts extends fflib_SObjectDomain
    implements IAccounts
{

	/**
	 * @description Use this method to create a instance of the Accounts class.
	 * @param recordList 
	 * @return  `IAccounts`
	 */
	public static IAccounts newInstance(List<Account> recordList)
	{
		return (IAccounts) Application.Domain.newInstance(recordList);
	}

	/**
	 * @description
	 * @param sObjectList 
	 */
	public Accounts(List<Account> sObjectList)
	{
		super(sObjectList, Schema.Account.SObjectType);
	}

	/**
	* @description Use the getRecords method from the fflib_SObjectDomain class to retrieve
        *              the Account records that are a part of this domain.
	* @return  `List<Account>`
	*/
	public List<Account> getAccounts()
	{
		return (List<Account>) getRecords();
	}

	/**
	 * @description 
	 */
	public class Constructor implements fflib_IDomainConstructor
	{
		public fflib_SObjects construct(List<Object> objectList)
		{
			return new Accounts((List<SObject>) objectList);
		}
	}
}
```