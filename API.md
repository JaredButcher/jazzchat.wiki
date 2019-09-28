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
  
GET /room/{roomID}  
REQUEST:  
  accessPassword:{accessPassword},  
  messageLowerBound: #,  
  messageUpperBound: #  
RESPONSE:  
  name:{roomName},  
  messages:[  
    {  
      id: #,  
      user:{sendingUserName},  
      message:{message}  
    }  
  ]  
       
  
POST /server/{serverID}/message  
  user:{userName},  
  message:{message}  

