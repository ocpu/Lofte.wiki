The `then()` method returns a Promise. It takes up to two arguments: callback functions for the success and failure cases of the Promise.

### Syntax
```js
p.then(onResolved[, onRejected]);

p.then(function(value) {
   // fulfillment
  }, function(reason) {
  // rejection
});
```

#### Parameters

`then` returns a Promise which is determined by the input functions:

- If `onResolved` or `onRejected` throws an error, or returns a Promise which rejects, then returns a rejected Promise.
- If `onResolved` or `onRejected` returns a Promise which resolves, or returns any other value, then returns a resolved Promise.

#### onResolved `Optional`
A Function called when the Promise is fulfilled. This function has one argument, the fulfillment value.

#### onRejected `Optional`
A Function called when the Promise is rejected. This function has one argument, the rejection reason.

#### Return value
A Promise.

___From [MDN][url-mdn]___

[url-mdn]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then