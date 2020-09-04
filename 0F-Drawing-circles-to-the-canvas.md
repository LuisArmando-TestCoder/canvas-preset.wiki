## Need an object like
```
arc {
    x Number
    y Number
    radious Number
    color CanvasColorString
}
```

## Use the render function
```JavaScript
render(myArcObject).arc()
```

## Example
```JavaScript
const myArcObject= {
    x: 73,
    y: 42,
    radious: 20,
    color: '#44f',
}

preset(({size, render}) => {
    size()
    render(myArcObject).arc()
}, '#canvasForArc')
```