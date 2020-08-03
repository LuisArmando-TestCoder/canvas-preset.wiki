# How to use onMouseMove

## Using the onMouseMove function
```JavaScript
onMouseMove(optionalCallback)
```
Once this function gets called **window.mousePosition** gets created so it will be updated with each mouse movement

## About OptionalCallback
```JavaScript
function optionalCallback(windowEvent) {
    // this triggers every time the 'mousemove' event triggers on window
}
```

## Using the window.mousePosition with the mouse function
```JavaScript
mouse() // returns window.mousePosition
```