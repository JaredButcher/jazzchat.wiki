```
POST /createRoom/  
  name:{roomName},  
  description:{description},  
  adminPassword:{adminPassword},  
  accessPassword:{accessPassword}　-optional  
  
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
  adminPassword:{adminPassword}  
  
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword}, -optional  
  messageCount: #,  
  messageOffset: #  
RESPONSE:  
  name:{roomName},  
  messages:[  
    {  
    id: #,  
      sender:{userName},  
      message:{message},  
      timeStamp:{timestamp}  
    }  
  ]  
  
  
POST /server/{serverID}/message  
  user:{userName},  
  message:{message}  
  
WEBSOCKET  
REQUEST  
  subscribe:{
    roomId:{roomId},
    accessPassword:{accessPassword} -optional  
  }  
  
REQUEST   
  unsubscribe:{roomId}  
   
RESPONSE  
  roomId:{roomId},  
  sender:{userName},  
  message{message}  
```