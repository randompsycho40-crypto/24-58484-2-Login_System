# 24-58484-2-Login_System
C# Windows Forms Login System with user registration and SQL Server integration.

# Login System

## What the Application Does

This is a simple C# Windows Forms login and registration system. Users can create a new account and then use their username and password to log in to the application. The application stores the user information in a SQL Server LocalDB database.

## How to Run

1. Open SQL Server Management Studio or SQL Server Object Explorer.
2. Open the `database.sql` file and run the script. It will create the `db_users` database, the `tbl_users` table, and a default admin account.
3. Open the project in Visual Studio and check the connection string in `App.config`. If the SQL Server name is different on another computer, change the `Data Source` value to their server name.
4. Run the application from Visual Studio.
5. The test account is:

   * Username: `admin`
   * Password: `admin123`

## What I Changed and Why

### Files I Edited

I edited the files related to the login and registration forms, the database connection, and the project configuration. I also added the `database.sql` file so that the database and table can be created easily.

### Replacing OleDb

I replaced OleDb with `System.Data.SqlClient` because the application is using SQL Server LocalDB instead of Microsoft Access. OleDb was being used for the previous Access database, but SQL Server works better with SqlClient for this project.

### App.config

I kept the database connection string inside `App.config` instead of writing it separately in every form. This makes the connection easier to manage because if the server name or database name needs to be changed, I only need to update it in one place.

### System.Configuration Reference

I added the System.Configuration reference because the application reads the database connection string from App.config using ConfigurationManager.

### Parameters

I used `@username` and `@password` as parameters in the SQL queries. They are used to send the username and password entered by the user to the database without directly putting the input inside the SQL query. This also helps make the queries safer and reduces the risk of SQL injection.

## Screenshots
<img width="1920" height="1019" alt="image" src="https://github.com/user-attachments/assets/849e29f0-94a9-4308-b87f-226c355ebc67" />
<img width="1920" height="1019" alt="image" src="https://github.com/user-attachments/assets/992df5c0-4dc8-4ffa-9400-5ad3932ad9c3" />
<img width="1920" height="1019" alt="image" src="https://github.com/user-attachments/assets/ce8de78f-f6cf-497a-b561-d71b01e15a41" />





Screenshots of the running application are included below to show the login, registration, and dashboard screens.

