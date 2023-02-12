# Bottle Version 0.2 Docs [UNFINISHED]

### **Setting Up Your Project**

<br>

#### Installation:
```
pip install bottledollarstoreflask
```

<br>

#### File Structure:
```
myproject/
├─ pages/
│  ├─ index.html
├─ app.py
```
##### This is the file structure you will want because the `renderPage()` function searches for HTML documents in a `pages` folder.

<br>

#### Beginning Your Application:
##### Enter your `app.py` file and import Bottle.
```python
from bottledollarstoreflask import Bottle
```
