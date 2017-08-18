### Use cases:

**Use Case 1 -**  
user to user relation use case:    
1) Login as an end user (eg. alice)
2) Go to Following tab and click on search users
3) Click on a users profile and click on "Follow" button
4) Followers are displayed in user profile

**Use Case 2 -**  
user to domain object use case:  
1) Login as an end user (eg. alice)
2) Go to Search tab
3) Search by place name/category and location
4) Click on one of the results
5) On this page you can "Bookmark" the venue
6) Bookmarks are displayed in user profile

**Use Case 3 -**  
domain object to domain object use case:  
1) Login as an end user (eg. alice)
2) Go to Search tab
3) Search by place name/category and location
4) Click on one of the results
5) On this page you can create a review for the venue
6) Reviews are displayed in on venue page or user profile

**Use Case 4 -**  
searching a third party API:  
1) Go to home page or search tab
2) Enter place name and your desired location and search
3) Or switch search mode, select category and search places near you
4) Results are displayed according to response from the third party api

**Use Case 5 -**  
detail view of a search result:
1) Go to home page or search tab
2) Enter place name and your desired location and search
3) Or switch search mode, select category and search places near you
4) Click on one of the results to navigate to details view

**Use Case 6 -**  
profile view:
1) Login as an end user (eg. alice)
2) You are redirected to user profile
3) Switch between different tabs to see summary list of notifications, followers, bookmarks, reviews

### Additional use cases:

**Use Case 7 -**  
notifications:
1) Login as an end user (eg. alice)
2) Follow another user (eg. ed)
3) Whenever "ed" reviews a place, updates status or checkin to a place, alice will get a notification
4) Notifications are displayed in user profile

**Use Case 8 -**
Register manager:
1) Go to venue page
2) If there is no manager for the venue, a message is displayed - "Register here as a manager to manage this page and post offers!"
3) Click on the register link
4) If you are already logged in, click on the button to associate the user as manager for that venue
5) If you are not logged in, fill the register form to create user as manager for that venue

**Use Case 9 -**
Venue offers:
1) Login as an venue manager (eg. bob)
2) Go to venue page
3) Click on manage venue
4) Post offer / update existing offer
5) Offers are displayed on venue page

**Use Case 10 -**
Venue Reply:
1) Login as an venue manager (eg. bob)
2) Go to venue page
3) Click on manage venue
4) Search for a review you want to reply to
5) Enter your reply and click on submit
6) Venue reply is displayed below its review

**Use Case 11-**
Admin CRUD operations:
1) Login as admin (eg. admin)
2) Either edit or delete user from the list of users
3) Click on create user button to create a new user