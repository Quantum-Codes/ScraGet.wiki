Welcome to the ScraGet wiki!<br>
Here is a detailed guide to help you use this package!<br>
**ONLY project, user and Studio pages are complete..**
**user page still needs more editing but currentlyis well documented**

# Install and upgrade

## Installation: (in terminal)
```
pip install ScraGet
```
## Installation: (in program)
```python
import os
os.system("pip install ScraGet")
```
## To upgrade: (in terminal)
Upgrading installs the latest version.
```
pip install --upgrade ScraGet
```
## To upgrade: (in program)
Upgrading installs the latest version.
```python
import os
os.system("pip install --upgrade ScraGet")
```

# Common data:
Some pieces of information are common to all classes(user,project,etc).<br>
**object** here is a _class_
```
object.status_code #returns https status codes. (This library only uses https lol)
object.response_time #returns request time from API (coming soon)
```