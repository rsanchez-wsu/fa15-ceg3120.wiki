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
* reviewText : String
* reviewRating : Int ( Doesn't need to be a char, can be just 0 to 5 then handled by the GUI. )
 * (0-5 stars?)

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
* reviewText : String
* reviewRating : Int ( Doesn't need to be a char, can be just 0 to 5 then handled by the GUI. )
 * (0-5 ~~stars~~ hardhats?)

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