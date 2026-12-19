
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Zema's | Tap To Drift</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Inter:wght@400;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',sans-serif;-webkit-tap-highlight-color:transparent}
body{background:#0A0A0A;color:#fff;text-align:center;padding:24px 16px 40px;user-select:none;overflow-x:hidden;position:relative;min-height:100dvh}
.chrome-text{font-family:'Orbitron',sans-serif;font-weight:900;letter-spacing:2px;text-transform:uppercase;background:linear-gradient(110deg,#8A8A8A,#fff,#C0C0C0,#6E6E6E,#fff,#8A8A8A);background-size:250% 100%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:move 3.5s linear infinite}
@keyframes move{0%{background-position:250% 0}100%{background-position:-250% 0}}

/* BACKGROUND CANTIK - CHROME + PURPLE GLOW */
.chrome-bg{position:fixed;inset:0;z-index:-1;overflow:hidden;background:#0A0A0A}
.chrome-bg::before{content:"";position:absolute;inset:-50%;background:radial-gradient(ellipse 60% 40% at 20% 20%,rgba(147,51,234,.28),transparent 60%),radial-gradient(ellipse 50% 40% at 80% 30%,rgba(255,255,255,.16),transparent 60%),radial-gradient(ellipse 50% 40% at 50% 85%,rgba(88,28,135,.35),transparent 60%),linear-gradient(115deg,#0A0A0A 0%,#1A0A2A 20%,#3A3A3A 35%,#0A0A0A 50%,#2A0A4A 65%,#0A0A0A 80%,#1F1F1F 100%);background-size:200% 200%;animation:chromeBg 10s ease-in-out infinite alternate}
@keyframes chromeBg{0%{transform:rotate(0deg) scale(1);background-position:0% 0%}100%{transform:rotate(-2deg) scale(1.1);background-position:0% 100%}}
.chrome-wave{position:absolute;left:-20%;width:140%;height:160px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.20),rgba(192,132,252,.35),rgba(255,255,255,.20),transparent);transform:rotate(-8deg);filter:blur(12px);animation:waveMove 6s ease-in-out infinite alternate}
.wave1{top:12%}.wave2{top:62%;opacity:.65;animation-delay:1.5s}
@keyframes waveMove{0%{transform:translateX(-8%) rotate(-8deg)}100%{transform:translateX(8%) rotate(-8deg)}}

h1{font-size:34px;margin-bottom:4px}
p{color:#aaa;font-size:12px;letter-spacing:3px;text-transform:uppercase;font-weight:800;margin-bottom:18px}
.line{width:60px;height:2px;background:linear-gradient(90deg,transparent,#9333EA,#fff,#581C87,transparent);margin:0 auto 20px}
input{width:100%;max-width:360px;padding:14px;background:rgba(17,17,17,.85);border:1px solid #333;color:#fff;text-align:center;font-size:16px;font-weight:800;letter-spacing:1px;text-transform:uppercase;outline:none;backdrop-filter:blur(6px)}
input:focus{border-color:#9333EA;box-shadow:0 0 18px rgba(147,51,234,.45)}
#score{font-family:'Orbitron',sans-serif;font-size:15px;margin:14px 0;line-height:1.8;text-shadow:0 2px 12px rgba(0,0,0,.8)}
canvas{background:rgba(10,10,15,.88);border:1px solid #3B0764;box-shadow:0 0 35px rgba(147,51,234,.35),inset 0 0 40px rgba(0,0,0,.7);display:block;margin:auto;max-width:100%;touch-action:none}
.bar-wrap{max-width:360px;margin:14px auto 0;text-align:left}
.bar-label{display:flex;justify-content:space-between;font-size:11px;font-weight:800;letter-spacing:1px;text-transform:uppercase;margin-bottom:6px}
.bar{height:14px;background:rgba(34,34,34,.9);border:1px solid #333;overflow:hidden}
.bar-fill{height:100%;width:0%}
#heatFill{background:linear-gradient(90deg,#fff,#ffcc00,#ff3300)}
#driftFill{background:linear-gradient(90deg,#581C87,#9333EA,#E9D5FF)}
button{background:#fff;color:#000;border:none;padding:13px 28px;font-weight:800;letter-spacing:1px;text-transform:uppercase;cursor:pointer;font-size:12px;margin-top:16px}
#driftBtn{width:100%;max-width:360px;padding:26px;font-size:20px;font-family:'Orbitron',sans-serif;margin-top:18px;touch-action:none;background:linear-gradient(110deg,#2E1065,#7C3AED,#fff,#581C87,#2E1065);background-size:250% 100%;color:#fff;animation:move 3.5s linear infinite;box-shadow:0 0 25px rgba(147,51,234,.55);border:1px solid #A855F7}
#driftBtn:active{transform:scale(.98)}
#leaderboard{max-width:360px;margin:26px auto 0;text-align:left;border:1px solid #3B0764;padding:18px;background:rgba(17,17,17,.85);backdrop-filter:blur(6px);box-shadow:0 0 25px rgba(88,28,135,.35)}
#leaderboard h3{font-family:'Orbitron',sans-serif;font-size:14px;letter-spacing:2px;margin-bottom:12px;text-align:center}
#leaderboard div{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #2A2A2A;font-size:14px;font-weight:700}
#leaderboard div:last-child{border-bottom:none}
footer{margin-top:28px;color:#888;font-size:12px;letter-spacing:1px;line-height:2}
</style>
</head>
<body>

<div class="chrome-bg"><div class="chrome-wave wave1"></div><div class="chrome-wave wave2"></div></div>

<h1 class="chrome-text">Tap To Drift</h1>
<p>Figure 8 • Dark Purple Metallic</p>
<div class="line"></div>

<input id="playerName" type="text" placeholder="INSERT YOUR NAME" maxlength="12">
<div id="score">SCORE: 0 &nbsp;|&nbsp; BEST: 0</div>

<canvas id="game" width="360" height="340"></canvas>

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

<footer>© 2026 Zema — Built for the love of cars</footer>

<script>
const canvas=document.getElementById('game'), ctx=canvas.getContext('2d');
const nameInput=document.getElementById('playerName');
let score=0, heat=0, drift=100, holding=false, playing=false, t=0, smoke=[], skid=[], currentName='', difficulty=1;
nameInput.value=localStorage.getItem('zemaPlayerName')||'';

// FIGURE 8 PATH
function fig8(time){
  const cx=180, cy=170, a=128;
  return {
    x: cx + a * Math.sin(time),
    y: cy + a * Math.sin(time) * Math.cos(time) * 1.05
  };
}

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
function drawTrack(){
  // glow under track
  ctx.lineCap='round'; ctx.lineJoin='round';
  for(let pass of [{w:58,c:'rgba(147,51,234,0.18)'},{w:50,c:'#1C1C22'},{w:50,c:'transparent'}]){
    ctx.strokeStyle=pass.c; ctx.lineWidth=pass.w; ctx.beginPath();
    for(let i=0;i<=140;i++){ let p=fig8(i/140*Math.PI*2); i===0?ctx.moveTo(p.x,p.y):ctx.lineTo(p.x,p.y); }
    ctx.closePath(); ctx.stroke();
  }
  // edge lines
  ctx.strokeStyle='rgba(255,255,255,0.55)'; ctx.lineWidth=2; ctx.setLineDash([8,10]);
  ctx.beginPath();
  for(let i=0;i<=140;i++){ let p=fig8(i/140*Math.PI*2); i===0?ctx.moveTo(p.x,p.y):ctx.lineTo(p.x,p.y); }
  ctx.closePath(); ctx.stroke(); ctx.setLineDash([]);
  // center crossover glow
  let g=ctx.createRadialGradient(180,170,0,180,170,45);
  g.addColorStop(0,'rgba(168,85,247,0.35)'); g.addColorStop(1,'transparent');
  ctx.fillStyle=g; ctx.fillRect(120,110,120,120);
}
function draw(msg){
  ctx.clearRect(0,0,360,340);
  ctx.fillStyle='#0B0B10'; ctx.fillRect(0,0,360,340);
  drawTrack();
  // skid marks
  for(let s of skid){ ctx.fillStyle=`rgba(0,0,0,${s.life/120})`; ctx.beginPath(); ctx.arc(s.x,s.y,3,0,Math.PI*2); ctx.fill(); s.life--; }
  skid=skid.filter(s=>s.life>0);
  // smoke purple/white
  smoke=smoke.filter(s=>s.life>0);
  for(let s of smoke){ s.life--; s.r+=1.1; s.y-=0.4; ctx.fillStyle=s.purple?`rgba(192,132,252,${s.life/55})`:`rgba(255,255,255,${s.life/45})`; ctx.beginPath(); ctx.arc(s.x,s.y,s.r,0,Math.PI*2); ctx.fill(); }

  let pos=fig8(t), next=fig8(t+0.02);
  let angle=Math.atan2(next.y-pos.y,next.x-pos.x);

  // underglow
  let glow=ctx.createRadialGradient(pos.x,pos.y,0,pos.x,pos.y,48);
  glow.addColorStop(0,'rgba(147,51,234,0.75)'); glow.addColorStop(1,'transparent');
  ctx.fillStyle=glow; ctx.beginPath(); ctx.arc(pos.x,pos.y,48,0,Math.PI*2); ctx.fill();

  ctx.save(); ctx.translate(pos.x,pos.y); ctx.rotate(angle + (holding?0.55:0.12));
  // shadow
  ctx.fillStyle='rgba(0,0,0,0.55)'; ctx.fillRect(-16,-28,38,66);
  // DARK PURPLE METALLIC BODY
  let body=ctx.createLinearGradient(-18,0,18,0);
  body.addColorStop(0,'#1E0538'); body.addColorStop(0.28,'#4C1D95'); body.addColorStop(0.5,'#A855F7');
  body.addColorStop(0.62,'#F3E8FF'); body.addColorStop(0.78,'#6D28D9'); body.addColorStop(1,'#17032E');
  if(heat>82){ body=ctx.createLinearGradient(-18,0,18,0); body.addColorStop(0,'#3B0764'); body.addColorStop(.5,'#F59E0B'); body.addColorStop(1,'#581C87'); }
  ctx.fillStyle=body;
  ctx.beginPath(); ctx.roundRect(-18,-34,36,68,9); ctx.fill();
  ctx.strokeStyle='rgba(233,213,255,0.8)'; ctx.lineWidth=1; ctx.stroke();
  // hood shine
  ctx.fillStyle='rgba(255,255,255,0.35)'; ctx.fillRect(-3,-32,5,26);
  // windshield + roof + rear
  ctx.fillStyle='#0A0A12'; ctx.beginPath(); ctx.roundRect(-12,-15,24,19,4); ctx.fill();
  let roof=ctx.createLinearGradient(-12,0,12,0); roof.addColorStop(0,'#2E1065'); roof.addColorStop(.5,'#8B5CF6'); roof.addColorStop(1,'#1E0538');
  ctx.fillStyle=roof; ctx.fillRect(-11,5,22,15);
  ctx.fillStyle='#0A0A12'; ctx.fillRect(-11,21,22,8);
  // headlights / taillights
  ctx.fillStyle='#FFF7CC'; ctx.shadowColor='#FDE68A'; ctx.shadowBlur=10;
  ctx.fillRect(-14,-33,9,5); ctx.fillRect(5,-33,9,5);
  ctx.fillStyle='#FF2255'; ctx.shadowColor='#FF2255';
  ctx.fillRect(-14,29,9,4); ctx.fillRect(5,29,9,4);
  ctx.shadowBlur=0;
  // spoiler
  ctx.fillStyle='#120224'; ctx.fillRect(-20,30,40,6);
  ctx.fillStyle='#A855F7'; ctx.fillRect(-20,30,40,2);
  // wheels
  ctx.fillStyle='#050505';
  ctx.fillRect(-22,-22,6,15); ctx.fillRect(16,-22,6,15); ctx.fillRect(-22,13,6,15); ctx.fillRect(16,13,6,15);
  ctx.restore();

  if(holding && playing){
    smoke.push({x:pos.x+(Math.random()*24-12),y:pos.y+(Math.random()*24-12),r:6,life:38,purple:Math.random()>0.5});
    skid.push({x:pos.x,y:pos.y,life:110});
  }
  if(msg){
    ctx.fillStyle='rgba(0,0,0,0.86)'; ctx.fillRect(0,0,360,340);
    ctx.fillStyle='#fff'; ctx.textAlign='center'; ctx.font='900 27px Orbitron';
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
  score=0; heat=0; drift=100; t=0; difficulty=1; smoke=[]; skid=[]; playing=true;
  updateUI(); loop();
}
function gameOver(reason){ playing=false; holding=false; saveScore(currentName,score); updateUI(); draw(reason); }
function loop(){
  if(!playing) return;
  difficulty=1+score/1200;
  if(holding){ score+=2; heat+=0.55*difficulty; drift=Math.min(100,drift+0.9); t+=0.022*difficulty; }
  else { heat=Math.max(0,heat-0.85); drift-=0.55*difficulty; t+=0.008; }
  if(heat>=100){ heat=100; updateUI(); gameOver('TIRE EXPLODED!'); return; }
  if(drift<=0){ drift=0; updateUI(); gameOver('DRIFT ENDED!'); return; }
  draw(); updateUI(); requestAnimationFrame(loop);
}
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
ctx.fillStyle='#fff'; ctx.textAlign='center'; ctx.font='900 22px Orbitron'; ctx.fillText('READY?',180,160);
ctx.font='400 13px Inter'; ctx.fillStyle='#bbb'; ctx.fillText('Insert name, then press Start',180,187);
showBoard();
if(nameInput.value){ currentName=nameInput.value; updateUI(); }
</script>
</body>
</html>
