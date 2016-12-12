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
#### [[Lofte.prototype.then|then]]
Appends fulfillment and rejection handlers to the promise, and returns a new promise resolving to the return value of the called handler, or to its original settled value if the promise was not handled (i.e. if the relevant handler onFulfilled or onRejected is not a function).

#### [[Lofte.prototype.catch|catch]]
Appends a rejection handler callback to the promise, and returns a new promise resolving to the return value of the callback if it is called, or to its original fulfillment value if the promise is instead fulfilled.
[url-doc-then]: https://github.com/PoroShadows/Lofte/wiki/then