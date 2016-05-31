# 1. Minimum Requeriments
To install this WebApp you need to have a Web Server running with:
* **PHP 5.6 or greter**
* **MySQL 5.6 or greater**
* **Write permissions in the directory**

# 2. Download the WebApp
To install it, yoo have to dowload the ZIP or clone the repository from [here](https://github.com/RifatSabina1/RestaurantManagementSRC1.git). And then place the directory with the **index.php** into the root of your server (or where you want). 

# 3. Setting the Database
You need a database created in the MySQL. You can use phpMyAdmin to manage your databases an create a new one to store all the information of the APP. We provide an SQL with the APP with a preloaded Database. 

Once the database is created, then you need to configure the APP connection to it. To do this, you only have to change these 4 lines of code in the file **'DBConnect.php'** located at the directory of the APP **'php/model/persist/DBConnect.php'**:

`$this->server = `**server of the database (normally localhost)**;

`$this->dataBase = `**name of the database**;

`$this->user = `**user of the database**;

`$this->password = `**password of the user**

The credentials must be correct to do the connection successfully. 

# 4. Testing the users

When you have the database created you can access to the URL where the APP is located (in your server). And then do the logging to the app with any of the users from the table **users** (only the admin of the server must have privileges to see the Database)