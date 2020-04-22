```
{
  entities : {
    users: {
      id: {
        id: id,
        displayName: displayName,
        title: title
      }
    }
    messages: {
      id: {
        id: id,
        body: body,
        authorId: authorId,
        recipientId: recipientId,
        attachments: []
        reactions: []
      }
    }
    conversations: {
      id: {
        id: id,
        name : name,
        description: description,
        playlistUrl: playlistUrl.
        members: []
        type: type
      }
    }
      attachments: {
        id: {
          id: id,
          attachmentUrl: attachmentUrl,
          messageId: messageId,
          uploaderId: uploaderId
        }
      }
      reactions:{
        id: {
          id: id,
          body: body,
          messageId: messageId
          authorId: authorId
        }
      }
    }
  conversation_policies: {
    "direct message": {
      type: "direct message",
      addUsers: false,
      allowAdmins: false,
      minUsers: 2,
      maxUsers: 2
    }
    "group message": {
      type: "groupMessage message",
      addUsers: false,
      allowAdmins: false,
      minUsers: 3,
      maxUsers: 15
    }
    "channel": {
      type: "channel",
      addUsers: true,
      allowAdmins: true,
      allowAdmins: true,
      minUsers: 3,
      maxUsers: "unlimited"
    }
  }
  session: {
    currentUser: currentUser
  }
  ui: {
    unreadMessage: boolean,
  }
  errors: {
    userErrors: [],
    sessionErrors: [],
    messageErrors:[]
  }
}
```