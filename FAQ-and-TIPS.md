``## 1. Authentication:``
If your mongodb instance requires a user name and password edit the database_configuration.json
and use a connection string like the following:
"url": "mongodb://adminuser:adminpassword@mydbacct.mongolab.com:port/dbname"

`## 2. Need socket.io and mongodb then type:`
A. npm install mongodb   (even if you access mongodb remotely you will still need the commands locally)
B. npm install socket.io
