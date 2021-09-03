# Post:
You can get User data from only ScratchDB
## Scratch:
Scratch API doesnt support posts :/ (feels weird while writing this line lol)
BTW Scratch does have Post API that **only returns BBcode of post**. ScraGet will soon have feature to request it(somebody, make a PR lol)

## ScratchDB:
```python
from ScraGet import ScraGet #import package
post = ScraGet.get_post() #create object
post.updateScratchDB(pkkkkk) #update data
print(post.id) #print required info from data**
```

### **Data:
```python

```

# Topic:
You can get User data from ONLY ScratchDB
## Scratch:
I think i clearly explained it above...

## ScratchDB:
```python
from ScraGet import ScraGet #import package
topic = ScraGet.get_topic() #create object
topic.updateScratchDB("griffpatch") #update data
print(topic.id) #print required info from data**
```

### **Data:
```python

```