# Project:
You can get Project data from both Scratch and ScratchDB
## Scratch:
```python
from ScraGet import ScraGet #import package
project = ScraGet.get_project() #create object
project.updateScratch(476678019) #update data
print(project.title) #print required info from data*
```

### *Data:
```python
project.id
project.title
project.description
project.instructions
project.visibility
project.public
project.commenting
project.published
project.author
project.thumbnail
project.images
project.created
project.last_modified
project.shared
project.stats
project.remix
```

## ScratchDB:
```python
from ScraGet import ScraGet #import package
project = ScraGet.get_project() #create object
project.updateScratchDB(476678019) #update data
print(project.title) #print required info from data**
```

### **Data:
```python
project.id
project.thumbnail
project.title
project.description
project.instructions
project.public
project.commenting
project.author
project.created
project.last_modified
project.shared
project.ranks
project.stats
project.remix
project.metadata
```
<br>
# Project Comments:
You can get project comments through Scratch API only.

## Scratch:
```
```