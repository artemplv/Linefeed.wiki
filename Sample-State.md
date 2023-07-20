```JavaScript
{
  entities: {
    workspaces: {
      1: {
        id: 1,
        ownerId: 1,
      },
      2: {
        id: 2,
        ownerId: 1,
      },
    },
    users: {
      1: {
        id: 1,
        email: "johndoe@example.com",
        firstName: "John",
        lastName: "Doe",
      },
    },
    channels: {
        1: {
           id: 1, 
           name: "Some channel",
           description: "Channel description",
           ownerId: 1,
        }
    },
    chats: {
        1: {
           id: 1, 
           ownerId: 1,
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```