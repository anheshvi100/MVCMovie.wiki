1) How does your DBContext derived class find the database?
 The Entity Framework looks for a connection string in the web.config file named the same as the object context   class .

2)Where are ConnectionStrings stored?
Connection String is stored in web.config file.

3)What is the format for a Connection string?

The format for Connection String starts with 
1) <add-name> specifies the name of the object context class.
2) <Connection String>> specifies the localDB  database  Movie.mdf located in the App_Data  folder.
3) <provider name> "System.Data.SqlClient" is the place where the database is stored.



