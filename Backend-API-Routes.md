# Backend API Routes
## Auth Routes
### AUTHENTICATE USER
**Method:** `GET`  

**Route:** `/api/auth`  

**Successful Response:**  
Status Code: `200`  
Body:  
``` json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "firstName": "Demo",
  "lastName": "User",
  "profileImg": "https://image.com/123.jpeg",
  "likes": []
}
```

**Error Response:**  
Status Code: `401`  
Body:  
``` json
{
  "errors": {
    "authentication": "Unauthorized"
  }
}
```

### LOGIN USER
**Method:** `POST`  

**Route:**  `/api/auth/login`

**Successful Response:**  
Status Code: `200`  
Body:
``` json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "firstName": "Demo",
  "lastName": "User",
  "profileImg": "https://image.com/123.jpeg",
  "likes": []
}
```

**Error Response:**  
Status Code: `401`  
Body:  
``` json
{
  "errors": {
    "email": "This field is required",
    "password": "This field is required"
  }
}
```

### LOGOUT USER
**Method:** `GET`  

**Route:**  `/api/auth/logout`

**Successful Response:**  
Status Code: `200`  
Body:
``` json
{
  "message": "User logged out"
}
```

### SIGN UP USER
**Method:** `POST`  

**Route:**  `/api/auth/signup`

**Successful Response:**  
Status Code: `200`  
Body:
``` json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "firstName": "Demo",
  "lastName": "User",
  "profileImg": "https://image.com/123.jpeg",
  "likes": []
}
```

**Error Response:**  
Status Code: `401`  
Body:  
``` json
{
  "errors": {
    "username": "Username is already in use.",
    "email": "Email address is already in use.",
    "password": "This field is required.",
    "first_name": "This field is required.",
    "last_name": "This field is required.",
    "profile_img": "This field is required."
  }
}
```

## Post Routes
### GET ALL POSTS
**Method:** `GET`  

**Route:**  `/api/posts`

**Successful Response:**  
Status Code: `200`  
Body:
``` json
"1": {
    "author": {
      "email": "demo@aa.io", 
      "firstName": "Demo", 
      "id": 1, 
      "lastName": "User", 
      "profileImg": "https://creazilla-store.fra1.digitaloceanspaces.com/icons/7915728/user-icon-md.png", 
      "username": "Demo"
    }, 
    "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
    "id": 1, 
    "likes": [
      3
    ], 
    "numReactions": 2, 
    "postImages": {
      "1": {
        "id": 1, 
        "postId": 1, 
        "preview": true, 
        "url": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg"
      }, 
      "2": {
        "id": 2, 
        "postId": 1, 
        "preview": false, 
        "url": "https://images.pexels.com/photos/1856455/pexels-photo-1856455.jpeg"
      }
    }, 
    "previewImg": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg", 
    "title": "Happy Landscape", 
    "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
  }, 
  "2": {
    "author": {}
  }
}
```

### GET POST DETAILS
**Method:** `GET`  

**Route:**  `/api/posts/:postId`

