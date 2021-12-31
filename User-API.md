# User:
You can get User data from both Scratch and ScratchDB
## Scratch:
```python
from ScraGet import ScraGet #import package
user = ScraGet.get_user() #create object
user.updateScratch("griffpatch") #update data
print(user.id) #print required info from data*
```

### *Data:
```
user.username #returns username 
user.id #returns user id
user.join_date #returns joindate
user.scratchteam #returns if scratchteam or not.(true or false)
user.profile_stats #returns a dictionary of user info
user.profile_id #returns some ID? I honestly don't know.. create a discussion and inform me
user.pfp #returns a 90×90 sized image
user.country #returns country of user
user.AboutMe # about me of user
user.wiwo # what I'm working on of user
```

## ScratchDB:
```python
from ScraGet import ScraGet #import package
user = ScraGet.get_user() #create object
user.updateScratchDB("griffpatch") #update data
print(user.id) #print required info from data**
```

### **Data:
```python
user.username #returns username
user.id #returns user id
user.pfp #returns PFP link (size:90×90)
user.join_date #returns joining date
user.country #returns country of user
user.AboutMe #returns "about me" of user
user.wiwo #returns "What Im Working On" of user
user.status #returns whether user is Scratcher,New Scratcher or Scratch team
user.school #returns the school ID. 
user.country_rank #returns a dictionary of ranks in country
user.rank #returns a dictionary of ranks in the whole Scratch website
user.stats #returns a dictionary of statistics about followers, loves, etc

```

# User Extra:
Only provided by Scratch.<br>

## Scratch:
```python
from ScraGet import ScraGet #import package
user_extras = ScraGet.get_user_extra() #create object
user_extras.get_profile("griffpatch") #update data for profile
user_extras.get_followers("Ankit_Anmol") #gets followers(takes many APi calls. So it's slow)
user_extras.get_messages("Scratch") #gets message notification count
print(user_extras.messages, user_extras.follower_count) #print required info from data*
```
### *Data:
#### For `user_extras.get_messages("griffpatch")`
```python
user_extras.messages_response_time
user_extras.messages_response_object #raw response object
user_extras.messages_status_code
user_extras.messages
```
#### For `user_extras.get_profile("griffpatch")`
```python
user_extras.profile_status_code
user_extras.profile_response_time
user_extras.profile_response_object #raw response object

user_extras.label_name
user_extras.featured_project_data #raw data... better not use this lol
user_extras.featured_project_id
user_extras.creator_id
user_extras.user
user_extras.creator
user_extras.change_time
user_extras.featured_project_label_id
user_extras.title
user_extras.thumbnail
user_extras.pfp
user_extras.id
```
#### For `user_extras.get_followers("Ankit_Anmol")`
```python
user_extras.followers_response_object #list of raw response objects
user_extras.followers #list of followers (with people who unfollowed)
user_extras.follower_count #Number of followers (includes unfollowers too)
```
#### For `user_extras.check_username("me")`
```python
user_extras.user_response_object
user_extras.user_response_time
user_extras.user_status_code

user_extras.username #username 
user_extras.valid #Whether username is valid or not
user_extras.taken #whether it's taken or not 

```
<br>
<hr style="border:2px solid gray"> </hr>
<br>

# Example (User API)

**Aim:**
Inputting a Wrongly capitalized username and converting it to correct one!
Uses [get_user class](https://github.com/Quantum-Codes/ScraGet/wiki/User-API#scratch).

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