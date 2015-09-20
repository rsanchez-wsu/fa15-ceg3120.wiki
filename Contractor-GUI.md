Contractor GUI
# Features
- Fields for login info (depending on how we chose to authenticate login)
    * Username(and any restrictions we chose to put on said username)[String]
    * Password[String]
        * will have to communicate with the DB team
    * Do we want to allow auto fill?
* (we may need to communicate with the other GUI's for a unified home/information page that then branches off to our individual applications)
    * Also allow for a creation of new accounts on this unified page 
        * *We were thinking of having new account creation as a function of the login dialog* __Homeowner GUI__
    * In creation of new business account, allow user to specify where their expertise lies
        * Possible use of a tree (Josh's idea)
* Place to add pictures
    * Some sort of avatar? A profile picture perhaps?
* Search for open jobs 
    * Ability to search by a variety of criteria
        * Proximity
            * May want to do a similar function as the apartments.com client
        * Type of job
        * If there is a reserve set 
        * By reputation of the person looking to hire( IF we chose to implement this feature)
* Submit a bid for a job
    * Have the ability to check on the status of your current bids
        * Possibly a live feed?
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
    * Send updates on progress to the homeowner if the job is more extensive