## Need an object like
```
img {
    x Number                 // canvas x coord
    y Number                 // canvas y coord
    w Number                 // rectangle width
    h Number                 // rectangle height
    c CanvasColorString      // foreground color
    rot RotationDegreeNumber // rectangle rotation
    img HTMLImageElement     // image
}
```
More about [HTMLImageElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement)

## Use the render function
```JavaScript
render(myImageObject).img()
```

## Example
```JavaScript
const myImage = new Image(36, 36)
myImage.src = 'picture.jpg'

const myImageObject = {
    x: 73,
    y: 42,
    w: 144,
    h: 128,
    c: '#44f',
    rot: 45,
    img: myImage 
}

preset(({size, render}) => {
    size()
    render(myImageObject).img()
}, '#canvasForImage')
```
If the image is not specified this will behave like a regular rect object