### All Dates are ISO 8601 Strings

## Homeowner
* id : Int
* name : String
* email : String
* password : String
* memberSince : String

## HomeownerPostedJobs
* userID : Int
* jobID : Int

## HomeownerReviews
* userID : Int
* reviewID : Int

## Contractor
* id : Int
* name : String
* email : String
* phone : String, max/min 10 chars
* website: String
* password : String
* finishedJobs : Int
* isPromoted : Boolean

## ContractorReviews
* contractorID : Int
* reviewID : Int

## Job
* id : Int
* budget : Float
* datePosted : String
* expirationDate : String
* description : String
* picture : String
 + URL/Location? How to send multiple images?
* isFinished : Bool
* winningBid : Float
* hiredContractorID : Int

## JobReviews
* jobID : Int
* reviewID : Int

## JobBids
* bidID : Int
* jobID : Int

## JobTags
* tagID : Int
* jobID : Int

# Tag
* id : Int
* name : String

## Bid
* id : Int
* contractorID : String
* jobID : String
* bidAmt : Float
* date : String

## Review
* id : Int
* userID : Int
* contractorID : Int
* jobID : Int
* date : String
* comment : String
* reviewRating : Int ( Doesn't need to be a char, can be just 0 to 5 then handled by the GUI. )
 * (0-5 stars?)

## Database Access Object
*We will be implementing a data access layer that will handle the getting and setting to the database.
*This class will simply be created and called.
*Example:
<br/>
<br/>DatabaseAccess dba = new DatabaseAccess()
<br/>dba.SendPaymentToServer( float amount, String PaymentForm );

XML result will be similar to this:
<br/><br/>
\<DatabaseAccess\><br/>
&nbsp; &nbsp;\<Payment\><br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  \<Amount\>32.00\</Amount\><br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  \<Paymentform\>Cash\</Paymentform\><br/>
 &nbsp;&nbsp;\</Payment\><br/>
\</DatabaseAccess\><br/>

##Questions
* From **Payment & Scheduling**: Because we are having the homeowner pick a date for the job to be completed, and also choose a time from the group of times the contractor is available, we were wondering if you wanted to include a String for specific times in your list of items also to include with the appointment date and info? 