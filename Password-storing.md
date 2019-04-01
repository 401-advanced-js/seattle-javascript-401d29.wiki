# Passwords
In most web applications, a customer needs to login to that site to benefit from all the features of that site. Logic credientials will be needed, and storing that new user credentials needs to happen. Keeping hackers in mind, how the company stores those user credentials determines how easy or hard time a hacker will have trying to obstruct users. Below are a couple up to date ways of storing user credientials as a company.
### Hashing
The idea is that in your database, user login credientials aren't shown as plain text. Hasing would be a function that would manipulate the plain text into something impossible to read, and more importantly, can't be reverted back to plain text
### Salting
Salting on a high level, is just a random string added anywhere into your hash. The idea is that hackers need to distinguish what characters of the string are hashed values, and what is the salt value