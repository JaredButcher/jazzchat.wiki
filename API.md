POST /createRoom/  
*Tabspace*name:{roomName},  
*Tabspace*adminPassword:{adminPassword},  
*Tabspace*accessPassword:{accessPassword}  
  
GET /room/  
RESPONSE:  
*Tabspace*rooms:[  
*Tabspace**Tabspace*{  
*Tabspace**Tabspace**Tabspace*id:{roomId},  
*Tabspace**Tabspace**Tabspace*name:{roomName}  
*Tabspace**Tabspace*}  
*Tabspace*]  
  
GET /room/{roomID}  
REQUEST:  
*Tabspace*accessPassword:{accessPassword},  
*Tabspace*messageLowerBound: #,  
*Tabspace*messageUpperBound: #  
RESPONSE:  
*Tabspace*name:{roomName},  
*Tabspace*messages:[  
*Tabspace**Tabspace*{  
*Tabspace**Tabspace**Tabspace*id: #,  
*Tabspace**Tabspace**Tabspace*user:{sendingUserName},  
*Tabspace**Tabspace**Tabspace*message:{message}  
*Tabspace**Tabspace*}  
*Tabspace*]  
       
  
POST /server/{serverID}/message  
*Tabspace*user:{userName},  
*Tabspace*message:{message}  

