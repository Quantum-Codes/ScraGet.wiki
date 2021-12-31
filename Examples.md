# Example 1 (User API)

**Aim:**
Inputting a Wrongly capitalized username and converting it to correct one!
Uses [get_user class](https://github.com/Quantum-Codes/ScraGet/wiki/User-API#scratch)

**Code:**
```python
import os
os.system("pip install ScraGet") #installs this package
os.system("clear") #clears console/display

from ScraGet import ScraGet #import package
user = ScraGet.get_user() #create class

while True: #forever loop
  user.updateScratch(input("Wrongly capitalized username: ")) #ask user then get data
  print(f"Correct username: {user.username}") #print actual username
  print()
```




Run this example here https://replit.com/@QuantumCodes/ScraGet-Sample-1?v=1