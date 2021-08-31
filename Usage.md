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
user.username = info["username"]
user.id = info["id"]
user.join_date = info["history"]["joined"]
user.scratchteam = info["scratchteam"]
user.profile_stats = info["profile"]
user.profile_id = info["profile"]["id"]
user.pfp = info["profile"]["images"]["90x90"]
user.country = info["profile"]["country"]
user.AboutMe = info["profile"]["bio"]
user.wiwo = info["profile"]["status"]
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