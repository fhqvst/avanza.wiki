# Socket

The private API also supports subscribing to real-time data. *Note that only* `quotes` *are supported at this moment.*
* `quotes` Self-explanatory
* `orderdepths` Coming soon
* `trades` Coming soon
* `brokertradesummary` Coming soon
* `orders` Coming soon
* `deals` Coming soon

Follow the example below to get started.

```javascript
avanza.socket.on('connect', () => {

  /**
   * 5479 is the instrumentId for Telia.
   */
  avanza.socket.subscribe('5479', ['quotes', 'brokertradesummary']);
});

avanza.socket.on('quote', data => {

  /**
   * Do something with the real-time quote data
   */
  console.info(Date.now(), 'Received quote: ', data);
});

/**
 * Authenticate as usual
 */
avanza.authenticate({
    username: 'draghimario',
    password: 'cashisking1337'
}).then(() => {

  /**
   * Initialize the socket after authentication
   */
  avanza.socket.initialize();
})
```