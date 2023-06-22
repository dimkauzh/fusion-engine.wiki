## Create window
```python
window = main.window.newWindow("Example: 1", 800, 600)
```
## Start loop
```python
while main.window.running(window):

   # Your own loop things

```
## Draw square (rectangle)
```python
main.draw.drawRect(window, 100, 100, 400, 400, main.color.BLUE)
```

## Draw image
You first need to create a variable with your image and image data:
```python
image = main.image.openImage(window, main.DEBUGIMAGE, 100, 100, 400, 400)
```
main.DEBUGIMAGE is an image that is included with the engine, so you can use it freely.
Then you need to render it (In the best situation this will happen in your loop):
```python
main.image.drawImage(image)
```

## Create entity (being worked on)
```python
entity = main.body.Entity("rigid", window, 100, 100, 50, 50)
```

## Quit
```python
main.quit(window)
```