```
POST /createRoom/ 
REQUEST:  
  name:{roomName},  
  description:{description},  
  adminPassword:{adminPassword},  
  accessPassword:{accessPassword}　-optional  
RESPONSE:  
  successful:{bool},   
  errMsg:{errorMsg}  
RESPONSE STATUS CODES:
  200: OK  
  401: UNAUTHORIZED - password is incorrect 
  422: UNPROCESSABLE ENTITY- argument is too long or missing   
```