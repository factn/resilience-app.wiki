## Authentication and 'sign in' use cases

_I have gathered all the user stories relating to sign in on this page. The actual user stories are on the Kanban board but hoping its easier to understand how this all hangs together if you see them all in one place_

#### As a new or returning user I can sign in with my phone number so I can get started straight away .  (57)
	
Two-step authentication

Should apply to both new and returning users, see 
https://firebase.google.com/docs/auth/web/phone-auth

We will require that a user has a phone number attached before they can undertake missions, but to let people get started easily we also let them sign in via Google or Facebook...

Note: Some mobile providers that offer prepaid plans do not allow SMS messages from anyone other than the mobile provider themselves. We will look into how to SMS them another way such as through an app on their phone like Whatsapp.

#### As a new or returning user I can sign in with my  Google Account so I can get started straight away  (58)

#### As a new or returning user I can sign in with my Facebook Account so I can get started straight away (59)

Note that this is 'sign in' not register and then login. Once someone signs in we either create a new account or retrieve the one related to that sign-in/auth method. We may add other authencation methods, such as 'nextdoor' or 'apple sign in' etc later. 

We also may add the standard register/sign in workflow for email but for now, just too make things easier, leaving that out of scope... 

#### As a new user, I am taken to a 'new user' page after my *first* sign in, so I know that I just created a new account and so I can get introduced to the system (60)

We don't have a 'register' then 'login' step, only 'sign in'. So, at the minimum to help avoid confusion we let people know when we create a new account for then.

The situation I worry about is that someone might forget they logged in via another method (say, Google) last time and then when they come back they log in via their phone number and wonder what happened to their account. We can't fix this completely but we can at least show them that we are creating a new account.

We also let people 'link' other methods of authentication to their existing account.

#### As any user, I can add (and then verify) my phone number from the 'linked accounts' page so that it is attached to my account  (63)
   
#### As any user, I can link my google or facebook accounts from the 'linked accounts page' so as to make sign in easier in future 

https://firebase.google.com/docs/auth/web/account-linking	

#### As any user, if I add a new form of authentication to an existing account, but the other account already existed, all data is merged so that I can authenticate either way (64)

This is the going to be the tricky use case, where we have to merge data. Basically we take a lot of the complexity and slam it in here but if we handle it here then a lot of other things are a lot simpler to code and also to use.

For 99.9% of cases this won't happen and everything will go smoothly, but for some cases we will need to deal with the annoying merge case.

See: https://firebase.google.com/docs/auth/web/account-linking for more info.

If there is no previously existing account we can just add the new form of authentication and we're done. It should show a success message saying something like 'you can now log in to this account either via x or y'.

But if we find data attached on 'both' sides we need to do a refactor, updating records on boths sides to effective merge accounts and link all data into one. We should show people a message showing them that their accounts has been merged with existing account and what effect that had. 

The merge should create a new account that basically has a super set of the existing accounts:
  - It should have a superset of all missions
  - It should upgrade permissions to highest in all accounts
  - One tricky edge case is that, for now, a user can only exist in one organisation. So, not sure how that will work. Fortunately we only *have* one organisation at launch so we can deal with that later.

There will be other tricky edge cases for this use case as we add more features, but I believe handling those edge cases will be 100% worth it for the 99% of users where this will be very helpful.
	
#### As a new user, if someone has already attached missions to my phone number before I signed in, they should be linked to my account so I can see them straight away (61)

The other really awesome 'merge' use case is where you have already been added (as a recipient) and can get access to the data relating to you that way. 

#### As any user, I can easily access the 'account settings' page where I can see which auth providers are linked to my account and their status (62)

#### As any user, I can link my Google or Facebook accounts from the 'linked accounts page' (going through the sign in process and then linking accounts) so as to make sign in easier in future (65)

This page should encourage me to verify my phone number but also allows me to link google or facebook accounts or to verify my phone number 

#### As a user without a phone number, if I try to volunteer for a mission, I am asked to add and verify a phone number before I can do that, so that all people volunteering for missions have a verified phone number (66)

This ensures that 'phone number' is effectively a 'required' field.

#### As a user I can delete a linked authentication method from the account settings screen (70)

Because you can imagine edge cases where people mess it all up we allow people to delete authentication ids from their account, effectively removing those account sign in methods completely. All data remains attached to the current account, but if they sign back in they can then start using that authentication id for a new account.

#### If I am not logged in and I try to access protected routes I should be taken to a login page, so that this content is protected (67)

#### As a user without sufficient enough access, if I try to access protected routes I should see a warning instead of the page, so that the content remains protected (68)

Finally. We control access to resources based on their authorizations.
	

