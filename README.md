<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>描いた剣で戦うゲーム</title>
<style>
*{box-sizing:border-box;user-select:none;margin:0;padding:0}
body{background:#0f172a;color:#f8fafc;font-family:sans-serif;overflow:hidden;height:100vh;display:flex;flex-direction:column}
button{cursor:pointer;border:none;border-radius:6px;font-weight:bold;padding:8px 12px}
.screen{display:none;width:100%;height:100%;flex-direction:column}
.screen.active{display:flex}
.bar{display:flex;justify-content:space-between;align-items:center;padding:8px;background:#1e293b;gap:6px;flex-wrap:wrap}
.c-btn{width:24px;height:24px;border-radius:50%;border:2px solid transparent}
.c-btn.active{border-color:#fff}
.s-btn{background:#334155;color:#fff;padding:4px 8px}
.s-btn.active{background:#38bdf8;color:#000}
.main{display:flex;flex:1;gap:8px;padding:8px;overflow:hidden}
@media(max-width:700px){.main{flex-direction:column}}
.wrap{position:relative;flex:2;background:#0b1120;border:2px solid #38bdf8;border-radius:10px;touch-action:none}
canvas{display:block;width:100%;height:100%}
.info{flex:1;background:#1e293b;border-radius:10px;padding:10px;font-size:12px;overflow-y:auto}
table{width:100%;border-collapse:collapse;margin:6px 0}
th,td{border:1px solid #334155;padding:4px;text-align:left}
.hud{position:absolute;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;pointer-events:none}
.hud button{pointer-events:auto}
.ctrls{position:absolute;bottom:16px;right:16px;display:flex;gap:10px}
.act{width:64px;height:64px;border-radius:50%;color:#fff;font-size:12px}
#banner{position:absolute;top:30%;left:50%;transform:translate(-50%,-50%);font-size:28px;font-weight:bold;color:#fbbf24;text-shadow:0 2px 8px #000;pointer-events:none;display:none}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.85);align-items:center;justify-content:center;text-align:center;z-index:50}
.modal.active{display:flex}
.card{background:#1e293b;border:2px solid #38bdf8;padding:24px;border-radius:12px;max-width:360px}
</style>
</head>
<body>
<div id="s-draw" class="screen active">
  <div class="bar">
    <b>描いた剣で戦うゲーム</b>
    <div>
      <button id="b-undo" style="background:#475569;color:#fff">戻す</button>
      <button id="b-clr" style="background:#ef4444;color:#fff">全消し</button>
      <button id="b-go" style="background:#10b981;color:#fff">バトル開始</button>
    </div>
  </div>
  <div class="bar">
    <div id="colors">
      <button class="c-btn active" data-c="#38bdf8" style="background:#38bdf8"></button>
      <button class="c-btn" data-c="#f43f5e" style="background:#f43f5e"></button>
      <button class="c-btn" data-c="#fbbf24" style="background:#fbbf24"></button>
      <button class="c-btn" data-c="#22c55e" style="background:#22c55e"></button>
      <button class="c-btn" data-c="#f8fafc" style="background:#f8fafc"></button>
    </div>
    <div id="sizes">
      <button class="s-btn" data-s="4">4px</button>
      <button class="s-btn active" data-s="8">8px</button>
      <button class="s-btn" data-s="16">16px</button>
      <button id="b-ers" class="s-btn">消しゴム</button>
    </div>
    <span id="w-type">判定: 未描画</span>
  </div>
  <div class="main">
    <div class="wrap" id="d-wrap"><canvas id="d-cv"></canvas></div>
    <div class="info">
      <b>武器の基準と進化</b>
      <table>
        <tr><th>種類</th><th>基準</th><th>覚醒進化</th><th>500W</th></tr>
        <tr><td>双剣</td><td>離して2本描く</td><td>日月双刀</td><td id="r-dual">0</td></tr>
        <tr><td>大剣</td><td>太く大きく描く</td><td>エクスカリバー</td><td id="r-great">0</td></tr>
        <tr><td>太刀</td><td>長く細身に描く</td><td>無限刃</td><td id="r-katana">0</td></tr>
        <tr><td>短剣</td><td>小さく短く描く</td><td>フラガラッハ</td><td id="r-dagger">0</td></tr>
      </table>
      <p id="wii-msg">珍武器(Wiiリモコン): 全4種で500W到達で解放(長方形に十字で変化)</p>
      <p style="margin-top:6px;color:#94a3b8">緑の丸(持ち手)から上に剣を描いてください。離して2本描くと双剣になります。</p>
    </div>
  </div>
</div>

<div id="s-bat" class="screen">
  <canvas id="b-cv"></canvas>
  <div class="hud">
    <div>
      <div id="hp-txt" style="font-size:20px">♥♥♥♥♥</div>
      <div id="wp-txt">武器: 太刀</div>
    </div>
    <div style="text-align:center">
      <div id="wv-txt" style="font-size:18px;font-weight:bold">WAVE 1</div>
      <div id="pt-txt" style="font-size:12px">ボス天井: 100W</div>
    </div>
    <button id="b-back" style="background:#ef4444;color:#fff">描き直す</button>
  </div>
  <div id="banner">WAVE 1</div>
  <div class="ctrls">
    <button id="b-spin" class="act" style="background:#2563eb">回転攻撃</button>
    <button id="b-skl" class="act" style="background:#d97706">スキル</button>
  </div>
</div>

<div id="m-over" class="modal">
  <div class="card">
    <h2>GAME OVER</h2>
    <p id="over-txt" style="margin:12px 0"></p>
    <button id="b-ret" style="background:#10b981;color:#fff">新しい剣を描く</button>
  </div>
</div>

<div id="m-end" class="modal">
  <div class="card" style="border-color:#fbbf24">
    <h2 style="color:#fbbf24">TRUE ENDING</h2>
    <p style="margin:12px 0">全武器覚醒＆1000WAVE制覇おめでとうございます！</p>
    <button id="b-endok" style="background:#fbbf24;color:#000">戻る</button>
  </div>
</div>

<script>
window.onload=function(){
var KEY='sword_save_ok';
var sv={w:{great:0,katana:0,dual:0,dagger:0,wii:0,pickaxe:0},a:{great:0,katana:0,dual:0,dagger:0,wii:0,pickaxe:0}};
try{var d=JSON.parse(localStorage.getItem(KEY));if(d){sv=d;}}catch(e){}
function save(){try{localStorage.setItem(KEY,JSON.stringify(sv));}catch(e){}updUI();}
function wiiOk(){return sv.w.great>=500&&sv.w.katana>=500&&sv.w.dual>=500&&sv.w.dagger>=500;}
function updUI(){
['dual','great','katana','dagger'].forEach(function(k){
var el=document.getElementById('r-'+k);
if(el)el.textContent=(sv.w[k]||0)+(sv.a[k]?'★':'');
});
if(wiiOk())document.getElementById('wii-msg').innerHTML='<b style="color:#38bdf8">Wiiリモコン解放済！</b> 長方形に十字で変化！';
}
updUI();

var dc=document.getElementById('d-cv'),dx=dc.getContext('2d'),dw=document.getElementById('d-wrap');
var sts=[],cur=null,drw=false,col='#38bdf8',sz=8,ers=false;
function grip(){return{x:dc.width*0.5,y:dc.height*0.82};}
function rszD(){var r=dw.getBoundingClientRect();dc.width=r.width||400;dc.height=r.height||300;drwD();}
window.onresize=rszD;setTimeout(rszD,100);

document.querySelectorAll('.c-btn').forEach(function(b){b.onclick=function(){ers=false;document.getElementById('b-ers').classList.remove('active');document.querySelectorAll('.c-btn').forEach(function(x){x.classList.remove('active');});b.classList.add('active');col=b.dataset.c;};});
document.querySelectorAll('.s-btn').forEach(function(b){if(b.dataset.s)b.onclick=function(){ers=false;document.getElementById('b-ers').classList.remove('active');document.querySelectorAll('.s-btn').forEach(function(x){x.classList.remove('active');});b.classList.add('active');sz=Number(b.dataset.s);};});
document.getElementById('b-ers').onclick=function(){ers=!ers;this.classList.toggle('active',ers);};
document.getElementById('b-undo').onclick=function(){sts.pop();drwD();chk();};
document.getElementById('b-clr').onclick=function(){sts=[];drwD();chk();};

function pt(e){var r=dc.getBoundingClientRect(),t=e.touches?e.touches.item(0):e;return{x:t.clientX-r.left,y:t.clientY-r.top};}
function dn(e){if(e.target!==dc)return;if(e.cancelable)e.preventDefault();drw=true;cur={p:[pt(e)],c:ers?'#0b1120':col,s:sz,e:ers};sts.push(cur);drwD();}
function mv(e){if(!drw||!cur)return;if(e.cancelable)e.preventDefault();cur.p.push(pt(e));drwD();}
function up(){if(!drw)return;drw=false;cur=null;chk();}
dc.onmousedown=dn;window.onmousemove=mv;window.onmouseup=up;
dc.addEventListener('touchstart',dn,{passive:false});window.addEventListener('touchmove',mv,{passive:false});window.addEventListener('touchend',up);

function drwD(){
dx.clearRect(0,0,dc.width,dc.height);
sts.forEach(function(s){
if(!s.p.length)return;dx.lineCap='round';dx.lineJoin='round';dx.strokeStyle=s.c;dx.lineWidth=s.s;
dx.beginPath();dx.moveTo(s.p.at(0).x,s.p.at(0).y);
for(var i=1;i<s.p.length;i++)dx.lineTo(s.p.at(i).x,s.p.at(i).y);
if(s.p.length===1)dx.lineTo(s.p.at(0).x+0.5,s.p.at(0).y);
dx.stroke();
});
var g=grip();dx.fillStyle='#22c55e';dx.beginPath();dx.arc(g.x,g.y,11,0,6.28);dx.fill();
dx.fillStyle='#fff';dx.font='11px sans-serif';dx.textAlign='center';dx.fillText('持ち手',g.x,g.y+22);
}

function chk(){
var vs=sts.filter(function(s){return!s.e&&s.p.length>0;});
var lb=document.getElementById('w-type');
if(!vs.length){lb.textContent='判定: 未描画';return null;}
var x1=1e9,x2=-1e9,y1=1e9,y2=-1e9,len=0,ar=0;
vs.forEach(function(s){s.p.forEach(function(p,i){
if(p.x<x1)x1=p.x;if(p.x>x2)x2=p.x;if(p.y<y1)y1=p.y;if(p.y>y2)y2=p.y;
if(i>0){var d=Math.hypot(p.x-s.p.at(i-1).x,p.y-s.p.at(i-1).y);len+=d;ar+=d*s.s;}
});});
var w=Math.max(10,x2-x1),h=Math.max(10,y2-y1);
if(wiiOk()&&vs.length>=2){
var cx=(x1+x2)/2,cy=(y1+y2)/2,hh=0,vv=0;
vs.forEach(function(s){
var a1=1e9,a2=-1e9,b1=1e9,b2=-1e9;
s.p.forEach(function(p){if(p.x<a1)a1=p.x;if(p.x>a2)a2=p.x;if(p.y<b1)b1=p.y;if(p.y>b2)b2=p.y;});
if((a2-a1)<w*0.85&&(b2-b1)<h*0.85){
if((a2-a1)>(b2-b1)*1.4&&Math.abs((b1+b2)/2-cy)<h*0.35)hh=1;
if((b2-b1)>(a2-a1)*1.4&&Math.abs((a1+a2)/2-cx)<w*0.35)vv=1;
}
});
if(hh&&vv){lb.textContent='判定: Wiiリモコン';return{t:'wii',n:'Wiiリモコン',an:'Wiiリモコンプラス'};}
}
var tp=0,bp=0,tx1=1e9,tx2=-1e9,bx1=1e9,bx2=-1e9,sy=y1+h*0.38;
vs.forEach(function(s){s.p.forEach(function(p){
if(p.y<=sy){tp++;if(p.x<tx1)tx1=p.x;if(p.x>tx2)tx2=p.x;}
else{bp++;if(p.x<bx1)bx1=p.x;if(p.x>bx2)bx2=p.x;}
});});
if(h>90&&tp&&(tx2-tx1)>90&&(tx2-tx1)>(bp?bx2-bx1:0)*2.1&&bp>=4){lb.textContent='判定: ？？？';return{t:'pickaxe',n:'つるはし',an:'ダイヤつるはし'};}
if(vs.length>=2){
var g1=vs.at(0).p.at(0),g2=vs.at(vs.length-1).p.at(0);
if(Math.hypot(g1.x-g2.x,g1.y-g2.y)>50){lb.textContent='判定: 双剣';return{t:'dual',n:'双剣',an:'日月双刀'};}
}
if(ar>3500||(w>85&&h>120)){lb.textContent='判定: 大剣';return{t:'great',n:'大剣',an:'エクスカリバー'};}
if(Math.max(w,h)<115&&len<160){lb.textContent='判定: 短剣';return{t:'dagger',n:'短剣',an:'フラガラッハ'};}
