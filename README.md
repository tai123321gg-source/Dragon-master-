# Dragon-master-
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dragon World – Đảo Rồng</title>
<style>
:root{--ink:#24304a;--gold:#f5b942;--sky:#bce9ff;--panel:#ffffffeb;--green:#4aaf79}
*{box-sizing:border-box}body{margin:0;font-family:system-ui,-apple-system,Segoe UI,sans-serif;color:var(--ink);background:linear-gradient(#a8e5ff,#e5f8ff 55%,#c9efc1);min-height:100vh}
header{padding:18px 16px;text-align:center;background:#ffffffaa;backdrop-filter:blur(8px);border-bottom:2px solid #ffffff}
h1{margin:0;font-size:clamp(25px,5vw,38px);color:#31518a;text-shadow:1px 2px #fff}header p{margin:5px 0 0}
.wrap{max-width:1000px;margin:auto;padding:16px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-bottom:14px}
.stat,.panel{background:var(--panel);border:2px solid #fff;border-radius:18px;padding:12px;box-shadow:0 5px 16px #4776a522}
.stat b{display:block;font-size:clamp(17px,3vw,24px)}.stat span{font-size:13px;color:#64718b}
.island{position:relative;overflow:hidden;border:3px solid white;border-radius:24px;min-height:290px;background:linear-gradient(#78d5ff 0 55%,#6ec7d2 55%);box-shadow:0 8px 24px #386b7a33}
.sun{position:absolute;right:9%;top:22px;font-size:48px}.cloud{position:absolute;top:35px;left:12%;font-size:38px}
.land{position:absolute;bottom:-95px;left:5%;width:90%;height:230px;border-radius:50%;background:linear-gradient(#83d66e,#4cae65);border:8px solid #d9f8a6;box-shadow:inset 0 10px #ffffff55}
.habitat{position:absolute;bottom:83px;left:10%;font-size:58px;filter:drop-shadow(0 4px 2px #285b3a44)}
.dragon{position:absolute;bottom:86px;left:48%;font-size:86px;cursor:pointer;filter:drop-shadow(0 5px 2px #285b3a44);animation:bob 2s infinite ease-in-out}
@keyframes bob{50%{transform:translateY(-9px) rotate(3deg)}}
.eggspot{position:absolute;bottom:88px;right:13%;font-size:48px}
.island-label{position:absolute;top:12px;left:12px;background:#ffffffcc;border-radius:12px;padding:7px 10px;font-weight:700}
.columns{display:grid;grid-template-columns:1.15fr .85fr;gap:14px;margin-top:14px}
h2{font-size:19px;margin:0 0 10px}.dragon-card{display:flex;align-items:center;gap:12px;background:#f3f8ff;border-radius:15px;padding:12px;margin:8px 0}
.pet{font-size:52px}.muted{color:#68758e;font-size:13px}
button{border:0;border-radius:13px;padding:11px 13px;font-weight:750;color:#24304a;background:#f4c45d;cursor:pointer;box-shadow:0 3px 0 #d69c32;transition:.12s}
button:active{transform:translateY(2px);box-shadow:0 1px 0 #d69c32}button:disabled{opacity:.45;cursor:not-allowed}
.actions{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}.actions button{min-height:48px}.blue{background:#9cdbfa;box-shadow:0 3px 0 #69b4db}.green{background:#a8e4b5;box-shadow:0 3px 0 #70bb82}.pink{background:#ffc1d6;box-shadow:0 3px 0 #e995b2}
.log{margin-top:12px;padding:10px;background:#f5f8ff;border-radius:12px;min-height:44px;font-size:14px}
.progress{height:11px;background:#e5eaf2;border-radius:20px;overflow:hidden;margin:8px 0}.progress i{display:block;height:100%;background:linear-gradient(90deg,#77d9a1,#35aa77);width:0%}
footer{text-align:center;padding:20px;color:#66748b;font-size:12px}
@media(max-width:680px){.stats{grid-template-columns:repeat(2,1fr)}.columns{grid-template-columns:1fr}.island{min-height:260px}.dragon{left:43%}}
</style>
</head>
<body>
<header><h1>🐉 DRAGON WORLD</h1><p>Nuôi rồng • Lai tạo • Xây dựng đảo của riêng bạn</p></header>
<main class="wrap">
  <section class="stats">
    <div class="stat"><b>🪙 <span id="gold">500</span></b><span>Vàng</span></div>
    <div class="stat"><b>🍖 <span id="food">100</span></b><span>Thức ăn</span></div>
    <div class="stat"><b>⭐ Lv.<span id="level">1</span></b><span>Cấp độ</span></div>
    <div class="stat"><b>🥚 <span id="eggs">0</span></b><span>Trứng</span></div>
  </section>

  <section class="island" aria-label="Đảo rồng">
    <div class="sun">☀️</div><div class="cloud">☁️</div>
    <div class="island-label">🏝️ Đảo Rồng Của Bạn</div>
    <div class="land"></div><div class="habitat">🌋</div>
    <div class="dragon" id="dragonArt" title="Nhấn để vuốt ve">🐲</div>
    <div class="eggspot" id="eggArt">🪺</div>
  </section>

  <section class="columns">
    <div class="panel">
      <h2>🐲 Rồng của bạn</h2>
      <div class="dragon-card"><div class="pet" id="pet">🐲</div><div style="flex:1"><b id="dragonName">Lửa Nhỏ</b><div class="muted" id="dragonStage">Rồng con · Hệ Lửa</div><div class="progress"><i id="xpbar"></i></div><div class="muted">Kinh nghiệm: <span id="xp">0</span>/100</div></div></div>
      <div class="actions">
        <button class="green" id="feed">🍖 Cho ăn · 20</button>
        <button class="blue" id="collect">🪙 Thu vàng · +50</button>
        <button class="pink" id="breed">🧬 Lai tạo · 150</button>
        <button id="hatch">🥚 Ấp trứng</button>
      </div>
      <div class="log" id="log" role="status">Trứng rồng đã nở! Chào mừng đến với hòn đảo của bạn.</div>
    </div>
    <div class="panel">
      <h2>🏗️ Phát triển đảo</h2>
      <p class="muted">Dùng vàng để mở rộng nơi ở cho rồng và chăm sóc chúng.</p>
      <div class="dragon-card"><div class="pet">🌳</div><div style="flex:1"><b>Khu vườn thức ăn</b><div class="muted">Nhận thêm 40 thức ăn</div></div><button class="green" id="garden">100 🪙</button></div>
      <div class="dragon-card"><div class="pet">🏡</div><div style="flex:1"><b>Mở rộng đảo</b><div class="muted">Trang trí đảo của bạn</div></div><button class="blue" id="expand">250 🪙</button></div>
      <div class="dragon-card"><div class="pet">📛</div><div style="flex:1"><b>Đổi tên rồng</b><div class="muted">Đặt tên theo ý thích</div></div><button id="rename">Đổi tên</button></div>
      <p class="muted">Mẹo: Cho rồng ăn để tăng kinh nghiệm. Đạt 100 XP để rồng tiến hóa!</p>
    </div>
  </section>
</main>
<footer>Dragon World – bản chơi thử chạy ngay trên trình duyệt.</footer>
<script>
let gold=500,food=100,level=1,xp=0,eggs=0,stage=0,dragonName='Lửa Nhỏ',expanded=false;
const $=id=>document.getElementById(id);
function say(t){$('log').textContent=t}
function render(){
 $('gold').textContent=gold;$('food').textContent=food;$('level').textContent=level;$('eggs').textContent=eggs;$('xp').textContent=xp;
 $('xpbar').style.width=xp+'%';$('dragonName').textContent=dragonName;
 const forms=['🐣','🐲','🐉'];$('pet').textContent=forms[stage];$('dragonArt').textContent=forms[stage];
 $('dragonStage').textContent=['Rồng con · Hệ Lửa','Rồng trưởng thành · Hệ Lửa','Rồng tiến hóa · Hệ Lửa'][stage];
 $('eggArt').textContent=eggs?'🥚 × '+eggs:'🪺';
 $('feed').disabled=food<20;$('breed').disabled=gold<150;$('garden').disabled=gold<100;$('expand').disabled=gold<250||expanded;
}
$('feed').onclick=()=>{if(food<20)return;food-=20;xp+=25;if(xp>=100){xp-=100;stage=Math.min(2,stage+1);level++;say('✨ Tuyệt vời! '+dragonName+' đã tiến hóa lên cấp '+level+'!');}else say(dragonName+' ăn ngon lành! +25 XP.');render()};
$('collect').onclick=()=>{gold+=50;say('Bạn thu hoạch được 50 vàng từ nơi ở của rồng!');render()};
$('breed').onclick=()=>{if(gold<150)return;gold-=150;eggs++;say('🧬 Lai tạo thành công! Bạn nhận được một trứng rồng bí ẩn.');render()};
$('hatch').onclick=()=>{if(!eggs){say('Bạn chưa có trứng. Hãy lai tạo để nhận trứng nhé!');return;}eggs--;const names=['Rồng Mây','Tia Chớp','Sương Lam','Than Hồng'];dragonName=names[Math.floor(Math.random()*names.length)];stage=0;xp=0;say('🎉 Trứng nở rồi! Rồng mới tên là '+dragonName+'!');render()};
$('garden').onclick=()=>{if(gold<100)return;gold-=100;food+=40;say('Khu vườn thu hoạch được 40 thức ăn!');render()};
$('expand').onclick=()=>{if(gold<250||expanded)return;gold-=250;expanded=true;$('island').style.background='linear-gradient(#78d5ff 0 55%,#83d7bd 55%)';$('habitat').textContent='🌋🏡';say('🏝️ Đảo đã được mở rộng! Khu đất mới sẵn sàng.');render()};
$('rename').onclick=()=>{const n=prompt('Tên mới cho rồng của bạn:',dragonName);if(n&&n.trim()){dragonName=n.trim().slice(0,22);say('Đã đổi tên rồng thành '+dragonName+'.');render()}};
$('dragonArt').onclick=()=>say(dragonName+' vui vẻ khi được vuốt ve! 💚');
render();
</script>
</body>
</html>
