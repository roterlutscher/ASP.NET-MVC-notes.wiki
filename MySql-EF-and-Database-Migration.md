Create console application

```PS
PM> Install-Package MySql.Data.Entity
```

Modify created `App.config`

```C#
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
    <clear />
    <add name="ef6test" providerName="MySql.Data.MySqlClient" connectionString="server=192.168.0.99;port=3306;database=ef6test;uid=****;pwd=****" />
  </connectionStrings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6.1" />
  </startup>
  <entityFramework codeConfigurationType="MySql.Data.Entity.MySqlEFConfiguration, MySql.Data.Entity.EF6">
    <providers>
      <provider invariantName="MySql.Data.MySqlClient" type="MySql.Data.MySqlClient.MySqlProviderServices, MySql.Data.Entity.EF6, Version=6.10.7.0, Culture=neutral, PublicKeyToken=c5687fc88969c44d" />
     </providers>
  </entityFramework>
</configuration>
```
Create a class for DBContext

```C#
using EF6Test.BO;
using System.Data.Entity;

namespace EF6Test.DAL
{
    public class EF6Context : DbContext
    {
        public EF6Context() : base("name=ef6test") {}

        public DbSet<Person> Persons { get; set; }
    }
}
``` 

Create business object(s)

```C#
namespace EF6Test.BO
{
    public class Person
    {
        public int Id { get; set; }
        public string FirstName { get; set; }
    }
}
```

Enable database-migration for project

```PS
PM> Enable-Migrations
Checking if the context targets an existing database...
Code First Migrations enabled for project EF6Test.
PM>
```

Create initial migration to add tables to existing database

```PS
PM> Add-Migration Initial
Scaffolding migration 'Initial'.
The Designer Code for this migration file includes a snapshot of your current Code First model. This snapshot is used to calculate the changes to your model when you scaffold the next migration. If you make additional changes to your model that you want to include in this migration, then you can re-scaffold it by running 'Add-Migration Initial' again.
PM>
```

Change `Migrations\Configuration.cs` to use MySql DDL syntax instead of default SQL-server syntax

```C#
namespace EF6Test.Migrations
{
    using System.Data.Entity.Migrations;

    internal sealed class Configuration : DbMigrationsConfiguration<EF6Test.DAL.EF6Context>
    {
        public Configuration()
        {
            AutomaticMigrationsEnabled = false;
            SetSqlGenerator("MySql.Data.MySqlClient", new MySql.Data.Entity.MySqlMigrationSqlGenerator());
        }

        protected override void Seed(EF6Test.DAL.EF6Context context)
        {
            context.Persons.AddOrUpdate(
                new BO.Person { Id = 1, FirstName = "Hannes" }
                , new BO.Person { Id = 2, FirstName = "Seppel" }
            );
        }
    }
}
```
Start database migration with initial changes

```PS
PM> Update-Database -Verbose
Using StartUp project 'EF6Test'.
Using NuGet project 'EF6Test'.
Specify the '-Verbose' flag to view the SQL statements being applied to the target database.
Target database is: 'ef6test' (DataSource: 192.168.0.99, Provider: MySql.Data.MySqlClient, Origin: Configuration).
Applying explicit migrations: [201806131801547_Initial].
Applying explicit migration: 201806131801547_Initial.
create table `People` (`Id` int not null  auto_increment ,`FirstName` longtext,primary key ( `Id`) ) engine=InnoDb auto_increment=0
create table `__MigrationHistory` (`MigrationId` nvarchar(150)  not null ,`ContextKey` nvarchar(300)  not null ,`Model` longblob not null ,`ProductVersion` nvarchar(32)  not null ,primary key ( `MigrationId`) ) engine=InnoDb auto_increment=0
INSERT INTO `__MigrationHistory`(
`MigrationId`, 
`ContextKey`, 
`Model`, 
`ProductVersion`) VALUES (
'201806131801547_Initial', 
'EF6Test.Migrations.Configuration', 
0x1F8B08000 ... 0, 
'6.1.3-40302');
Running Seed method.
PM>
```

Check creation and access in main program

```C#
using EF6Test.BO;
using EF6Test.DAL;
using System;

namespace EF6Test
{
    class Program
    {
        static void Main(string[] args)
        {
            EF6Context context = new EF6Context();

            context.Persons.Add(new BO.Person { FirstName = "Gerlinde"});
            context.SaveChanges();

            foreach(Person p in context.Persons)
            {
                Console.WriteLine(String.Format("{0} {1}", p.Id, p.FirstName));
            }

            Console.ReadKey();
        }
    }
}
```
