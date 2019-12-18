# Sample State

```
{
  entities: {
    users {
      1: {
        id: 1,
        username: "fatlip",  
        server_memberships: [1],
        admined_servers: [1] 
      },
      2: {
        id: 2,
        username: "macdre",  
        server_memberships: [1],
        admined_servers: []
      },
      3: {
        id: 3,
        username: "e-40",  
        server_memberships: [2],
        admined_servers: []
      }
    },

    servers: {
      1: {
        id: 1,
        name: "thebay",
        admin_id: 1,
        invite_code: 'xfw12c',
        channels: [1, 2],
        members: [1, 2]
      },
      2: {
        id: 2,
        name: "o-town",
        admin_id: 2,
        invite_code: 'f1223c',
        channels: [3, 4],
        members: [3]
      }
    },

    channels: {
      1: {
        id: 1,
        name: "#general",
        serverId: 1,
        messageIds: [1]
      },
      2: {
        id: 2,
        name: "#picturemerollin",
        serverId: 1,
        messageIds: [2, 3]
      },
      3: {
        id: 3,
        name: "#general",
        serverId: 2,
        messageIds: [4]
      },
      4: {
        id: 4,
        name: "#itwasagoodday",
        serverId: 2,
        messageIds: []
      }
    },

    messages {
      1: {
        id: 1,
        body: "darker the berry",
        channelId: 1
        authorId: 1
      },
      2: {
        id: 2,
        body: "two shots in the dark",
        channelId: 2
        authorId: 2
      },
      3: {
        id: 3,
        body: "first off",
        channelId: 2
        authorId: 2
      },
      4: {
        id: 4,
        body: "chino xl",
        channelId: 3
        authorId: 3
      }
    }
  },

  errors: {
    session: {
      email: 'Email can't be blank',
      username: 'Username can't be blank'
    }
  },

  session: {
    currentUserId: 1
  }

  ui: {

  }
}
```