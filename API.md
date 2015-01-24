#Devoir API

##Users
GET /users   
Parameters: userID, token   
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
Parameters: username, password   
Logs in a user   

POST /logout   
Logs out the user   

##Calendars
GET /calendars   
Parameters: userID, token   
Returns a list of the user's calendars

POST /calendars   
Parameters: userID, token, name, icalId, icalFeed, color, visible   
Creates a new calendar   

GET /calendars/{calendarID}   
Parameters: userID, token   
Returns the specified calendar   

PUT /calendars/{calendarID}   
Parameters: userID, token, name, icalId, icalFeed, color, visible   
Updates the specified calendar   

DELETE /calendars/{calendarID}   
Parameters: userID, token   
Deletes the specified calendar   

##Tasks
GET /calendars/{calendarID}/tasks   
Parameters: userID, token, calendarID   
Returns all the tasks for a particular calendar   

POST /calendars/{calendarID}/tasks   
Parameters: userID, token, name, calendarID, taskName, dueDate, completed   
Creates a new task belonging to the specified calendar   

GET /calendars/{calendarID}/tasks/{taskID}   
Parameters: userID, calendarID   
Returns the specified task   

PUT /calendars/{calendarID}/tasks/{taskID}   
Parameters: userID, calendarID, taskName, dueDate, completed   
Updates the specified task   

DELETE /calendars/{calendarID}/tasks/{taskID}   
Parameters: userID, calendarID   
Deletes the specified task