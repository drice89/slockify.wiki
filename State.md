```
{
  entities : {
    users: {
      4: {
        id: 4,
        displayName: "Dillon Rice",
        title: "Developer",
        userDescription: "A blurb about myself",
        userAvatarUrl: assetPath(something),
        userStatus: "emoji: out to lunch"
      }
    }
    messages: {
      1: {
        id: 1,
        body: body,
        authorId: authorId,
        recipientId: recipientId,
        attachments: []
        reactions: []
      }
    }
    conversations: {
      5: {
        id: 5,
        name : "FunChannel",
        playlistUrl: playlistUrl,
        members: [],
        type: "channel",
        ownerId: 5,
        description: "This channel is for something",
        isPrivate: "true"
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
  }
  session: {
    currentUser: currentUser,
    memberships: []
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