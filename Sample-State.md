conVerse Sample State

{
  entities: {
    servers: {
      1: { //current server
        id: 1,
        name: 'destiny2',
        img_url: 'destiny2_url',
        channel_ids: [1]
        user_ids: [6, 8],
        }
      2: { 
        id: 2,
        name: 'WoW',
        img_url: 'wow_legion_url',
        channel_ids: [2, 3]
        user_ids: [6, 7, 8],
        }
    }
    channels: {
      1: { // current channel
        id: 1,
        name: 'asdf',
        message_ids: [4, 5]
      },
      2: {
        id: 2,
        name: '',
      },
      3: {
        id: 3,
        name: 'asdf',
      }
    },
    users: {
      6: {
        id: 6,
        username: 'mike',
        img_url: 'dog_url'
      }
      7: {
        id: 7,
        username: 'bike',
        img_url: 'bike_url'
      },
      8: {
        id: 8,
        username: 'sike',
        img_url: 'cat_url'
      }
    },
    
    messages: {
      4: {
        id: 4,
        body: 'Mike is here',
        user_id: 1,
        channel_id: 1,
        time: timestamp,
      },
      5: {
        id: 5
        body: 'Mike is not here',
        user_id: 1,
        channel_id: 1,
        time: timestamp,
      }
    }
  },
  
  ui: {
    dropdown: null, // or the dropdown itself
    loading: true,
    modal: true,
    currentServer: 1,
    currentChannel: 
  }
  
  errors: {
    session: ['Invalid credentials'],
    messageForm: ["Message can't be blank"],
    channel: ["Name can't be blank"],
    server: ["Name can't be blank"]
  }
  
  session: {
    currentUser: {
      id: 1,
      username: 'asdf',
      img_url: 'asdfasdf'
    },
    email: "example@email.com",
  }
}