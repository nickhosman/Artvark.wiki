# Backend API Routes
## Auth Routes
### GET CURRENT USER
**Requires Authentication:** True  

**Method:** GET  

**Route:** /api/session  

**Successful Response:**  
Status Code: 200 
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