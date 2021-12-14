# Cloud:
You can request Cloud data from Scratch API only.

## Scratch:
```python
from ScraGet import ScraGet #import the package 
data = ScraGet.get_cloud_data() #create a class
data.updateScratch("431041540",limit="10",offset="0") #update data
print(data.cloud_data) #print required info
```

### *Data:
```python
data.cloud_data #yes. That's it. 
```

## ScratchDB:
ScratchDB doesn't support/return Cloud data.