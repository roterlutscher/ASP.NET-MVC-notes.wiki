# Quickstart MySQL and Entityframework
Install necessary packages:

```
Install-Package MySql.Data.Entity
```
Edit `web.config` in project root and add connectionstring after `</configSections>`

```XML
<configuration>
  <configSections>
  ...
  </configSections>
  <connectionStrings>
    <clear />
    <add name="MyDB" providerName="MySql.Data.MySqlClient" connectionString="server=192.168.178.99;port=3306;database=myDB;uid=******;pwd=******" />
  </connectionStrings>
  ...
</configuration>
```

In section `<entityFramework>` change provider `MySql.Data.MySqlClient`

```XML
<entityFramework>
  <providers>
  ...
    <provider invariantName="MySql.Data.MySqlClient" type="MySql.Data.MySqlClient.MySqlProviderServices, MySql.Data.Entity.EF6" />
  </providers>
</entityFramework>
```
In `Global.asax.cs` add necessary using statements

```C#
using MySql.Data.Entity;
using System.Data.Entity;
```

In `Global.asax.cs` in method `Application_start()` add 

```C#
DbConfiguration.SetConfiguration(new MySqlEFConfiguration());
```

Create model class add annotations for EF:

```C#
using System.ComponentModel.DataAnnotations.Schema;

namespace MVCStarter.Model
{
    [Table("tblinventoryitem")]
    public class InventoryAccount
    {
        [Column("id")]
        public int Id { get; set; }
        [Column("type")]
        public int Type { get; set; }
        [Column("account_url")]
        public string Url { get; set; }
        [Column("account_username")]
        public string Username { get; set; }
        [Column("account_email")]
        public string Email { get; set; }
        [Column("account_status")]
        public int Status { get; set; }
    }
}
```

Create a DBContext class for the MySQL database

```C#
using MySql.Data.Entity;
using System.Data.Entity;
using MVCStarter.Model;

namespace MVCStarter.Repository
{
    [DbConfigurationType(typeof(MySqlEFConfiguration))]
    public class MyDB : DbContext
    {
        public MyDB()
            : base("name=MyDB")
        {
        }

        public PromtDB(string connectionString)
            : base(connectionString)
        {
        }

        public DbSet<InventoryAccount> InventoryAccounts { get; set; }
    }
}
```

In a controller a model can now be created

```C#
public ActionResult Index(string searchTerm = null)
{
var model = promtDB.InventoryAccounts
    .Where(a => a.Type == 1 && (searchTerm == null || a.Email.Contains(searchTerm)))
    .OrderBy(a => a.Email)
    .ToList();

    if(Request.IsAjaxRequest())
    {
       return PartialView("InventoryAccountList", model);
    }
    return View(model);
}
```

This data can now be rendered in a strongly typed View

```ASP
@model IEnumerable<MVCStarter.Model.InventoryAccount>
@{
    ViewBag.Title = "Account list view";
}

<table class="table">
    <tr>
        <th>
            @Html.DisplayNameFor(model => model.Type)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Url)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Username)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Email)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Status)
        </th>
        <th></th>
    </tr>

    @foreach (var item in Model)
    {
        <tr>
            <td>
                @Html.DisplayFor(modelItem => item.Type)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Url)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Username)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Email)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Status)
            </td>
            <td>
                @Html.ActionLink("Edit", "Edit", new { id = item.Id }) |
                @Html.ActionLink("Details", "Details", new { id = item.Id }) |
                @Html.ActionLink("Delete", "Delete", new { id = item.Id })
            </td>
        </tr>
    }

</table>
```