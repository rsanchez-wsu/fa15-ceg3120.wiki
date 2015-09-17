# Server Control GUI #
The Server Control GUI is the primary access point for the administrators to view and access the various aspects of the application providing a simpler way to access and control the server.
## Dash Board ##
The dash board will be the loading page of the Server Control GUI. From this page, the user will be able to access various features to edit, maintain, and troubleshoot issues with the application. These features may include, but are not limited to, the following:
* Analytics
* Database Access
* Messaging System
* Task Scheduler
* System Logs
  
### Analytics ###
The analytics page will consist of a status information about the application. This may include information such as number of homeowners, number of contractors, total current jobs, total past jobs, completed jobs per month, system up-time, as well as the current status and version of the database and other protocols. The analytics page need not contain any methods to edit these features just to view the overall status of the application.  

### Database ###
The database aspect of the Server Control GUI will consist of two parts, access the homeowners database/table and access to the contractors database/table. **This is dependent upon the database schema used.** Access to the homeowners database will be similar to the contractors database in function. From this screen an administrator will be able to:
* Manually add, remove, or ban users
  * Removing user accounts should be confirmed by requiring administrator to retype the username or a similar check.
* View or modify user accounts including password reset
* Enable and disable user accounts
* Show and hide user accounts
* View user account history.

Viewing the user account history may vary between homeowner and contractor accounts. **This will also depend on the database schema.** While a homeowner will typically only contact one contractor for each job, multiple contractors will bid on each job. To view a complete history, the administrator must have access to view past bids, both successful and unsuccessful, for the contractors while only needing to view completed jobs for the homeowner. Both homeowner and contractor will have pending jobs to be viewed. The final part of the database aspect of the Server Control GUI will be access to transaction history. This will allow the administrator to view and handle any previous payments to assist in any payment disputes or issues.

reboot server and schedule reboots.

Panel to add maintenance mass emails and such

View log files


GUI Design:

![Rough Image Server GUI](http://i292.photobucket.com/albums/mm38/starssoftball15/Rough%20Sketch_Server%20GUI_zpsk2daxfag.jpg)

*I like the idea of using tabbedView. I think I'm going to pitch that idea to my group as well. Thanks!* **Homeowner UI**