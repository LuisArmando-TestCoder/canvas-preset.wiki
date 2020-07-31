# Canvas Preset wiki

## What is Canvas Preset?
Is a preset for the HTML5 Canvas API to avoid boilerplating

You could see it as an abstraction but it doesn't abstract the whole API as it provides Canvas object and the CanvasRenderingContext2D for the developer to use it whenever needed

## Why use Canvas Preset?
You **avoid boilerplating** when using the HTML5 Canvas API, your **code looks cleaner**, is **easier to write**, **easier to read**, you **don't relay on frameworks** to use it

## What is cool about it?
You provide it with an object with certain properties and it will handle the rendering.
Also, It can set the boilerplate for rotating a line, get you the frequencies of an audio context 60 times a second (depends on your page frame rate) and more... so you can focus on the logic

## Installing Canvas Preset
```bash
npm i -S canvas-preset
```
For latest version
```bash
npm i -S canvas-preset@latest
```


## Importing Canvas Preset
```JavaScript
import preset from 'canvas-preset'
```