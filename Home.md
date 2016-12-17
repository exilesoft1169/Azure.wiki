Welcome to the Azure wiki!

working on https://www.asp.net/mvc/overview/getting-started/getting-started-with-ef-using-mvc/migrations-and-deployment-with-the-entity-framework-in-an-asp-net-mvc-application


To make a real application available for other people to use over the Internet, you have to deploy it to a web hosting provider. In this tutorial you'll deploy the Contoso University application to the cloud in Azure.

Enable Code First Migrations. The Migrations feature enables you to change the data model and deploy your changes to production by updating the database schema without having to drop and re-create the database

how to delete existing migration information
You need to :

Delete the state: Delete the migrations folder in your project; And
Delete the __MigrationHistory table in your database (may be under system tables); Then
Run the following command in the Package Manager Console:

Enable-Migrations -EnableAutomaticMigrations -Force
Use with or without -EnableAutomaticMigrations
And finally, you can run:
Add-Migration Initial




1)Disable the initializer that you set up earlier by commenting out or deleting the contexts element that you added to the application Web.config file.

2)Also in the application Web.config file, change the name of the database in the connection string to ContosoUniversity2.


3)From the Tools menu, click Library Package Manager and then Package Manager Console.

4) At the PM> prompt enter the following commands:

enable-migrations
add-migration InitialCreate




