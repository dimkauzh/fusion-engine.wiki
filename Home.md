Welcome to the fusion-engine wiki!
Here you will find everything you would need to start with Fusion Engine!
For examples you can find them in example page, and for API look into the API page.
Because Fusion Engine is under development, this wiki won't be updated a lot or it could have some unfilled pages.

## Using it for your project

For now this engine is still in development, so to use it in your own project, you put the engine folder in the src directory into your project and access functionality using this:
```python
import os
import sys
sys.path.append(os.getcwd())
from engine import main as engine
```
And after that you need to create a object of our engine to run functions of it:
```python
main = engine.Main()
```