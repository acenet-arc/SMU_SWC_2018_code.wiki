This is how you save a figure to a file with matplotlib:

```bash
$ python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
```
```python
import matplotlib.pyplot
matplotlib.pyplot.figure()
<Figure size 640x480 with 0 Axes>
matplotlib.pyplot.plot([1,2,3],[1,2,3])
[<matplotlib.lines.Line2D object at 0x000002262B473358>]
matplotlib.pyplot.savefig('test.png')
```

Turn off nano syntax highlighting put the following in '~/.nanorc'
```bash
syntax "disabled" ".*"
color white "^$"
```
