## Using the draw function

```JavaScript
preset(({draw}) => {
    draw(() => {
        // rendering functions and more can go here
    }, optionalFrameRate)
})
```
This uses [requestAnimationFrame](https://developer.mozilla.org/es/docs/Web/API/Window/requestAnimationFrame) under the hood

## About optionalFrameRate
You could set it between 0 and a **maximumFrameRate** fps which by the default is 60

## About maximumFrameRate
I you want to change the default maximumFrameRate just bind and object like
```
anyConfig {
    maxFrameRate Number // your desired maximum frame rate
}
```
This also depends on the browser's implementation of **requestAnimationFrame** for the maximum frame rate

[Information about frame rates](https://developer.mozilla.org/en-US/docs/Tools/Performance/Frame_rate#:~:text=In%20general%2C%20a%20high%20and,in%20response%20to%20some%20event.)