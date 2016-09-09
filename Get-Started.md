The first step into the world of ~~gambling~~ professional trading, using the private Avanza API, involves authenticating yourself.

Note: All of the following examples will be written in ES6 style. This mostly means we'll be using [arrow functions](https://googlechrome.github.io/samples/arrows-es6/), and instead of `var` we write `const` or `let`.

```
import Avanza from 'avanza'

// Create a new client instance
const avanza = new Avanza()

// Authenticate the client
avanza.authenticate({
    username: 'draghimario',
    password: 'cashisking1337'
}).then(() => {

   // This is where you do the magic
   
})

```

Because callbacks are apparently outdated these days, this API wrapper uses promises everywhere instead. If you're unsure about how promises work, [click here](https://davidwalsh.name/promises) to read some more before continuing.