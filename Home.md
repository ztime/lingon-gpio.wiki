#  lingon-gpio

- [[MotorController Manual|motorController.md]]
- [[Sr04Controller|sr04Controller.md]]

### Tips and tricks

If you don't want to copy paste the files to every project you do , you can import it by appending
it to the sys.path

Example:

```python

import sys
sys.path.append('lingon-gpio/')
import Sr04Controller
```

I'm very new to python so i dont know if this is the right way to do it, but it works

You may also want to rename them since the names are quite long

Example:

```python
import Sr04Controller as sr04

sensor = sr04.Sr04Controller(21,25)
```

