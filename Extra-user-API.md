# User Extra:
Only provided by Scratch.<br>

## Scratch:
```python
from ScraGet import ScraGet #import package
user_extras = ScraGet.get_user_extra() #create object
user_extras.get_profile("griffpatch") #update data for profile
user_extras.get_followers("Ankit_Anmol") #gets followers(takes many APi calls. So it's slow)
user_extras.get_messages("Scratch") #gets message notification count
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
#### For `user_extras.get_profile("griffpatch")`
```python
user_extras.profile_status_code
user_extras.profile_response_time
user_extras.profile_response_object #raw response object

user_extras.label_name
user_extras.featured_project_data #raw data... better not use this lol
user_extras.featured_project_id
user_extras.creator_id
user_extras.user
user_extras.creator
user_extras.change_time
user_extras.featured_project_label_id
user_extras.title
user_extras.thumbnail
user_extras.pfp
user_extras.id
```
#### For `user_extras.get_followers("Ankit_Anmol")`
```python
user_extras.followers_response_object #list of raw response objects
user_extras.followers #list of followers (with people who unfollowed)
user_extras.follower_count #Number of followers (includes unfollowers too)
```
#### For `user_extras.check_user("me")`
```python
user_extras.user_response_object
user_extras.user_response_time
user_extras.user_status_code

user_extras.username #username 
user_extras.valid #Whether username is valid or not
user_extras.taken #whether it's taken or not 

```
