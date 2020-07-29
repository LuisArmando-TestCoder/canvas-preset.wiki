# How to start using Canvas Preset

## Initializing the canvas
```HTML
<canvas id="theOptionalId"></canvas>
```
As the canvas element id says, it is optional, if you don't use it the preset function will grab the element with the 'canvas' selector as its canvas

```JavaScript
preset(presetObject => {
    // this is it?
}, '#theOptionalId')
```

## Functions that presetObject provides
```JavaScript
presetObject {
    c,
    ctx,
    size,
    clear,
    draw,
    render,
    renderGroup,
    random,
    get2DVerticesDistance,
    analyseAudio,
    onMouseMove,
    setFullScreen,
    speech,
    getDistanceBetween
}
```