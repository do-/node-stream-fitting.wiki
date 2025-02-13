`stream-fitting` is an [npm](https://www.npmjs.com/package/npm) module for building branched stream pipelines.

# Synopsis
In the following example, a `Fitting` is built to sort mixed incoming data by two outgoing streams: one for classified messages, another for the rest.

```js
const {Fitting} = require ('stream-fitting')

// Basic Usage ================================================

const mixedIn =       // ... a Readable source of messages

const classifiedOut = // ... some Writable for classified ones
const generalOut =    // ... another Writable for the rest

const sorter = new Fitting ({objectMode: true,
  write (o, _, callback) {
    (o.isClassified ? classifiedOut : generalOut).write (o)
    callback ()
  }
})
.weld (classifiedOut)  // observe for clog/drain, end on close
.weld (generalOut)     // this one too

mixedIn.pipe (sorter)

// Lower Level ===============================================

const {CLOG, makeReportClogging} = require ('stream-fitting')

const myWritable = // ...some Writable

makeReportClogging (myWritable)
  .on ('clog',  () => {/* custom pause */})
  .on ('drain', () => {/* custom resume */})

if (myWritable [CLOGGED]) {
  // wait until drained, or even abort processing
}
else {
  myWritable.write (moreData)
}

```

# Rationale

In some applications, an input data stream is mapped to several output ones, to be processed in parallel. Then you need a [`Transform`](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) like object with the ability to feed multiple output streams.

One approach here is to implement a [`Writable`](https://nodejs.org/docs/latest/api/stream.html#writable-streams) which custom `_write ()` writes to two or more different `Writable`s, some of which may happen to be [`PassThrough`](https://nodejs.org/docs/latest/api/stream.html#class-streampassthrough) instances in case when the [`Readable`](https://nodejs.org/docs/latest/api/stream.html#readable-streams) interface is required by data receivers.

But here comes the [back pressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams) problem: to avoid memory leaks, you need to check the [write ()](https://nodejs.org/docs/latest/api/stream.html#writablewritechunk-encoding-callback) return value and stop the data processing until the [`'drain'`](https://nodejs.org/docs/latest/api/stream.html#event-drain) event lets you start it over. With standard [pipelines](https://nodejs.org/docs/latest/api/stream.html#streampipelinesource-transforms-destination-options), this is done automatically, but, alas, they are one dimensional, without any branching.

To cope with this issue, the `'stream-fitting'` module lets the developer:
* extend any existing `Writable` so it emits `'clog'` events in case when `write()` returns `false` (which complements standard `'drain'`);
* install all necessary handlers to invoke [`pause ()`](https://nodejs.org/docs/latest/api/stream.html#readablepause) / [`resume ()`](https://nodejs.org/docs/latest/api/stream.html#readableresume) automatically.

# Description

The `Fitting` class provided by this library address the issue described above. It extends the standard [`Writable`](https://nodejs.org/docs/latest/api/stream.html#writable-streams) with the `weld` method which accepts a `Writable` and registers it as an output destination.

Each time `classifiedOut.write()` or `generalOut.write()` returns `false`, the `mixedIn` will be [`pause`](https://nodejs.org/docs/latest/api/stream.html#readablepause)d until both outgoing branches properly [`drain`](https://nodejs.org/docs/latest/api/stream.html#event-drain)ed. 

This works as for standard [.pipe ()](https://nodejs.org/docs/latest/api/stream.html#readablepipedestination-options), but with multiple destination streams accessible via arbitrary `write ()` calls.

# Details
Executing `.weld (branch)` replaces the original [`branch.write ()`](https://nodejs.org/docs/latest/api/stream.html#writablewritechunk-encoding-callback) method with a wrapper and installs some event handlers.

The wrapped `branch.write ()` maintains the additional `branch [Fitting.CLOG]` boolean flag:
* initially `false`;
* it becomes `true` when the original `.write ()` returns `false` (i. e. an overflow occurs);
* and is reset to `false` on `'drain'`.