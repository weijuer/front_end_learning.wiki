过滤Emoji：

```js
var regx = /\uD83C[\uDF00-\uDFFF]|\uD83D[\uDC00-\uDE4F]/

console.log(regex.test('🙂')) // true
```