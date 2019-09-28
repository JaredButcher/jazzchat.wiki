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
  successful:{bool},  
  errMsg:{errorMsg}  
  
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword}, -optional  
  messageCount: #,  
  messageOffset: {messageId}  
RESPONSE:  
  successful:{bool},  
  errMsg:{errorMsg},  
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
  successful:{bool},  
  errMsg:{errorMsg}  
    
WEBSOCKET  
REQUEST:  
  subscribe:{
    roomId:{roomId},
    accessPassword:{accessPassword} -optional  
  }  
RESPONSE:  
  successful:{bool},  
  errorMsg:{errorMsg}  
  
REQUEST   
  unsubscribe:{roomId}  
   
RESPONSE  
  roomId:{roomId},  
  sender:{userName},  
  message{message}  
```