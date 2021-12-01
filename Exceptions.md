# Catching exceptions:

You can find the full list of exceptions [here](https://github.com/Quantum-Codes/ScraGet/blob/master/ScraGet/Exceptions.py).

To catch an exception:
```python
from ScraGet import ScraGet, Exceptions #Importing the exceptions

user = ScraGet.get_user()
try: #to handle error
  user.updateScratch("Hello world! Hello? Hi.... anyone?") #this user doesn't exist. So this should throw an error
except Exceptions.UserNotFound:
  print("OH..  this user doesn't exist!!")
```
You can do the same with other exceptions. Just replace the `<the exception>` in `Exceptions.<the exception>` to catch a different error.

<br><br>

Did you get an error caused internally by ScraGet but didn't get an error from exceptions list? Make an [issue](https://github.com/Quantum-Codes/ScraGet/issues)!