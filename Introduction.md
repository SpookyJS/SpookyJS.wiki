SpookyJS makes it possible to drive CasperJS suites from Node.js. At a high
level, Spooky accomplishes this by spawning Casper as a child process and
controlling it via RPC.

Specifically, each Spooky instance spawns a child Casper process that runs a
[bootstrap
script](https://github.com/WaterfallEngineering/SpookyJS/blob/master/lib/bootstrap.js).
The bootstrap script sets up a JSON-RPC server that listens for commands from
the parent Spooky instance over a *transport* (either HTTP or stdin). The script
also sets up a JSON-RPC client that sends events to the parent Spooky instance
via stdout.

# JavaScript Environments

The tricky part of this arrangement is that there are now *three* distinct
JavaScript environments to consider: Spooky (Node.js), Casper (PhantomJS), and
the web page under test.

```javascript
spooky.start('http://example.com/the-page.html');

spooky.then(function () {
  // this function runs in Casper's environment
});

spooky.thenEvaluate(function () {
  // this function runs in the page's environment
})

// this function (and the three spooky calls above) runs in Spooky's environment
spooky.run();
```

The Node.js, PhantomJS, and web page environments are isolated from one another.
It is not possible to reference values in one environment another.

```javascript
var x = 'spooky';
spooky.start('http://example.com/the-page.html');

spooky.then(function () {
  var y = 'casper';
  console.log('x:', x); // -> x: undefined
});

spooky.thenEvaluate(function () {
  console.log('x:', x); // -> x: undefined
  console.log('y:', y); // -> y: undefined
});

spooky.run();
```

However, it *is* possible to *copy* values from one environment to another -
provided the value can be serialized to JSON.

```javascript
var x = 'spooky';
spooky.start('http://example.com/the-page.html');

// spooky.then accepts a function tuple
spooky.then([{
  x: x
}, function () {
  console.log('x:', x); // -> x: spooky
}]);

// spooky.thenEvaluate accepts an options argument (just like Casper)
spooky.thenEvaluate(function (x) {
  console.log('x:', x); // -> x: spooky
}, {
  x: x
});

spooky.then([{
  x: x
}, function () {
  var y = 'casper';
  var z = this.evaluate(function (x, y) {
    console.log('x:', x); // -> x: spooky
    console.log('y:', y); // -> y: casper

    return 'the-page.html';
  }, {
    x: x,
    y: y
  });

  console.log('z:', z); // -> x: the-page.html
}]);

spooky.run();
```
