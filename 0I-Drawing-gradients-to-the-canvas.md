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
const myGradientObject= {
    x: 100,
    y: 200,
    r: 350,
    colors: ['#cc2b5e', '#753a88']
}

preset(({size, render}) => {
    size()
    render(myGradientObject).gradient()
}, '#canvasForGradient')
```