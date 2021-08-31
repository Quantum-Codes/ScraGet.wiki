# User:
You can get User data from both Scratch and ScratchDB
## Scratch:
```python
from ScraGet import ScraGet #import package
project = ScraGet.get_project() #create object
project.updateScratch(476678019) #update data
print(project.title) #print required info from data*
```

### *Data:
```python
```

## ScratchDB:
```python
from ScraGet import ScraGet #import package
project = ScraGet.get_project() #create object
project.updateScratchDB("griffpatch") #update data
print(project.title) #print required info from data**
```

### **Data:
```python

```