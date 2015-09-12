* login popup
     * current member
     * new members
* job history
    * This would require an http request to query the DB, preferably a POST request
* new jobs
     * view bids
     * payment options
* profile
* search options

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
        * Get path to image file
            * Possible thumbnail?
            * Suggest multiple POSTs if we incorporate images and let the backend
handle linking the images with the XML data