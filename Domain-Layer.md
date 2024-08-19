# Introduction
The Domain layer is

# Example

`
public class Accounts extends fflib_SObjectDomain
    implements IAccounts
{

	public static IAccounts newInstance(List<Account> recordList)
	{
		return (IAccounts) Application.Domain.newInstance(recordList);
	}

	public Accounts(List<Account> sObjectList)
	{
		super(sObjectList, Schema.Account.SObjectType);
	}

	public List<Account> getAccounts()
	{
		return (List<Account>) getRecords();
	}

	public class Constructor implements fflib_IDomainConstructor
	{
		public fflib_SObjects construct(List<Object> objectList)
		{
			return new Accounts((List<SObject>) objectList);
		}
	}
}`