**Successful Response:**  
Status Code: `200`  
Body:
``` json
{
  "author": {
    "email": "demo@aa.io", 
    "firstName": "Demo", 
    "id": 1, 
    "lastName": "User", 
    "profileImg": "https://creazilla-store.fra1.digitaloceanspaces.com/icons/7915728/user-icon-md.png", 
    "username": "Demo"
  }, 
  "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
  "id": 1, 
  "postImages": {
    "1": {
      "id": 1, 
      "postId": 1, 
      "preview": true, 
      "url": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg"
    }, 
    "2": {
      "id": 2, 
      "postId": 1, 
      "preview": false, 
      "url": "https://images.pexels.com/photos/1856455/pexels-photo-1856455.jpeg"
    }
  }, 
  "reactions": {
    "1": {
      "author": {
        "email": "marnie@aa.io", 
        "firstName": "Marnie", 
        "id": 2, 
        "lastName": "Smith", 
        "likes": [], 
        "profileImg": "https://cdnstorage.sendbig.com/unreal/female.webp", 
        "username": "marnie"
      }, 
      "content": "\ud83e\udd29\ud83d\udc40", 
      "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
      "id": 1, 
      "postId": 1, 
      "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
    }, 
    "4": {
      "author": {
        "email": "bobbie@aa.io", 
        "firstName": "Bobbie", 
        "id": 3, 
        "lastName": "Jacobs", 
        "likes": [
          {
            "author": {
              "email": "demo@aa.io", 
              "firstName": "Demo", 
              "id": 1, 
              "lastName": "User", 
              "profileImg": "https://creazilla-store.fra1.digitaloceanspaces.com/icons/7915728/user-icon-md.png", 
              "username": "Demo"
            }, 
            "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
            "id": 1, 
            "likes": [
              3
            ], 
            "numReactions": 2, 
            "postImages": {
              "1": {
                "id": 1, 
                "postId": 1, 
                "preview": true, 
                "url": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg"
              }, 
              "2": {
                "id": 2, 
                "postId": 1, 
                "preview": false, 
                "url": "https://images.pexels.com/photos/1856455/pexels-photo-1856455.jpeg"
              }
            }, 
            "previewImg": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg", 
            "title": "Happy Landscape", 
            "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
          }
        ], 
        "profileImg": "https://images.pexels.com/photos/3482947/pexels-photo-3482947.jpeg", 
        "username": "bobbie"
      }, 
      "content": "\ud83d\ude31\ud83d\udc80", 
      "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
      "id": 4, 
      "postId": 1, 
      "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
    }
  }, 
  "title": "Happy Landscape", 
  "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
}
```

