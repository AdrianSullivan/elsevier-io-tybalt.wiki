# API

Each API call contains a security key and one or more actions. See below for example of a POST request sent from angelica to tybalt when you submit the update account details form in My Account / Account Info

`{
  "key":"U6fP8KmAUQbx",
  "actions":
    [
      {"update":
        {"user":
           {"title":"Mr",
            "firstname":"Adrian",
            "lastname":"Sullivan"}
         }
      },
      {"get":
         {"addresses":""}
      }
   ]
}`

## Actions

The structure is an array of 
Verb
Object 
Arguments

So in the first call the verb is "update", the target object is "user" and the arguments are "Mr, Adrian, Sullivan"

Within the Tybalt API module this will do something like:
 
$user = new User();
$user->update($data);

After updating the user data there is a second action to get addresses - required to display the my account page that's loaded after updating the user data.

Note that the verbs will often relate to the CRUD operations, but are not limited to this. Any method on the User class can be called so there is flexibility. The class will be located in Elsio_Service module.