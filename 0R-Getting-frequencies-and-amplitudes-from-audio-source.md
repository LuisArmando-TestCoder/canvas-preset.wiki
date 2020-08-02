# How to use the analyseAudio function

## Use the analyseAudio function
```JavaScript
analyzer = analyseAudio(audio)
```
Make sure you call this function after an user input, like a click or another type of event because there might be problems with [autoplay blocking for media sources](https://developers.google.com/web/updates/2017/09/autoplay-policy-changes)

## Use the analyzer to get frequencies and amplitudes
```JavaScript
analyzer.getFrequencies()
analyzer.getAmplitudes()
```
These will return a 1024 elements long array full of frequencies or amplitudes

## Getting the average
```JavaScript
analyzer.getFrequencies().average
analyzer.getAmplitudes().average
```

## Example
```JavaScript
let analyser

preset(({analyseAudio, setAudioToggle}) => {
  setAudioToggle({
    src: 'https://luisarmando-testcoder.github.io/keeper/mp3/moving.mp3'
  }, audio => {
    if (!analyser) analyser = analyseAudio(audio)
    // To avoid reasining the analyzer if it is already connected previously to a different MediaElementSourceNode
  })
})
```