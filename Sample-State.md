# **Sample State**
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John Milton",
        email: "ridingwiththedevil@optonline.net",
        imgUrl: "#"
      }
      2: {
        id: 2,
        username: "Mary Shelley",
        email: "frankenfine@tinder.com",
        imgUrl: "#"
      }
    },
    notes: {
      1: {
        id: 1,
        title: "1337 Hax",
        body: "ctrl + alt + f4",
        authorId: 1,
        notebookId: 4,
        tagsIds: [1, 2]
      }
    },
    notebooks: {
      4: {
        id: 4,
        title: "Motivational Excerpts",
        authorId: 7,
      }
    },
    tags: {
      1: {
        id: 1,
        name: "quote"
      },
      2: {
        id: 2,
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
  session: { currentUserId: 1 }
}

```