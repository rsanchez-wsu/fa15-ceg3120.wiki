### All Dates are ISO 8601 Strings

## User
* id : Int
* name : String
* email : String
* password : String
* memberSince : String

## UserPostedJobs
* userID : Int
* jobID : Int

## UserReviews
* userID : Int
* reviewID : Int

## Contractor
* id : Int
* name : String
* email : String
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