When you start DataDigger and get this error:

![](Problem-CannotCreateDummyDB.png)

It means you try to start DataDigger without any database connected. This should normally be no problem. When DataDigger needs to recompile its sources and it detects that it is started without a database, it will create an empty database in randomly named folder in your temp dir. 

If you get this error, it means that something went wrong. Please contact me at patrick@tingen.net so I can possibly solve this error. 

## Workarounds
- Create an empty database 
- Change the startup of DataDigger to connect to that database