### Prerequisites:

- CouchDB must be running
- the CouchDB user `foodstore` must exist with password `$PASS$`
- the CouchDB user `foodstore` must be admin (check for an entry in the `_config` database)

---

## Initialization

---

**GET init**

    // request
    req.path = "http://localhost:3000/init"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened"  // optional description
    });
This procedure, if successful, will ensure that a working database exists, especially including recipes.  
Note that any previous state of the database might get lost in the process.  
Some dummy objects will be created, too (shopping list, customer, items).

---

## Recipes

---

**GET all recipes**

    // request
    req.path = "http://localhost:3000/recipes"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": arrayOfAllRecipes                            // array of recipes, if successful
    });

---

**GET a single recipe**

    // request
    req.path = "http://localhost:3000/recipe/Name+of+the+Recipe"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": requestedRecipe                              // the recipe object, if successful
    });

Images will be returned as path (e.g. "/images/pasta.jpg"). You still have to prepend the `protocol`+`host`+`port` part of the URL (e.g. "http://localhost:3000").

---

## Shopping Lists

---

**GET all shopping lists**

    // request
    req.path = "http://localhost:3000/shoppinglists"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": arrayOfAllShoppinglists                      // array of shopping lists, if successful
    });

Note that all shopping lists are returned __regardless of the user__. This might not be what we want.

---

**GET all shopping lists of a particular user**

    // request
    req.path = "http://localhost:3000/shoppinglists/Username"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": arrayOfAllShoppinglists                      // array of shopping lists, if successful
    });

Note that no authentication is implemented, i.e. you can get the lists __for every user__. This might not be what we want.

---

**GET a single shopping list**

    // request
    req.path = "http://localhost:3000/shoppinglist/Username/Name+of+the+List"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": requestedShoppinglist                        // the shopping list object, if successful
    });

---

**POST a single shopping list**

    // request
    req.path = "http://localhost:3000/shoppinglist/Username/Name+of+the+List"
    req.body.data = JSON.stringify(newShoppinglist);

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened"  // optional description
    });

---

**PUT a single shopping list**

    // request
    req.path = "http://localhost:3000/shoppinglist/Username/Original+Name+of+the+List"
    req.body.data = JSON.stringify(updatedShoppinglist);

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "location": "/shoppinglist/New+Name+of+the+List"     // optional new location of the document
    });

If the `name` of the shopping list changes during the update, the location will change, too.  
The `user` must not be changed during the update.

---

**DELETE a single shopping list**

    // request
    req.path = "http://localhost:3000/shoppinglist/Username/Original+Name+of+the+List"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened"  // optional description
    });

---

## Items

---

**GET the item list for a single shopping list**

    // request
    req.path = "http://localhost:3000/itemlist/Username/Name+of+the+Shopping+List"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened", // optional description
      "data": customerAndResults                           // a custom object (see below), if successful
    });

The resulting data object will look like this:

    {
      "customer": {
        "user_name": "wincor",
		...
       "type": "Customer",
      },
      "results": [
        {
          "demand": "Pizza",
          "items": [
            {
              "name": "Yummy Pizza 500g",
              ... (other item attributes) ...
              "type": "Item"
            },
            { ... (second item) ... },
            { ... (third item) ... }
          ]
        },
        {
          "demand": "Booze",
          "items": [
            {
              "name": "Can o' Beer",
              ... (other item attributes) ...
              "type": "Item",
            },
            { ... (second item) ... },
            { ... (third item) ... }
          ]
        },
        { ... (results for additional demands) ... },
        { ... (results for additional demands) ... }
      ]
    }

---

## Customers

## Social Networks

### Facebook

**Connect to Facebook**

    // request
    req.method = "GET"
    req.path = "http://localhost:3000/facebook/login"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "loginUrl": facebook login url   // url to show in popup window for allowing app access to profile
    });

---

**Verify connection to Facebook**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/facebook/verify"
    req.data = user.facebook.token                      // access token of the user stored in his profile

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": facebook profile data w/ user name, birthdate, ...
    });

---
   
**Post message to Facebook**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/facebook/post"
    req.data = { 
       "token": user.facebook.token,                      // access token of the user stored in his profile
       "message": "text message to post to facebook"
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": facebook post data containing the id of the post
    });

---

**Get Users' Friendlist from Facebook**

    // request
    req.method = "GET"
    req.path = "http://localhost:3000/facebook/friendLists"
    req.data = { 
       "token": user.facebook.token                      // access token of the user stored in his profile
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": array of facebook friendlist objects w/ name and id of each list
    });

---

**Post message to a Facebook friend list**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/facebook/post"
    req.data = { 
       "token": user.facebook.token,                      // access token of the user stored in his profile
       "message": "text message to post to facebook",
       "friendlist": friendlist.id || csvOfFriendLists   // id(s) of the friendlist(s) that the post should go to
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": facebook post data containing the id of the post
    });

---

**Check into Facebook Places**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/facebook/checkIn"
    req.data = { 
       "token": user.facebook.token,                      // access token of the user stored in his profile
       "latitude": current latitude,
       "longitude": current longitude
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": place object from facebook w/ name and location information
    });

---

### Twitter

**Connect to Twitter**

    // request
    req.method = "GET"
    req.path = "http://localhost:3000/twitter/authorize"

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "loginUrl": twitter login url   // url to show in popup window for allowing app access to profile
    });

---

**Verify connection to Twitter**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/twitter/verify"
    req.data = {
      "token": user.twitter.token,                      // access token of the user stored in his profile
      "secret": user.twitter.secret                     // access secret of the user stored in his profile
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": twitter profile data w/ user name, ...
    });

---
   
**Post message to Twitter**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/twitter/post"
    req.data = { 
      "token": user.twitter.token,                      // access token of the user stored in his profile
      "secret": user.twitter.secret                     // access secret of the user stored in his profile
      "message": "text message to post to twitter"
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": twitter post data containing the id of the post
    });

---

**Get Users' Channels from Twitter**

    // request
    req.method = "GET"
    req.path = "http://localhost:3000/twitter/channels"
    req.data = { 
      "token": user.twitter.token,                      // access token of the user stored in his profile
      "secret": user.twitter.secret                     // access secret of the user stored in his profile
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": array of twitter channel objects w/ name and id of each list
    });

---

**Check into Twitter w/ location**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/twitter/checkIn"
    req.data = { 
      "token": user.twitter.token,                      // access token of the user stored in his profile
      "secret": user.twitter.secret                     // access secret of the user stored in his profile
      "latitude": current latitude,
      "longitude": current longitude
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened",  // optional description
      "data": place object from twitter w/ name and location information
    });

---

**Add social coins to a customer**

    // request
    req.method = "POST"
    req.path = "http://localhost:3000/customers/Username/addcoins"
    req.data = { 
      "coins": numberOfCoinsToAdd  // this many coins will be added
    }

    // response
    res.send({
      "result": "success | failure",
      "description": "a message describing what happened"  // optional description
      "customer": updatedUser                              // the user object after adding the coins
    });
---