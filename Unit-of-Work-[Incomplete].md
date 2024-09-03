# Introduction
Unit of work will maintain a list of objects that are being created, edited and deleted and coordinates the writing of the changes to the database.

To implement a new instance of unit of work:
```
fflib_ISObjectUnitOfWork uow = Application.UnitOfWork.newInstance();
```

Use only one unit of work instance throughout the scope of a service method. If multiple service methods are called, pass the unit of work instance as a parameter to other service methods.

Objects in the application file need to be listed in dependency order.
```

```

[Complete list of methods in the fflib_ISObjectUnitOfWork interface.](git@github.com:cdelfattore/apex-enterprise-patterns.git)