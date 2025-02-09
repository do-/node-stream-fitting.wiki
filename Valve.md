`Valve` is a slightly strengthened extension to the standard [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) proxy stream.

While `PassThrough` allows [writing](https://nodejs.org/docs/latest/api/stream.html#writablewritechunk-encoding-callback) data at any rate whether the [`writableHighWaterMark`](https://nodejs.org/docs/latest/api/stream.html#writablewritablehighwatermark) is still kept above or completely overflown, `Valve` offers the [`write`](https://nodejs.org/docs/latest/api/stream.html#writablewritechunk-encoding-callback) method with slightly altered semantics:

* the first time the original `write` returns `false` (i. e. overflow occurs), the `Valve` instance emits the extra `'clog'` event;
* once `'clog'`ged, the `Valve` instance refuses to `write` any more (throws errors) until [`drain`](https://nodejs.org/docs/latest/api/stream.html#event-drain)ed.

The `.write ()` availability is exposed by the `isOpen` property: initially `true`, but `false` from each `'clog'` to the next `'drain'`.

Otherwise, it's the same standard `PassThrough`.

```js
const {Valve} = require ('stream-fitting')
const destination = new Valve ({
  objectMode: true,
//  highWaterMark: 10,
// ...any other PassThrough options
})

const source = // some Readable

destination.on ('clog', () => source.pause ())

if (destination.isOpen) source.pipe (destination)
```

The above synopsys just illustrates the API and doesn't have any practical sense: the standard `.pipe ()` solves the back pressure problem transparently, behind the scenes.