# Welcome to the Mendz.Data.SqlServer wiki!
Mendz.Data.SqlServer provides a generic Mendz.Data-aware context for ADO.Net-compatible access to SQL Server databases.
## Announcements
Date | Description
---- | -----------
1/27/2020 | Released v1.2.0. Note breaking change: switched reference from System.Data.SqlClient to Microsoft.Data.SqlClient.
10/11/2018 | Released v1.1.3.
6/7/2018 | Released v1.1.2.
11/7/2017 | Released v1.1.1.
10/12/2017 | Released v1.1.0.
10/7/2017 | Released v1.0.0.
## Contents
Name | Description
---- | -----------
[SqlServerDbDataContext](https://github.com/etmendz/Mendz.Data.SqlServer/wiki/SqlServerDbDataContext) | Provides the database context for an SQL Server database.
[SqlServerDataSettingOption](https://github.com/etmendz/Mendz.Data.SqlServer/wiki/SqlServerDataSettingOption) | Provides the data setting options for SQL Server access.
## Examples
* [TestRepositories](https://github.com/etmendz/Mendz.Data.SqlServer/wiki/Sample:-TestRepositories) shows a sample repository that derives from DbRepositoryBase and implements the Mendz.Data.Repository CRUDS interfaces.
* [TestController](https://github.com/etmendz/Mendz.Data.SqlServer/wiki/Sample:-TestMVC-Controllers-TestController) shows how to use TestRepositories in a controller.
* [TestMVC](https://github.com/etmendz/Mendz.Data.SqlServer/wiki/Sample:-TestMVC) walks through creating an ASP.Net Core MVC application using Mendz.Data and Mendz.Data.SqlServer.
## Download
[NuGet package](https://www.nuget.org/packages/Mendz.Data.SqlServer/)