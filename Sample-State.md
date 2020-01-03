```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "username1",
        name: "Firstname1 Lastname1",
        status: "Accepting Guests",
      },
      2: {
        id: 2,
        username: "username2",
        name: "Firstname2 Lastname2",
        status: "Accepting Guests",
      },
      3: {
        id: 3,
        username: "username3",
        name: "Firstname3 Lastname3",
        status: "Not Accepting Guests",
      }
    },
    cities: {
      1: {
        id: 1,
        name: "San Francisco",
        userId: 1,      
      },
      2: {
        id: 2,
        name: "Los Angeles",
        userId: 2,
      }
      3: {
        id: 3,
        name: "New York",
        userId: 3,
      }
    },
    direct_requests: {
      1: {
        id: 1,
        userId: 1,
        hostId: 3,
        status: "Pending",
        start: 2020-02-20,
        end: 2020-02-24
      },
      2: {
        id: 2,
        userId: 2,
        hostId: 3,
        status: "Accepted",
        start: 2020-03-01,
        end: 2020-03-02
      },
      3: {
        id: 3,
        userId: 3,
        hostId: 1,
        status: "Pending",
        start: 2020-04-10,
        end: 2020-04-12
      }
    },
    indirect_requests: {
      1: {
        id: 1,
        userId: 1,
        status: "Pending",
        start: 2020-10-20,
        end: 2020-10-24
      }
    },
    reviews: {
      1: {
        id: 1,
        authorId: 1,
        recipientId: 2,
        body: "Best host!"
      },
      2: {
        id: 2,
        authorId: 2,
        recipientId: 1,
        body: "Had a wonderful time with host!"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```