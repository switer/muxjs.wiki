> http://jsperf.com/defineproperties-vs-looped-defineproperty

looped-defineProperty:

```js
for (prop in options) {
    Object.defineProperty(model, prop, {
        get: function () {
            return options[prop]
        },
        set: function (v) {
            options[props] = v
        }
    })
}
```
defineproperties:

```js
var defOpts = {}
for (prop in options) {
    defOpts[prop] = {
        get: function () {
            return options[prop]
        },
        set: function (v) {
            options[props] = v
        }
    }
}
Object.defineProperty(model, defOpts)
```

Currently (version: 2.0.4), [Muxjs](https://github.com/switer/muxjs) is using *defineProperties* for observing multiple property at once.


But `looped-defineProperty` is faster than `defineproperties` after compare, so using **looped-defineProperty** instead of **defineproperties**