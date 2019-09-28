POST /createRoom/  
&nbsp;name:{roomName},  
&nbsp;adminPassword:{adminPassword},  
&nbsp;accessPassword:{accessPassword}  
  
GET /room/  
RESPONSE:  
&nbsp;rooms:[  
&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;id:{roomId},  
&nbsp;&nbsp;&nbsp;name:{roomName}  
&nbsp;&nbsp;}  
&nbsp;]  
  
DELETE /room/{roomID}  
&nbsp;adminPassword:{adminPassword}  
  
GET /room/{roomID}  
REQUEST:  
&nbsp;accessPassword:{accessPassword},  
&nbsp;messageCount: #,  
&nbsp;messageOffset: #  
RESPONSE:  
&nbsp;name:{roomName},  
&nbsp;messages:[  
&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;id: #,  
&nbsp;&nbsp;&nbsp;sender:{userName},  
&nbsp;&nbsp;&nbsp;message:{message},  
&nbsp;&nbsp;&nbsp;timeStamp:{timestamp}  
&nbsp;&nbsp;}  
&nbsp;]  
  
  
POST /server/{serverID}/message  
&nbsp;user:{userName},  
&nbsp;message:{message}  
  
WEBSOCKET  
REQUEST  
&nbsp;subscribe:{roomId}  
  
REQUEST   
&nbsp;unsubscribe:{roomId}  
   
RESPONSE  
&nbsp;roomId:{roomId},  
&nbsp;sender:{userName},  
&nbsp;message{message}  
