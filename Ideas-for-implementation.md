#Core Implementation
Jason Gottweis:I think the posts for work should have a number. It should start as an ID for a job that has not been taken and change to an ID for jobs that have been paid for. Once the client picks the contractor that they want the ID should go from open to taken on the server. 
* One way this could be done would be to keep the ID number the same for the job but have a flag that, when triggered as taken, removes the job from the search list so it is only visible to the homeowner who submitted it and the contractor who won the bid. - Josh Thomas

Jason Gottweis: Server should be able to store finished and unfinished jobs for easy access when searching.

Ethan Dennewitz: Who is allowed to sign up as a contractor only those with a company and license? or could a local handyman or retired contractor sign up? 
* Carly Rolfes: We could let anyone sign up but then have a verification system where you have to have a license to be verified and then the homeowner can choose if they want a verified contractor or an unverified handyman and be able to search accordingly.

Ethan Dennewitz: When a bid is placed the estimated job time and availability along with the price should be displayed,some people would be willing to pay more if the job could be done sooner.

Corey Miller:I like this ID idea, I do however suggest to further expand on the ending of a job bid. Instead of making the job just visible to the homeowner and the contractor who received it, I believe it would make more sense to at least notify the other contractors that the bid is now closed, so its more apparent to them that they lost the bid and not that the bid just disappeared.  
* I agree with your idea. Once a bid has been accepted, an email could go out to the contractors who did not win the bid, informing them that it is closed. The job would then be marked as closed/taken on the app and contractors could no longer submit bids for it.

Nathan: I propose that this discussion be moved to a forum. Wikis are not ideal for discussion.

Jason Gottweis: A couple things. I was just wondering if we wanted to set up this system as a one time payment system, or as a payment schedule system. It will affect how our team will develop our payment system. Right now how we set it up is as follows: after the final bid, the winners contractor ID/name and the client ID/name along with the total bid(final cost) will be sent to a method that we were going to develop that allows the client and contractor to set up their payment. At this time we were only going to do a one time payment, however we could do this whatever way works best for the other groups. 