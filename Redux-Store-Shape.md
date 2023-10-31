# Redux Store Shape
```
{
  posts: {
    1: {
      author: {
        email: "demo@aa.io",
        firstName: "Demo",
        id: 1,
        lastName: "User",
        profileImg: "https://www.someurl.com/1234342.png",
        username: "Demolition"
      },
      id: 1,
      likes: [5],
      numReactions: 2,
      postImages: {
        1: {
          id: 1,
          postId: 1,
          preview: true,
          url: "https://www.someurl.com/3452345.jpg"
        },
        2: {
          ...,
        },
        ...
      },
      previewImg: "https://www.someurl.com/3452345.jpg",
      title: "Happy Landscape",
      createdAt: "Wed, 11 Oct 2023 14:32:19 GMT",
      updatedAt: "Wed, 11 Oct 2023 14:32:19 GMT",
    },
    2: {...}
  },
  reactions: {
    1: {
      author: {
        email: "demo@aa.io",
        firstName: "Demo",
        id: 1,
        lastName: "User",
        profileImg: "https://www.someurl.com/1234342.png",
        username: "Demolition"
      },
      content: "🤩👀",
      id: 1,
      postId: 1,
      createdAt: "Wed, 11 Oct 2023 14:32:19 GMT",
      updatedAt: "Wed, 11 Oct 2023 14:32:19 GMT",
    },
    4: {...}
  },
  session: {
    user: {
      email: "demo@aa.io",
      firstName: "Demo",
      id: 1,
      lastName: "User",
      profileImg: "https://www.someurl.com/1234342.png",
      username: "Demolition",
      likes: [],
      following: []
    }
  }
}
```