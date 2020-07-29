## How to use clear

## Use the clear function

```JavaScript
// transparent canvas clearing
clear()

// canvas clearing with color
clear('#f44')

// canvas clearing with semi-transparent color
clear('#f448')
```
## Example
```JavaScript
preset(({clear}) => {
    clear('#f44')
}, '#canvasForClearing')
```