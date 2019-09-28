```
POST /createRoom/  
  name:{roomName},  
  adminPassword:{adminPassword},  
  accessPassword:{accessPassword}  
  
GET /room/  
RESPONSE:  
  rooms:[  
    {  
      id:{roomId},  
      name:{roomName}  
    }  
  ]  
  
DELETE /room/{roomID}  
  adminPassword:{adminPassword}  
  
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword},  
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
  subscribe:{roomId}  
  
REQUEST   
  unsubscribe:{roomId}  
   
RESPONSE  
  roomId:{roomId},  
  sender:{userName},  
  message{message}  
```