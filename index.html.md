<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>For Ana 🤍</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<!-- Romantic Font -->  
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&display=swap" rel="stylesheet">  
  
<style>  
* {  
  box-sizing: border-box;  
}  
  
body {  
  margin: 0;  
  font-family: 'Playfair Display', serif;  
  overflow: hidden;  
  height: 100vh;  
  color: white;  
}  
  
/* Pages */  
.page {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  opacity: 0;  
  transition: opacity 1.2s ease;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  text-align: center;  
}  
  
.page.active {  
  opacity: 1;  
  z-index: 2;  
}  
  
/* Backgrounds */  
.page1 {  
  background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)),  
  url("https://images.unsplash.com/photo-1526045612212-70caf35c14df") center/cover;  
}  
  
.page2 {  
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
}  
  
.page3 {  
  background: linear-gradient(135deg, #ff758c, #ff7eb3);  
}  
  
.page4 {  
  background: linear-gradient(135deg, #fff0f5, #ffd6e8);  
  color: #c2185b;  
}  
  
/* Card */  
.card {  
  background: rgba(255,255,255,0.15);  
  padding: 35px;  
  border-radius: 20px;  
  max-width: 700px;  
  box-shadow: 0 25px 50px rgba(0,0,0,0.3);  
}  
  
/* Buttons */  
button {  
  padding: 14px 30px;  
  border-radius: 30px;  
  border: none;  
  font-size: 18px;  
  cursor: pointer;  
  margin: 15px;  
  font-family: inherit;  
}  
  
.yes {  
  background: #ff3366;  
  color: white;  
}  
  
.no {  
  background: white;  
  color: #ff3366;  
  position: absolute;  
  transition: top 0.4s ease, left 0.4s ease;  
}  
  
/* Falling hearts */  
.fall {  
  position: absolute;  
  top: -20px;  
  animation: fall 6s linear infinite;  
}  
  
@keyframes fall {  
  to {  
    transform: translateY(110vh);  
    opacity: 0;  
  }  
}  
</style>  
</head>  
  
<body>  
  
<!-- Sounds -->  
<audio id="yay" src="https://www.myinstants.com/media/sounds/yay.mp3"></audio>  
<audio id="buzz" src="https://www.myinstants.com/media/sounds/wrong-answer-sound-effect.mp3"></audio>  
  
<!-- PAGE 1 -->  
<div class="page page1 active" id="p1">  
  <div class="card">  
    <h1 style="font-size: 3rem;">Hey Ana 🤍</h1>  
    <p style="font-size: 1.2rem;">  
      It’s me Saul. As you can tell I have a lot of time in my hands and I decided to be creative.  
      I have a pretty big question to ask you but first let’s talk. 😂  
    </p>  
    <button onclick="nextPage(1)">Continue</button>  
  </div>  
</div>  
  
<!-- PAGE 2 -->  
<div class="page page2" id="p2">  
  <div class="card">  
    <p style="font-size: 1.15rem;">  
      Hey Ana, it’s me again, I first wanted to ask, how are you? I bet you’re doing just fine.  
      I just want to take this time to appreciate everything you’ve done for me and all the memories  
      we’ve made together for the last 2-3 ish years. It’s truly been a blessing and an honor really  
      sharing this type of relationship that we have.  
      <br><br>  
      I don’t wanna continue sounding corny but I do really really REALLY like you and I know you see that.  
      I’m just super excited for the future has planned for the both of us and I honestly believe we’re  
      heading in a good direction.  
      <br><br>  
      Hopefully this year is full of more opportunities for us to spend time together and less side hugs! 😂  
    </p>  
    <button onclick="nextPage(2)">Next</button>  
  </div>  
</div>  
  
<!-- PAGE 3 -->  
<div class="page page3" id="p3">  
  <div class="card">  
    <h2>sooooo…. now I have an important question for you….</h2>  
    <h1 style="margin-top:20px;">Will you, Ana Castellanos, be my Valentine?</h1>  
    <p style="font-size: 0.9rem;">(“No” is not an option)</p>  
  
    <button class="yes" onclick="yes()">Yes 🤍</button>  
    <button class="no" id="noBtn" onclick="no()">No 💔</button>  
  
    <p id="msg"></p>  
  </div>  
</div>  
  
<!-- PAGE 4 -->  
<div class="page page4" id="p4">  
  <div class="card">  
    <h1>I KNEW YOU WOULD SAY YES 🤍</h1>  
    <p style="font-size:1.2rem;">  
      You better be free on Saturday Feb 14 because I’m coming to your house with flowers and chocolates  
      and we’re going out and you don’t have a choice 💐🍫  
    </p>  
  </div>  
</div>  
  
<script>  
const messages = [  
  "you cant say that!😠",  
  "no is not an option😂",  
  "can you please lock in🙏",  
  "just say yes😊",  
  "stop being mean☹️",  
  "we both know we like each other just say yes🙄",  
  "bro🙄🙄🙄",  
  "if you keep saying no i swear😡",  
  "im gonna have to beat you up now🤭"  
];  
  
let msgIndex = 0;  
  
function nextPage(n) {  
  document.getElementById(`p${n}`).classList.remove("active");  
  document.getElementById(`p${n+1}`).classList.add("active");  
}  
  
function no() {  
  document.getElementById("buzz").play();  
  const btn = document.getElementById("noBtn");  
  btn.style.left = Math.random() * (window.innerWidth - 120) + "px";  
  btn.style.top = Math.random() * (window.innerHeight - 120) + "px";  
  document.getElementById("msg").innerText = messages[msgIndex];  
  msgIndex = (msgIndex + 1) % messages.length;  
}  
  
function yes() {  
  document.getElementById("yay").play();  
  document.getElementById("p3").classList.remove("active");  
  document.getElementById("p4").classList.add("active");  
  
  setInterval(() => {  
    const flower = document.createElement("div");  
    flower.className = "fall";  
    flower.innerHTML = Math.random() > 0.5 ? "🤍" : "🌸";  
    flower.style.left = Math.random() * 100 + "vw";  
    flower.style.fontSize = (18 + Math.random() * 20) + "px";  
    document.body.appendChild(flower);  
    setTimeout(() => flower.remove(), 6000);  
  }, 300);  
}  
</script>  
  
</body>  
</html>  
