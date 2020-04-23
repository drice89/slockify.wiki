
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

`GET` `/api/:user_id/:conversation_id/messages` - returns messages, attachments, and reactions for a given channel/dm/gm

`POST` `/api/:user_id/:conversation_id/messages` - adds a messages for a given channel/dm/gm

`PATCH` `/api/:user_id/:conversation_id/message/:id` - edits a messages for a given channel/dm/gm

`DELETE` `/api/:user_id/:conversation_id/message/:id` - deletes a messages for a given channel/dm/gm

### **`Reaction`**

`POST` `/api/:user_id/:conversation_id/:message_id/reactions`

`DELETE` `/api/:user_id/:conversation_id/:message_id/reaction/:id`


### **`Attachment`**

`POST` `/api/:user_id/:conversation_id/:message_id/attachments`

`DELETE` `/api/:user_id/:conversation_id/:message_id/attachment/:id`

### **`Conversation`**

`POST` `/api/:user_id/conversations` - create new channel

`DELETE` `/api/:user_id/conversation/:id` - create new channel

`PATCH` `/api/:user_id/conversation/:id` - edit channel (add new user, change topic, etc)

