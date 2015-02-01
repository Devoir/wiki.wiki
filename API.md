#Devoir API

##Users
GET /users   
Parameters: NONE  
Returns a list of all users. For use by admin only.   

POST /users   
Parameters: username, password, email   
Creates a new user   

GET /users/{userID}   
Parameters: userID, token   
Returns the specified user   

PUT /users/{userID}   
Parameters: userID, token, username, password, email   
Updates the specified user   

POST /login   
Parameters: email, access_token, (optional) refresh_token   
Logs in a user   

POST /logout   
Logs out the user   

##Courses
GET /courses   
Parameters: userID   
Returns a list of the user's calendars

POST /courses   
Parameters: userID, name, color, visible, icalFeed   
Creates a new calendar   

GET /courses/{courseID}   
Parameters: userID   
Returns the specified calendar   

PUT /courses/{courseID}   
Parameters: userID, name, color, visible, icalFeed   
Updates the specified calendar   

DELETE /courses/{courseID}   
Parameters: userID   
Deletes the specified calendar   

##Tasks
GET /courses/{courseID}/tasks   
Parameters: NONE   
Returns all the tasks for a particular calendar   

POST /courses/{courseID}/tasks   
Parameters: userID, name, description, startDate, endDate, completed, visible (optional)  
Creates a new task belonging to the specified calendar   

GET /courses/{courseID}/tasks/{taskID}   
Parameters: NONE   
Returns the specified task   

PUT /courses/{courseID}/tasks/{taskID}   
Parameters: userID, name, description, startDate, endDate, completed, visible (optional)  
Updates the specified task   

DELETE /courses/{courseID}/tasks/{taskID}   
Parameters: userID   
Deletes the specified task