### First - The database
All projects starts from a mysql database skeleton called vacio.sql (you can find this skeleton inside the folder database _4TPyModel/database)

#### Step 1 - Create an empty database on MySQL or MariaDB
#### Step 2 - Load vacio.sql inside your database. 
You can do this from terminal on linux/windows with mysql.exe or mysql -u root -p databasebame < path/to/vacio.sql
#### Step 3 - Update dbstring.py (_4TPyModel/code/dbstring.py) with database info like username, database name, server ip or name and port (usually 3306)
#### Step 4 - You can now run the flask project. I recommend using PyCharm Community Edition (runserver.py)

### Second - Creating the data pages

Well this the most important point here. PyWebBuilder can understand some logic about tables creation. We must follow some rules;

#### First Rule. All tables names are lower case
#### Second Rule. All tables name begins with tbl
Example;
tblcustomer, tblprovider, tblsell,e tc...
#### Thrid Rule. First field on every table must;
1. All fields must be UPPERCASED
2. First field must start with ID plus the tablename without tbl. Example. A table called tblcustomer bust have the first field called IDCUSTOMER
3. The first field is the keyfield is INT (11) auto increment and not null. IT's a keyfield.
#### All fields must be UPPERCASED

### Field Types
PyWebBulder understand some field types. PyWebBulder checks the comment made on every field on mysql comments field area. This is the key concept for PyWebBuilder understand what kind of control must create.

The field types are; short text, big text, date, time, sublinked table, numeric field, money field, url field, email field, whatsapp field, password field, rating field, checkbox field, and calendar field.

Please see this video for understand this better. 
LINK TO VIDEO ABOUT CREATING FIELDS

# Sysbuild

# Building
buildsys

# Systable

# Master/detail

# Attachments and notes

# Calendar

# Blocking Records

# Deleting Records

# Clone Records

# Hide fields on form

# Hide fields on grid

# Not editable fields

# Store Procedures AFTER INSERT, AFTER UPDATE, REFRESCADOR

# Grid Buttons

# Form Buttons

# Grid Inclusions

# Form Inclusions

# Status item

# On Value Change Trigger

# Blocky Development Integration

# Help text

# User Types (levels)

# Permissions

# Login and users creation

# Main menu config

# Graphical menu config

# Making diagrams

# Voice integration

# SMTP

# Form Config (captions, field order, etc..)

# Adding custom controls

# Mobile version

# Google Form Integration

# Templates

# Admin Template

# Home Template Redirection

# External Perspetives

# Mobile Menu

# Stimulsoft Report and DashBoard Integration

# Google Data Studio Integration
