# **Sample State**
```javascript
{
  entities: {
    users: {
      42: {
        id: 42,
        username: "John Milton",
        email: "ridingwiththedevil@optonline.net",
        imgUrl: "#"
      }
      100: {
        id: 100,
        username: "Mary Shelley",
        email: "frankenfine@tinder.com",
        imgUrl: "#"
      }
    },
    notes: {
      1337: {
        id: 1337,
        title: "1337 Hax",
        authorID: 1337,
        notebook_id: 4
      }
    },
    notebooks: {
      22: {
        id: 22,
        title: "Motivational Excerpts",
        authorID: 7,
      }
    },
    tags: {
      0: {
        id: 0,
        name: "quote"
      },
      1: {
        id: 1,
        name: "beefy excerpt"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Required data missing"]
  },
  session: { currentUserId: 0 }
}

```