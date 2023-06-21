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

## Create entity (being worked on)
```python
entity = main.body.Entity("rigid", window, 100, 100, 50, 50)
```

## Quit
```python
main.quit(window)
```