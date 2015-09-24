## **Page Flow**
* Someone mentioned very early on about having some kind of splash screen with stock photos w/e so we could have that be the startup page with a login/register button 
* Alternately, we could take the user directly to the login/register page (see "Login Popup" below)
* Login page -> Database -> Home page
* Register button -> Registration form (see "Create New Profile link" below) -> Database -> Home page (or some kind of confirmation page which then goes to the home page)
* Logout -> Startup page/Login page (depending on which we choose as the starting point)
* Create new job -> Job entry form (see "Create New Job Button" below) -> Database -> Confirmation/review page
* ... continue to describe flows/communication with server/database as page descriptions are fleshed out below ...

## **INDIVIDUAL PAGE ORGANIZATION** 


### **Comms**
* We need to establish what connection protocol is going to be used. Most likely TCP
    * _TCP has my vote, at least, and I assume that will be what most of us are familiar with_
* Are we going to hard code the server address for now? (_Probably the best way to handle it unless the class decides otherwise_) If not how would this be resolved?
* Need to establish data format for transmission (XML, JSON, binary, URL parameters, etc)
* Protocol for dropped connection
    * How often should we retry? Timeout lengths?
    * Should we kill/restart the process after n retries to attempt to reconnect?
* _Will this be something standardized for ALL groups or do we each develop our own protocol?_
* __From my understanding, we won't be making the connection ourselves.  We will provide the network an ADT obj, they will translate that to XML ship it to the DB, and, if necessary, ship a return ADT obj back to us.  We just need to provide the Network team with the nitty gritty on what those objs will look like__
    * __We will need to decide whether we are going to wait for a comms fail response, timeout ourselves, or do both__

### **Home Page**
![](http://i.imgur.com/77IgMXA.png?1)
* Links to other pages, and general information and news updates.
* We should probably refer to windows/frames/tabs instead of "pages" to prevent confusion 
* News and updates could be a separate window that is displayed after successful login
    * With focus going to this dialogBox
* To clarify, would "news updates" be like an announcement stream (like the Wings home page) or more of a notification system (like "X has bid on your job Y")?
* Links
    * Profile
    * Search bar
    * Create new job
    * View jobs
    * ... more links as needed ...
    * Logout

### **Login Popup**
* We could share this with the contractor since both parties are required to log in
    * Based on their account type launch corresponding window for further job creation/view
* UID & PWD field
* Login button
* Create New Profile link
    * Opens new dialog with labels and textfields for data req. in profile
        * Name
        * Address
        * Phone # (JFormattedTextField)
        * UID
        * PWD
        * Submit Button
            * Will need to communicate with the DB (validity checks: ensure UID is indeed unique)
    * Once new profile is created, users will return to the login prompt
* Possible create a profile window. Please put any suggestions or comments below
![Create an Account](https://i.imgur.com/fasdp5g.png)

### **Profile**
* Show past jobs (which contracts they used for past jobs)
* how should we handle contact info (eg: where the contractor needs to go like address etc.)
    * Detailed contact info for contractors should go in job posting/description IMO
    * Customer profile should only display maybe like City, State (something general so they can have an idea of location, but not necessarily ALL of their contact info)
* Show rating from contractors
* Show open jobs

* Possible layout for Homeowner Profile window. Please put any suggestions or comments below.
![](https://i.imgur.com/qpD1Lvs.png)
    * I like the newsfeed sidebar but maybe we could move the search bar so it's above/inline with the newsfeed 
    * Maybe the "report contractor" button should go on the contractor's page? That way you just click it and it reports that user's profile (after checking that the homeowner has actually had a job done by that contractor ofc)- otherwise how do you specify which contractor you want to report? Would clicking the button take you to a page that lists all the contractors you've hired? I'm just having a hard time visualizing it and I feel like it would be more intuitive to have on each contractor's page.
    * If we are going to incorporate an image with the profile, they should be able to input it here...

### **Search Bar**
* Search for contractors
     * Options to narrow by distance, contractor specialty, or keyword.
* Search past projects

### **Create New Job Button**
* This button could hide the current frame while displaying a new frame containing the form that the user must fill to request a new job creation
    * Submit Button
        * This will structure all the data input by the user into XML in preparation for a POST request (*_REQ_*: XML schema)
        * Establish connection with server, send headers and POST body
    * JComboBox for job type (Plumbing, Electrical, etc)
    * Auto-fill name, address, phone# from profile
        * Allow editing with these fields, profile just provides default values
        * JFormattedTextField for input
    * Get path to image file
        * Possible thumbnail?
        * Suggest multiple POSTs if we incorporate images and let the backend handle linking the images with the XML data
    * _The data transmission concepts will continue to change until we hash out how we will communicate_

* Possible layout for job posting window. Please put any suggestions or comments below.
![Post a job](https://i.imgur.com/MAoL4nq.png)

### **View Jobs**
* Different pages/tabs to show PAST jobs vs OPEN jobs
* This would require an http request to query the DB, preferably a POST request
* Open Jobs
     * View bids/time left before job closes
     * Contractor name should link to their profile
     * Payment options
* Possible previous jobs and review windows. Please put any suggestions or comments below.
![Previous Jobs Window](http://i.imgur.com/yDzAWwY.png)
![Review a Contractor](http://i.imgur.com/RcB8abh.png)

### **Contractor Profile**
* Need communication with Contractor GUI group to synchronize as much as possible
    * _This data would actually come from the database. We could share the Contractor UI profile display code if it's modular enough to slip in.  Otherwise we'll need our own profile display_
    * _Apologies for not clarifying- I meant more in terms of what types of information they are displaying. Predictably, any information they deem important enough for the contractor's view of their own/other contractors' profiles should also go in the homeowner's view of the contractor profile. Unless all of that is sorted out by the database as well (the way I assumed was that we had to specify what information we would request from the database and then already have a coded format for displaying it therefore need to know what types of information the contractors are storing into the database)? Tbh I have very shaky/limited database knowledge so that's all sort of fuzzy for me._
* Should be able to see past jobs, reviews, pics