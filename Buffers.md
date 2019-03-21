## Buffers
Similarly to the concept of a promise or asynchronous functions where data can come back at a later time from a previous wiki page, [asych](https://github.com/401-advanced-js/seattle-javascript-401d29/wiki/Async), Node's Buffer class allows the ability to manipulate data received in segments of bytes. If there's a large piece of data being sent in, you can process that data as it's coming in when it hits a minimum amount of data sent back requirement. 



stream of data (files) => buffer => js file