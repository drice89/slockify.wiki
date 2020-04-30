
# Backend Routes

## HTML

* `GET` `/StaticPagesController#root`

## API Endpoints

### **`users`**

`GET` `/api/users` - return all users for users index

`POST` `/api/users` - sign up

### **session**

`POST` `/api/session` - log in and return all conversations the user is subscribed to

`DELETE` `/api/session` - log out

### **`messages`**

`GET` `/api/conversations/:conversation_id/messages` - returns messages, attachments, and reactions for a given channel/dm/gm

`POST` `/api/conversations/:conversation_id/messages` - adds a messages for a given channel/dm/gm

`PATCH` `/api/conversations/:conversation_id/messages/:id` - edits a messages for a given channel/dm/gm

`DELETE` `/api/messages/:id` - deletes a messages for a given channel/dm/gm

### **`Conversations`**

`GET` `/api/users/:user_id/conversations` - get all conversations currently available to a specific user

`GET` `/api/conversations/:id` - get specific conversation details

`POST` `/api/conversations` - create new conversation

`DELETE` `/api/conversations/:id` - delete channel

`PATCH` `/api/conversations/:id` - edit channel (add new user, change topic, etc)




