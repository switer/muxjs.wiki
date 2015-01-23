Your can't set value to an unobserved property directly using "=" operator. Because it can't observe a not exist
property of an object using **Object.defineProperty**.
Look at the case:
```js
var mux = new Mux({
    deep: true,
    props: {
        wiki: {
            title: 'muxjs'
        }
    }
})

mux.$watch('wiki.title', function (next, pre) {
    next // --> "mux.js"
    pre // --> "muxjs"
})
mux.$set('wiki.title', 'mux.js')
```

Then append a new property to **wiki** object:

```js
mux.$watch('wiki.content', function (next, pre) {
    // this callback will not be invoked
})
mux.wiki.content = 'doc of mux.js'
```

Resolve with **$set()**: 
```js
mux.$watch('wiki.content', function (next, pre) {
    next // --> "mux.js"
    pre // --> "muxjs"
})
mux.wiki.content = 'doc of mux.js'
```