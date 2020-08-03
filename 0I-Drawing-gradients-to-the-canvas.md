## Need an object like
```JavaScript
gradient {
    x Number                   // canvas x coord
    y Number                   // canvas y coord
    r Number > 0               // circular gradient radius
    colors []CanvasColorString // colors array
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
        r: c.width / 2,
        colors: ['#cc2b5e', '#753a88']
    }
    draw(() => {
        clear()
        render(myGradientObject).gradient()
    })
})
```