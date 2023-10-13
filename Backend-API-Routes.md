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

**Route:**  `/`

**Successful Response:**
Status Code: 
Body:
``` json
```

**Error Response:**
Status Code: 
Body:  
``` json
```