
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Zema's | Tap To Drift</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Inter:wght@400;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',sans-serif;-webkit-tap-highlight-color:transparent}
body{background:#0A0A0A;color:#fff;text-align:center;padding:20px 16px;user-select:none}
.chrome-text{font-family:'Orbitron',sans-serif;font-weight:900;letter-spacing:2px;text-transform:uppercase;background:linear-gradient(110deg,#8A8A8A,#fff,#C0C0C0,#6E6E6E,#fff,#8A8A8A);background-size:250% 100%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:move 3.5s linear infinite}
@keyframes move{0%{background-position:250% 0}100%{background-position:-250% 0}}
h1{font-size:32px;margin-bottom:4px}
p{color:#888;font-size:12px;letter-spacing:2px;text-transform:uppercase;font-weight:800;margin-bottom:16px}
input{width:100%;max-width:360px;padding:14px;background:#111;border:1px solid #333;color:#fff;text-align:center;font-size:16px;font-weight:800;letter-spacing:1px;text-transform:uppercase;outline:none}
input:focus{border-color:#fff}
#score{font-family:'Orbitron',sans-serif;font-size:15px;margin:12px 0;line-height:1.8}
canvas{background:#111;border:1px solid #333;display:block;margin:auto;max-width:100%;touch-action:none}
.bar-wrap{max-width:360px;margin:14px auto 0;text-align:left}
.bar-label{display:flex;justify-content:space-between;font-size:11px;font-weight:800;letter-spacing:1px;text-transform:uppercase;margin-bottom:6px}
.bar{height:14px;background:#222;border:1px solid #333;overflow:hidden}
.bar-fill{height:100%;width:0%;transition:width .05s linear}
#heatFill{background:linear-gradient(90deg,#fff,#ffcc00,#ff3300)}
#driftFill{background:linear-gradient(90deg,#8A8A8A,#fff)}
button{background:#fff;color:#000;border:none;padding:13px 28px;font-weight:800;letter-spacing:1px;text-transform:uppercase;cursor:pointer;font-size:12px;margin-top:16px}
#driftBtn{width:100%;max-width:360px;padding:26px;font-size:20px;font-family:'Orbitron',sans-serif;margin-top:18px;touch-action:none}
#driftBtn:active{background:#C0C0C0;transform:scale(.98)}
#leaderboard{max-width:360px;margin:24px auto 0;text-align:left;border:1px solid #222;padding:16px;background:#111}
#leaderboard h3{font-family:'Orbitron',sans-serif;font-size:14px;letter-spacing:2px;margin-bottom:12px;text-align:center}
#leaderboard div{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #222;font-size:14px;font-weight:700}
#leaderboard div:last-child{border-bottom:none}
</style>
</head>
<body>

<h1 class="chrome-text">Tap To Drift</h1>
<p>Zema's Mini Game • Don't Overheat</p>

<input id="playerName" type="text" placeholder="INSERT YOUR NAME" maxlength="12">
<div id="score">SCORE: 0 &nbsp;|&nbsp; BEST: 0</div>

<canvas id="game" width="360" height="320"></canvas>

<div class="bar-wrap">
  <div class="bar-label"><span>🔥 Tire Heat</span><span id="heatText">0%</span></div>
  <div class="bar"><div class="bar-fill" id="heatFill"></div></div>
</div>
<div class="bar-wrap">
  <div class="bar-label"><span>💨 Drift Meter</span><span id="driftText">100%</span></div>
  <div class="bar"><div class="bar-fill" id="driftFill" style="width:100%"></div></div>
</div>

<button id="driftBtn">HOLD TO DRIFT</button>
<br>
<button onclick="startGame()">Start / Restart</button>

<div id="leaderboard">
  <h3 class="chrome-text">Top Drifters</h3>
  <div id="boardList">No scores yet. Be the first.</div>
</div>

<script>
const canvas=document.getElementById('game'), ctx=canvas.getContext('2d');
const nameInput=document.getElementById('playerName');
let score=0, heat=0, drift=100, holding=false, playing=false, angle=0, smoke=[], currentName='', difficulty=1;
nameInput.value=localStorage.getItem('zemaPlayerName')||'';

function getBest(n){return parseInt(localStorage.getItem('zemaDriftBest_'+n.toLowerCase()))||0}
function saveScore(name,s){
  let board=JSON.parse(localStorage.getItem('zemaDriftBoard')||'[]');
  let ex=board.find(b=>b.name.toLowerCase()===name.toLowerCase());
  if(ex){ if(s>ex.score) ex.score=s; } else board.push({name,score:s});
  board.sort((a,b)=>b.score-a.score); board=board.slice(0,5);
  localStorage.setItem('zemaDriftBoard',JSON.stringify(board));
  if(s>getBest(name)) localStorage.setItem('zemaDriftBest_'+name.toLowerCase(),s);
  showBoard();
}
function showBoard(){
  let board=JSON.parse(localStorage.getItem('zemaDriftBoard')||'[]');
  document.getElementById('boardList').innerHTML = board.length
    ? board.map((b,i)=>`<div><span>${i+1}. ${b.name}</span><span>${b.score}</span></div>`).join('')
    : 'No scores yet. Be the first.';
}
function updateUI(){
  document.getElementById('heatFill').style.width=heat+'%';
  document.getElementById('driftFill').style.width=drift+'%';
  document.getElementById('heatText').innerText=Math.floor(heat)+'%';
  document.getElementById('driftText').innerText=Math.floor(drift)+'%';
  document.getElementById('score').innerHTML=currentName
    ? `DRIFTER: ${currentName.toUpperCase()}<br>SCORE: ${score} &nbsp;|&nbsp; BEST: ${getBest(currentName)}`
    : `SCORE: 0 &nbsp;|&nbsp; BEST: 0`;
}
function draw(msg){
  ctx.fillStyle='#111'; ctx.fillRect(0,0,360,320);
  // track circle
  ctx.strokeStyle='#333'; ctx.lineWidth=52;
  ctx.beginPath(); ctx.arc(180,160,105,0,Math.PI*2); ctx.stroke();
  ctx.strokeStyle='#fff'; ctx.lineWidth=2; ctx.setLineDash([10,12]);
  ctx.beginPath(); ctx.arc(180,160,105,0,Math.PI*2); ctx.stroke(); ctx.setLineDash([]);
  // smoke
  smoke=smoke.filter(s=>s.life>0);
  for(let s of smoke){ s.life--; s.r+=1.2; ctx.fillStyle=`rgba(255,255,255,${s.life/40})`; ctx.beginPath(); ctx.arc(s.x,s.y,s.r,0,Math.PI*2); ctx.fill(); }
  // car position on circle
  let x=180+Math.cos(angle)*105, y=160+Math.sin(angle)*105;
  ctx.save(); ctx.translate(x,y); ctx.rotate(angle+Math.PI/2 + (holding?0.55:0.15));
  ctx.fillStyle= heat>80 ? '#ffcc00' : '#e8e8e8'; ctx.fillRect(-18,-32,36,64);
  ctx.fillStyle='#0A0A0A'; ctx.fillRect(-12,-14,24,20); ctx.fillRect(-12,14,24,10);
  ctx.fillStyle='#fff'; ctx.fillRect(-14,-30,8,5); ctx.fillRect(6,-30,8,5);
  ctx.fillStyle='#000'; ctx.fillRect(-22,-20,6,14); ctx.fillRect(16,-20,6,14); ctx.fillRect(-22,14,6,14); ctx.fillRect(16,14,6,14);
  ctx.restore();
  if(holding && playing) smoke.push({x:x+(Math.random()*20-10),y:y+(Math.random()*20-10),r:6,life:35});
  if(msg){
    ctx.fillStyle='rgba(0,0,0,0.85)'; ctx.fillRect(0,0,360,320);
    ctx.fillStyle='#fff'; ctx.textAlign='center'; ctx.font='900 28px Orbitron';
    ctx.fillText(msg,180,145);
    ctx.font='800 16px Inter'; ctx.fillText(currentName.toUpperCase(),180,180);
    ctx.font='400 15px Inter'; ctx.fillStyle='#ccc';
    ctx.fillText('Score: '+score+'  |  Best: '+getBest(currentName),180,208);
    ctx.fillText('Tap Start to try again',180,238);
  }
}
function startGame(){
  currentName=nameInput.value.trim();
  if(!currentName){ alert('Insert nama dulu bro!'); nameInput.focus(); return; }
  localStorage.setItem('zemaPlayerName',currentName);
  score=0; heat=0; drift=100; angle=0; difficulty=1; smoke=[]; playing=true;
  updateUI(); loop();
}
function gameOver(reason){
  playing=false; holding=false;
  saveScore(currentName,score); updateUI(); draw(reason);
}
function loop(){
  if(!playing) return;
  difficulty=1+score/1200;
  if(holding){
    score+=2;
    heat+=0.55*difficulty;
    drift=Math.min(100,drift+0.9);
    angle+=0.035*difficulty;
  } else {
    heat=Math.max(0,heat-0.85);
    drift-=0.55*difficulty;
    angle+=0.012;
  }
  if(heat>=100){ heat=100; updateUI(); gameOver('TIRE EXPLODED!'); return; }
  if(drift<=0){ drift=0; updateUI(); gameOver('DRIFT ENDED!'); return; }
  draw(); updateUI();
  requestAnimationFrame(loop);
}
// controls: hold button, canvas, or spacebar
const btn=document.getElementById('driftBtn');
function press(e){ if(e) e.preventDefault(); if(playing) holding=true; }
function release(){ holding=false; }
btn.addEventListener('touchstart',press); btn.addEventListener('touchend',release);
btn.addEventListener('mousedown',press); btn.addEventListener('mouseup',release); btn.addEventListener('mouseleave',release);
canvas.addEventListener('touchstart',press); canvas.addEventListener('touchend',release);
canvas.addEventListener('mousedown',press); canvas.addEventListener('mouseup',release);
document.addEventListener('keydown',e=>{
  if(document.activeElement===nameInput){ if(e.key==='Enter') startGame(); return; }
  if(e.code==='Space'){ e.preventDefault(); holding=true; }
});
document.addEventListener('keyup',e=>{ if(e.code==='Space') holding=false; });

draw(); 
ctx.fillStyle='#fff'; ctx.textAlign='center'; ctx.font='900 22px Orbitron'; ctx.fillText('READY?',180,155);
ctx.font='400 13px Inter'; ctx.fillStyle='#888'; ctx.fillText('Insert name, then press Start',180,182);
showBoard();
if(nameInput.value){ currentName=nameInput.value; updateUI(); }
</script>
</body>
</html>
