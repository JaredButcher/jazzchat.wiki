```
POST /createRoom/ 
REQUEST:  
  name:{roomName},  
  description:{description},  
  adminPassword:{adminPassword},  
  accessPassword:{accessPassword}　-optional  
RESPONSE:  
  newRoomId:{roomId},  
  successful:{bool},   
  errMsg:{errorMsg}  
RESPONSE STATUS CODES:  
  401: UNAUTHORIZED - password is incorrect 
  422: UNPROCESSABLE ENTITY- argument is too long or missing   
```
```
GET /server/  
RESPONSE:  
  name:{serverName},
  rooms:[  
    {  
      id:{roomId},  
      name:{roomName},  
      description:{description},  
      hasPassword:{hasPassword},  
    }  
  ]   
```
```
DELETE /room/{roomID}  
REQUEST:  
  adminPassword:{adminPassword}  
RESPONSE:  
  successful:{bool},  
  errMsg:{errorMsg}  
RESPONSE STATUS CODES:  
  401: UNAUTHORIZED - password is incorrect  
  404: NOT FOUND - room not found  
  422: UNPROCESSABLE ENTITY- argument is too long or missing  
```
```
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword}, -optional  
  messageCount: #,  
  messageOffset: {messageId} -optional  
RESPONSE:  
  successful:{bool},  
  errMsg:{errorMsg},  
  name:{roomName},  
  description:{description},  
  messages:[  -ordered by roomId oldest to newest
    {  
      id: #, -sequental integers  
      sender:{userName},  
      message:{message},    
      timeStamp:{timestamp} -unix timestamp in seconds   
    }  
  ]  
RESPONSE STATUS CODES:  
  401: UNAUTHORIZED - password is incorrect  
  404: NOT FOUND - room not found  
  422: UNPROCESSABLE ENTITY- argument is too long or missing  
```
```
POST /room/{roomID}/message  
REQUEST:  
  user:{userName},  
  message:{message},  
  accessPassword:{accessPassword}, -optional  
RESPONSE:  
  successful:{bool},  
  errMsg:{errorMsg},  
  messageId:{messageId}  
RESPONSE STATUS CODES:  
  401: UNAUTHORIZED - password is incorrect  
  404: NOT FOUND - room not found  
  422: UNPROCESSABLE ENTITY- argument is too long or missing  
```
WEBSOCKET ----------------------------------------------  
```
REQUEST:  
  subscribe:{
    roomId:{roomId},
    accessPassword:{accessPassword} -optional  
  }  
RESPONSE:  
  successful:{bool},  
  errorMsg:{errorMsg}  
RESPONSE STATUS CODES:  
  401: UNAUTHORIZED - password is incorrect  
  404: NOT FOUND - room not found  
  422: UNPROCESSABLE ENTITY- argument is too long or missing  
```
```
REQUEST:   
  unsubscribe:{roomId}  
```
```
UPDATE:  
  roomId:{roomId},  
  message: {  
      id: #,
      sender:{userName},  
      message:{message},  
      timeStamp:{timestamp} -unix timestamp in seconds   
    }  
```