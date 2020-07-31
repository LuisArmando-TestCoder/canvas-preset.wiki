## Use the setFullScreen function
```JavaScript
setFullScreen({
    element,
    triggerBy = 'click',
    callback,
    wrapper
})
```

## About element
The **element** property has to be a [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), so it listens to the event provided by the **triggerBy** property

## About triggerBy
Is the event that will trigger the full screen. If it is not set 'click' will be used

## About callback
The **callback** property is **optional**. It will trigger every time the **triggerBy** event gets triggered on **element**. It will receive two parameters
1. The first one tells if fullscreen is available for your browser
```JavaScript
document.isFullScreen || document.webkitIsFullScreen || document.mozIsFullScreen
```
2. The second one is the **element** event

## About wrapper
The **wrapper** property is the element that will receive the fullscreen, it could be the wrapper of a canvas or something else