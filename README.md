# Shadow

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Shadow</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:sans-serif;color:#fff;text-align:center;background:#050510 url('8db00c01-2980-45b0-bfb7-8ac9d44c0b4f.gif') center/cover fixed no-repeat;min-height:100vh;padding-bottom:40px}
.overlay{position:fixed;inset:0;background:rgba(5,5,16,.6);z-index:-1}
nav{display:flex;justify-content:space-between;align-items:center;max-width:900px;margin:14px auto;padding:12px 20px;background:rgba(15,18,30,.85);border:1px solid rgba(255,255,255,.2);border-radius:50px;width:92%}
.logo{font-weight:800;letter-spacing:2px;color:#00d2ff;text-transform:uppercase}
header{padding:25px 15px 10px}
h1{font-size:2.4rem;letter-spacing:4px;text-transform:uppercase;text-shadow:0 0 15px #fff,0 0 25px #00d2ff}
#search{width:90%;max-width:500px;padding:12px 18px;margin:15px auto;border-radius:30px;border:1px solid #00d2ff;background:rgba(15,18,30,.9);color:#fff;font-size:1rem;outline:none}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px;max-width:900px;margin:15px auto;padding:0 16px}
.card{background:rgba(15,18,30,.82);border:1px solid rgba(255,255,255,.2);border-radius:16px;padding:18px;display:flex;flex-direction:column;justify-content:space-between}
.card h2{font-size:1.15rem;margin-bottom:6px}
.card p{font-size:.85rem;color:#b8c6db;margin-bottom:12px}
.btn{display:block;width:100%;padding:10px;border-radius:25px;border:none;font-weight:bold;color:#fff;text-decoration:none;background:linear-gradient(90deg,#00d2ff,#3a7bd5);cursor:pointer;font-size:.92rem}
.red{background:linear-gradient(90deg,#ff416c,#ff4b2b)}
.green{background:linear-gradient(90deg,#10b981,#059669)}
#modal{display:none;position:fixed;inset:0;background:rgba(5,5,15,.97);z-index:99;flex-direction:column;align-items:center;justify-content:center;padding:10px}
.m-top{display:flex;justify-content:space-between;width:320px;margin-bottom:10px;align-items:center}
.x-btn{background:#ff416c;color:#fff;border:none;padding:6px 14px;border-radius:20px;font-weight:bold}
canvas{background:#0d1117;border:2px solid #00d2ff;border-radius:12px;touch-action:none}
.dpad{display:none;grid-template-columns:repeat(3,56px);gap:8px;margin-top:12px}
.dpad button{height:48px;background:rgba(0,210,255,.2);border:1px solid #00d2ff;color:#fff;font-size:1.2rem;border-radius:10px}
#bb-board{display:none;grid-template-columns:repeat(8,34px);gap:3px;background:#161b22;padding:8px;border-radius:10px;border:2px solid #00d2ff}
.cell{width:34px;height:34px;background:#21262d;border-radius:4px}
.cell.on{background:#00d2ff}
#bb-tray{display:none;gap:14px;margin-top:14px}
.piece{display:grid;gap:2px;padding:6px;background:rgba(255,255,255,.08);border:2px solid transparent;border-radius:8px}
.piece.sel{border-color:#00d2ff}
.mini{width:14px;height:14px}
</style>
</head>
<body>
<div class="overlay"></div>
<nav><span class="logo">Shadow</span><span>Mobile Hub</span></nav>
<header><h1>Shadow</h1></header>
<input id="search" placeholder="Search games..." onkeyup="filter()">
<main class="grid">
  <div class="card" data-n="block blast"><h2>Block Blast</h2><p>Tap a shape below, then tap the grid to clear lines.</p><button class="btn" onclick="openGame('bb')">Play Block Blast</button></div>
  <div class="card" data-n="roblox"><h2>Roblox</h2><p>Stream Roblox in your browser via cloud gaming.</p><a href="https://now.gg" target="_blank" class="btn red">Launch Roblox</a></div>
  <div class="card" data-n="call of duty mobile cod"><h2>COD Mobile</h2><p>Launch Call of Duty Mobile via cloud gaming.</p><a href="https://now.gg" target="_blank" class="btn red">Launch COD</a></div>
  <div class="card" data-n="rainbow six mobile siege r6"><h2>Rainbow Six Mobile</h2><p>Tactical 5v5 Siege operators via cloud play.</p><a href="https://now.gg" target="_blank" class="btn red">Launch R6 Siege</a></div>
  <div class="card" data-n="minecraft"><h2>Minecraft Classic</h2><p>Free official browser Minecraft creative mode.</p><a href="https://minecraft.net" target="_blank" class="btn green">Play Minecraft</a></div>
  <div class="card" data-n="snake"><h2>Neon Snake</h2><p>Classic arcade snake with phone D-Pad controls.</p><button class="btn" onclick="openGame('snake')">Play Snake</button></div>
  <div class="card" data-n="astro flap flappy"><h2>Astro Flap</h2><p>Tap anywhere on screen to dodge space barriers.</p><button class="btn" onclick="openGame('flap')">Play Astro Flap</button></div>
  <div class="card" data-n="breaker bricks"><h2>Cosmic Breaker</h2><p>Slide finger to bounce ball and smash bricks.</p><button class="btn" onclick="openGame('brick')">Play Breaker</button></div>
</main>
<div id="modal">
  <div class="m-top"><b id="m-title" style="color:#00d2ff">Game</b><span id="score">Score: 0</span><button class="x-btn" onclick="closeGame()">Exit</button></div>
  <canvas id="cv" width="320" height="360"></canvas>
  <div id="bb-board"></div>
  <div id="bb-tray"></div>
  <div class="dpad" id="dpad"><div></div><button onclick="dir(0,-1)">▲</button><div></div><button onclick="dir(-1,0)">◀</button><button onclick="dir(0,1)">▼</button><button onclick="dir(1,0)">▶</button></div>
</div>
<script>
const modal=document.getElementById('modal'),cv=document.getElementById('cv'),ctx=cv.getContext('2d'),dpad=document.getElementById('dpad'),bbB=document.getElementById('bb-board'),bbT=document.getElementById('bb-tray'),scEl=document.getElementById('score');
let loopId=null,dx=1,dy=0;
function filter(){let q=document.getElementById('search').value.toLowerCase();document.querySelectorAll('.card').forEach(c=>c.style.display=c.dataset.n.includes(q)?'flex':'none')}
function closeGame(){clearInterval(loopId);cancelAnimationFrame(loopId);modal.style.display=cv.style.display=dpad.style.display=bbB.style.display=bbT.style.display='none';cv.onclick=cv.ontouchmove=cv.ontouchstart=null}
function openGame(g){closeGame();modal.style.display='flex';scEl.textContent='Score: 0';if(g=='bb')startBB();if(g=='snake')startSnake();if(g=='flap')startFlap();if(g=='brick')startBrick()}
const shapes=[[[1,1],[1,1]],[[1,1,1]],[[1],[1],[1]],[[1,1],[1,0]],[[1,1,1],[0,1,0]],[[1]]];
let grid,pcs,sel,bbSc;
function startBB(){document.getElementById('m-title').textContent='Block Blast';bbB.style.display='grid';bbT.style.display='flex';grid=Array(64).fill(0);bbSc=0;newPcs();drawBB()}
function newPcs(){pcs=[0,1,2].map(()=>shapes[Math.floor(Math.random()*shapes.length)]);sel=0}
function drawBB(){
  bbB.innerHTML='';grid.forEach((v,i)=>{let d=document.createElement('div');d.className='cell'+(v?' on':'');d.onclick=()=>putPc(Math.floor(i/8),i%8);bbB.appendChild(d)});
  bbT.innerHTML='';pcs.forEach((s,idx)=>{if(!s)return;let p=document.createElement('div');p.className='piece'+(sel==idx?' sel':'');p.style.gridTemplateColumns=`repeat(${s[0].length},14px)`;p.onclick=()=>{sel=idx;drawBB()};s.forEach(r=>r.forEach(v=>{let m=document.createElement('div');m.className='mini';m.style.background=v?'#00d2ff':'transparent';p.appendChild(m)}));bbT.appendChild(p)});
}
function putPc(r,c){
  let s=pcs[sel];if(!s)return;
  for(let y=0;y<s.length;y++)for(let x=0;x<s[0].length;x++)if(s[y][x]&&(r+y>7||c+x>7||grid[(r+y)*8+c+x]))return;
  for(let y=0;y<s.length;y++)for(let x=0;x<s[0].length;x++)if(s[y][x]){grid[(r+y)*8+c+x]=1;bbSc+=5}
  pcs[sel]=null;sel=pcs.findIndex(p=>p);if(sel<0)newPcs();
  let rows=[],cols=[];
  for(let i=0;i<8;i++){if([0,1,2,3,4,5,6,7].every(x=>grid[i*8+x]))rows.push(i);if([0,1,2,3,4,5,6,7].every(y=>grid[y*8+i]))cols.push(i)}
  rows.forEach(y=>{for(let x=0;x<8;x++)grid[y*8+x]=0;bbSc+=50});cols.forEach(x=>{for(let y=0;y<8;y++)grid[y*8+x]=0;bbSc+=50});
  scEl.textContent='Score: '+bbSc;drawBB();
}
function dir(nx,ny){if(nx!=-dx&&ny!=-dy){dx=nx;dy=ny}}
function startSnake(){
  document.getElementById('m-title').textContent='Neon Snake';cv.style.display='block';cv.height=320;dpad.style.display='grid';
  let sn=[{x:8,y:8}],fd={x:12,y:8},sc=0;dx=1;dy=0;
  loopId=setInterval(()=>{
    let h={x:sn[0].x+dx,y:sn[0].y+dy};
    if(h.x<0||h.x>15||h.y<0||h.y>15||sn.some(s=>s.x==h.x&&s.y==h.y))return startSnake();
    sn.unshift(h);
    if(h.x==fd.x&&h.y==fd.y){sc+=10;scEl.textContent='Score: '+sc;fd={x:Math.floor(Math.random()*16),y:Math.floor(Math.random()*16)}}else sn.pop();
    ctx.fillStyle='#0d1117';ctx.fillRect(0,0,320,320);ctx.fillStyle='#ff416c';ctx.fillRect(fd.x*20+2,fd.y*20+2,16,16);ctx.fillStyle='#00d2ff';sn.forEach(s=>ctx.fillRect(s.x*20+1,s.y*20+1,18,18));
  },150);
}
function startFlap(){
  document.getElementById('m-title').textContent='Astro Flap';cv.style.display='block';cv.height=360;
  let y=180,v=0,ps=[],f=0,sc=0;cv.onclick=()=>v=-6;cv.ontouchstart=e=>{e.preventDefault();v=-6};
  function step(){
    f++;v+=.35;y+=v;if(f%90==0)ps.push({x:320,t:Math.random()*160+40,p:0});
    ctx.fillStyle='#0d1117';ctx.fillRect(0,0,320,360);ctx.fillStyle='#00d2ff';ctx.beginPath();ctx.arc(60,y,11,0,6.28);ctx.fill();ctx.fillStyle='#3a7bd5';
    for(let i=ps.length-1;i>=0;i--){
      let p=ps[i];p.x-=2.5;ctx.fillRect(p.x,0,42,p.t);ctx.fillRect(p.x,p.t+110,42,360);
      if(!p.p&&p.x+42<60){p.p=1;scEl.textContent='Score: '+(++sc)}
      if(70>p.x&&50<p.x+42&&(y-10<p.t||y+10>p.t+110))return startFlap();
      if(p.x<-50)ps.splice(i,1);
    }
    if(y>360||y<0)return startFlap();loopId=requestAnimationFrame(step);
  }
  loopId=requestAnimationFrame(step);
}
function startBrick(){
  document.getElementById('m-title').textContent='Cosmic Breaker';cv.style.display='block';cv.height=360;
  let px=120,bx=160,by=220,vx=3,vy=-3,sc=0,bs=[];
  for(let r=0;r<4;r++)for(let c=0;c<6;c++)bs.push({x:c*50+12,y:r*22+25,a:1});
  cv.ontouchmove=e=>{e.preventDefault();px=e.touches[0].clientX-cv.getBoundingClientRect().left-40};
  function step(){

bx+=vx;by+=vy;if(bx<7||bx>313)vx=-vx;if(by<7)vy=-vy;if(by>330&&bx>px&&bx<px+80)vy=-Math.abs(vy);if(by>360)return startBrick();
ctx.fillStyle='#0d1117';ctx.fillRect(0,0,320,360);
bs.forEach(b=>{if(!b.a)return;if(bx>b.x&&bx<b.x+44&&by>b.y&&by<b.y+16){b.a=0;vy=-vy;sc+=10;scEl.textContent='Score: '+sc}ctx.fillStyle='#3a7bd5';ctx.fillRect(b.x,b.y,44,16)});
ctx.fillStyle='#00d2ff';ctx.fillRect(px,335,80,10);ctx.fillStyle='#ff416c';ctx.beginPath();ctx.arc(bx,by,7,0,6.28);ctx.fill();
loopId=requestAnimationFrame(step);
}
loopId=requestAnimationFrame(step);
}
</script>
</body>
</html>