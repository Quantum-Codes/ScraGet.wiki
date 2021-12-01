# Catching exceptions:

You can find the full list of exceptions <link here>.

To catch am exception:
```python
from ScraGet import ScraGet, Exceptions #Importing the exceptions

user = ScraGet.get_user()
try: #to handle error
  user.updateScratch("Hello world! Hello? Hi.... anyone?") #this user doesn't exist. So this should throw an error
except Exceptions.UserNotFound:
  print("OH..  this user doesn't exist!!")
```