Welcome to the Lofte wiki.

# What is Lofte
Lofte is a promise polyfill for EcmaScript 5 and above. It aims to be
simplistic and to behave like a normal promise would. There are more 
methods and functions in Lofte than what a promise would have. These are
usually convenience methods or improvements upon the the original. 
Lofte implements the Promises/A+ specification.

Lofte also has coroutines for EcmaScript 6/2015 and above with
generators.

# What is a promise
The core idea behind promises is that a promise represents the result of an asynchronous operation. A promise is in one of three different states:

- pending - The initial state of a promise.
- resolved/fulfilled - The state of a promise representing a successful operation.
- rejected - The state of a promise representing a failed operation.

Once a promise is fulfilled or rejected, it is immutable (i.e. it can never change again).
>The Promise object is used for asynchronous computations. A Promise
represents a value which may be available now, or in the future, or
never. - [MDN][url-mdn-promise]

# What is Promises/A+
Promises/A+ is the specification standard for promises

## Promise examples
Most common example is with xhr (XmlHttpRequest) since it takes some
time to get a response and data.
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
    // The function in the arguments is usually called executor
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


[url-mdn-promise]: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise