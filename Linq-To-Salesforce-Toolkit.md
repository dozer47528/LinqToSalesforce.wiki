# Introduction

In the previous article ( [[Linq To Salesforce|Linq-To-Salesforce]] ), I just introduced the basic principles of Linq To Salesforce.

But many people are more concerned about how to use, and later I wrote a Tooltik project, including not only the query, but also includes some basic additions and deletions to change the package, can help developers to quickly develop and Salesforce API interactive applications, Open the bag to eat it!

# Use guidelines

## Download the project

First download the [Linq To Salesforce](https://github.com/dozer47528/LinqToSalesforce) project on Github.

## Compile the entire project

![sln](https://www.dozer.cc/uploads/2012/10/sln.png)

## Use LinqToSalesforce's dll

Dll as long as the use of LinqToSalesforce this dll can.

There is also a part of the code you need to implement their own, you can also use the Toolkit project code.

But why not put these code off together? Because the Salesforce API put the entity and query methods are on the excuse, and these query logic need to use the code, it can not be integrated in a dll.

## Use the code in the LinqToSalesforce.Toolkit project

Copy both `SalesforceHelper.cs` and `SalesforceProvider.cs` to your own project.

Delete using `LinqToSalesforce.Toolkit.Mock;` two files: using `LinqToSalesforce.Toolkit.Mock;`

Note that the Mock folder does not need to be copied! These two classes need to rely on the Salesforce API, and I did not use the real Salesforce API, but wrote some Mock class.

## Quote the Salesforce API in your project

People who have used the Salesforce API should know that they are not described here, quoting the strong type of wsdl file downloaded from the Salesforce website.

In the two Toolkit code, add the Salesforce API namespace.

This time, it has been working, because my Mock class class name and method name and Salesforce API name is the same, then, do not need to do more changes.

## Get started!

Specific use can refer to the Test project, Test also used the Toolkit project code, the use of the back has been very simple!

Can be very convenient to cope with the addition and deletion of the check!

# Sample code

Lazy, in order to let you feel the powerful features of LinqToSalesforce, remove the direct download after the trouble, I posted directly under the test class it

Various functional points are shown in each method.

    [TestClass]
    public class SalesforceQueryTest
    {
        #region HelpMethod
        protected SalesforceHelper Helper = new SalesforceHelper();
        protected SalesforceQuery<T> Query<T>(SelectTypeEnum selectType = SelectTypeEnum.SelectIdAndUseAttachModel) where T : sObject
        {
            return Helper.Query<T>(selectType);
        }
        #endregion

        #region Where
        [TestMethod]
        public void WhereTest()
        {
            var result = Query<Contract>()
                .Where(c => c.CreatedDate > DateTime.Now.AddMonths(-1))
                .ToList();

            Assert.IsTrue(result.Any());
        }

        [TestMethod]
        public void WhereRelatedTest()
        {
            var result = Query<Contract>().Where(c => c.Owner.Name != "").FirstOrDefault();
            Assert.IsNotNull(result);
        }
        #endregion

        #region First

        [TestMethod]
        public void First_NoneTest()
        {
            try
            {
                var result = Query<User>().First(u => u.Name == Guid.NewGuid().ToString());
                Assert.Fail("the First() method did not throw any exception");
            }
            catch { }
        }

        [TestMethod]
        public void First_OneTest()
        {
            // find an user
            var firstUser = Query<User>().Select(u => new User { Id = u.Id }).FirstOrDefault();
            Assert.IsNotNull(firstUser);

            var result = Query<User>().First(u => u.Id == firstUser.Id);
            Assert.IsNotNull(result);
        }

        [TestMethod]
        public void First_ManyTest()
        {
            var result = Query<User>().First();
            Assert.IsNotNull(result);
        }

        [TestMethod]
        public void FirstOrDefault_NoneTest()
        {
            //query for an inexistent user should not throw an exception
            var result2 = Query<User>().FirstOrDefault(u => u.Name == Guid.NewGuid().ToString());
            Assert.IsNull(result2);
        }

        [TestMethod]
        public void FirstOrDefault_OneTest()
        {
            // find an user
            var firstUser = Query<User>().Select(u => new User { Id = u.Id }).FirstOrDefault();
            Assert.IsNotNull(firstUser);

            var result = Query<User>().FirstOrDefault(u => u.Id == firstUser.Id);
            Assert.IsNotNull(result);
        }

        [TestMethod]
        public void FirstOrDefault_ManyTest()
        {
            var result1 = Query<User>().FirstOrDefault();
            Assert.IsNotNull(result1);
        }
        #endregion

        #region Single
        [TestMethod]
        public void Single_NoneTest()
        {
            try
            {
                var result = Query<User>().Single(u => u.Name == Guid.NewGuid().ToString());
                Assert.Fail("the First() method did not throw any exception");
            }
            catch { }
        }

        [TestMethod]
        public void Single_OneTest()
        {
            // find an user
            var firstUser = Query<User>().Select(u => new User { Id = u.Id }).FirstOrDefault();
            Assert.IsNotNull(firstUser);

            var result = Query<User>().Single(u => u.Id == firstUser.Id);
            Assert.IsNotNull(result);
        }

        [TestMethod]
        public void Single_ManyTest()
        {
            try
            {
                var result = Query<User>().Single();
                Assert.Fail("the Single() method did not throw any exception");
            }
            catch { }
        }

        [TestMethod]
        public void SingleOrDefault_NoneTest()
        {
            var result = Query<User>().SingleOrDefault(u => u.Name == Guid.NewGuid().ToString());
            Assert.IsNull(result);
        }

        [TestMethod]
        public void SingleOrDefault_OneTest()
        {
            // find an user
            var firstUser = Query<User>().Select(u => new User { Id = u.Id }).FirstOrDefault();
            Assert.IsNotNull(firstUser);

            var result = Query<User>().SingleOrDefault(u => u.Id == firstUser.Id);
            Assert.IsNotNull(result);
        }

        [TestMethod]
        public void SingleOrDefault_ManyTest()
        {
            try
            {
                var result = Query<User>().SingleOrDefault();
                Assert.Fail("the SingleOrDefault() method did not throw any exception");
            }
            catch { }
        }
        #endregion

        #region Any
        [TestMethod]
        public void Any_NoneTest()
        {
            var result = Query<User>().Any(u => u.Name == Guid.NewGuid().ToString());
            Assert.IsFalse(result);
        }

        [TestMethod]
        public void Any_ManyTest()
        {
            var result = Query<User>().Any();
            Assert.IsTrue(result);
        }
        #endregion

        #region Count
        [TestMethod]
        public void Count_NoneTest()
        {
            var result = Query<User>().Count(u => u.Name == Guid.NewGuid().ToString());
            Assert.AreEqual(result, 0);
        }

        [TestMethod]
        public void Count_OneTest()
        {
            // find an user
            var firstUser = Query<User>().Select(u => new User { Id = u.Id }).FirstOrDefault();
            Assert.IsNotNull(firstUser);

            var result = Query<User>().Count(u => u.Id == firstUser.Id);
            Assert.AreEqual(result, 1);
        }

        [TestMethod]
        public void Count_ManyTest()
        {
            var result = Query<User>().Count();
            Assert.IsTrue(result > 0);
        }
        #endregion

        #region Select
        [TestMethod]
        public void SelectTest()
        {
            var user = Query<User>()
                .Select(u => new User { Name = u.Name })
                .FirstOrDefault();
            Assert.IsNotNull(user.Name);
        }

        [TestMethod]
        public void SelectRelatedTest()
        {
            var result = Query<Contract>().Select(c => new Contract
            {
                Id = c.Id,
                IsDeleted = c.IsDeleted,
                Account = new Account
                {
                    Name = c.Account.Name,
                    Owner = new User { Name = c.Account.Owner.Name },
                },
            }).FirstOrDefault();

            Assert.IsNotNull(result);
            Assert.IsNotNull(result.IsDeleted);
            Assert.IsNotNull(result.Account.Name);
            Assert.IsNotNull(result.Account.Owner.Name);
            Assert.IsNull(result.Account.Owner.Phone);
        }
        #endregion

        #region SelectType
        [TestMethod]
        public void SelectIdAndUseAttachModelTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectIdAndUseAttachModel)
                .Select(u => new User { Name = u.Name })
                .FirstOrDefault();

            Assert.IsNotNull(user.Id);
            Assert.IsNotNull(user.Name);
            Assert.IsNull(user.MobilePhone);
        }

        [TestMethod]
        public void SelectIdAndUseReplaceModel_NoSelectTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectIdAndUseReplaceModel)
                .FirstOrDefault();

            Assert.IsNotNull(user.Id);
            Assert.IsNull(user.Name);
            Assert.IsNull(user.MobilePhone);
        }

        [TestMethod]
        public void SelectIdAndUseReplaceModel_UseSelectTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectIdAndUseReplaceModel)
                .Select(u => new User { Name = u.Name })
                .FirstOrDefault();

            Assert.IsNull(user.Id);
            Assert.IsNotNull(user.Name);
        }

        [TestMethod]
        public void SelectAllAndUseAttachModelTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectAllAndUseAttachModel)
                .Select(u => new User { Name = u.Name })
                .FirstOrDefault();

            Assert.IsNotNull(user.Id);
            Assert.IsNotNull(user.Name);
            Assert.IsNotNull(user.CreatedDate);
        }

        [TestMethod]
        public void SelectAllAndUseReplaceModel_NoSelectTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectAllAndUseReplaceModel)
                .FirstOrDefault();

            Assert.IsNotNull(user.Id);
            Assert.IsNotNull(user.Name);
            Assert.IsNotNull(user.CreatedDate);
        }

        [TestMethod]
        public void SelectAllAndUseReplaceModel_UseSelectTest()
        {
            var user = Query<User>(SelectTypeEnum.SelectAllAndUseReplaceModel)
                .Select(u => new User { Name = u.Name })
                .FirstOrDefault();

            Assert.IsNull(user.Id);
            Assert.IsNotNull(user.Name);
            Assert.IsNull(user.CreatedDate);
        }
        #endregion
    }

# How to use the Test project

Test project can be connected to the real environment to run, you just modify the configuration file, you can directly run:

1. `sfusername` and `sfpassword` config
2. If your project is an online project, modify the `https://test.salesforce.com/services/Soap/c/25.0` to `https://login.salesforce.com/services/Soap/c/25.0` 

Why do not you use your own Salesforce API here? Because I quoted a basic API, including the basic salesforce in the class, it can be common.

And my test items are also built-in test object, if you want to test the custom object, you need to reference their own API.

This work is created by [Dozer](https://www.dozer.cc/) and is [licensed under the Creative Commons Attribution-Noncommercial 4.0 International License Agreement](http://creativecommons.org/licenses/by-nc/4.0/) . 