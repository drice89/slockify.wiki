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
        attachments: [1,2,3]
        reactions: [1,2,4]
      }
    }
    conversations: {
      5: {
        id: 5,
        name : "FunChannel",
        playlistUrl: playlistUrl,
        members: [2,4,5,6],
        type: "channel",
        ownerId: 5,
        description: "This channel is for something",
        isPrivate: "true"
      }
    }
      attachments: {
        4: {
          id: 4,
          attachmentUrl: www.something.com,
          messageId: 3,
          uploaderId: 4
        }
      }
      reactions:{
        2: {
          id: 2,
          body: "thumbs up emoji",
          messageId: 5,
          authorId: 2
        }
      }
    }
  }
  session: {
    currentUser: 1,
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