# Backend API Routes
## Auth Routes
### GET CURRENT USER
**Requires Authentication:** True  
**Method:** GET  
**Route:** /api/session  
**Successful Response:**  
Status Code: 200  
``` json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```