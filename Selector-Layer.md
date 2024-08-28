# Introduction
The selector layer is where all of the SOQL queries are stored for a given object. All standard and custom objects can have a selector class.

# Naming Conventions
## Class
* Use the plural form of the object name (Accounts, Contact, Opportunities, etc.).
* End the class name with the "Selector" suffix.

### Examples
* `AccountsSelector`
* `ContactsSelector`
* `OpportunitiesSelector`

## Methods
* Use "selectBy[fieldName]" when creating a method that selects by a specific field.
* If the select method uses more that one field [do what?]

### Example
* `selectById()`

# Class Example
See below for an example of a selector class that can be used for an account object.
```
public with sharing class AccountsSelector extends fflib_SObjectSelector
	implements IAccountsSelector
{
	/**
	 * @description Use this to create new instances of this class.
	 * @return  `IAccountsSelector`
	 */
	public static IAccountsSelector newInstance()
	{
		return (IAccountsSelector) Application.Selector.newInstance(Account.SObjectType);
	}
	
	public List<Schema.SObjectField> getSObjectFieldList()
	{
		return new List<Schema.SObjectField> {
			Account.AnnualRevenue,
			Account.Description,
                        Account.Id,
			Account.Name,
			Account.Opportunity_Total__c
		};
	}

	public Schema.SObjectType getSObjectType()
	{
		return Account.SObjectType;
	}

	/**
	 * @description Select by the Account Id.
	 * @param accountIds 
	 * @return  `List<Account>`
	 */
	public List<Account> selectById(Set<Id> accountIds)
	{
		return (List<Account>) selectSObjectsById(accountIds);
	}

	/**
	 * @description Select by the LastModifiedId, OrderByLastModifiedDate Desc, with related Contacts.
	 * @param userIds 
	 * @param recordAmount 
	 * @return  `List<Account>`
	 */
	public List<Account> selectByLastModifiedIdWithContacts(Set<Id> userIds, Integer recordAmount)
	{
		fflib_QueryFactory accountsQueryFactory = newQueryFactory();

		fflib_QueryFactory contactsQueryFactory = new ContactsSelector().addQueryFactorySubselect(accountsQueryFactory);

		return (List<Account>) Database.query(
			accountsQueryFactory
				.setCondition('LastModifiedById IN :userIds')
				.setOrdering('LastModifiedDate', fflib_QueryFactory.SortOrder.DESCENDING)
				.setLimit(recordAmount)
				.toSOQL()
		);
	}

}
```
The implemented interface
```
public interface IAccountsSelector
{
    List<Account> selectById(Set<Id> idSet);
    List<Account> selectByLastModifiedIdWithContacts(Set<Id> userIds, Integer recordAmount);
}
```
Calling a selector method can be done by calling the newInstance() method and chaining the method you would like to call like so:
```
List<Account> accountsWithContacts = AccountsSelector.newInstance().selectByLastModifiedIdWithContacts(userIds, amount);
```

Additional examples can be found is this repo and at [Apex Enterprise Pattern Github repositories.](https://github.com/apex-enterprise-patterns/fflib-apex-common-samplecode/tree/master/sfdx-source/apex-common-samplecode/main/classes/selectors)