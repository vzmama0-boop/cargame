
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Zema's | Chrome Racer</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Inter:wght@400;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',sans-serif}
body{background:#0A0A0A;color:#fff;text-align:center;padding:20px 16px;overflow:hidden}
.chrome-text{font-family:'Orbitron',sans-serif;font-weight:900;letter-spacing:2px;text-transform:uppercase;background:linear-gradient(110deg,#8A8A8A,#fff,#C0C0C0,#6E6E6E,#fff,#8A8A8A);background-size:250% 100%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;animation:move 3.5s linear infinite}
@keyframes move{0%{background-position:250% 0}100%{background-position:-250% 0}}
h1{font-size:32px;margin-bottom:4px}
p{color:#888;font-size:12px;letter-spacing:2px;text-transform:uppercase;font-weight:800;margin-bottom:16px}
#score{font-family:'Orbitron',sans-serif;font-size:18px;margin-bottom:12px}
canvas{background:#111;border:1px solid #333;display:block;margin:auto;max-width:100%;touch-action:none}
button{margin-top:16px;background:#fff;color:#000;border:none;padding:13px 28px;font-weight:800;letter-spacing:1px;text-transform:uppercase;cursor:pointer;font-size:12px}
.controls{display:flex;gap:10px;justify-content:center;margin-top:12px}
.controls button{flex:1;max-width:160px;padding:18px;font-size:20px}
</style>
</head>
<body>

<h1 class="chrome-text">Chrome Racer</h1>
<p>Zema's Mini Game • Dodge Traffic</p>
<div id="score">SCORE: 0 &nbsp;|&nbsp; BEST: 0</div>

<canvas id="game" width="360" height="520"></canvas>

<div class="controls">
  <button id="leftBtn">◀</button>
  <button id="rightBtn">▶</button>
</div>
<button onclick="startGame()">Start / Restart</button>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
let player, enemies, score, best = localStorage.getItem('zemaBest') || 0, speed, gameOver, keys = {}, roadOffset = 0;

function startGame(){
  player = {x: 155, y: 430, w: 50, h: 80};
  enemies = [];
  score = 0;
  speed = 5;
  gameOver = false;
  loop();
}
function spawnEnemy(){
  const lanes = [35, 125, 215, 295];
  const lane = lanes[Math.floor(Math.random()*lanes.length)];
  enemies.push({x: lane, y: -90, w: 50, h: 80, color: ['#fff','#C0C0C0','#555','#999'][Math.floor(Math.random()*4)]});
}
function drawCar(x,y,w,h,color,isPlayer){
  ctx.fillStyle = color;
  ctx.fillRect(x, y, w, h); // body
  ctx.fillStyle = '#0A0A0A';
  ctx.fillRect(x+8, y+18, w-16, 22); // windshield
  ctx.fillRect(x+8, y+h-32, w-16, 14); // rear window
  ctx.fillStyle = isPlayer ? '#fff' : '#ffcc00';
  ctx.fillRect(x+5, y+4, 10, 6);
  ctx.fillRect(x+w-15, y+4, 10, 6);
  ctx.fillStyle = '#000';
  ctx.fillRect(x-4, y+12, 6, 16); ctx.fillRect(x+w-2, y+12, 6, 16);
  ctx.fillRect(x-4, y+h-28, 6, 16); ctx.fillRect(x+w-2, y+h-28, 6, 16);
}
function loop(){
  if(gameOver) return;
  // move player
  if(keys['ArrowLeft'] || keys['a']) player.x -= 6;
  if(keys['ArrowRight'] || keys['d']) player.x += 6;
  player.x = Math.max(10, Math.min(canvas.width - player.w - 10, player.x));

  // road
  ctx.fillStyle = '#111'; ctx.fillRect(0,0,canvas.width,canvas.height);
  roadOffset = (roadOffset + speed) % 60;
  ctx.fillStyle = '#fff';
  for(let laneX of [95, 185, 275]){
    for(let y = -60 + roadOffset; y < canvas.height; y += 60){
      ctx.fillRect(laneX, y, 4, 35);
    }
  }
  ctx.fillStyle = '#333'; ctx.fillRect(0,0,8,canvas.height); ctx.fillRect(canvas.width-8,0,8,canvas.height);

  // spawn + move enemies
  if(Math.random() < 0.02 + score/8000) spawnEnemy();
  enemies = enemies.filter(e => e.y < canvas.height + 90);
  
  for(let e of enemies){
    e.y += speed;
    drawCar(e.x, e.y, e.w, e.h, e.color, false);
    // collision
    if(player.x < e.x + e.w && player.x + player.w > e.x && player.y < e.y + e.h && player.y + player.h > e.y){
      gameOver = true;
      if(score > best){ best = score; localStorage.setItem('zemaBest', best); }
      ctx.fillStyle = 'rgba(0,0,0,0.85)'; ctx.fillRect(0,0,canvas.width,canvas.height);
      ctx.fillStyle = '#fff'; ctx.font = '900 32px Orbitron'; ctx.textAlign = 'center';
      ctx.fillText('CRASHED!', 180, 240);
      ctx.font = '700 16px Inter'; ctx.fillText('Score: ' + score, 180, 275);
      ctx.fillText('Tap Start to try again', 180, 305);
    }
  }

  drawCar(player.x, player.y, player.w, player.h, '#e8e8e8', true);
  score++;
  if(score % 500 === 0) speed += 0.7; // get faster
  document.getElementById('score').innerText = `SCORE: ${score}  |  BEST: ${best}`;
  requestAnimationFrame(loop);
}

document.addEventListener('keydown', e => keys[e.key] = true);
document.addEventListener('keyup', e => keys[e.key] = false);

// phone controls
function hold(id, key){
  const btn = document.getElementById(id);
  btn.addEventListener('touchstart', e => {e.preventDefault(); keys[key]=true});
  btn.addEventListener('touchend', () => keys[key]=false);
  btn.addEventListener('mousedown', () => keys[key]=true);
  btn.addEventListener('mouseup', () => keys[key]=false);
}
hold('leftBtn','ArrowLeft'); hold('rightBtn','ArrowRight');

// draw start screen
ctx.fillStyle='#111'; ctx.fillRect(0,0,360,520);
ctx.fillStyle='#fff'; ctx.font='900 24px Orbitron'; ctx.textAlign='center';
ctx.fillText('READY?',180,250);
ctx.font='400 14px Inter'; ctx.fillStyle='#888';
ctx.fillText('Press Start / Restart',180,280);
document.getElementById('score').innerText = `SCORE: 0  |  BEST: ${best}`;
</script>
</body>
</html>
