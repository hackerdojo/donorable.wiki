We have a few collections.

Users

Organizations

Campaigns


# Users

We are using Google Cloud Platform's Firebase Authentication service to manage authentication and login flow.

Firebase Auth will give us a UID which we use as a key to the users collection in our Firestore Database collection.

The schema for the users collection:

| Field | Type | Description |
|id| String | Produced by Firebase Auth and saved by our app |
email: String
enteredLocation: String // user entered location
favorites: String[]  // Array of organizationids favorited by the user
firstname: String
lastname: String
phone: String // no validation yet
registered: String // ISO-8601 UTC produced by Firebase Store
registeredAs: String // "donor", "donee"  how user has registered, does not limit being the other role in the app.
searchFilter: String[] //  Array of catalog filters selected on the search or keyword screens.

... more to come ...

# Organization

These are the 
