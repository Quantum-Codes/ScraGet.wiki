# Studios:
You can get Studio data from only Scratch.<br>
Didn't find what you were looking for? Search [here](https://github.com/Quantum-Codes/ScraGet/wiki/Extra-studio-API)
## Scratch:
```python
from ScraGet import ScraGet #import package
studios = ScraGet.get_studio() #create object
studios.updateScratch(28380734) #update data
print(studios.title) #print required info from data*
```

### *Data:
```python
studios.id
studios.title
studios.host_id
studios.description
studios.visibility
studios.public
studios.open
studios.com_allow
studios.image
studios.created
studios.modified
studios.history
studios.stats
```

## ScratchDB:
Scratch DB doesn't support studios currently 