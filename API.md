## Create window:
```python
window = main.window.newWindow("Example: 1", 800, 600)
```
## Start loop:
```python
while main.window.running:

   # Your own loop things
    
    main.window.refresh(window)
```
## Draw square (rectangle):
```python
main.draw.drawRect(window, 100, 100, 400, 400, main.color.BLUE)
```

## Create entity (Work in progess, I don't know if it will work):
```python
entity = main.body.Entity("rigid", window, 100, 100, 50, 50)
```