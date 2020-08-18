### Need an object like
```
rect {
    x Number                 // canvas x coord
    y Number                 // canvas y coord
    w Number                 // rectangle width
    h Number                 // rectangle height
    c CanvasColorString      // foreground color
    rot RotationDegreeNumber // rectangle rotation
}
```

## Use the render function
```JavaScript
render(mySquareObject).rect()
```

## Example
```JavaScript
const mySquareObject = {
    x: 73,
    y: 42,
    w: 144,
    h: 128,
    c: '#44f',
    rot: 45
}

preset(({size, render}) => {
    size()
    render(mySquareObject).rect()
}, '#canvasForSquare')
```