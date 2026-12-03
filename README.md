
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Chat AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080808;color:white;
 font-family:Arial,sans-serif;
 height:100vh;display:flex;flex-direction:column;
}
header{
 padding:18px;text-align:center;
 border-bottom:1px solid #444;
 font-size:23px;font-weight:bold;
}
.robot{font-size:35px}
#chat{
 flex:1;overflow-y:auto;padding:18px;
 display:flex;flex-direction:column;gap:12px;
}
.msg{
 padding:13px 16px;border-radius:15px;
 max-width:85%;line-height:1.5;
 white-space:pre-wrap;
}
.user{background:white;color:black;align-self:flex-end}
.ai{background:#222;border:1px solid #555;align-self:flex-start}
footer{
 display:flex;gap:8px;padding:12px;
 border-top:1px solid #444;
}
input{
 flex:1;min-width:0;padding:14px;
 border-radius:25px;border:1px solid #777;
 background:#222;color:white;font-size:16px;
}
button{
 border:0;border-radius:25px;padding:12px 18px;
 background:white;color:black;font-weight:bold;
}
#status{text-align:center;color:#aaa;font-size:12px;padding:5px}
</style>
</head>
<body>

<header>
<div class="robot">🤖</div>
MY CHAT AI
<div style="font-size:12px;color:#aaa">Your Personal AI Assistant</div>
</header>

<div id="chat">
<div class="msg ai">
Hello! Welcome to My Chat AI 🤖
<br>Namaste! Aap mujhse Hindi ya English mein baat kar sakte hain.
</div>
</div>

<div id="status">AI Assistant</div>

<footer>
<input id="message" placeholder="Ask me anything..." />
<button onclick="sendMessage()">SEND</button>
</footer>

<script>
async function sendMessage(){
 const input=document.getElementById("message");
 const chat=document.getElementById("chat");
 const status=document.getElementById("status");
 const message=input.value.trim();

 if(!message)return;

 const user=document.createElement("div");
 user.className="msg user";
 user.textContent=message;
 chat.appendChild(user);
 input.value="";
 status.textContent="My Chat AI is thinking...";

 const reply=document.createElement("div");
 reply.className="msg ai";
 reply.textContent="Connecting to AI...";

 chat.appendChild(reply);
 chat.scrollTop=chat.scrollHeight;

 try{
   const response=await fetch("/api/chat",{
     method:"POST",
     headers:{"Content-Type":"application/json"},
     body:JSON.stringify({message:message})
   });

   if(!response.ok)throw new Error("AI server not connected");

   const data=await response.json();
   reply.textContent=data.reply || "No response received.";
 }catch(error){
   reply.textContent="AI server abhi connect nahi hai. Backend setup karna baaki hai.";
 }
 status.textContent="My Chat AI";
 chat.scrollTop=chat.scrollHeight;
}

document.getElementById("message")
.addEventListener("keydown",function(e){
 if(e.key==="Enter")sendMessage();
});
</script>

</body>
</html>
