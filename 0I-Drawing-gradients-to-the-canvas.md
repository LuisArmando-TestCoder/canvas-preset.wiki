## Need an object like
```JavaScript
gradient {
    x Number
    y Number
    radius Number > 0
    colors []CanvasColorString
}
```

## Use the render function
```JavaScript
render(myGradientObject).gradient()
```

## Example
```JavaScript

preset(({size, draw, clear, c, render}) => {
    size()
    const myGradientObject = {
        x: c.width / 2,
        y: c.height / 2,
        radius: c.width / 2,
        colors: ['#cc2b5e', '#753a88']
    }
    draw(() => {
        clear()
        render(myGradientObject).gradient()
    })
})
```