The __catch()__ method returns a Promise and deals with rejected cases only. It behaves the same as calling [[Promise.prototype.then(undefined, onRejected)|then]].

### Syntax
```js
p.catch(onRejected);

p.catch(function(reason) {
   // rejection
});
```
### Parameters

#### onRejected
A Function called when the Promise is rejected. This function has one argument:

##### reason
The rejection reason.

The Promise returned by `catch()` is rejected if `onRejected` throws an error or returns a Promise which is itself rejected; otherwise, it is resolved.

#### Return value
A Promise.

___From [MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)___