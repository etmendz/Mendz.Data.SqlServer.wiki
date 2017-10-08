1. In Visual Studio, create a .Net Core class library project called TestRepositories.
2. Add a reference to [Mendz.Data](https://www.nuget.org/packages/Mendz.Data).
3. Add a reference to [Mendz.Data.SqlServer](https://www.nuget.org/packages/Mendz.Data.SqlServer).
4. Add a reference to [TestModels](https://github.com/etmendz/Mendz/wiki/Sample:-TestModels).
5. Add a class file named TestRepository.cs, and enter the following:

_**Note: under contruction... the general idea is to use ADO.Net or Dapper**_

```C#
using Mendz.Data;
using Mendz.Data.Common;
using Mendz.Data.Repository;
using Mendz.Data.SqlServer;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.Common;
using System.Linq;
using TestModels;

namespace TestRepositories
{
    public class TestRepository : DbRepositoryBase<SqlServerDbDataContext>, 
        IDbDataCreatable<Test>, IDbDataReadable<Test>, IDbDataUpdatable<Test>, IDbDataDeletable<Test>,
        IDbDataSearchable<Test>
    {
        public TestRepository()
            : base()
        {
        }

        internal TestRepository(TestContext dbDataContext)
            : base(dbDataContext)
        {
            DbDataContext = dbDataContext;
        }

        public Test Create(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            //model = DbDataContext...;
            return model;
        }

        public Test Read(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            return DbDataContext...;
        }

        public Test Update(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            //model = DbDataContext...;
            return model;
        }

        public Test Delete(Test model, dynamic expansion = null, List<ResultInfo> result = null)
        {
            //model = DbDataContext...;
            return model;
        }

        public IEnumerable<Test> Search<F, S>(F filter, S sort, 
            dynamic expansion = null, PagingInfo paging = null, List<ResultInfo> result = null)
        {
            return DbDataContext...;
        }
    }
}
```