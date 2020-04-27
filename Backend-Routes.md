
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

`GET` `/api/:conversation_id/messages` - returns messages, attachments, and reactions for a given channel/dm/gm

`POST` `/api/:conversation_id/messages` - adds a messages for a given channel/dm/gm

`PATCH` `/api/:conversation_id/message/:id` - edits a messages for a given channel/dm/gm

`DELETE` `/api/:conversation_id/message/:id` - deletes a messages for a given channel/dm/gm

### **`Conversations`**

`GET` `/api/:user_id/conversations` - get all conversations currently available to a specific user

'GET` `/api/conversations/:id - get specific conversation details

`POST` `/api/conversations` - create new conversation

`DELETE` `/api/conversation/:id` - delete channel

`PATCH` `/api/conversation/:id` - edit channel (add new user, change topic, etc)


### **`Reaction`**

`POST` `/api/:conversation_id/:message_id/reactions`

`DELETE` `/api/:conversation_id/:message_id/reaction/:id`


### **`Attachment`**

`POST` `/api/:conversation_id/:message_id/attachments`

`DELETE` `/api/:conversation_id/:message_id/attachment/:id`



