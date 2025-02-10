`stream-fitting` is an npm module for branching stream pipelines: connecting one source to many destinations, while keeping the memory footprint limited. It features two classes:

* [`Valve`](https://github.com/do-/node-stream-fitting/wiki/Valve) extending [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) with an extra `'clog'` event and `isOpen` property;
* [`Fitting`](https://github.com/do-/node-stream-fitting/wiki/Fitting) extending [`Readable`](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) with `addBranch` method for registering `Valve`s as output destinations.

In the following example, a `Fitting` is built to sort mixed incoming data by two outgoing streams: one for classified messages, another for the rest.

```js
const {Fitting} = require ('stream-fitting')

const mixedSrc =      // ... a Readable source of messages
const classifiedDst = // ... some Writable for classified ones
const generalDst =    // ... another Writable for the rest

const sorter = new Fitting ({objectMode: true,
  write (o, _, callback) {
    (o.isClassified ? classifiedDst : generalDst).write (o)
    callback ()
  }
})
.addBranch (classifiedDst)
.addBranch (generalDst)

mixedSrc.pipe (sorter)
```

What `Fitting` does that standard `Writable` doesn't is controlling the [back pressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams).

Each time `classifiedDst.write` or `generalDst.write` returns `false`, the `mixedSrc` will be [`pause`](https://nodejs.org/docs/latest/api/stream.html#readablepause)d until both outgoing branches properly [`drain`](https://nodejs.org/docs/latest/api/stream.html#event-drain)ed. This works as for standard [.pipe ()](https://nodejs.org/docs/latest/api/stream.html#readablepipedestination-options), but with multiple destination streams accessible via arbitrary `write ()` calls.