Welcome to the ScraGet wiki!<br>
Here is a detailed guide to help you use this package!<br>
```⚠️The wiki is only to be referred for the latest version. Old versions wiki doesn't exist⚠️```
# Install and upgrade

## Installation: (in terminal)
```bash
pip install ScraGet
pip3 install ScraGet #Use this instead for MacOS. Also don't write anything beyond "ScraGet" word in command
```
## Installation: (in program)
```python
import os
os.system("pip install ScraGet")
os.system("pip3 install ScraGet") #For MacOS
```
## To upgrade: (in terminal)
Upgrading installs the latest version.
```bash
pip install --upgrade ScraGet
pip3 install --upgrade ScraGet #Use this instead for MacOS. Also don't write anything beyond "ScraGet" word in command
```
## To upgrade: (in program)
Upgrading installs the latest version.
```python
import os
os.system("pip install --upgrade ScraGet")
os.system("pip3 install --upgrade ScraGet") #for MacOS
```

# Common data:
Some pieces of information are common to all classes(user,project,etc).<br>
**object** here is a _class_. <br>
The common data is not applicable for [users_extra](https://github.com/Quantum-Codes/ScraGet/wiki/User-API#user-extra)
```
object.status_code #returns https status codes. (This library only uses https lol)
object.response_time #returns request time from API
object.response_object #returns the while response object
```

### look at the sidebar on right to read usage and other stuff