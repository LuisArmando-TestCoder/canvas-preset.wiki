# The size function

```JavaScript
preset(({size}) => {
    size()
})
```
If you don't pass arguments to the function, the canvas's size will attach the window.innerWidth and window.innerHeight values to the canvas width and height respectively

## Set a fixed size
```JavaScript
size({
    width: 400,
    height: 300
})
```

## Set a dynamic size
```JavaScript
size({
    width: () => element.clientWidth,
    height: () => element.clientHeight
})
```
If your element changes its width the window resize event it will change the size of the canvas as well