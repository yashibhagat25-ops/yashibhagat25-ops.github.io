# Index . HTML  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Yashi ❤️ Ashish</title>  
  
<style>  
body {  
  margin: 0;  
  height: 100vh;  
  background: linear-gradient(135deg,#ff9a9e,#fad0c4);  
  font-family: 'Comic Sans MS', cursive;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  overflow: hidden;  
}  
  
.box {  
  background: rgba(255,255,255,0.9);  
  padding: 30px;  
  border-radius: 20px;  
  text-align: center;  
  z-index: 5;  
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);  
}  
  
h1 { color:#e6005c; }  
  
button {  
  font-size: 20px;  
  padding: 12px 26px;  
  border: none;  
  border-radius: 12px;  
  margin: 10px;  
  cursor: pointer;  
}  
  
#yes { background:#ff3366; color:white; }  
#no { position:absolute; background:white; }  
  
.photos img {  
  width: 90px;  
  height: 90px;  
  border-radius: 50%;  
  margin: 5px;  
  object-fit: cover;  
}  
  
/* hearts */  
.heart {  
  position: absolute;  
  font-size: 20px;  
  animation: float 6s linear infinite;  
}  
  
@keyframes float {  
  0% { transform: translateY(100vh); opacity:1; }  
  100% { transform: translateY(-10vh); opacity:0; }  
}  
</style>  
</head>  
  
<body>  
  
<!-- 🎵 REPLACE SONG LINK BELOW -->  
<audio autoplay loop>  
  <source src="PASTE-YOUR-SONG-LINK-HERE.mp3" type="audio/mpeg">  
</audio>  
  
<div class="box">  
  <h1>Ashish 🥺💘</h1>  
  <p>Will you be my Valentine?<br><b>— Yashi 💕</b></p>  
  
  <!-- 📸 REPLACE IMAGE FILE NAMES -->  
  <div class="photos">  
    <img src="yashi.jpg">  
    <img src="ashish.jpg">  
  </div>  
  
  <br>  
  <button id="yes" onclick="yesClicked()">Yes ❤️</button>  
  <button id="no" onclick="fakeNo()" onmouseover="moveNo()">No 🙄</button>  
</div>  
  
<script>  
function moveNo() {  
  const no = document.getElementById("no");  
  no.style.left = Math.random()*(window.innerWidth-100)+"px";  
  no.style.top = Math.random()*(window.innerHeight-50)+"px";  
}  
  
function fakeNo() {  
  document.body.innerHTML = `  
    <h1 style="color:#fff;text-align:center;">  
      Oh no 😭<br>Wrong choice Ashish...  
    </h1>`;  
  setTimeout(yesClicked, 2000);  
}  
  
function yesClicked() {  
  document.body.innerHTML = `  
  <div style="text-align:center;">  
    <h1 style="color:#fff;">YAYYYY 💖🥰</h1>  
    <p style="font-size:22px;color:#fff;">  
      Ashish is officially Yashi’s Valentine 💑💘  
    </p>  
    <a href="https://wa.me/?text=I%20just%20became%20Yashi's%20Valentine%20💖"  
       target="_blank">  
      <button style="background:#25D366;color:white;">  
        Share on WhatsApp 💬  
      </button>  
    </a>  
  </div>`;  
}  
  
// floating hearts  
setInterval(()=>{  
  const h=document.createElement("div");  
  h.className="heart";  
  h.innerHTML="❤️";  
  h.style.left=Math.random()*window.innerWidth+"px";  
  document.body.appendChild(h);  
  setTimeout(()=>h.remove(),6000);  
},300);  
</script>  
  
</body>  
</html>  
