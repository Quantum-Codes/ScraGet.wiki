# Cloud:
You can request Cloud data from Scratch API only.

## Scratch:
```python
from ScraGet import ScraGet #import the package 
cloud_data = ScraGet.get_cloud_data() #create a class
cloud_data.updateScratch("431041540",limit="10",offset="0") #update data
print(cloud_data.recent) #print required info
```