# Instantiation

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
#### [[Lofte.prototype.catch|catch]]

[url-doc-then]: https://github.com/PoroShadows/Lofte/wiki/then