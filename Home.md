Welcome to the Lofte wiki. Most of the standardized methods documentation is from [MDN][url-mdn-promise].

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

[url-mdn-promise]: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise