## How to use renderGroup

## First you need an array like
```
Array [
    homogeneousShape // it can be any of these shape types rect | img | txt | arc | lines
]
```

## Use the renderGroup function
```JavaScript
renderGroup(
    shapeType,
    homogeneousShapes,
    beforeRenderCallback,
    AfterRenderCallback
)
```
'Before' and 'after' render callbacks both receive the current object that iterator it is iterating trough and its index in the group (perfect for updating the shape before and/or after its rendering)

## Example
```JavaScript
const mySquareObjectGroup = [{
    x: 0,
    y: 2,
    w: 50,
    h: 50,
    c: '#44f',
    rot: 5
}, {
    x: 100,
    y: 20,
    w: 150,
    h: 20,
    c: '#f44',
    rot: 275
}]

const updateSquare = (object, index) => {
    object.x += 2 * (index + 1)
    object.rot++
}

preset(({size, render}) => {
    size()
    renderGroup(
        'rect',
        mySquareObjectGroup,
        updateSquare,
        bounceSquare
    )
}, '#canvasForSquareGroup')
```