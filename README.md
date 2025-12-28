# Shadow
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Shadow Game Hub</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Mini oyunlar içeren web sitesi">

<style>
body{margin:0;font-family:Arial;background:#0b0b0b;color:#fff;text-align:center}
header{background:linear-gradient(90deg,#ff003c,#7a00ff);padding:20px}
nav{background:#111;padding:10px}
nav button{margin:5px;padding:10px 18px;background:black;color:white;border:2px solid white;cursor:pointer}
nav button:hover{background:white;color:black}
.section{display:none;padding:20px}
.active{display:block}
.box{background:#1a1a1a;padding:20px;margin:20px auto;width:320px;border-radius:10px}
</style>
</head>

<body>

<header>
<h1>🎮 Shadow Game Hub</h1>
<p>Mini Oyun Merkezi</p>
</header>

<nav>
<button onclick="showPage('home')">Ana Ekran</button>
<button onclick="showPage('game1')">Sayı Tahmin</button>
<button onclick="showPage('game2')">Tıklama Oyunu</button>
</nav>

<div id="home" class="section active">
<h2>Hoş Geldin</h2>
<p>Mini oyunları seç ve oyna</p>
</div>

<div id="game1" class="section">
<div class="box">
<h3>Sayı Tahmin</h3>
<input type="number" id="guess">
<br><br>
<button onclick="guessNumber()">Tahmin</button>
<p id="guessResult"></p>
</div>
</div>

<div id="game2" class="section">
<div class="box">
<h3>Tıklama Oyunu</h3>
<h2 id="score">0</h2>
<button onclick="clickGame()">TIKLA</button>
</div>
</div>

<script>
function showPage(id){
document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
document.getElementById(id).classList.add('active');
}

let num=Math.floor(Math.random()*10)+1;
function guessNumber(){
let g=document.getElementById("guess").value;
document.getElementById("guessResult").innerText=
(g==num)?"🎉 Doğru!": "❌ Yanlış";
}

let score=0;
function clickGame(){
score++;
document.getElementById("score").innerText=score;
}
</script>

</body>
</html>
