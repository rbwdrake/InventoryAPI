#InventoryAPI

This  project is a light one. I practiced creating my own RESTful web API using ASP.NET Core and Entity Framework Core. These work together to run CRUD operations against a Microsoft SQL server database I created. I specifically designed the database to mimic an inventory management system/db that is reminiscant of something that the supply/retail industry might use.

## Technologies I Used
- ASP.NET Core 9
- Entity Framework Core
- Microsoft SQL Server
- Swagger UI (or Swashbuckle)
- C# for my scripts

## Features
- CRUD operations (the normal create, read, update, delete)
- Basic emdpoint design
- Entity Framework for communication between my database
- Swagger UI to show my endpoints and test my CRUD operations

## Endpoints
- I have two GET methods, one for all IDs and one for specific searches
- POST is the endpoint that handles adding a new product
- PUT updates an existing product with new information typed in by the user
- DELETE is pretty self-explanatory.. 

## How to Setup
1. Clone the repo
2. If you don't have it already, you will need to install SQL Server and make a database called 'InventoryDB'
3. Then, run the Products table script in SSMS
4. Make sure that your server name is updated in the 'appsetting.json' file (right now it is set to my device, so make sure you change that to the name of yours)
5. From there you should be able to start. Just make sure that you changed your directory to the file path for this project in cmd, then run the 'dotnet run' command. Type 'http://localhost:5188/swagger' in your browser and it should be running smoothly.
6. ----If none of these steps got the result that it should, you might doulbe check that SQL server is running in your MS services----
