<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sorry Pooja ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
overflow:hidden;
background:linear-gradient(-45deg,#ff4d6d,#ff758f,#ff99ac,#ffc2d1);
background-size:400% 400%;
animation:bg 10s infinite;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
color:white;
text-align:center;
}

@keyframes bg{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

.screen{
position:absolute;
width:100%;
height:100%;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
transition:.8s;
}

.hidden{
opacity:0;
pointer-events:none;
transform:scale(.8);
}

button{
padding:15px 35px;
border:none;
border-radius:50px;
font-size:20px;
cursor:pointer;
background:white;
color:#ff3366;
font-weight:bold;
box-shadow:0 0 20px rgba(255,255,255,.5);
transition:.3s;
}

button:hover{
transform:scale(1.1);
}

h1{
font-size:45px;
margin-bottom:20px;
text-shadow:0 0 20px white;
}

p{
font-size:20px;
max-width:700px;
padding:20px;
line-height:1.8;
}

.heart{
position:absolute;
font-size:25px;
animation:float 8s linear infinite;
opacity:.7;
}

@keyframes float{
0%{
transform:translateY(100vh);
opacity:0;
}
20%{opacity:1;}
100%{
transform:translateY(-120vh);
opacity:0;
}
}

#yes{
background:#fff;
margin-right:15px;
}

#no{
background:#ffd6e0;
}
</style>
</head>

<body>

<div id="hearts"></div>

<div class="screen" id="page1">
<h1>💌</h1>
<button onclick="nextPage()">Click Here</button>
</div>

<div class="screen hidden" id="page2">
<h1>I'm Sorry Pooja ❤️</h1>

<p id="text"></p>

<div style="margin-top:20px;">
<button id="yes" onclick="forgive()">❤️ Yes</button>
<button id="no" onclick="moveButton()">🙈 Think Again</button>
</div>
</div>

<div class="screen hidden" id="page3">
<h1>🥹 Thank You Pooja ❤️</h1>

<p>
Thank you for giving me another chance.<br><br>

I promise I'll always respect you,<br>
care for you,<br>
and keep making you smile. ❤️
</p>

<h2 style="margin-top:20px;">Forever Yours 🌹</h2>

</div>

<script>

const message="I know I made a mistake, and I'm truly sorry. I never wanted to hurt you. Your smile means the world to me. Every moment without talking to you feels incomplete. Please forgive me and give me one more chance. ❤️";

let i=0;

function nextPage(){
document.getElementById("page1").classList.add("hidden");
document.getElementById("page2").classList.remove("hidden");
type();
}

function type(){
if(i<message.length){
document.getElementById("text").innerHTML+=message.charAt(i);
i++;
setTimeout(type,40);
}
}

function forgive(){
document.getElementById("page2").classList.add("hidden");
document.getElementById("page3").classList.remove("hidden");
}

function moveButton(){
let btn=document.getElementById("no");
btn.style.position="absolute";
btn.style.left=Math.random()*70+"%";
btn.style.top=Math.random()*70+"%";
}

for(let i=0;i<35;i++){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.animationDuration=(Math.random()*5+5)+"s";
heart.style.fontSize=(Math.random()*20+15)+"px";
document.body.appendChild(heart);
}

</script>

</body>
</html>
