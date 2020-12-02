# Document Types #

## Recipe ##

```
#!javascript
  
Recipe: {

   "name": "<name of recipe>",
   "servedPersons": <no. of persons (default setting)>,
   "durationInMinutes": <time duration for preparing the recipe>,
   "photo": "<image for the recipe>",
   "ingredients": [{
         
          "minQuantity": <minimum quantity for ingredient>,
          "maxQuantity": <maximum quantity for ingredient>,
          "unit": "<unit of qty for ingredient>",
          "item": "<name of ingredient (qty = 1)>",
          "itemPlural": "<name of ingredient (qty > 1)",
          "tags": ['tag1', 'tag2', 'tag3', ...]           // allows searching for items later on
    }],
    "steps": [{

           "description": "<description of the step>",
           "photo": "<image for this step (if available)>"
    }],
   "type": "Recipe"                              // important to figure out the available recipes
}
```

## Shopping List ##

```
#!javascript

ShoppingList: {

   "name": "<name / context of the shopping list>",
   "user": "<token of the user that maintains this shopping list>",
   "color": "<color code in hex for this shopping list>",
   "demands": [{

           "quantity": "<demanded quantity>",
           "unit": "<unit of demanded quantity>",
           "description": "<description of the demanded item>",
           "tags": [ 'tag1', 'tag2', 'tag3', ... ],
           "photo": "<photo of the demanded item if available>",
           "done": "<flag for marking a demanded item as done>",
           "id": "<UUID for this demand>"
   }],
   "type": "ShoppingList"
}
```

## Item ##

```
#!javascript

Item: {

   "name": "<name of the item>",
   "brand": "<brand of the item>",
   "quantity": <qty of the item>,
   "unit": "<unit of the qty of the item>",
   "packsize": "<qty of single items in the item (pack)>",
   "price": <normal price of the item>,
   "promo": <promotional price of the item>,
   "stock": <no. of items on stock>,
   "tags": [ 'tag1', 'tag2', 'tag3', ... ],
   "type": "Item"
}
```

## Customers ##

```
#!javascript

Customer: {

   "username": "<short unique user name used to identify and lookup shopping lists>",
   "name": "<display-name of customer>",
   "scoins": <amnt. of social coins available>,
   "sconnect": {

      "facebook": {
              
              "appID": <facebook app id for easy dinner>,
              "accessToken": <token to access facebook account of the user>
      },
      "twitter": {

              "appID": <twitter app id for easy dinner>
              "accessToken": <token to access twitter account of the user>
      }
   },
   "type": "Customer"
}

```

# Views #
