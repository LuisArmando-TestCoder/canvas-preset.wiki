## First you need an object like
```
txt {
    x Number                           // canvas x coord
    y Number                           // canvas y coord
    c CanvasColorString                // foreground color
    font CanvasRenderingContext2D.font // text style
    txt String                         // text to show
}
```
More about [CanvasRenderingContext2D.font](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/font)

## Use the render function
```JavaScript
render(myTextObject).txt()
```

## Example
```JavaScript
const myTextObject= {
    x: 73,
    y: 42,
    c: '#44f', // also '#44ff' | '#4444ff' | '#4444ffff' | 'rgb(68,68,255)' | 'rgba(68,68,255,1)'
    txt: 'Hello, Canvas Preset'
}

preset(({size, render}) => {
    size()
    render(myTextObject).txt()
}, '#canvasForText')
```