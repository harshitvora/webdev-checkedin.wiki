**Class diagram**

In my proposed solution, there are three users namely: Admin, End user, Venue manager. I make use of 2 APIs, to retrieve venue information and Facebook event information. The users have attributes such as username, password, email, isAdmin. All the users have basic CRUD operations to create, read, update and delete operations. Admin can delete users and delete review. End users have the ability to review a venue/event, follow other users, invite other users. A user can follow many users, and a user can be followed by many other users. A venue manager can delete reviews, feature reviews. A Venue/event has attributes such as name, location, reviews, time. A user can review many venues, and a venue can be review by many users. A venue has only one place manager, but a place manager can manage many places.
***

![](https://github.com/harshitvora/vora-harshit-webdev/blob/master/Project%20Class%20Diagram.jpeg)