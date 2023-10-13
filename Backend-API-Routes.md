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