**Error Response:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found."
}
```

### CREATE POST
**Requires Authentication**

**Method:** `POST`  

**Route:**  `/api/posts/new`

**Successful Response:**  
Status Code: `201`  
Body:
``` json
{
  "id": 1,
  "username": "Demo",
  "email": "demo@aa.io",
  "firstName": "Demo",
  "lastName": "User",
  "profileImg": "https://image.com/123.jpeg",
  "likes": []
}
```

**Error Response:**  
Status Code: `400`  
Body:  
``` json
{
  "errors": {
    "title": "This field is required.",
    "image1": "This field is required.",
    "image2": "File does not have an approved extension: jpeg, pdf, jpg, png, webp, gif",
  }
}
```

### DELETE A POST
**Requires Authentication**

**Method:** `DELETE`  

**Route:**  `/api/posts/:postId`

**Successful Response:**  
Status Code: `201`  
Body:
``` json
{
  "message": "Successfully deleted post."
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

Status Code: `401`  
Body:  
``` json
{
  "error": "Unauthorized"
}
```

### EDIT A POST
**Requires Authentication**

**Method:** `PUT`  

**Route:**  `/api/posts/:postId`

**Successful Response:**  
Status Code: `201`  
Body:
``` json
{
  "author": {
    "email": "demo@aa.io", 
    "firstName": "Demo", 
    "id": 1, 
    "lastName": "User", 
    "profileImg": "https://creazilla-store.fra1.digitaloceanspaces.com/icons/7915728/user-icon-md.png", 
    "username": "Demo"
  }, 
  "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
  "id": 1, 
  "likes": [
    3
  ], 
  "numReactions": 2, 
  "postImages": {
    "1": {
      "id": 1, 
      "postId": 1, 
      "preview": true, 
      "url": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg"
    }, 
    "2": {
      "id": 2, 
      "postId": 1, 
      "preview": false, 
      "url": "https://images.pexels.com/photos/1856455/pexels-photo-1856455.jpeg"
    }
  }, 
  "previewImg": "https://cdn.pixabay.com/photo/2021/04/26/01/39/trees-6207925_1280.jpg", 
  "title": "Happy Landscape", 
  "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

Status Code: `401`  
Body:  
``` json
{
  "error": "Unauthorized"
}
```

Status Code: `400`  
Body:  
``` json
{
  "errors": {
    "title": "This field is required.",
    "image1": "This field is required.",
    "image2": "File does not have an approved extension: jpeg, pdf, jpg, png, webp, gif",
  }
}
```

## Reaction Routes
### GET REACTIONS BY POST ID
**Method:** `GET`  

**Route:**  `/api/posts/:postId/reactions`

**Successful Response:**  
Status Code: `201`  
Body:
``` json
{
  "1": {
    "author": {
      "email": "marnie@aa.io", 
      "firstName": "Marnie", 
      "id": 2, 
      "lastName": "Smith", 
      "likes": [], 
      "profileImg": "https://cdnstorage.sendbig.com/unreal/female.webp", 
      "username": "marnie"
    }, 
    "content": "\ud83e\udd29\ud83d\udc40", 
    "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
    "id": 1, 
    "postId": 1, 
    "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
  }, 
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

### ADD REACTION TO POST
**Authentication Required**

**Method:** `POST`  

**Route:**  `/api/posts/:postId/reactions`

**Successful Response:**  
Status Code: `201`  
Body:
``` json
{
  "1": {
    "author": {
      "email": "marnie@aa.io", 
      "firstName": "Marnie", 
      "id": 2, 
      "lastName": "Smith", 
      "likes": [], 
      "profileImg": "https://cdnstorage.sendbig.com/unreal/female.webp", 
      "username": "marnie"
    }, 
    "content": "\ud83e\udd29\ud83d\udc40", 
    "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
    "id": 1, 
    "postId": 1, 
    "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
  }
}
```

**Error Responses:**  
Status Code: `400`  
Body:  
``` json
{
  "errors": {
    "content": "This field is required."
  }
}
```

Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

### EDIT A REACTION
**Authentication Required**  

**Method:** `PUT`  

**Route:** `/api/reactions/:reactionId`

**Successful Response:**  
Status Code: `200`  
Body:  
``` json
{
  "1": {
    "author": {
      "email": "marnie@aa.io", 
      "firstName": "Marnie", 
      "id": 2, 
      "lastName": "Smith", 
      "likes": [], 
      "profileImg": "https://cdnstorage.sendbig.com/unreal/female.webp", 
      "username": "marnie"
    }, 
    "content": "\ud83e\udd29\ud83d\udc40", 
    "createdAt": "Wed, 11 Oct 2023 14:32:19 GMT", 
    "id": 1, 
    "postId": 1, 
    "updatedAt": "Wed, 11 Oct 2023 14:32:19 GMT"
  }
}
```

**Error Responses:**  
Status Code: `400`  
Body:  
``` json
{
  "errors": {
    "content": "This field is required."
  }
}
```

Status Code: `404`  
Body:  
``` json
{
  "errors": "Reaction not found"
}
```

Status Code: `401`  
Body:  
``` json
{
  "errors": "Unauthorized"
}
```

### DELETE A REACTION
**Authentication Required**  

**Method:** `DELETE`  

**Route:** `/api/reactions/:reactionId`

**Successful Response:**  
Status Code: `200`  
Body:  
``` json
{
  "message": "Successfully deleted reaction"
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Reaction not found"
}
```

Status Code: `401`  
Body:  
``` json
{
  "errors": "Unauthorized"
}
```

## Like Routes
### ADD LIKE TO POST
**Authentication Required**

**Method:** `POST`

**Route:** `/api/posts/:postId/likes`

**Successful Response:**  
Status Code: `200`  
Body:  
``` json
{
  "message": "Successfully liked post"
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

Status Code: `400`  
Body:  
``` json
{
  "errors": "User already liked this post"
}
```

### REMOVE LIKE FROM POST
**Authentication Required**

**Method:** `POST`

**Route:** `/api/posts/:postId/likes`

**Successful Response:**  
Status Code: `200`  
Body:  
``` json
{
  "message": "Successfully removed like from post"
}
```

**Error Responses:**  
Status Code: `404`  
Body:  
``` json
{
  "errors": "Post not found"
}
```

Status Code: `400`  
Body:  
``` json
{
  "errors": "User has not liked this post"
}
```