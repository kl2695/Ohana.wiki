# Routes 

## HTML 
- GET / StaticPagesController#root 

## API Endpoints 
### users 
- GET /api/users - returns a list of all users 
- POST /api/users - Sign up a user 
- GET /api/users/:userId - shows the profile page of a user 
- PATCH /api/users/:userId - edits the profile of a user 


### session 
- POST /api/session - log in 
- DELETE /api/session - log out 

### groups 
- GET /api/groups - returns a list of all groups 
- GET /api/groups/:groupId - returns a single group 
- POST /api/groups - creates a group 
- PATCH /api/groups/:groupId - edit a group 
- DELETE /api/groups/:groupId - delete a group 

- messages 
    - GET /api/groups/:groupId/messages - returns a list of all messages for a single group 
    - POST /api/groups/:groupId/messages - creates a message within a group 


### moments 
- GET /api/moments - returns a list of all moments 
- GET /api/moments/:momentId - returns a single moment 
- POST /api/moments - creates a moment 
- PATCH /api/moments/:momentId - edits a moment 
- DELETE /api/moments/:momentId - delete a moment 



## Frontend Routes 
- /login 
- /signup 
- /feed 
- /users/:userId - user profile 
- /moments/new - create a moment 
- /moments/:momentId - show a moment 
- /moments/:momentId/edit - update a moment
- /groups/new - create a group 
- /groups/:groupId - show a group  
- /groups/:groupId/edit - update a group 



