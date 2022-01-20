Will be released in 0.2.4

# Studio Extra:
Only provided by Scratch.<br>
Didn't find what you were looking for? Search [here](https://github.com/Quantum-Codes/ScraGet/wiki/Studio-API). Still didn't get it? Make an [Issue](https://github.com/Quantum-Codes/ScraGet/issues) suggesting it.

## Scratch:
<!-- #user_extras.get_followers("Ankit_Anmol") #gets followers(takes many APi calls. So it's slow) -->
```python
from ScraGet import ScraGet #import package
studio_extras = ScraGet.studio_extras() #create object
studio_extras.get_projects(30909939,offset=0) #gets a list of projects the user made
studio_extras.get_comments(30909939,count=2) #gets a list of comments of the studio 
print(studio_extras.project_count, studio_extras.follower_count) #print required info from data*
```
### *Data:
#### For `studio_extras.get_comments(30909939, count=1)`
```python
studio_extras.comments_response_object #raw response object
studio_extras.comments #list of comments
```
#### For `studio_extras.get_projects(30909939, offset=0)`
```python
studio_extras.projects_response_object #raw response object
studio_extras.projects #list of projects
studio_extras.project_count #no of projects
```