# Using onMouseMove
## Call the onMouseMove function
```
onMouseMove(optionalCallback)
```
The optionalCallback argument receives the event object of the mousemove window listener

Once you call onMouseMove, a **window.mousePosition** object that receives the x and y coordinates of the mouse position will be created and updated on the mouse movement

Also, **presetObject** will have a **mouse** function that once invoked will retrieve **window.mousePosition**