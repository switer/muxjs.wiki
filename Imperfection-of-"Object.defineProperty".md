Your can't set value to an unobserved property directly using "=" operator. Look at the case:
```js
var mux = new Mux({
    deep: true
    props: function () {
        return {
            wiki: {
                title: 'muxjs'
            }
        }
    }
})

mux.$watch('wiki.title', function (next, pre) {
    next // --> "mux.js"
    pre // --> "muxjs"
})
mux.wiki.title = "mux.js"
```

Then append a new property to **wiki** object:

```js
mux.$watch('wiki.content', function (next, pre) {
    // this callback will not be invoked
})
mux.wiki.content = 'doc of mux.js'
```

Resolve with *$set()*: 
```js
mux.$watch('wiki.content', function (next, pre) {
    next // --> "mux.js"
    pre // --> "muxjs"
})
mux.wiki.content = 'doc of mux.js'
```