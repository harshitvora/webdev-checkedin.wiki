## Human users:
**Admin-**

Goals:
* Update / Delete users
* Update / Delete venues
* Update / Delete reviews

Relation with users:
* View user information
* Update / Delete users
* Update / Delete user reviews

Relation with domain objects:
* Update / Delete user profiles
* Update / Delete venue or event information


**End user-**

Goals:
* Search for venues and events around him
* Rate and review venues
* Follow other users
* Check in at venue
* invite friends to venue/event

Relation with users:
* Follow other users
* Upvote / downvote reviews of other users

Relation with domain objects:
* Search for venue or event
* Check in at venue or event
* Rate and review venue



**Place manager-**

Goals:
* Update venue information
* Reply back to user reviews
* Post pictures of venue/event

Relation with users:
* Upvote / downvote reviews of other users
* Reply back to user reviews

Relation with domain objects:
* Update information about venue/event
* Upload pictures of venue/event



**Anonymous user:**
Anonymous user can search for venues/ events around them


## Domain objects:
**Venue-**
* Users can check in at venue
* Place can be rated and reviewed by many users

**Event-**
* Users can check in at event
* Event can be rated and reviewed by many users

**Reviews-**
* User can review and rate venue/ events
* Venue manager can delete reviews and reply to them
* Venue manager can feature reviews

**User profile-**
* User can check in at venue/ event
* User can rate / review many venue/ events
* User can follow and invite other users