# Bottle Version 0.2 Docs [UNFINISHED]

### **Setting Up Your Project**

<br>

#### Installation:
```
pip install bottledollarstoreflask
```

<br>

#### File Structure:
##### This is the file structure you will want because the `renderPage()` function (really useful) only searches for HTML documents in a `pages` folder.

```
root/
├─ pages/
│  ├─ index.html
├─ app.py
```

<br>

#### Beginning Your Application:
##### Enter your `app.py` file and import Bottle.
```python
from bottledollarstoreflask import Bottle
```
##### Then, define your `app` variable and use the `run()` function.
```python
app = Bottle

app.run()
```
##### Between the `app` variable and `run()` function is where your other code will go. So lets look at what stuff goes there.

<br>

###### In Bottle, web pages are displayed in your web app with "paths", which is basically a class object that contains a _path_ (URL path) and some HTML content.
###### _**Ex:**_
```python
app.path("/", "<h1>aUUUGGHHH</h1>")
```
###### If it isnt obvious, the path is `"/"` and the content is that HTML code. This would make it so when you go to `http://localhost:80/`, it would say  aAUUUGGHGHH on the screen. Note that the URL path can be anything you want as long as it starts with `/`.

<br> 

###### Hol up that theres no way in hell im typing out a whole html document in one string. This is where the `renderPage()` function comes in. We mentioned earlier that all of your HTML pages need to be in a "pages" folder, since this function specifically searches for files in that folder.
###### _**Ex:**_
```python
app.path("/", app.renderPage("index.html"))
```
###### Thats pretty much it other than the temporary storage for post requests. To get the stored data use `app.storage`.
###### Good luck cause this framework is ass.
