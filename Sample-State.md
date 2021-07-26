```javascript
{
  entities: {
    calendars: {
      1: {
        id: 1,
        userId: 3,
        name: "Family Calendar",
        description: "The whole family's events",
        timezone: "Mountain Time (-6)",
      },
      2: {
        id: 2,
        userId: 4,
        name: "Personal Calendar",
        description: "Only my events",
        timezone: "Mountain Time (-6)",
      },
      3: {
        id: 3,
        userId: 5,
        name: "Birthdays",
        description: "Family and friends birthdays",
        timezone: "Mountain Time (-6)",
      }
    },
    users: {
      3: {
        id: 3,
        email: "calendarwizz@gmail.com",       
      },
      4: {
        id: 4,
        email: "birdwatcher1989@gmail.com"
      }
    },
    Events: {
      1: {
        id: 1,
        userId: 3,
        name: "commute to work",
        description: "commuting time",
        date: 2021-July-26,
        time: 8:00AM,
        timezone: "Mountain Time (-6)",
      },
      2: {
        id: 2,
        userId: 4,
        name: "take dogs to dog park",
        description: "",
        date: 2021-July-26,
        time: 5:30PM,
        timezone: "Mountain Time (-6)",
      },
      3: {
        id: 3,
        userId: 5,
        name: "email time",
        description: "",
        date: 2021-July-26,
        time: 3:00PM,
        timezone: "Mountain Time (-6)",
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    Event: ["Event name cannot be blank"], ["Event description cannot be blank"], ["Event time cannot be blank"], ["Event date cannot be blank"]
    Calendar: ["Calendar name cannot be blank"]
  },
  session: { currentUserId: 3 }
}