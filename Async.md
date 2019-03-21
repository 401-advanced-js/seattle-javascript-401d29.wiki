# Async
### Call stack, event loop, callback que
There are certain functions that you would call in Javascript that might take some time to respond. This is usually the case when calls are made to fetch data from an outside source. Since javascript is a single threaded language, meaning it only handles one function on the call stack at a time, by declaring a function to be asynchronous puts that function in the call stack outside of the to do list. Asychronous functions are particularly useful in the situation described above since the other functions on the call stack never ping until everything before it is done, including any function that might have to wait on data to return back. 

![Screenshot](https://cdn-images-1.medium.com/max/1600/1*4lHHyfEhVB0LnQ3HlhSs8g.png)