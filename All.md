The `Promise.all(iterable)` method returns a promise that resolves when all of the promises in the iterable argument have resolved, or rejects with the reason of the first passed promise that rejects.

### Syntax
```js
Promise.all(iterable);
```
### Parameters

#### iterable
An iterable object, such as an  Array.

### Return value

A Promise  that resolves when all of the promises in the given iterable have resolved, or rejects if any of the promises rejects.

___From [MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)___