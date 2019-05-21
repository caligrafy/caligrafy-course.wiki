# Introduction to MySQL

Databases are an important part of any web application. SQL is one of the most popular database languages out there. MySQL is an open-source interpreter and compiler. There are many other servers available but MySQL is open-source and it integrates well with PHP.

In this course, we will be using MySQL to use with the Caligrafy framework. In order to get you up and running quickly on the language, we are providing external resources that can get you up to speed quickly on the concepts of the SQL statements and to help you understand the syntax. This course is not a database course, we therefore need a basic understanding of database programming to be able to work with the Caligrafy framework.

## phpMyAdmin

MySQL is a database server that allows you to handle multiple databases each with their own set of tables. There is therefore a need to manage all these databases, create or delete new ones, adding tables, removing tables etc.

phpMyAdmin comes prepackaged with MAMP and XAMPP.

### Setting up your first database

1. MySQL databases come with an admin user out-of-the-box. You need to get the username and password. In order to do that, you will need to go to the MAMP or XAMPP main page which are [http://localhost/MAMP](http://localhost/MAMP) and [http://localhost/XAMPP](http://localhost/XAMPP) respectively.

2. In order to access phpMyAdmin, go to [http://localhost/phpmyadmin.](http://localhost/phpmyadmin).

3. You now need to create a database. In order to do that, from the main page of phpmyadmin, under the `Create Database` section, enter a database name. Let's call it `caligrafy` for example. 

4. Select `utf8_general_ci` from the dropdown that is to the right of the database name field. This defines the encoding type of the information in the database. UTF8 is the standard that covers a wide variety of characters and will be the one that we will be using throughout this course.

5. Press `Go` to finish.

### Creating your first table

Now that you created a database, you will notice that a `caligrafy` entry got added to the list on the left in phpmyadmin. Click on it to go to show the content of the database and you will realize that it's empty - meaning that there are no tables yet in it.

In this course, we are not going to create tables using phpmyadmin, we will be doing this programmatically using SQL scripts that we will import into phpmyadmin.

Since we will be creating SQL scripts then it is important for us to understand the SQL language.

## SQL Language

We curated a list of the typical SQL statements that we will be using in this course. Familiarize yourself with them and throughout the course we will be using them intermittently. You will notice that you can either program using SQL or PHP to interface with the database. For Caligrafy, you only need to understand how to create database tables using SQL code. All the other capabilities are handled directly by Caligrafy using PHP code. 

**Required**
- [Create Tables](https://www.w3schools.com/php/php_mysql_create_table.asp)

**Further Optional Readings**
- [Adding a record](https://www.w3schools.com/php/php_mysql_insert.asp)
- [Reading records](https://www.w3schools.com/php/php_mysql_select.asp)
- [Deleting records](https://www.w3schools.com/php/php_mysql_delete.asp)
- [Editing records](https://www.w3schools.com/php/php_mysql_update.asp)

## Resources
- [W3schools MySQL](https://www.w3schools.com/php/php_mysql_intro.asp)

