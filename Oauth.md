# Oauth
Upon signing up to your website, you can allow the user to choose other methods of signing up through other applications out there (ex. Facebook, Instagram, github). The server side code will redirect to the 'other method' website and our server will expect to have an authorization token. Once a user clicks on the 'allow __YOUR_WEBSITE__ to have access to ...', an authorization token is sent back that allows our server to query their database on the user's behalf. We then make that request, and then have access to the data the user agreed to share.


![Diagram](http://3.bp.blogspot.com/-CzYxTTo2fy0/U-EYrKQ4RhI/AAAAAAAABqE/vZXin4aIeKA/s1600/oauth_2.0.png)