# How to use setAudioToggle

## First you need an object like
```JavaScript
AudioToggler {
    toggler HTMLElement (Optional)       // Element that the event will be attached to
    triggerBy DOM Event Name (Optional)  // Event name that will trigger the play/pause audio toggle
    src path                             // Absolute or relative path to the audio file
    audio HTMLAudioElement               // Audio that will be toggled
}
```
The **toggler** property will be by default will be the **window** object
The **triggerBy** property will be by default the string event name **'click'**
If you set the **src** property this will overwrite src in the audio that you specified
If you don't set an audio source this will be created inside the **setAudioToggle** function

More about [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), [DOM Events](https://developer.mozilla.org/en-US/docs/Web/Events), [HTMLAudioElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement), [absolute and relative paths](https://en.wikipedia.org/wiki/Path_(computing)#Absolute_and_relative_paths) and [window](https://developer.mozilla.org/en-US/docs/Web/API/Window)

## Using the setAudioToggle function
```JavaScript
setAudioToggle({
    toggler: playButton,
    src: 'https://luisarmando-testcoder.github.io/keeper/mp3/moving.mp3'
}, audio => {
    console.log(audio.src)
})
```
