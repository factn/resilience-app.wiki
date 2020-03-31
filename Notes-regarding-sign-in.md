## Authentication and 'sign in' use cases

_After discussing with some of the devs I added a bunch of new user stories around login today._

_I believe it's a lot easier to understand how it will hang together if you see all the stories in one place so, I have gathered all the stories here together in the hope that reading them all on one page will give a sense of how it works. I should probably add a diagram or something also but haven't got time now so hope you can make sense of this by just reading it. The actual user stories are added to the Kanban board already and are probably best discussed in detail one by one on the actual cards. Thanks - Miles_

#### As a new or returning user I can sign in with my phone number so I can get started straight away 
	
	Two-step authentication

	Should apply to both new and returning users, see 
	https://firebase.google.com/docs/auth/web/phone-auth

	We will require that a user has a phone number attached before they can undertake missions, but to let people get started easily we also let them sign in via Google or Facebook...

#### As a new or returning user I can sign in with my Google Account so I can get started straight away 

#### As a new or returning user I can sign in with my Facebook Account so I can get started straight away 

	We may add other authencation methods, such as 'nextdoor' or 'apple sign in' etc later. 

	We also may add the standard register/sign in workflow via email but for now leaving that off. 

#### As a new user, I am taken to a 'new user' page after my first sign in, so I know that I just created a new account and so I can get introduced to the system

	We don't have a 'register' then 'login' step, only 'sign in'. So, at the minimum to help avoid confusion we let people know when we create a new account for then.

	The situation I worry about is that someone might forget they logged in via another method (say, Google) last time and then when they come back they log in via their phone number and wonder what happened to their account. We can't fix this completely but we can at least show them that we are creating a new account.

	We also let people 'link' other methods of authentication to their existing account.

#### As any user, I can add (and then verify) my phone number from the 'linked accounts' page so that it is attached to my account 
   
   https://firebase.google.com/docs/auth/web/account-linking

#### As any user, I can link my google or facebook accounts from the 'linked accounts page' so as to make sign in easier in future 

	https://firebase.google.com/docs/auth/web/account-linking	

#### As any user, if I add a new form of authentication to an existing account, but the other account alrady existed, all data is merged 

	This is the only really annnoying use case, where we have to merge data. 

	For 99.9% of cases this won't happen and everything will go smoothly, but for some cases we will need to deal with the annoying merge case.

	See: https://firebase.google.com/docs/auth/web/account-linking for more info.

	If there is no previously existing account we can just add the new form of authentication and we're done. It should show a success message saying something like 'you can now log in to this account either via x or y'.

	But if we find data attached on 'both' sides we need to do a refactor, updating records on boths sides to effective merge accounts and link all data into one. We should show people a message showing them that their accounts has been merged with existing account and what effect that had. 

	The merge should create a new account that basically has a super set of the existing accounts:
	  - It should have a superset of all missions
	  - It should upgrade permissions to highest in all accounts
	  - One tricky edge case is that, for now, a user can only exist in one organisation. So, not sure how that will work. Fortunately we only *have* one organisation at launch so we can deal with that later.

	There will be other tricky edge cases for this use case as we add more features, but I believe handling those edge cases will be 100% worth it for the 99% of users where this will be very helpful.

	
#### As a new user, if someone has already attached missions to my phone number before I signed in, they should be linked to my account so I can see them straight away

	The other really awesome 'merge' use case is where you have already been added (as a recipient) and can get access to the data relating to you that way. 

#### As any user, I can easily access the 'linked accounts' page so I can quickly see which accounts are linked to my account and their status

	This should encourage me to verify my phone number 
	and let me know that i cannot undertake missions 
	till I verify a phone number.



#### As a user without a phone number, if I try to volunteer for a mission, I am asked to add and verify a phone number before I can do that, so that all people volunteering for missions have a verified phone number 

#### As a user without sufficient enough access, if I try to access protected routes I should see a warning instead of the page, so that that content is protected

	

