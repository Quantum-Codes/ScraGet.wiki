Will be released in 0.2.4

# Studio Extra:
Only provided by Scratch.<br>
Didn't find what you were looking for? Search [here](https://github.com/Quantum-Codes/ScraGet/wiki/Studio-API). Still didn't get it? Make an [Issue](https://github.com/Quantum-Codes/ScraGet/issues) suggesting it.

## Scratch:
```python
from ScraGet import ScraGet #import package
user_extras = ScraGet.studio_extras() #create object
user_extras.get_profile("griffpatch") #update data for profile
user_extras.get_followers("Ankit_Anmol") #gets followers(takes many APi calls. So it's slow)
user_extras.get_messages("Scratch") #gets message notification count
user_extras.get_projects("Chiroyce") #gets a list of projects the user made
user_extras.check_user("hello") #checks if username is valid and if already taken
print(user_extras.messages, user_extras.follower_count) #print required info from data*
```
### *Data:
#### For `studio_extras.get_comments(1881828181828282, count=1)`
```python
studio_extras.messages_response_time
studio_extras.messages_response_object #raw response object
studio_extras.messages_status_code
studio_extras.messages
```