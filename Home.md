Welcome to the Azure wiki!

working on https://www.asp.net/mvc/overview/getting-started/getting-started-with-ef-using-mvc/migrations-and-deployment-with-the-entity-framework-in-an-asp-net-mvc-application


To make a real application available for other people to use over the Internet, you have to deploy it to a web hosting provider. In this tutorial you'll deploy the Contoso University application to the cloud in Azure.

Enable Code First Migrations. The Migrations feature enables you to change the data model and deploy your changes to production by updating the database schema without having to drop and re-create the database

1)Disable the initializer that you set up earlier by commenting out or deleting the contexts element that you added to the application Web.config file.

2)Also in the application Web.config file, change the name of the database in the connection string to ContosoUniversity2.


3)From the Tools menu, click Library Package Manager and then Package Manager Console.

4) At the PM> prompt enter the following commands:

enable-migrations
add-migration InitialCreate




