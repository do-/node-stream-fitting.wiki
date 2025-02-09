`Fitting` is an extension to the standard [Readable](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) stream designed to build [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) like proxies splitting incoming data by multiple destinations. 

The sole added method here is `addBranch (writable)`: accepting a [Valve](https://github.com/do-/node-stream-fitting/wiki/Valve) instance (or some other [Writable](https://nodejs.org/docs/latest/api/stream.html#writable-streams) with extra `'clog'` event and `isOpen` property) to set up necessary event handlers and return `this` instance (for chaining).

```js
const mixedSource = /* some Readable */
const incomingPx = new Valve ({objectMode: true}).pipe (/* destination for incoming messages */)
const outgoingPx = new Valve ({objectMode: true}).pipe (/* destination for outgoing messages */)

const sorter = new Fitting ({objectMode: true,
  write (o, _, callback) {
    (o.isIncoming ? incomingPx : outgoingPx).write (o)
    callback ()
  }
})
.addBranch (incomingPx)
.addBranch (outgoingPx)

mixedSource.pipe (sorter)
```