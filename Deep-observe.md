### Deep obseve *Object*:
Use "deep" option, will observe prop of the instance recursively.
```js
var mux = new Mux({
    deep: true,
    person: {
        info: {name:"switer", email: "guankaishe@gmail.com"}
    }
})
```
So it can set value to sub-property object by "=" operation directly:
```js
mux.$watch('person.info.name', function (next, pre) {
    next // --> guankaishe
})
mux.person.info.name = 'guankaishe'
```
