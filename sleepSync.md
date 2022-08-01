Sleep for specified time.

> Alternatives: [sleep], [sleepSync].

<br>

```javascript
function sleepSync(ms)
// ms: time in milliseconds
```

<br>

```javascript
const {sleepSync} = require('extra-sleep');


console.log('Turn on Alarm');
// → Turn on Alarm

sleepSync(1000);
console.log('Turn on Shower');
// → Turn on Shower (after 1s)
```

<br>
<br>


## References

- [Sleep (Unix): Wikipedia](https://en.wikipedia.org/wiki/Sleep_(Unix))
- [setTimeout(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout)


[sleepSync]: https://github.com/nodef/extra-sleep/wiki/sleepSync
[sleep]: https://github.com/nodef/extra-sleep/wiki/sleep
