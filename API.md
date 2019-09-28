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
  
GET /room/{roomID}  
REQUEST:  
&nbsp;accessPassword:{accessPassword},  
&nbsp;messageLowerBound: #,  
&nbsp;messageUpperBound: #  
RESPONSE:  
&nbsp;name:{roomName},  
&nbsp;messages:[  
&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;id: #,  
&nbsp;&nbsp;&nbsp;user:{sendingUserName},  
&nbsp;&nbsp;&nbsp;message:{message}  
&nbsp;&nbsp;}  
&nbsp;]  
       
  
POST /server/{serverID}/message  
&nbsp;user:{userName},  
&nbsp;message:{message}  

