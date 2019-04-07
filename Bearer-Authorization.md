# Bearer Authorization
Json Web Tokens (JWT) provide a secure encryption of json objects between servers with a digital sign on the object.<br>
A json web token can be broken down into these three components:<br><br>
### Header
Headers contain the token type, and the algorithm for the signature appended to the token. 
### Payload
The object that is being sent in Json
### Signature
The security piece of the token

![JWT](http://docs.forgerock.org/en/openam/12.0.0/admin-guide/index/images/oauth2-jwt-bearer-authz.png)