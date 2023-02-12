# Bottle [[V.0.2]](https://github.com/rigityrooahhdev/bottle/wiki/version-0.2) 
### Dollar store Flask 
### Welcome to Bottle, a poorly developed Python framework for developing web applications. 

<br>

---- 
### Install
```python
pip install bottledollarstoreflask
```
[Get Started (Enter the Docs)](https://github.com/rigityrooahhdev/bottle/wiki/docs-0.2)
<br> 

---- 

<br>

Note how un complicated it is to make an okish web app with Bottle. 
```python 
from bottle import bottle 
app = Bottle 
app.path("/", "surprisingly this will work") 
app.run("localhost", 80) 
``` 

<br> 

this code but with flask: 
```python 
from flask import Flask 
app = Flask(__name__) 
@app.route("/") 
def x(): 
    return "surprisingly this will work" 
app.run() 
``` 

<br> 

Dispite still being worse than Flask, Bottle does not require as much knowledge or complex symbols to get started with your projects. And thats the only benefit to using Bottle.