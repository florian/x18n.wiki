# `t.noConflict()`

`t` has a `noConflict` method, so you can use it together with other libraries that define `window.t` like [t.js](https://github.com/jasonmoo/t.js).

Calling `t.noConflict` restores the old `window.t` and returns the `x18n.t` method.

```js
var tr = t.noConflict();
```

You can also use `x18n.t`.