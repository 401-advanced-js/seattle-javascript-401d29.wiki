# router.params('parameter', callback);

As we all know by now, the internet is a bunch of requests and responses from a client to a server. NPM's express allows for the handling of these requests in a server file. Requests have headers, and can be given a 'params' property. Express can handle these requests when specified a route like this:

### Example request ='localhost:3000/:parameter' 
where 3000 is the port, and parameter can be anything specifying after the port path.

### router.params('parameter', callback) 
is a method extending the express instance that is called upon every request with 'parameter' as the path. The callback takes in the usual router handling parameters (request,response,next). The function will contain the request object, response object and next. Next needs to be invoked at the end of the function to run the rest of the middleware in the request callstack.