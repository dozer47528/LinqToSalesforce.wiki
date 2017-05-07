Welcome to the LinqToSalesforce wiki!

this is a google translate of the only known documentation of this project from chinese:

## Hammer and nail

In the hands of a hammer, everything in front of all become a nail ...

[LINQ](http://msdn.microsoft.com/library/bb397926.aspx) on the hands, wanted to convert everything into LINQ. The [Salesforce](http://www.salesforce.com/) API is no exception .

Salesforce API call method is fairly simple, can automatically generate entities, but the following shortcomings:

1. The query statement is still the original SOQL , similar to SQL
2. Each query up to 200 objects, if more than, but also need to use QueryMore method to continue to query 

In short, I would like to Salesforce API query statement into LINQ query form, is feasible?

## Research

If the Internet has a good framework can be used, why should write their own?

But it may be very little to use Salesforce, the use of. Net call Salesforce even less.

But still found a few frameworks:

Http://salesforce-entity-framework.smartcode.com/

Http://www.devart.com/dotconnect/salesforce/

Http://www.rssbus.com/ado/salesforce/features.aspx

Which, devart.com that I tried a bit, very large! There are all kinds of errors, because it is not just Linq To Salesforce, it is Linq To Entity Framework, it also includes the entity design and other functions, and Linq To Salesforce Linq query is only converted into SOQL Bale.

So still give up.

And these frameworks are charged, are too heavyweight, so it is a write their own bar.

## Implementing Linq To Salesforce yourself

Linq To Salesforce to achieve their most critical is to convert the expression [tree](http://msdn.microsoft.com/library/bb397951.aspx) SOQL:

    var result = Query<Contract>() .Where(c => c.CreatedDate > DateTime.Now.AddMonths(-1)) .ToList(); // SELECT Id FROM Contract WHERE CreatedDate > 20120801T00:00:00.000Z

So, the key point is to parse the expression tree, you can use their own logic to achieve the analysis of the expression tree, but it is recommended to use Microsoft's IQueryable, IQueryProvider and ExpressionVisitor to achieve the standard expression tree analysis.

Here are two articles recommended:

Http://blogs.msdn.com/b/mattwar/archive/2008/11/18/linq-links.aspx

Http://msdn.microsoft.com/en-us/library/bb546158.aspx

There is also an example project in the first article:

Http://iqtoolkit.codeplex.com/

## My Linq To Salesforce

My project has been posted to Github: https://github.com/dozer47528/LinqToSalesforce
Framework Content brief introduction:

`SalesforceQuery` : The `SalesforceQuery` is to save references to `IQueryProvider` and Expression and call `IQueryProvider` get the end result;

`SalesforceProviderBase` : `IQueryProvider` specific `IQueryProvider` , abstract class, need to inherit after the `ExpressionVisitor` key `ExpressionVisitor` is to call `ExpressionVisitor` tree is resolved into SOQL `ExpressionVisitor` ;

`SalesforceVisitor` : `ExpressionVisitor` specific `SalesforceVisitor` , the `ExpressionVisitor` is to parse the `ExpressionVisitor` tree into SOQL statement.

Note: Why is `SalesforceProviderBase` abstract class, but also need to manually `SalesforceProviderBase` ? Because Salesforce APIs are generated using strongly typed WSDL , they are not uniform, and each organization has its own WSDL file, so if there is no uniform query method and object, I can not implement it in the framework. However, my Test project gives an example of an implementation that is very simple.

### Use Step 1:

Inherit `SalesforceProviderBase<T>` , to achieve their own `SalesforceProvider<T>` , here need to rewrite 2 methods:

    protected abstract int GetCount(string cmd); protected abstract IEnumerable<T> GetEnumerable(string cmd);

The incoming SOQL are already resolved SOQL , the first method is used to return the total number, the second method is used to return IEnumerable of.

The project's LinqToSalesforce.Test / SalesforceQuery / SalesforceProviderSample.cs is an instance of the code.

### Use Step 2:

Create IQueryable Object:

    protected SalesforceQuery<T> Query<T>(SelectTypeEnum selectType = SelectTypeEnum.SelectIdAndUseAttachModel) where T : sObject { return new SalesforceQuery<T>(new SalesforceProviderSample<T> { SelectType = selectType }); }
 

Next, call the LINQ method directly on this object:
 
    var result = Query<Contract>() .Where(c => c.CreatedDate > DateTime.Now.AddMonths(-1)) .ToList();
 
### Precautions:

* When `SalesforceProviderBase<T>` the `GetEnumerable` method in `SalesforceProviderBase<T>` , please note that all data is retrieved using iterator mode, since Salesforce will only return 200 data by default.
* SOQL not a join query, if you want to query the `[SELECT Accoint.Name From Contract]` object, SOQL is achieved: `[SELECT Accoint.Name From Contract]` , and in Linq To Salesforce, this query may be a bit cumbersome, the specific reference to the test project SelectRelatedTest test.
* What is the `SelectTypeEnum` when creating the query object? Because the specificity of Salesforce (no `Select *` , no `join` ), I default to provide four query query mode: the default query Id field and then call the Select method when using the Select class content; the default query Id field and then call Select Method of the time to add the class in the Select (default); default query after all the fields and then call the Select method when using the Select class in the class; default query after all the fields and then call the Select method to add the Select class The
* Do not compare `DateTime` types with `DateTime` types in Salesforce because there are no date types in .NET, so they are converted to `DateTime`. But in SOQL , their format is not the same. So if you want to use the date type as a filter, use the `SalesforceDate` object. 

## function list:

* Supports Select Association objects
* Support First, FirstOrDefault, Single, SingleOrDefault method
* Support Count method 

Finally, if you have any questions, we can leave a message on my blog, or you can communicate with me on Github.

This work is created by [Dozer](https://www.dozer.cc/) and is [licensed under the Creative Commons Attribution-Noncommercial 4.0 International License Agreement](http://creativecommons.org/licenses/by-nc/4.0/) . 
