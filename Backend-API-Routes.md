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
Status Code: 401  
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
