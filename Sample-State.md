
```json
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Tom Cruise",
        notebookIds: 4
      },
      2: {
        id: 2,
        username: "Angelina Jolie",
        notebookIds: 13
      }
    },

    notebooks: {
      1: {
        id: 1,
        title: "Sports",
        userId: 1,
        noteId: 5
      },
      2: {
        id: 2,
        title: "Academic",
        userId: 2,
        noteIds: 2
      },
      3: {
        id: 3,
        title: "Final Project",
        userId: 2,
        noteIds: 4
      },
      4: {
        id: 4,
        title: "Secret Kraby Patty Formula",
        userId: 1,
        noteIds: 6
      }
    },

    notes: {
      1: {
        id: 1,
        title: "Project 1",
        body: "Needs to be completed by: 9/25/2018",
        userId: 1,
        notebookId: 1,
        tagId: 1
      },
      2: {
        id: 2,
        title: "Software Conference",
        body: "Take notes, ask questions, network",
        userId: 2,
        notebookId: 2,
        tagId: 2
      },
      3: {
        id: 3,
        title: "Academic Pursuits",
        body: "Salary increase, read 2 books/month etc.",
        userId: 2,
        notebookId: 3,
        tagId: 5
      },
      4: {
        id: 4,
        title: "Jarvis AI",
        body: "At your service sir",
        userId: 2,
        notebookId: 3,
        tagId: [2,3]
      },
      5: {
        id: 5,
        title: "Web ideas",
        body: "taser web, web grenade...",
        userId: 1,
        notebookId: 1,
        tagId: 1
      },
    },

    tags: {
      1: {
        id: 1,
        name: "Homework"
      }
      2: {
        id: 2,
        name: "Software"
      }
      3: {
        id: 3,
        name: "Hobbies"
      }
      4: {
        id: 4,
        name: "Tasks"
      }
    },

    taggings: {
      1: {
        id: 1,
        tagId: 3,
        noteId: 1
      }
      2: {
        id: 2,
        tagId: 2,
        noteId: 8,
      }
      3: {
        id: 3,
        tagId: 11,
        noteId: 1,
      }
      4: {
        id: 4,
        tagId: 7,
        noteId: 3,
      }
      5: {
        id: 5,
        tagId: 10,
        noteId: 3,
      }
    },
  

  ui: {
   loading: true/false
  },

  errors: {
    login: ["Incorrect username/password."],
    notes: ["Title can't be blank."],
    notebooks: ["Notebook must have title."],
    tags: ["Tag name can't be blank."]
  }
}
```