# Transform

##.transform( string , function )

Transform allows you to modify your object format within your collection.  The first argument is the new property name.  You can replace or add to existing properties. You can create as many .transform() calls as you want.  This will permanently transform your collection.  You can use this to map properties from an ajax call or creating new compound properties.

### Example 1 - Compound Value
If you had the following collection and you wanted to have a property with the full name. You would use .transform() to create the new property.
```
var data = [
               {
                   "first_name": "Don",
                   "last_name": "Fisher"
               },
               {
                   "first_name": "April",
                   "last_name": "Smith"
               },
               {
                   "first_name": "Ariel",
                   "last_name": "Jackson"
               }
           ];

var people = new JSQL(data);
people.transform("full_name", function(obj){
   return obj.first_name + ' ' + obj.last_name;
});
```
The first argument we passed in was "full_name".  The second argument is a function that will have the object as an argument passed to it.  This allows you to have access to the current objects properties for modification.  In this example we're simply adding first and last names together and returning the value.  This is what our new collection will look like.

```
people.get();

/* result
/*-------------------------------------------------------*/
[
    {
        "first_name": "Don",
        "last_name": "Fisher",
        "full_name": "Don Fisher"
    },
    {
        "first_name": "April",
        "last_name": "Smith",
        "full_name": "April Smith"
    },
    {
        "first_name": "Ariel",
        "last_name": "Jackson",
        "full_name": "Ariel Jackson"
    }
]
*/-------------------------------------------------------*/
```

### Example 1 - Property Mapping

There is a third party API you want to use but provides data in a different format, you can use transform to modify the format of the objects.  Your system expects cammelCase but you "get_this".  Here is how you would modify your data.

```
var dataFromApi = [
                    {
                        "user_id": 1,
                        "name": "Don",
                    },
                    {
                        "user_id": 2,
                        "name": "April",
                    },
                    {
                        "user_id": 3,
                        "name": "Ariel",
                    }
                ];

var people = new JSQL(dataFromApi);

// convert the object
people.transform("userId", function(obj){
   var tmp = obj.user_id  // hold original user_id data temporarily
   delete obj.user_id;    // remove old property
   return tmp;            // return original value
}).get(); 

/* result
/*-------------------------------------------------------*/
[
    {
        "userId": 1,
        "name": "Don",
    },
    {
        "userId": 2,
        "name": "April",
    },
    {
        "userId": 3,
        "name": "Ariel",
    }
]
*/-------------------------------------------------------*/
```
What we did here was create a new property called "userId" then pass the original value of "user_id" to a temporary variable so we could delete the "user_id" property we didn't need, then we returned the original value.  In other words, converted "user_id" to "userId"

That's two examples of how you could use transform.