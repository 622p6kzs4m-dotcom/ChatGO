# ChatGO
Meine eigene KI-App mit Chat, Sprachsteuerung und Bildfunktionen.

<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ChatGO</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#fff;
  color:#202123;
  height:100vh;
  display:flex;
  flex-direction:column;
}
header{
  padding:17px 20px;
  border-bottom:1px solid #eee;
  display:flex;
  align-items:center;
  gap:12px;
}
.logo{
  background:#111827;
  color:white;
  width:38px;height:38px;
  border-radius:12px;
  display:grid;
  place-items:center;
  font-weight:bold;
}
header h2{margin:0;font-size:20px}
header small{color:#777}
#chat{
  flex:1;
  overflow:auto;
  width:100%;
  max-width:760px;
  margin:auto;
  padding:24px 18px;
}
.message{
  padding:14px 17px;
  border-radius:17px;
  margin:14px 0;
  line-height:1.55;
  white-space:pre-wrap;
  max-width:90%;
}
.bot{background:#f1f3f5;margin-right:auto}
.user{background:#202123;color:white;margin-left:auto}
footer{
  padding:15px;
  border-top:1px solid #eee;
}
form{
  max-width:760px;
  margin:auto;
  display:flex;
  gap:9px;
  background:#f4f4f4;
  padding:8px;
  border-radius:18px;
}
input{
  flex:1;
  min-width:0;
  border:0;
  outline:0;
  background:transparent;
  padding:12px;
  font-size:16px;
}
button{
  border:0;
  border-radius:13px;
  background:#202123;
  color:white;
  padding:0 17px;
  font-size:16px;
}
.note{
  text-align:center;
  color:#888;
  font-size:11px;
  margin:10px 0 0;
}
</style>
</head>
<body>
<header>
  <div class="logo">G</div>
  <div>
    <h2>ChatGO</h2>
    <small>Dein persönlicher KI-Assistent</small>
  </div>
</header>

<main id="chat">
  <div class="message bot">
    Hallo! 👋 Ich bin ChatGO.
    Was möchtest du heute wissen?
  </div>
</main>

<footer>
  <form id="form">
    <input id="question" placeholder="Nachricht an ChatGO..." autocomplete="off">
    <button type="submit">➤</button>
  </form>
  <p class="note">ChatGO kann Fehler machen. Prüfe wichtige Informationen.</p>
</footer>

<script>
const chat=document.getElementById("chat");
const form=document.getElementById("form");
const input=document.getElementById("question");

form.addEventListener("submit",function(e){
  e.preventDefault();
  const question=input.value.trim();
  if(!question)return;
  addMessage(question,"user");
  input.value="";
  setTimeout(()=>{
    addMessage("Danke für deine Nachricht! 😊 Ich bin ChatGO. Eine echte KI-Verbindung wird noch eingerichtet.","bot");
  },400);
});

function addMessage(text,type){
  const div=document.createElement("div");
  div.className="message "+type;
  div.textContent=text;
  chat.appendChild(div);
  chat.scrollTop=chat.scrollHeight;
}
</script>
</body>
</html>
