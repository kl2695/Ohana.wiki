# React Component Hierarchy 

## Functional Component Hierarchy 
* App  
    * navbar 
    * main page 
    * footer 
 

## NavBar 
+ NavBar
    * Components 
         - SessionButtonsContainer + SessionButtons 
    * State: session

Note: All other components are rendered inside of Mainpage


## Groups 

- GroupsIndexContainer + GroupsIndex 
    - Route: /#/groups 
    - State: groups, users 
    - Components: 
       - GroupIndexItem 
           - State: groups[:id], users[:id] 

- GroupShowContainer + GroupShow 
    - Route: /#/groups/:groupId  
    - State: groups[:id], users[:id] 

- GroupFormContainer + GroupForm 
     - Route: /#/groups/:groupId 


## Moments 

- MomentsIndexContainer + MomentsIndex 
     - Route: /#/moments 
     - State: moments, users, groups 
     - Components: 
         - MomentIndexItem 
              - State: moments[:id], users[:id], group[:id] 

- MomentShowContainer + MomentShow 
    - Route: /#/moments/:momentId 
    - state: moments[:id], users[:id]

- MomentFormContainer + MomentForm 
    - Route: /#/moments/new 


## Messages 

- MessageIndexContainer + MessagesIndex 
     - Route: /#/messages 
     - State: messages, groups, users 
     - Components: 
          - MessageIndexItem 
              - State: messages[:id], users[:id]



- MessageFormContainer + MessageForm 
    - Route: /#/messages/new 
       

## Session 
- SessionFormContainer + SessionForm 
   - Route /#/login and /#/signup 
   - State: errors.login 

## UsersSearch 
- UserSearchIndexContainer + UserSearchIndex 
    - Route: /#/ 
    - State: ui 
    - Components: 
        - UserSearchIndexItem   
        - State: none 
