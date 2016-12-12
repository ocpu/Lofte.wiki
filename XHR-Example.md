Most common example is with xhr (XmlHttpRequest) since it takes some
time to get a response and data. And the most obvious asynchronous operation.
```js
getSomeResource('https://example.com').then(function(data) {
    console.log(data);
}, function (reason) {
    console.error(reason);
});
```
You can implement the previous function like this
```js
var Lofte = require('lofte');

function getSomeResource(url) {
    // The function in the arguments is usually called executor or resolver
    return new Lofte(function (resolve, reject) {
        // Create the request
        var xhr = new XMLHttpRequest();
        
        // When the data is loaded we want to resolve the promise
        xhr.addEventListener('load', resolve);
        
        // When any error happens we want to reject the promise
        xhr.addEventListener('error', reject);
        
        // Open the request
        xhr.open('GET', url);
        
        // And send the request
        xhr.send();
    });
}
```

So that is the standard implementation in Lofte you can do more.

The executor function can contain 2 more parmeters. `onCancel` and `notify`.
With these you can do something on cancellation and notify other who lisen on the
promise notifications. `onCancel` is the third parameter and `notify` is the fourth.

Knowing this we can add this to the `getSomeResource` executor.

```js
// And for those who want to cancel the promise/request we abort the request
onCancel(function() {
    xhr.abort();
});

// For those who listen on our notifications we send them the xhr progression events
xhr.addEventListener('progress', notify);
```
