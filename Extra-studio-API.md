Will be released in 0.2.4

# User Extra:
Only provided by Scratch.<br>

## Scratch:
```python
from ScraGet import ScraGet #import package
user_extras = ScraGet.get_user_extra() #create object
user_extras.get_profile("griffpatch") #update data for profile
user_extras.get_followers("Ankit_Anmol") #gets followers(takes many APi calls. So it's slow)
user_extras.get_messages("Scratch") #gets message notification count
user_extras.get_projects("Chiroyce") #gets a list of projects the user made
user_extras.check_user("hello") #checks if username is valid and if already taken
print(user_extras.messages, user_extras.follower_count) #print required info from data*
```
### *Data:
#### For `user_extras.get_messages("griffpatch")`
```python
user_extras.messages_response_time
user_extras.messages_response_object #raw response object
user_extras.messages_status_code
user_extras.messages
```