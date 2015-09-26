Contractor GUI
# Pages/Screens
* Splash Screen on startup
* (Possible) Landing page with buttons to choose Homeowner, Contractor or Server login
  * Will need to coordinate with both Homeowner and Server Teams
* Login page (building on basic login classes created by Homeowner Team)
* Account Creation page (account creation to be a function of the login dialog - per Homeowner GUI Team)
* Main page - Tabbed page to allow quick access to all information
  * Main tab
  * Current Bids tab (interface with DB)
    * Shows a listing of current open bids
    * Allows for re-ordering of the list by date, bid amount, or location
    * Bids can be updated from this page (?)
  * Notifications tab (interface with DB/P&S)
  * Search tab (interface with DB)
    * Search filters include: job type, price range, proximity (or by area code), duration
    * on-click pop-up window for entering bid information
  * Edit Profile tab (interface with DB)
  * Payments tab (interface with DB/P&S)
    * Payment history
    * Outstanding payments
  * Calendar/Scheduling tab (interface with DB/P&S)
  * Open Jobs tab (interface with DB)
    * List can be re-ordered by date, job price, location
    * Once a job has been completed (images uploaded, P&S information sent, etc.) it will be moved to the history listing on the main tab and removed from the Open Jobs list

# Ideas to be Considered moving forward

* Fields for login info (depending on how we chose to authenticate login)
    * Username(and any restrictions we chose to put on said username)[String]
    * Password[String]
        * will have to communicate with the DB team
    * Do we want to allow auto fill?
* Include account creation on the Landing page, both for homeowners and contractors
* In creation of new business account, allow user to specify where their expertise lies
  * Possible use of a tree (Josh's idea)
* Place to add pictures
  * Some sort of avatar? A profile picture perhaps?
* Search for open jobs *** Need to coordinate with Homeowner Group to find out how they are handling job creation
  * Ability to search by a variety of criteria:
    * Proximity
      * May want to do a similar function as the apartments.com client
    * Area Code
    * Type of job
    * If there is a reserve set 
    * By reputation of the person looking to hire( IF we chose to implement this feature)
    * Expected duration of job
* Submit a bid for a job
    * once a bid is submitted, it will be shown on the Current Bids tab
    * Notification if you win a bid
        * Send an email notification
* Mark job as completed 
  * Upload images of completed work
    * Allow these images to show up on the profile for other homeowners to see their work 
  * Information [hours worked, materials used, etc.])
  * Want to automatically log info on the job?
    * Price completed for
    * The contractors that bid on the job
  * Possibly send invoice to the homeowner for completed work
    * Data on job completion will be sent to Payment & Scheduling to have the customer invoiced
  * Send updates on progress to the homeowner if the job is more extensive