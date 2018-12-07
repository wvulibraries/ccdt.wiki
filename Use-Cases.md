This page enlists the Use Cases of the CSS project.

## Creating Collections
All tables that are imported need to belong to a collection. To Create a new collection select the Collection(s) option from the Dashboard.

![dashboard](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/03-Dashboard.png)

From the Collection(s) screeen you will see the following where you can create collection(s), Edit or Disable existing collections.

![collections screen](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/04-Collection-Screen.png)

To create a new collection click Create Collection(s) and a popup window will appear.

![create collection](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/05-Create-Collection.png)

Once the collection has been created it will be displayed on the Collection(s) page.

![updated collections page](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/06-Collection-Screen-with-testing.png)

## Flat File Import

### Import/Select Flat File
To Import a flat file select Create Tables(s) from the Tables(s) menu. 

![Create Tables from Table(s) screen](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/07-Create-Tables.png )

Then Select `Import from Flat File` this will allow you to upload the file to the server.

![Create Table Wizard](https://github.com/wvulibraries/rockefeller-css/blob/master/screen_caps/09-Create-Table-Wizard.png)

If your file is too large to be uploaded through the web interface it can be manually be placed on the server in the following location.

    \src\project-css\storage\flatfiles

To import these files (or previously uploaded files) use `Select from directory` and you will be able to choose from any of these files.

After selecting 'Import from Flat File' the options will be revealed here you can enter your table name, choose the Collection to add the table to and select the file you want to upload and import.

![Flat File Import choices](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/08-Import-Flat-File.png)

### Schema Edit
On successfully reaching this page, automatically imported the schema from the flat file is shown. However, the user is given an option to edit `column names`, `data type` and `size`. Following are the conventions for `data type` and `size`:

![Edit Schema](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/11-Edit-Schema.png)

**data type**

The three data types appearing in the flat files from our observation are `string`, `text` and `integer`. For simplicity, the same two data types are provided at this point. As a general rule, any data type can be stored as `string` or `text`.

**size**

Following the idea to keep it simple and stupid, we have provided three predefined sizes for each `data type`. The Description for each size is outlined here:

| Data Type 	| Size    	| Description                                         	        |
|-----------	|---------	|---------------------------------------------------------------	|
| Integer   	| Default 	| INTEGER equivalent for the database.                	        |
|           	| Medium  	| MEDIUMINT equivalent for the database.              	        |
|           	| Big     	| BIGINT equivalent for the database.                 	        |
| String    	| Default 	| VARCHAR equivalent column with size 30 characters.  	        |
|           	| Medium  	| VARCHAR equivalent column with size 50 characters.  	        |
|           	| Big     	| VARCHAR equivalent column with size 150 characters. 	        | 
| Text    	| Default 	| TEXT equivalent column with size 65,535 characters.           |
|           	| Medium  	| MEDIUMTEXT equivalent column with size 16,777,215 characters. |
|           	| Big     	| LONGTEXT equivalent column with size 4,294,967,295 characters.| 

## CMS File Import
To Import CMS file(s) select Create Tables(s) from the Tables(s) menu. 

![Create Tables from Table(s) screen](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/07-Create-Tables.png )

If your file(s) are too large to be uploaded it can be manually be placed on the server in the following location.

    \src\project-css\storage\flatfiles

To import these files (or previously uploaded files) use `Select CMS Files from directory` and you will be able to choose from any (or multiple files) to import.

After selecting 'Import from CMS Files' the options will be revealed here you can choose the Collection to add the table to and select the file(s) you want to upload and import.

![CMS File Import choices](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/13-CMS-Import-Wizard.png)

Once you have selected your file(s) they will be placed into the queue to be imported.

![CMS File Import queue](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/14-CMS-Import.png)

Note: CMS table names are auto-generated.

## Table Import Queue
To view the current job queue click Admin from the menu bar then click `View Pending Job(s)`

![jobs menu](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/15-Viewing-Import-Jobs.png)

from here you should see the list of queued jobs

![view pending imports](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/16-View-Pending-Imports.png)

To view the failed job(s) click Admin from the menu bar then click `View Failed Job(s)`

![jobs menu](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/17-View-Failed-Imports.png)

From here you can manage the failed jobs.

## Search

To Search a table first select the table from the Table(s) menu by clicking on the icon that shows the
number of records.

![table select](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/18-Table-Select.png)

After you select the table you should see a search bar.

![table search](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/19-Table-Search.png)

## Access Control

Default users are kept in 

   /src/project-css/app/database/seeds/UserTableSeeder.php

It is recommended that you do not use the default accounts in production. These should be changed prior to setting up the application.

To add or change any users you first must be logged in as a Admin Then from the dashboard select `User(s)`

![dashboard](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/03-Dashboard.png)

This screen will allow you to Create New User(s), Restrict Access, Make Admin or Remove Admin privileges.

![manage users](https://raw.githubusercontent.com/wvulibraries/rockefeller-css/master/screen_caps/20-Manage-Users.png)

## Analytics

Planned for future releases.