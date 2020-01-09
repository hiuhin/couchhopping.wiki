```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        email: "email1",
        name: "Firstname1 Lastname1",
        status: "Accepting Guests",
        age: 18,
        job: "student",
        about_me: "This is information about me.",
        city_id: 1
      },
      2: {
        id: 2,
        username: "username2",
        email: "email2",
        name: "Firstname2 Lastname2",
        status: "Accepting Guests",
        age: 30,
        job: "accountant",
        about_me: "Blah Blah Blah.",
        city_id: 2
      },
      3: {
        id: 3,
        username: "username3",
        email: "email3",
        name: "Firstname1 Lastname3",
        status: "Not Accepting Guests",
        age: 52,
        job: "retired",
        about_me: "I am bored and ready to host.",
        city_id: 3
      }
    },
    spots: {
      1: {
          max_guests: 1,
          kid_friendly: true,
          pet_friendly: true,
          smoking: false,
          sleeping_arrangement: "private room",
          description: "This is where description of sleeping arrangement goes.",
          user_id: 1
        },
      2: {
          max_guests: 3,
          kid_friendly: true,
          pet_friendly: false,
          smoking: false,
          sleeping_arrangement: "shared room",
          description: "Share with 2 other people.",
          user_id: 2
        },
      3: {
          max_guests: 5,
          kid_friendly: no,
          pet_friendly: true,
          smoking: true,
          sleeping_arrangement: "shared bed",
          description: "Everyone shares one big bed.",
          user_id: 3
        }
    },
    cities: {
      1: {
        id: 1,
        name: "San Francisco",
        userIds: [1]      
      },
      2: {
        id: 2,
        name: "Los Angeles",
        userIds: [2]
      }
      3: {
        id: 3,
        name: "New York",
        userIds: [3],
      }
    },
    direct_requests: {
      1: {
        id: 1,
        userId: 1,
        hostId: 3,
        status: "Pending",
        start: 2020-02-20,
        end: 2020-02-24,
        message: "This is where direct_request messages goes."
      },
      2: {
        id: 2,
        userId: 2,
        hostId: 3,
        status: "Accepted",
        start: 2020-03-01,
        end: 2020-03-02,
        message: "Can I please stay for one night?"
      },
      3: {
        id: 3,
        userId: 3,
        hostId: 1,
        status: "Pending",
        start: 2020-04-10,
        end: 2020-04-12,
        message: "Please host me!"
      }
    },
    indirect_requests: {
      1: {
        id: 1,
        userId: 1,
        hostId: ,
        cityId: 1, 
        status: "Pending",
        start: 2020-10-20,
        end: 2020-10-24,
        message: "Can anyone host me?"
      }
    },
    references: {
      1: {
        id: 1,
        authorId: 1,
        recipientId: 2,
        host: false,
        body: "Best host!"
      },
      2: {
        id: 2,
        authorId: 2,
        recipientId: 1,
        host: true,
        body: "Respectful guest!"
      }
    }
  },
  ui: {
    modal: null/"",
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```