Say you wanted to read a JSON file from the disk. You would may be 
tempted to use this.
```js
function readJSON(file) {
    return JSON.parse(fs.readFileSync(file, 'utf-8'))
}
```
But it is a synchronous operation which blocks all operations. So
you would use the asynchronous version.
```js
function readJSON(file, callback) {
    fs.readFile(file, 'utf-8', function (err, data) {
        if (err) callback(err);
        else {
            var res;
            try {
                res = JSON.parse(data);
            } catch (e) {
                callback(e);
            }
            callback(null, res);
        }
    })
}
```
This version confuses input and output. So let's look at promises to
solve this.
```js
function readFile(file, encoding) {
    return new Lofte(function (resolve, reject) {
        fs.readFile(file, encoding, function(err, data) {
            if (err) reject(err);
            resolve(data);
        })
    })
}

function readJSON(file) {
    return new Lofte(function (resolve, reject) {
        readFile(file, 'utf-8').then(function(data) {
            try {
                resolve(JSON.parse(data))
            } catch (e) {
                reject(e)
            }
        },
         // We reject any errors readFile throws
         reject)
    })
}
```

Now we can re-write our original example as simply:

```js
function readJSON(filename){
  return readFile(filename, 'utf8').then(function (res){
    return JSON.parse(res)
  })
}
```
Since JSON.parse is just a function, we could re-write this as:
```js
function readJSON(filename){
  return readFile(filename, 'utf8').then(JSON.parse);
}
```
This is very close to the simple synchronous example we started out with.