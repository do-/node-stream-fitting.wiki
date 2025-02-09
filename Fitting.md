`Fitting` is an extension to the standard [Readable](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) stream designed to build [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) like proxies splitting incoming data by multiple destinations. 

The sole added method here is `addBranch (writable)`: accepting a [Valve](https://github.com/do-/node-stream-fitting/wiki/Valve) instance (or some other [Writable](https://nodejs.org/docs/latest/api/stream.html#writable-streams) with extra `'clog'` event and `isOpen` property) to set up necessary event handlers and return `this` instance (for chaining).

```
const incoming = new Valve ({objectMode: true}).pipe (/* some destination */)
const outgoing = new Valve ({objectMode: true}).pipe (/* another destination */)

const hub = new Fitting ({objectMode: true,
  write (o, _, callback) {
    (o.isIncoming ? incoming : outgoing).write (o)
    callback ()
  }
})
.addBranch (incoming)
.addBranch (outgoing)
```