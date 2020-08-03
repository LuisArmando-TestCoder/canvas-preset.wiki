## Using 'c' and 'ctx'

```JavaScript
preset(({c, ctx}) => {
    console.log(`canvas object of ${c.id}!!`, c)
    console.log(ctx, 'and the context')
}, '#TheCanvasAPI')
```