```
POST /createRoom/ 
REQUEST:  
  name:{roomName},  
  description:{description},  
  adminPassword:{adminPassword},  
  accessPassword:{accessPassword}　-optional  
RESPONSE:  
  sucessful:{bool},  
  errMsg:{errorMsg}  
  
GET /server/  
RESPONSE:  
  name:{serverName},
  rooms:[  
    {  
      id:{roomId},  
      name:{roomName},  
      description:{description},  
    }  
  ]  
  
DELETE /room/{roomID}  
REQUEST:  
  adminPassword:{adminPassword}  
RESPONSE:  
  sucessful:{bool},  
  errMsg:{errorMsg}  
  
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword}, -optional  
  messageCount: #,  
  messageOffset: #  
RESPONSE:  
  sucessful:{bool},  
  name:{roomName},  
  messages:[  
    {  
    id: #,  
      sender:{userName},  
      message:{message},  
      timeStamp:{timestamp}  
    }  
  ]  
  
POST /room/{roomID}/message  
REQUEST:  
  user:{userName},  
  message:{message}  
RESPONSE:  
  sucessful:{bool},  
  errMsg:{errorMsg}  
    
WEBSOCKET  
REQUEST:  
  subscribe:{
    roomId:{roomId},
    accessPassword:{accessPassword} -optional  
  }  
RESPONSE:  
  sucessful:{bool},  
  errorMsg:{errorMsg}  
  
REQUEST   
  unsubscribe:{roomId}  
   
RESPONSE  
  roomId:{roomId},  
  sender:{userName},  
  message{message}  
```