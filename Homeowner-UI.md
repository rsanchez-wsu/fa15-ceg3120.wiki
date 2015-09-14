* possibly tabular in design?
* job history
    * This would require an http request to query the DB, preferably a POST request
* new jobs
     * view bids
     * payment options
* profile
     * show past jobs (which contracts they used for past jobs)
     * how should we handle contact info (eg: where the contractor needs to go like address etc.)
     * show rating from contractors
     * show open jobs?
* search options
     * Search for contractors
          * Options to narrow by distance, contractor specialty, or keyword.
     * Search past projects
* Create New Job button
    * This button could hide the current frame while displaying a new frame
containing the form that the user must fill to request a new job creation
        * Submit Button
            * This will structure all the data input by the user into XML in
preparation for a POST request (*_REQ_*: XML schema)
            * Establish connection with server, send headers and POST body
        * JComboBox for job type (Plumbing, Electrical, etc)
        * Auto-fill name, address, phone# from profile
            * Allow editing with these fields, profile just provides default values
            * JFormattedTextField for input
        * Get path to image file
            * Possible thumbnail?
            * Suggest multiple POSTs if we incorporate images and let the backend
handle linking the images with the XML data
* Login Popup (Test GUI interface below)
![](http://i.imgur.com/NW6IzI3.png?1)
    * _We could share this with the contractor since both parties are required to log in_
        * _Based on their account type launch corresponding window for further job creation/view_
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
* Home page
    * Links to other pages, and general information and news updates.
    * *We should probably refer to windows and frames instead of "pages" to prevent confusion* 
    * *News and updates could be a separate window that is displayed after successful login*
        * *With focus going to this dialogBox*