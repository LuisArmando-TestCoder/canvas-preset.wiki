## Need an object like
```
txt {
    x Number                           // canvas x coord
    y Number                           // canvas y coord
    c CanvasColorString                // foreground color
    font CanvasRenderingContext2D.font // text style
    text String                         // text to show
}
```
More about [CanvasRenderingContext2D.font](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/font)

## Use the render function
```JavaScript
render(myTextObject).text()
```

## Example
```JavaScript
const myTextObject= {
    x: 73,
    y: 42,
    font: '10px monospace',
    color: '#44f',
    text: 'Hello, Canvas Preset'
}

preset(({size, render}) => {
    size()
    render(myTextObject).text()
}, '#canvasForText')
```