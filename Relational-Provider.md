# Nancy.Session.Relational

**NOTE: In writing this how-to, I discovered that the constructor for the options does not allow all the configuration that is necessary. Version 0.9.9 will address this problem, and this in-work document will be completed.**

A relational database-backed persistable session store for use with [Nancy](http://nancyfx.org). This version supports Microsoft SQL Server, PostgreSQL, MySQL, and SQLite. _(If there is another relational store that implements the standard ADO interfaces, feel free to submit an issue to add it.)_

*(This is a community project with no formal relationships with the awesome Nancy project or any of these fine relational database vendors.)*

## Enabling the Provider

The key to this provider is the `DbProviderFactory` type; this allows the project to create connections to various databases, utilizing the implementation specified when the store is set up. This is generally implemented as an `.Instance` property on the strongly typed provider. The examples below configure a SQLite session store, assuming that the connection string is contained in the configuration as `SessionDB`.

### C# Example #
```csharp
namespace ExampleNancyApp
{
    using Nancy;
    using Nancy.Bootstrapper;
    using Nancy.Session.Persistable;
    using Nancy.Session.Relational;
    using Nancy.TinyIoc;
    using System.Data.SQLite;

    public class ApplicationBootstrapper : DefaultNancyBootstrapper
    {
        protected override void ApplicationStartup(TinyIoCContainer container, IPipelines pipelines)
        {
            base.ApplicationStartup(container, pipelines);

            // Register the session store
            PersistableSessions.Enable(pipelines,
                new RelationalSessionConfiguration(SQLiteFactory.Instance, "SessionDB"));
        }
    }
}
```
### F# Example #

```fsharp
// Not right; actually for RavenDB
module ExampleNancyApp

open Nancy
open Nancy.Bootstrapper
open Nancy.Session.Persistable
open Nancy.Session.RavenDB
open Raven.Client.Documents

/// Set up a database connection
let docStore = lazy (() ->
    let store = new DocumentStore()
    // configure options
    store.Initialize())

type ApplicationBootstrapper() =
  inherit DefaultNancyBootstrapper()
  override this.ApplicationStartup (container, pipelines) =
    base.ApplicationStartup (container, pipelines)
    // RavenDB connection
    container.Register<IDocumentStore>(docStore.Force ())
    |> ignore
    // Sessions
    PersistableSessions.Enable
      (pipelines, RavenDBSessionConfiguration(container.Resolve<IDocumentStore>()))
```

### VB.NET Example

```vb.net
Imports Nancy
Imports Nancy.Bootstrapper
Imports Nancy.Session.Persistable
Imports Nancy.Session.Relational
Imports Nancy.TinyIoc
Imports System.Configuration
Imports System.Data.SQLite

Namespace ExampleNancyApp

    Public Class ApplicationBootstrapper
        Inherits DefaultNancyBootstrapper

        Protected Overrides Sub ApplicationStartup(container As TinyIoCContainer, pipelines As IPipelines)
            MyBase.ApplicationStartup(container, pipelines)
            Dim connStr = ConfigurationManager.ConnectionStrings("SQLite").ConnectionString
            Dim sessCfg = New RelationalSessionConfiguration(SQLiteFactory.Instance, connStr)
            ' Register the session store
            PersistableSessions.Enable(pipelines, sessCfg)

        End Sub
    End Class
End Namespace
```

## Configure It

The `DbProviderFactory` and connection string are two required parameters. In addition to the [options provided by Nancy.Session.Persistable](https://github.com/danieljsummers/Nancy.Session.Persistable/wiki#common-configuration), the following options are available ([SDHP](https://github.com/NancyFx/Nancy#the-super-duper-happy-path) uses all the defaults):

* **Table** (string - default: "NancySession")

  This is the name of the table that will be used for persistence.

* **Schema** (string - default: "", which will use the connection's default)

  This is the schema for the table that will be used for persistence.