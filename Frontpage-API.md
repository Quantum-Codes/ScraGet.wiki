# User:
You can get User data from both Scratch and ScratchDB
## Scratch:
```python
from ScraGet import ScraGet #import package
user = ScraGet.get_frontpage() #create object
user.updateScratch() #update data. NO ARGUEMENT GOES IN THE FUNCTION
print(frontpage.top_loved) #print required info from data*
```

### *Data:
```python
frontpage.new_projects
frontpage.top_remixed
frontpage.design_studio
frontpage.curated_projects
frontpage.featured_studios
frontpage.top_loved
frontpage.featured_projects
```

## ScratchDB:
ScratchDB doesn't support website frontpage API currently...