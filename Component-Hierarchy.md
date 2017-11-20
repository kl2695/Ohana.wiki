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


