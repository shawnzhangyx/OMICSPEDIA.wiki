# User profile:

## social login and identity
* Can support external login through ResearchGate, LinkedIn, __google__, etc.
* Users can also register with nicknames if they prefer privacy.
* Can follow other people and see their posts, votes, bookmarks 
  *If user don't want their activity to be seen but others, they can change the setting? (default is transparent) (we'll discuss whether we offer this option)

## Reputation & badges
* Account would accumulate reputation for asking questions, answering questions, writing wiki.
* Bounty System: users can spend their reputation on questions that they'd like to get an answer.

## User permission hierarchy: 
Users basically follow a permission hierarchy like this: Administrator; Moderator; trusted user; new user; anonymous user. __Trusted users__ of different levels of reputations can have different privileges.

Administrators: 
* Definition: accounts which are in-charge of maintaining the server. Super-user. 
* Size: 2-5. Include one dummy account (omicspedia-admin) which can be used by 1+ persons in UM)
* Duties: Be familiar with the system, fix stuff when necessary. Make decisions. More to come.
* Permissions: 
  * Super-user, can do anything ( danger:( )

Moderators: 
* Definition: Enthusiastic users who volunteer/voted to be the community 'police/cleaner'. A sub-class of trusted users. 
* Size: Depend on the community size and task burden. 
  * 10-20? 
  * 1 per 100 users? 
* Duties: 
  * Deal with disputes, spasms, duplicates, tag structures.
  * Approve or reject pending requests. 
  * More to come
* Permissions: 
  * __Elaborate on this__.

Trusted user: 
* Definition: Users who are validated and whose actions can be trusted. This is the major group of users. Require the following condition 
  * registered for at least 7 days
  * have a validated e-mail address
  * Think more?
* Duties: No duties. 
* Permissions:
  * Trusted users can have different levels of permission based on their reputations. Will need to create another section on this topic. 

New user: 
* Definition: Users who are registered but hasn't become a trusted user yet. The permissions for new user is very limited and subject to deletion if suspicious behavior has been detected. 

Anonymous user/session: 
* Definition: Sessions that are not logged in. 
* Permission: 
  * can view posts/wiki/e.t.c.
  * can submit revision of wiki? (will discuss this)

## Organization/ Group
Users could form groups or organization. An organization could be a __lab/consortium/class/any-group...__
Organization specific activities: 
* Create organization level wiki. Example: class wiki; class syllabus; lab wiki; project wiki. 
* Save organization level bookmarks you want to share with everyone in the group. 

## Miscellaneous 
* Users could choose to post a question anonymously (somehow they want to keep it confidential, like sensitive data). (we'll discuss whether this will be a useful option)