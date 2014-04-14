``## 1. Authentication:``
If your mongodb instance requires a user name and password edit the database_configuration.json
and use a connection string like the following:
"url": "mongodb://adminuser:adminpassword@mydbacct.mongolab.com:port/dbname"

`## 2. Need mongodb then type:`
npm install mongodb   (even if you access mongodb remotely you will still need the commands locally)

`## 3. Need socket.io then type:`
npm install socket.io  (Due to things like repository issues you might need this manual install)

`## 3. Getting an error about node-static then type:`
npm install node-static

`## 4. Wondering about connecting your android device to your dexcom:`
Try a micro USB OTG to USB cable adapter

Other notes: If you don't get a bower directory under node_modules: Bower may not have installed if so then type "npm install bower" followed by "bower install"