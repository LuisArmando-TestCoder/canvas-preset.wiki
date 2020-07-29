# Using the Canvas-Preset rect interface

## First you need an object like
```
rect {
    x Number                 // canvas x coord
    y Number                 // canvas y coord
    w Number                 // rectangle width
    h Number                 // rectangle height
    c CanvasColorString      // rectangle color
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
    c: '#44f', // also '#44ff' | '#4444ff' | '#4444ffff' | 'rgb(68,68,255)' | 'rgba(68,68,255,1)'
    rot: 45
}

preset(({size, render}) => {
    size()
    render(mySquareObject).rect()
}, '#canvasForSquare')
```