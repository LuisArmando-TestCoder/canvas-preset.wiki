## First you need an object like
```
arc {
    x Number                 // canvas x coord
    y Number                 // canvas y coord
    r Number                 // arc radius
    c CanvasColorString      // foreground color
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
    r: 20,
    c: '#44f', // also '#44ff' | '#4444ff' | '#4444ffff' | 'rgb(68,68,255)' | 'rgba(68,68,255,1)'
}

preset(({size, render}) => {
    size()
    render(myArcObject).arc()
}, '#canvasForArc')
```