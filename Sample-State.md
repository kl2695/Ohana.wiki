# sample state
```javascript 
{
  entities: {  
    users: {   
      11: {    
        id: 11,   
        username: "kzlee51",  
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-  
 Parrot-Bird-410144.jpg"  
      }  
      23: {  
        id: 23,  
        username: "desai_anuj",  
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"    
      },   
      25: {   
        id: 25,   
        username: "blue_toucan",   
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"   
      }   
    },    
    groups: {    
      1: {    
        id: 1,    
        name: 'KAR', 
        users: [1,2,3]
      },  
      2: {  
        id: 2,  
        name: 'The Cool Kids', 
        users: [1,2,3,4,5,6,7,8,9,10] 
      },  
      3: {  
        id: 3,   
        name: 'NYC Yeeast', 
        users: [1,2,5,6,19,21,55] 
      },  
    }  
    
  },  

   moments: {  
      1: {  
        id: 4,   
        user_id: 5,   
        group_id: 4, 
        title: 'Tom Brady is the GOAT',
        body: 'Let's go Pats!'   
      },  
      2: {  
        id: 2,   
        user_id: 6,   
        group_id: 2, 
        title: 'Happy Mother's day!', 
        body: 'Thank you to my beautiful mother for all that you've done over the years'
      },  
      3: {  
        id: 3,   
        user_id: 8,   
        group_id: 10, 
        title: 'Do dogs sleep?', 
        body: 'I'm not really sure' 
      }  
  },   

  messages: {  
      1: {  
        id: 1,   
        user_id: 1,   
        group_id: 4, 
        body: 'yo watsup dude'
      },  
      2: {  
        id: 2,   
        user_id: 9,   
        group_id: 3, 
        body: 'yeahhhhh.... i don't know about that'   
      },  
      3: { 
        id: 3,   
        user_id: 8,   
        group_id: 11, 
        body: 'come over now'  
      }  
  },   
  ui: {  
    loading: true/false  
  },  
  errors: {  
    login: ["Incorrect username/password combination"],  
    momentForm: ["Chirp body cannot be blank"],  
  },  
  session: {  
    currentUser: {  
      id: 57,  
      username: "kzlee51",  
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"  
    }  
  }  
}  
```