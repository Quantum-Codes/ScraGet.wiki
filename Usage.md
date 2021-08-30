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
      self.username #returns username
      self.id #returns user id
      self.pfp #returns PFP link (size:90×90)
      self.join_date #returns joining date
      self.country #returns country of user
      self.AboutMe #returns "about me" of user
      self.wiwo #returns "What Im Working On" of user
      self.status #returns whether user is Scratcher,New Scratcher or Scratch team
      self.school #returns the school ID. 
      self.country_rank #returns a dictionary of ranks in country
      self.rank #returns a dictionary of ranks in the whole Scratch website
      self.stats #returns a dictionary of statistics about followers, loves, etc
```