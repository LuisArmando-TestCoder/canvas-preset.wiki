### Need an object like
```
rect {
    x Number
    y Number
    width Number
    height Number
    color CanvasColorString
    rotation RotationDegreeNumber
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
    width: 144,
    height: 128,
    color: '#44f',
    rotation: 45
}

preset(({size, render}) => {
    size()
    render(mySquareObject).rect()
}, '#canvasForSquare')
```