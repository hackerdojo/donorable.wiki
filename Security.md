We will need to secure the Firebase instance.  Documentation at 
https://firebase.google.com/docs/rules/rules-language

User information will be secured with the authorization uid from firebase.auth. Aka. User-based security.

- "users" collection  .read .write

We will also need to have some data available publically. 
- "organizations" .read
- "campaigns"    .read

