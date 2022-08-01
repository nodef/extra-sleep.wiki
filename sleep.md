Sleep for specified time (async).

> Alternatives: [sleep], [sleepSync].

<br>

```javascript
function sleep(ms)
// ms: time in milliseconds
```

<br>

```javascript
const {sleep} = require('extra-sleep');


async function main() {
  console.log('Turn on Alarm');
  // → Turn on Alarm

  await sleep(1000);
  console.log('Turn on Shower');
  // → Turn on Shower (after 1s)
}
```

<br>
<br>


## References

- [Sleep (Unix): Wikipedia](https://en.wikipedia.org/wiki/Sleep_(Unix))
- [sleep package by Erik Dubbelboer](https://www.npmjs.com/package/sleep)
- [Atomics.wait(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Atomics/wait)


[sleep]: https://github.com/nodef/extra-sleep/wiki/sleep
[sleepSync]: https://github.com/nodef/extra-sleep/wiki/sleepSync
