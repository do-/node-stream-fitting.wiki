`Fitting` is an extension to the standard [Readable](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) stream designed to build [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) like proxies splitting incoming data by multiple destinations. 

The sole added method here is `addBranch (writable)`: accepting a [Valve](https://github.com/do-/node-stream-fitting/wiki/Valve) instance (or some other [Writable](https://nodejs.org/docs/latest/api/stream.html#writable-streams) with extra `'clog'` event and `isOpen` property) to set up necessary event handlers and return `this` instance (for chaining).

In the following example, a `Fitting` is built to sort mixed incoming data by two outgoing streams: one for classified messages, another for the rest.

```js
const mixedSource = /* some Readable */

const classifiedProxy = new Valve ({objectMode: true}).pipe (/* destination for classified messages */)
const generalProxy = new Valve ({objectMode: true}).pipe (/* destination for non-classified messages */)

const sorter = new Fitting ({objectMode: true,
  write (o, _, callback) {
    (o.isClassified ? classifiedProxy : generalProxy).write (o)
    callback ()
  }
})
.addBranch (classifiedProxy)
.addBranch (generalProxy)

mixedSource.pipe (sorter)
```

What `Fitting` + `Valve` do that standard `Writable` + `PassThrough` don't is controlling the back pressure.

Each time `classifiedProxy.write` or `generalProxy.write` returns `false`, the `mixedSource` will be [`pause`](https://nodejs.org/docs/latest/api/stream.html#readablepause)d until both outgoing branches properly [`drain`](https://nodejs.org/docs/latest/api/stream.html#event-drain)ed. This works as for standard [.pipe ()](https://nodejs.org/docs/latest/api/stream.html#readablepipedestination-options), but with multiple destination streams accessible via arbitrary `write ()` calls.