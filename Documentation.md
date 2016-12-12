### Lofte
```js
new Lofte( /*resolver*/ function (resolve, reject, onCancel, notify) { ... });
```
#### resolver
The function executed by the promise synchronously. It is it is called with `resolve`,
`reject`, `onCancel` and `notify` arguments. `resolve` resolves/fulfills the promise. 
`reject` rejects the promise. Call `onCancel` with a function to specify what happens
on cancellation. `notify` broadcasts a value to the promise listeners. If an error is 
thrown in the resolver function, the promise is rejected. The return value of the 
resolver is ignored.

### Methods
#### [Lofte.prototype.then([onResolved][, onRejected])](then)
Appends fulfillment and rejection handlers to the promise, and returns a new promise resolving to the return value of the called handler, or to its original settled value if the promise was not handled (i.e. if the relevant handler onFulfilled or onRejected is not a function).

#### [Lofte.prototype.catch([onRejected])](catch)
Appends a rejection handler callback to the promise, and returns a new promise resolving to the return value of the callback if it is called, or to its original fulfillment value if the promise is instead fulfilled.

#### [[Lofte.all(iterable)|all]]
Returns a promise that either fulfills when all of the promises in the iterable argument have fulfilled or rejects as soon as one of the promises in the iterable argument rejects. If the returned promise fulfills, it is fulfilled with an array of the values from the fulfilled promises in same order as defined in the iterable. If the returned promise rejects, it is rejected with the reason from the first promise in the iterable that rejected. This method can be useful for aggregating results of multiple promises.

#### [[Lofte.race(iterable)|race]]
Returns a promise that fulfills or rejects as soon as one of the promises in the iterable fulfills or rejects, with the value or reason from that promise.

#### [[Lofte.reject(reason)|reject]]
Returns a Promise object that is rejected with the given reason.

#### [[Lofte.resolve(value)|resolve]]
Returns a Promise object that is resolved with the given value. If the value is a thenable (i.e. has a then method), the returned promise will "follow" that thenable, adopting its eventual state; otherwise the returned promise will be fulfilled with the value. Generally, if you don't know if a value is a promise or not, Promise.resolve(value) it instead and work with the return value as a promise.

___Standardized method descriptions from [MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)___