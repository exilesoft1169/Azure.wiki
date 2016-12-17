Welcome to the Azure wiki!

example application [please click](http://conotso.azurewebsites.net/)
http://conotso.azurewebsites.net/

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

**enable-migrations**
**add-migration InitialCreate**

5)  *)Set up the Seed Method

When you are dropping and re-creating the database for every data model change, you use the initializer class's Seed method to insert test data, because after every model change the database is dropped and all the test data is lost. With Code First Migrations, test data is retained after database changes, so including test data in the Seed method is typically not necessary. In fact, you don't want the Seed method to insert test data if you'll be using Migrations to deploy the database to production, because the Seed method will run in production. In that case you want the Seed method to insert into the database only the data that you need in production. For example, you might want the database to include actual department names in the Department table when the application becomes available in production.


Because the Seed method runs every time you execute the update-database command

*)Build the project


6) *run update-database to create the database in sql


*Use Server Explorer to inspect the database as you did in the first tutorial, and run the application to verify that everything still works the same as before.


*you can download the profile of the web after creating a web and then you can use that file to publish without any issues

**updating model new changes to database**

**add-migration ADDCOLAdd**
**update-database**




