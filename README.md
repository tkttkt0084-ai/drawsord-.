<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>描いた剣で戦うゲーム</title>
<style>
*{box-sizing:border-box;user-select:none;-webkit-user-select:none;margin:0;padding:0}
html,body{width:100%;height:100%;background:#0f172a;color:#f8fafc;font-family:sans-serif;overflow:hidden}
button{cursor:pointer;border:none;border-radius:8px;font-weight:bold}
button:active{transform:scale(0.95)}
.screen{display:none;width:100%;height:100%;position:fixed;inset:0}
.screen.active{display:flex;flex-direction:column}
#draw-screen{padding:10px;gap:8px;overflow-y:auto}
.header-bar{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;z-index:30}
.title-area h1{font-size:1.15rem;color:#38bdf8}
.top-actions{display:flex;gap:8px;z-index:40}
.btn-clear{background:#ef4444;color:#fff;padding:8px 12px}
.btn-undo{background:#475569;color:#fff;padding:8px 12px}
.btn-start{background:#10b981;color:#fff;padding:9px 18px;font-size:1rem}
.toolbar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;background:#1e293b;padding:8px;border-radius:10px;border:1px solid #334155}
.tool-group{display:flex;align-items:center;gap:5px}
.color-btn{width:24px;height:24px;border-radius:50%;border:2px solid transparent}
.color-btn.active{border-color:#fff;transform:scale(1.15)}
.size-btn{background:#334155;color:#e2e8f0;padding:4px 8px;font-size:0.8rem}
.size-btn.active{background:#38bdf8;color:#0f172a}
.draw-main{display:flex;flex:1;gap:10px;min-height:250px}
@media(max-width:768px){.draw-main{flex-direction:column}}
.canvas-wrapper{position:relative;flex:2;background:#0b1120;border:2px solid #38bdf8;border-radius:12px;overflow:hidden;min-height:250px;touch-action:none}
#draw-canvas{width:100%;height:100%;display:block;cursor:crosshair}
.grip-hint{position:absolute;bottom:8px;left:50%;transform:translateX(-50%);background:rgba(15,23,42,0.85);padding:4px 10px;border-radius:20px;font-size:0.72rem;color:#cbd5e1;pointer-events:none;white-space:nowrap}
.detected-badge{position:absolute;top:10px;left:10px;background:rgba(15,23,42,0.85);border:1px solid #38bdf8;padding:5px 10px;border-radius:8px;font-size:0.82rem;pointer-events:none}
.spec-panel{flex:1;background:#1e293b;border:1px solid #334155;border-radius:12px;padding:10px;overflow-y:auto;font-size:0.76rem}
.spec-panel h2{font-size:0.88rem;margin-bottom:6px;color:#38bdf8}
.spec-table{width:100%;border-collapse:collapse;margin-bottom:8px}
.spec-table th,.spec-table td{border:1px solid #334155;padding:4px;text-align:left}
.spec-table th{background:#0f172a;color:#94a3b8}
.badge-cleared{color:#fbbf24;font-weight:bold}
.unlock-box{background:#0f172a;padding:7px;border-radius:8px;border:1px dashed #475569;font-size:0.74rem;color:#cbd5e1}
#battle-screen{background:#090d16;touch-action:none}
#battle-canvas{width:100%;height:100%;display:block}
.hud-top{position:absolute;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:flex-start;pointer-events:none;z-index:10}
.hearts-bar{font-size:1.3rem;letter-spacing:2px}
.regen-bar-wrap{width:130px;height:6px;background:#1e293b;border-radius:3px;overflow:hidden;margin:4px 0}
.regen-bar-fill{height:100%;width:0%;background:#22c55e}
.weapon-status{background:rgba(15,23,42,0.85);border:1px solid #334155;padding:5px 9px;border-radius:8px;font-size:0.82rem}
.awakened-text{color:#fbbf24;font-weight:bold}
.hud-center{text-align:center}
.wave-pill{background:rgba(30,41,59,0.9);border:1px solid #38bdf8;padding:5px 14px;border-radius:20px;font-weight:bold}
.pity-text{font-size:0.72rem;color:#94a3b8;margin-top:2px}
.hud-right{pointer-events:auto}
.btn-retire{background:#ef4444;color:#fff;padding:7px 12px;font-size:0.82rem}
#banner-overlay{position:absolute;top:30%;left:50%;transform:translate(-50%,-50%);pointer-events:none;text-align:center;z-index:15;opacity:0;transition:opacity 0.25s}
#banner-overlay.show{opacity:1}
.banner-title{font-size:2.1rem;font-weight:900;color:#f8fafc;text-shadow:0 0 18px #38bdf8,0 4px 10px #000}
.banner-sub{font-size:1rem;color:#fbbf24;font-weight:bold}
.battle-controls{position:absolute;bottom:16px;right:16px;display:flex;gap:12px;z-index:20}
.action-btn{width:66px;height:66px;border-radius:50%;font-size:0.8rem;color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;border:2px solid rgba(255,255,255,0.3)}
.btn-spin{background:#2563eb}
.btn-skill{background:#d97706}
.btn-skill:disabled{background:#334155;opacity:0.6}
.control-hint{position:absolute;bottom:16px;left:16px;background:rgba(15,23,42,0.8);padding:6px 10px;border-radius:8px;font-size:0.7rem;color:#cbd5e1;pointer-events:none}
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(2,6,23,0.9);z-index:50;align-items:center;justify-content:center;padding:20px;text-align:center}
.modal-overlay.active{display:flex}
.modal-card{background:#1e293b;border:2px solid #38bdf8;border-radius:16px;padding:24px;max-width:440px;width:100%}
.modal-card h2{font-size:1.6rem;margin-bottom:12px}
.modal-card p{color:#cbd5e1;margin-bottom:18px;line-height:1.5}
.ending-card{border-color:#fbbf24;background:#1e1b4b}
.ending-card h2{color:#fbbf24}
</style>
</head>
<body>
<div id="draw-screen" class="screen active">
  <div class="header-bar">
    <div class="title-area"><h1>⚔️ 描いた剣で戦うゲーム</h1></div>
    <div class="top-actions">
      <button type="button" class="btn-undo" id="btn-undo">↩ 戻す</button>
      <button type="button" class="btn-clear" id="btn-clear">🗑 全消し</button>
      <button type="button" class="btn-start" id="btn-start">▶ バトル開始</button>
    </div>
  </div>
  <div class="toolbar">
    <div class="tool-group">
      <span>色:</span>
      <button type="button" class="color-btn active" data-color="#38bdf8" style="background:#38bdf8"></button>
      <button type="button" class="color-btn" data-color="#f43f5e" style="background:#f43f5e"></button>
      <button type="button" class="color-btn" data-color="#fbbf24" style="background:#fbbf24"></button>
      <button type="button" class="color-btn" data-color="#22c55e" style="background:#22c55e"></button>
      <button type="button" class="color-btn" data-color="#a855f7" style="background:#a855f7"></button>
      <button type="button" class="color-btn" data-color="#f8fafc" style="background:#f8fafc"></button>
    </div>
    <div class="tool-group">
      <span>太さ:</span>
      <button type="button" class="size-btn" data-size="4">4px</button>
      <button type="button" class="size-btn active" data-size="8">8px</button>
      <button type="button" class="size-btn" data-size="14">14px</button>
      <button type="button" class="size-btn" data-size="22">22px</button>
    </div>
    <button type="button" class="size-btn" id="btn-eraser">🧹 消しゴム</button>
  </div>
  <div class="draw-main">
    <div class="canvas-wrapper" id="canvas-wrapper">
      <canvas id="draw-canvas"></canvas>
      <div class="detected-badge" id="detected-badge">判定: 未描画</div>
      <div class="grip-hint">下の緑の丸（持ち手）から上に向かって剣を描こう！離して2本で双剣！</div>
    </div>
    <div class="spec-panel">
      <h2>📋 武器の判定基準と固有スキル</h2>
      <div id="spec-list-container"></div>
      <div class="unlock-box" id="wii-unlock-status">🔒 <strong>珍武器（Wiiリモコン）</strong>: 大剣・太刀・双剣・短剣のすべてで500W到達で解放（解放後、長方形の中に十字で変化）</div>
    </div>
  </div>
</div>

<div id="battle-screen" class="screen">
  <canvas id="battle-canvas"></canvas>
  <div class="hud-top">
    <div class="hud-left">
      <div class="hearts-bar" id="hearts-display">❤️❤️❤️❤️❤️</div>
      <div class="regen-bar-wrap"><div class="regen-bar-fill" id="regen-fill"></div></div>
      <div class="weapon-status" id="battle-weapon-info">武器: 太刀</div>
    </div>
    <div class="hud-center">
      <div class="wave-pill" id="wave-display">WAVE 1</div>
      <div class="pity-text" id="pity-display">ボス天井まで: 100W</div>
    </div>
    <div class="hud-right"><button type="button" class="btn-retire" id="btn-retire">描き直す</button></div>
  </div>
  <div id="banner-overlay"><div class="banner-title" id="banner-title">WAVE 1</div><div class="banner-sub" id="banner-sub"></div></div>
  <div class="control-hint">PC: WASD/矢印移動・マウス向き・クリック攻撃・Spaceスキル / スマホ: 左ドラッグ移動・右ボタン攻撃</div>
  <div class="battle-controls">
    <button type="button" class="action-btn btn-spin" id="btn-spin">回転攻撃</button>
    <button type="button" class="action-btn btn-skill" id="btn-skill">固有スキル</button>
  </div>
</div>

<div id="gameover-modal" class="modal-overlay">
  <div class="modal-card">
    <h2>💀 GAME OVER</h2>
    <p id="gameover-summary">到達ウェーブ: WAVE 1</p>
    <button type="button" class="btn-start" id="btn-retry">新しい剣を描く</button>
  </div>
</div>

<div id="ending-modal" class="modal-overlay">
  <div class="modal-card ending-card">
    <h2>👑 TRUE ENDING 👑</h2>
    <p>すべての武器を極め、覚醒の力を手に入れ、前人未到の <strong>1000 WAVE</strong> を制覇しました！</p>
    <button type="button" class="btn-start" id="btn-continue-endless">タイトルへ戻る</button>
  </div>
</div>

<script>
(function(){
  const STORAGE_KEY = 'draw_sword_save_final';
  let saveData = {
    maxWave: { great: 0, katana: 0, dual: 0, dagger: 0, wii: 0, pickaxe: 0 },
    awakened: { great: false, katana: false, dual: false, dagger: false, wii: false, pickaxe: false }
  };
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const p = JSON.parse(raw);
      if (p.maxWave) Object.assign(saveData.maxWave, p.maxWave);
      if (p.awakened) Object.assign(saveData.awakened, p.awakened);
    }
  } catch(e){}

  function writeSave() {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(saveData)); } catch(e){}
    renderSpecTable();
  }

  function isWiiUnlocked() {
    return saveData.maxWave.great >= 500 && saveData.maxWave.katana >= 500 && saveData.maxWave.dual >= 500 && saveData.maxWave.dagger >= 500;
  }

  function renderSpecTable() {
    const c = document.getElementById('spec-list-container');
    const rows = [
{ k: 'dual', n: '双剣', d: '左右に離して2パーツ以上', s: '連撃乱舞 / 覚醒:日月双刀' },
{ k: 'great', n: '大剣', d: '面積・横幅が大きい重量型', s: '衝撃波 / 覚醒:エクスカリバー' },
{ k: 'katana', n: '太刀', d: '長さがあり細身なバランス型', s: '真空斬撃 / 覚醒:無限刃' },
{ k: 'dagger', n: '短剣', d: '全体的にコンパクトで短い', s: '高速突進 / 覚醒:フラガラッハ' }
];
let h = '種類基準スキル / 覚醒500W';
rows.forEach(r => {
const w = saveData.maxWave[r.k] || 0;
const a = saveData.awakened[r.k] ? '★' : '';
h += <tr><td><b>${r.n}</b></td><td>${r.d}</td><td>${r.s}</td><td>${w >= 500 ? '<span class="badge-cleared">✔'+w+'W'+a+'</span>' : w+'/500'+a}</td></tr>;
});
c.innerHTML = h + '';
if (isWiiUnlocked()) {
const box = document.getElementById('wii-unlock-status');
box.innerHTML = '🔓 珍武器（Wiiリモコン）解放済！ 長方形の中に十字で変化！';
box.style.borderColor = '#38bdf8';
}
}
const drawCanvas = document.getElementById('draw-canvas');
const dCtx = drawCanvas.getContext('2d');
const wrapper = document.getElementById('canvas-wrapper');
let strokes = [], curStroke = null, drawing = false, brushColor = '#38bdf8', brushSize = 8, isEraser = false;
function getGrip() { return { x: drawCanvas.width * 0.5, y: drawCanvas.height * 0.82 }; }
function resizeDraw() {
const r = wrapper.getBoundingClientRect();
drawCanvas.width = Math.max(300, Math.floor(r.width));
drawCanvas.height = Math.max(240, Math.floor(r.height));
renderDraw();
}
window.addEventListener('resize', resizeDraw);
document.querySelectorAll('.color-btn').forEach(b => b.onclick = e => {
e.stopPropagation(); isEraser = false;
document.getElementById('btn-eraser').classList.remove('active');
document.querySelectorAll('.color-btn').forEach(x => x.classList.remove('active'));
b.classList.add('active'); brushColor = b.dataset.color;
});
document.querySelectorAll('.size-btn[data-size]').forEach(b => b.onclick = e => {
e.stopPropagation(); isEraser = false;
document.getElementById('btn-eraser').classList.remove('active');
document.querySelectorAll('.size-btn[data-size]').forEach(x => x.classList.remove('active'));
b.classList.add('active'); brushSize = parseInt(b.dataset.size, 10);
});
document.getElementById('btn-eraser').onclick = e => {
e.stopPropagation(); isEraser = !isEraser; e.target.classList.toggle('active', isEraser);
};
document.getElementById('btn-undo').onclick = e => { e.stopPropagation(); strokes.pop(); renderDraw(); analyze(); };
document.getElementById('btn-clear').onclick = e => { e.stopPropagation(); strokes = []; renderDraw(); analyze(); };
function getPt(e) {
const r = drawCanvas.getBoundingClientRect();
const cx = e.touches ? e.touches[0].clientX : e.clientX;
const cy = e.touches ? e.touches[0].clientY : e.clientY;
return { x: (cx - r.left) * (drawCanvas.width / r.width), y: (cy - r.top) * (drawCanvas.height / r.height) };
}
function startStroke(e) {
if (e.target !== drawCanvas) return;
if (e.cancelable) e.preventDefault();
drawing = true;
curStroke = { points: [getPt(e)], color: isEraser ? '#0b1120' : brushColor, size: brushSize, isEraser };
strokes.push(curStroke);
renderDraw();
}
function moveStroke(e) {
if (!drawing || !curStroke) return;
if (e.cancelable) e.preventDefault();
curStroke.points.push(getPt(e));
renderDraw();
}
function endStroke() {
if (!drawing) return;
drawing = false; curStroke = null; analyze();
}
drawCanvas.addEventListener('mousedown', startStroke);
window.addEventListener('mousemove', moveStroke);
window.addEventListener('mouseup', endStroke);
drawCanvas.addEventListener('touchstart', startStroke, { passive: false });
window.addEventListener('touchmove', moveStroke, { passive: false });
window.addEventListener('touchend', endStroke);
function renderDraw() {
dCtx.clearRect(0, 0, drawCanvas.width, drawCanvas.height);
dCtx.strokeStyle = 'rgba(56,189,248,0.08)'; dCtx.lineWidth = 1;
for (let x = 0; x < drawCanvas.width; x += 30) { dCtx.beginPath(); dCtx.moveTo(x,0); dCtx.lineTo(x,drawCanvas.height); dCtx.stroke(); }
for (let y = 0; y < drawCanvas.height; y += 30) { dCtx.beginPath(); dCtx.moveTo(0,y); dCtx.lineTo(drawCanvas.width,y); dCtx.stroke(); }
strokes.forEach(s => {
if (!s.points.length) return;
dCtx.save(); dCtx.lineCap = 'round'; dCtx.lineJoin = 'round'; dCtx.strokeStyle = s.color; dCtx.lineWidth = s.size;
dCtx.beginPath(); dCtx.moveTo(s.points[0].x, s.points[0].y);
for (let i = 1; i < s.points.length; i++) dCtx.lineTo(s.points[i].x, s.points[i].y);
if (s.points.length === 1) dCtx.lineTo(s.points[0].x + 0.5, s.points[0].y);
dCtx.stroke(); dCtx.restore();
});
const g = getGrip();
dCtx.save(); dCtx.fillStyle = '#22c55e'; dCtx.beginPath(); dCtx.arc(g.x, g.y, 12, 0, Math.PI*2); dCtx.fill();
dCtx.strokeStyle = '#fff'; dCtx.lineWidth = 2; dCtx.stroke();
dCtx.fillStyle = '#fff'; dCtx.font = 'bold 11px sans-serif'; dCtx.textAlign = 'center';
dCtx.fillText('持ち手', g.x, g.y + 25); dCtx.restore();
}
function analyze() {
const vs = strokes.filter(s => !s.isEraser && s.points.length > 0);
const badge = document.getElementById('detected-badge');
if (!vs.length) { badge.textContent = '判定: 未描画'; return null; }
let minX=Infinity, maxX=-Infinity, minY=Infinity, maxY=-Infinity, len=0, area=0;
vs.forEach(s => s.points.forEach((p, i) => {
if (p.x < minX) minX = p.x; if (p.x > maxX) maxX = p.x;
if (p.y < minY) minY = p.y; if (p.y > maxY) maxY = p.y;
if (i > 0) { const seg = Math.hypot(p.x - s.points[i-1].x, p.y - s.points[i-1].y); len += seg; area += seg * s.size; }
}));
const w = Math.max(10, maxX - minX), h = Math.max(10, maxY - minY);
if (isWiiUnlocked() && vs.length >= 2) {
const cx = (minX+maxX)/2, cy = (minY+maxY)/2;
let hasH = false, hasV = false;
vs.forEach(s => {
const xs = s.points.map(p=>p.x), ys = s.points.map(p=>p.y);
const sx1 = Math.min(...xs), sx2 = Math.max(...xs), sy1 = Math.min(...ys), sy2 = Math.max(...ys);
const sw = sx2 - sx1, sh = sy2 - sy1;
if (sw < w0.85 && sh < h0.85) {
if (sw > sh1.4 && Math.abs((sy1+sy2)/2 - cy) < h0.35) hasH = true;
if (sh > sw1.4 && Math.abs((sx1+sx2)/2 - cx) < w0.35) hasV = true;
}
});
if (hasH && hasV) { badge.innerHTML = '判定: 珍武器・Wiiリモコン'; return { type:'wii', name:'Wiiリモコン', awkName:'Wiiリモコンプラス' }; }
}
let topP=0, botP=0, tMinX=Infinity, tMaxX=-Infinity, bMinX=Infinity, bMaxX=-Infinity;
const splitY = minY + h * 0.38;
vs.forEach(s => s.points.forEach(p => {
if (p.y <= splitY) { topP++; if(p.x<tMinX)tMinX=p.x; if(p.x>tMaxX)tMaxX=p.x; }
else { botP++; if(p.x<bMinX)bMinX=p.x; if(p.x>bMaxX)bMaxX=p.x; }
}));
const topSpan = topP ? tMaxX - tMinX : 0, botSpan = botP ? bMaxX - bMinX : 0;
if (h > 90 && topSpan > 90 && topSpan > botSpan * 2.1 && botP >= 4) {
badge.innerHTML = '判定: ？？？';
return { type:'pickaxe', name:'つるはし', awkName:'ダイヤつるはし' };
}
const clusters = getClusters(vs);
if (clusters.length >= 2) {
clusters.sort((a,b) => b.count - a.count);
if (Math.hypot(clusters[0].cx - clusters[1].cx, clusters[0].cy - clusters[1].cy) > 45 && clusters[1].count >= 2) {
badge.innerHTML = '判定: 双剣';
return { type:'dual', name:'双剣', awkName:'日月双刀', clusters: [clusters[0], clusters[1]] };
}
}
if (area > 3600 || (w > 85 && h > 120)) { badge.innerHTML = '判定: 大剣'; return { type:'great', name:'大剣', awkName:'エクスカリバー' }; }
if (Math.max(w,h) < 115 && len < 160) { badge.innerHTML = '判定: 短剣'; return { type:'dagger', name:'短剣', awkName:'フラガラッハ' }; }
badge.innerHTML = '判定: 太刀';
return { type:'katana', name:'太刀', awkName:'無限刃' };
}
function getClusters(vs) {
const boxes = vs.map(s => {
const xs = s.points.map(p=>p.x), ys = s.points.map(p=>p.y);
return { s, x1: Math.min(...xs)-16, x2: Math.max(...xs)+16, y1: Math.min(...ys)-16, y2: Math.max(...ys)+16 };
});
const vis = boxes.map(() => false), res = [];
for (let i=0; i<boxes.length; i++) {
if (vis[i]) continue;
const q = [boxes[i]], grp = []; vis[i] = true;
while (q.length) {
const c = q.shift(); grp.push(c.s);
for (let j=0; j<boxes.length; j++) {
if (!vis[j] && !(c.x2 < boxes[j].x1 || c.x1 > boxes[j].x2 || c.y2 < boxes[j].y1 || c.y1 > boxes[j].y2)) {
vis[j] = true; q.push(boxes[j]);
}
}
}
let sx=0, sy=0, cnt=0, maxY=-Infinity, bx=0;
grp.forEach(st => st.points.forEach(p => { sx+=p.x; sy+=p.y; cnt++; if(p.y>maxY){maxY=p.y; bx=p.x;} }));
res.push({ strokes: grp, cx: sx/cnt, cy: sy/cnt, gx: bx, gy: maxY, count: cnt });
}
return res;
}
// バトル画面
const bCanvas = document.getElementById('battle-canvas');
const bCtx = bCanvas.getContext('2d');
let rafId = null, state = null;
function resizeBattle() { bCanvas.width = window.innerWidth; bCanvas.height = window.innerHeight; }
window.addEventListener('resize', resizeBattle);
const keys = {};
let mouse = { x: 400, y: 300 }, tId = null, tOrig = {x:0,y:0}, tDel = {x:0,y:0};
window.addEventListener('keydown', e => { keys[e.code] = true; if (e.code === 'Space' && state && state.run) { e.preventDefault(); doSkill(); } });
window.addEventListener('keyup', e => keys[e.code] = false);
bCanvas.addEventListener('mousemove', e => { mouse.x = e.clientX; mouse.y = e.clientY; });
bCanvas.addEventListener('mousedown', e => { if (e.button === 0 && state && state.run) doSpin(); });
bCanvas.addEventListener('touchstart', e => {
for (const t of e.changedTouches) if (t.clientX < window.innerWidth*0.65 && tId === null) { tId = t.identifier; tOrig = {x:t.clientX,y:t.clientY}; tDel = {x:0,y:0}; }
});
bCanvas.addEventListener('touchmove', e => {
for (const t of e.changedTouches) if (t.identifier === tId) tDel = {x:t.clientX-tOrig.x, y:t.clientY-tOrig.y};
});
bCanvas.addEventListener('touchend', e => {
for (const t of e.changedTouches) if (t.identifier === tId) { tId = null; tDel = {x:0,y:0}; }
});
document.getElementById('btn-spin').onclick = doSpin;
document.getElementById('btn-skill').onclick = doSkill;
document.getElementById('btn-retire').onclick = () => { if(state) state.run = false; cancelAnimationFrame(rafId); switchScreen('draw-screen'); };
document.getElementById('btn-retry').onclick = () => { document.getElementById('gameover-modal').classList.remove('active'); switchScreen('draw-screen'); };
document.getElementById('btn-continue-endless').onclick = () => { document.getElementById('ending-modal').classList.remove('active'); if(state) state.run = false; switchScreen('draw-screen'); };
function switchScreen(id) {
document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
document.getElementById(id).classList.add('active');
if (id === 'draw-screen') resizeDraw(); else resizeBattle();
}
document.getElementById('btn-start').onclick = () => {
const info = analyze();
if (!info) { alert('キャンバスに剣を描いてください！'); return; }
switchScreen('battle-screen');
startBattle(info);
};
function startBattle(info) {
resizeBattle();
const g = getGrip(), sc = 0.72;
const vs = strokes.filter(s => !s.isEraser && s.points.length > 0);
const rel = vs.map(s => ({ color: s.color, size: Math.max(3, s.size*sc), points: s.points.map(p => ({ x:(p.x-g.x)*sc, y:(p.y-g.y)sc })) }));
let dual = null;
if (info.type === 'dual' && info.clusters) {
dual = info.clusters.map(cl => cl.strokes.map(s => ({ color: s.color, size: Math.max(3, s.sizesc), points: s.points.map(p => ({ x:(p.x-cl.gx)*sc, y:(p.y-cl.gy)*sc })) })));
}
state = {
run: true,
p: { x: bCanvas.width/2, y: bCanvas.height/2, r: 18, spd: info.type==='dagger'?5.2:info.type==='great'?3.4:4.2, ang: -Math.PI/2, hp: 5, maxHp: 5, inv: 0, reg: 0, spin: 0, spinSpd: 0, cd: 0, dash: 0 },
w: Object.assign({}, info, { awk: !!saveData.awakened[info.type], rel, dual }),
wave: 1, noBoss: 0, boss: false, toSpawn: 6, spawnT: 0, enemies: [], projs: [], parts: [], grabbed: []
};
showBanner('WAVE 1', '');
if (rafId) cancelAnimationFrame(rafId);
rafId = requestAnimationFrame(loop);
}
let banT = null;
function showBanner(t, sub, isBoss) {
const ov = document.getElementById('banner-overlay'), te = document.getElementById('banner-title');
te.textContent = t; te.style.color = isBoss ? '#f43f5e' : '#38bdf8';
document.getElementById('banner-sub').textContent = sub;
ov.classList.add('show'); clearTimeout(banT);
banT = setTimeout(() => ov.classList.remove('show'), 1500);
}
function doSpin() {
if (!state || !state.run || state.p.spin > 0) return;
if (state.w.type === 'pickaxe' && state.w.awk) { state.p.spin = 36; state.p.spinSpd = (Math.PI4)/36; }
else { state.p.spin = 18; state.p.spinSpd = (Math.PI2)/18; }
}
function doSkill() {
if (!state || !state.run || state.p.cd > 0) return;
const p = state.p, w = state.w; p.cd = 240;
if (w.type === 'great') {
const n = w.awk ? 3 : 1;
for (let i=0; i<n; i++) {
const sp = (i - (n-1)/2)*0.25;
state.projs.push({ x:p.x, y:p.y, vx:Math.cos(p.ang+sp)9, vy:Math.sin(p.ang+sp)9, r:w.awk?40:26, dmg:w.awk?15:8, life:60, ally:true, col:w.awk?'#fbbf24':'#38bdf8', pierce:true });
}
} else if (w.type === 'katana') {
const n = w.awk ? 12 : 6;
for (let i=0; i<n; i++) {
const a = p.ang + (Math.PI2i)/n;
state.projs.push({ x:p.x, y:p.y, vx:Math.cos(a)*11, vy:Math.sin(a)*11, r:15, dmg:w.awk?10:5, life:45, ally:true, col:w.awk?'#f43f5e':'#e2e8f0', pierce:true });
}
} else if (w.type === 'dual') {
p.spin = w.awk ? 50 : 32; p.spinSpd = 0.48; p.inv = Math.max(p.inv, 40);
} else if (w.type === 'dagger') {
p.dash = 14; p.inv = 25;
for (let i=0; i<(w.awk?8:4); i++) {
const a = p.ang + (Math.random()-0.5)*0.6;
state.projs.push({ x:p.x, y:p.y, vx:Math.cos(a)*14, vy:Math.sin(a)14, r:10, dmg:w.awk?9:4, life:40, ally:true, col:'#22c55e', pierce:false });
}
} else if (w.type === 'wii') {
p.spin = 45; p.spinSpd = 0.55;
for (let i=-2; i<=2; i++) {
const a = p.ang + i0.15;
state.projs.push({ x:p.x, y:p.y, vx:Math.cos(a)*15, vy:Math.sin(a)15, r:18, dmg:25, life:70, ally:true, col:'#38bdf8', pierce:true });
}
} else if (w.type === 'pickaxe') {
p.spin = 36; p.spinSpd = (Math.PI4)/36;
}
}
function loop() {
if (!state || !state.run) return;
update(); draw();
rafId = requestAnimationFrame(loop);
}
function update() {
const s = state, p = s.p;
let mx = 0, my = 0;
if (keys['KeyW'] || keys['ArrowUp']) my -= 1;
if (keys['KeyS'] || keys['ArrowDown']) my += 1;
if (keys['KeyA'] || keys['ArrowLeft']) mx -= 1;
if (keys['KeyD'] || keys['ArrowRight']) mx += 1;
if (tId !== null && Math.hypot(tDel.x, tDel.y) > 8) {
const d = Math.hypot(tDel.x, tDel.y); mx = tDel.x/d; my = tDel.y/d;
}
if (mx || my) {
const l = Math.hypot(mx, my); mx /= l; my /= l;
const spd = p.spd * (p.dash > 0 ? 2.6 : 1);
p.x += mx * spd; p.y += my * spd;
if (tId !== null && p.spin <= 0) {
let near = null, bd = 260;
s.enemies.forEach(e => { const d = Math.hypot(e.x-p.x, e.y-p.y); if(d<bd){bd=d; near=e;} });
p.ang = near ? Math.atan2(near.y-p.y, near.x-p.x) : Math.atan2(my, mx);
}
}
p.x = Math.max(24, Math.min(bCanvas.width-24, p.x));
p.y = Math.max(24, Math.min(bCanvas.height-24, p.y));
if (p.spin > 0) {
p.ang += p.spinSpd; p.spin--;
if (p.spin === 0 && s.grabbed.length) {
s.grabbed.forEach(en => {
if (en.hp > 0) {
en.grabbed = false; const ta = p.ang + (Math.random()-0.5)*0.5;
en.vx = Math.cos(ta)*18; en.vy = Math.sin(ta)*18; en.thrown = 30; en.hp -= 12;
boom(en.x, en.y, '#38bdf8', 10);
}
});
s.grabbed = [];
}
} else if (tId === null) {
p.ang = Math.atan2(mouse.y - p.y, mouse.x - p.x);
}
if (p.inv > 0) p.inv--; if (p.cd > 0) p.cd--; if (p.dash > 0) p.dash--;
if (p.hp < p.maxHp) {
p.reg++;
if (p.reg >= 360) { p.hp++; p.reg = 0; boom(p.x, p.y, '#22c55e', 12); }
} else p.reg = 0;
if (s.toSpawn > 0) {
s.spawnT--;
if (s.spawnT <= 0) {
spawn(false); s.toSpawn--;
s.spawnT = Math.max(8, 26 - Math.floor(s.wave * 0.3));
}
} else if (s.enemies.length === 0 && !s.boss) {
saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type]||0, s.wave);
if (s.w.awk) saveData.awakened[s.w.type] = true;
writeSave();
if (s.wave >= 1000 && ['great','katana','dual','dagger','wii'].every(k => saveData.awakened[k]) && isWiiUnlocked()) {
s.run = false; document.getElementById('ending-modal').classList.add('active'); return;
}
s.wave++; s.noBoss++;
if (!s.boss && (Math.random() < 0.03 || s.noBoss >= 100)) {
s.boss = true; s.noBoss = 0; spawn(true);
showBanner('⚠ BOSS APPEARED ⚠', 'WAVE ' + s.wave + ' - 撃破で武器覚醒！', true);
} else {
showBanner('WAVE ' + s.wave, '', false);
}
s.toSpawn = 6 + Math.min(45, Math.floor(s.wave * 0.8)); s.spawnT = 10;
}
const segs = getSegments();
const dmg = (s.w.awk ? 3.2 : 1.5) * (p.spin > 0 ? 1.5 : 1);
for (let i = s.enemies.length - 1; i >= 0; i--) {
const en = s.enemies[i];
if (en.grabbed) {
const tip = segs.length ? segs[segs.length-1].p2 : {x:p.x, y:p.y};
en.x = tip.x; en.y = tip.y; en.hp -= 0.15;
if (en.hp <= 0) kill(i);
continue;
}
if (en.thrown > 0) {
en.x += en.vx; en.y += en.vy; en.thrown--;
s.enemies.forEach((o, j) => { if (i !== j && !o.grabbed && Math.hypot(en.x-o.x, en.y-o.y) < en.r+o.r) { o.hp -= 6; boom(o.x,o.y,'#38bdf8',5); } });
if (en.hp <= 0) kill(i);
continue;
}
const dx = p.x - en.x, dy = p.y - en.y, dist = Math.hypot(dx, dy) || 1;
en.x += (dx/dist)*en.spd; en.y += (dy/dist)*en.spd;
if (en.shoot) {
en.st--;
if (en.st <= 0) {
en.st = en.isBoss ? 75 : 140;
const cnt = en.isBoss ? 5 : 1;
for (let k=0; k<cnt; k++) {
const a = Math.atan2(dy, dx) + (k - (cnt-1)/2)*0.22;
s.projs.push({ x:en.x, y:en.y, vx:Math.cos(a)*4.5, vy:Math.sin(a)*4.5, r:en.isBoss?9:6, dmg:1, life:160, ally:false, col:'#ef4444' });
}
}
}
if (en.hitCd > 0) en.hitCd--;
if (en.hitCd <= 0 && hitSegs(segs, en)) {
en.hp -= dmg; en.hitCd = p.spin > 0 ? 6 : 10;
en.x -= (dx/dist)(en.isBoss?4:14); en.y -= (dy/dist)(en.isBoss?4:14);
boom(en.x, en.y, s.w.awk ? '#fbbf24' : '#38bdf8', 5);
if (s.w.type === 'pickaxe' && s.w.awk && p.spin > 0 && !en.isBoss && s.grabbed.length < 5) {
en.grabbed = true; s.grabbed.push(en);
}
if (en.hp <= 0) { kill(i); continue; }
}
if (dist < p.r + en.r && p.inv <= 0) {
p.hp--; p.inv = 55; p.reg = 0; boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) {
s.run = false;
saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type]||0, s.wave);
writeSave();
document.getElementById('gameover-summary').textContent = 使用武器: ${s.w.awk?s.w.awkName:s.w.name} / 到達: WAVE ${s.wave};
document.getElementById('gameover-modal').classList.add('active');
}
}
}
for (let i = s.projs.length - 1; i >= 0; i--) {
const pr = s.projs[i]; pr.x += pr.vx; pr.y += pr.vy; pr.life--;
if (pr.life <= 0) { s.projs.splice(i, 1); continue; }
if (pr.ally) {
for (let j = s.enemies.length - 1; j >= 0; j--) {
const en = s.enemies[j];
if (Math.hypot(pr.x-en.x, pr.y-en.y) < pr.r + en.r) {
en.hp -= pr.dmg; boom(en.x, en.y, pr.col, 5);
if (en.hp <= 0) kill(j);
if (!pr.pierce) { s.projs.splice(i, 1); break; }
}
}
} else if (Math.hypot(pr.x-p.x, pr.y-p.y) < pr.r + p.r) {
if (p.inv <= 0) {
p.hp--; p.inv = 55; p.reg = 0; boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) { s.run = false; document.getElementById('gameover-modal').classList.add('active'); }
}
s.projs.splice(i, 1);
}
}
for (let i = s.parts.length - 1; i >= 0; i--) {
const pt = s.parts[i]; pt.x += pt.vx; pt.y += pt.vy; pt.life--;
if (pt.life <= 0) s.parts.splice(i, 1);
}
// HUD更新
let hs = ''; for (let i=0; i<p.maxHp; i++) hs += i < p.hp ? '❤️' : '🖤';
document.getElementById('hearts-display').textContent = hs;
document.getElementById('regen-fill').style.width = (p.hp < p.maxHp ? (p.reg/360)*100 : 100) + '%';
document.getElementById('battle-weapon-info').innerHTML = s.w.awk ? 武器: <span class="awakened-text">★${s.w.awkName}</span> : 武器: ${s.w.name};
document.getElementById('wave-display').textContent = WAVE ${s.wave};
document.getElementById('pity-display').textContent = s.boss ? '🔥 BOSS BATTLE 🔥' : ボス天井まで: ${Math.max(0, 100 - s.noBoss)}W;
const sb = document.getElementById('btn-skill');
sb.disabled = p.cd > 0;
sb.textContent = p.cd > 0 ? Math.ceil(p.cd/60)+'s' : '固有スキル';
}
function kill(idx) {
const s = state, en = s.enemies[idx];
boom(en.x, en.y, en.isBoss ? '#fbbf24' : '#f43f5e', en.isBoss ? 30 : 8);
if (en.isBoss) {
s.boss = false; s.noBoss = 0; s.w.awk = true;
saveData.awakened[s.w.type] = true; writeSave();
showBanner('✨ 武器覚醒進化！ ✨', 【${s.w.awkName}】に進化！, false);
}
s.enemies.splice(idx, 1);
}
function spawn(isBoss) {
const s = state, side = Math.floor(Math.random()4);
let x = side===1 ? bCanvas.width+30 : side===3 ? -30 : Math.random()bCanvas.width;
let y = side===0 ? -30 : side===2 ? bCanvas.height+30 : Math.random()bCanvas.height;
if (isBoss) {
s.enemies.push({ x, y, r: 38, hp: 65+s.wave2.5, maxHp: 65+s.wave2.5, spd: 1.5, col: '#dc2626', isBoss: true, shoot: true, st: 60, hitCd: 0 });
} else {
const sh = s.wave >= 3 && Math.random() < 0.25, hp = 2.5 + s.wave0.18;
s.enemies.push({ x, y, r: 14, hp, maxHp: hp, spd: (sh?1.5:2.1)+Math.min(1.8, s.wave*0.01), col: sh?'#a855f7':'#f43f5e', isBoss: false, shoot: sh, st: 100, hitCd: 0 });
}
}
function boom(x, y, col, n) {
for (let i=0; i<n; i++) {
const a = Math.random()Math.PI2, sp = 1.5 + Math.random()*4;
state.parts.push({ x, y, vx: Math.cos(a)*sp, vy: Math.sin(a)*sp, life: 20, col });
}
}
function getSegments() {
const p = state.p, w = state.w, segs = [], rot = p.ang + Math.PI/2, c = Math.cos(rot), s = Math.sin(rot);
const tr = (pt, ox, oy) => ({ x: p.x + ox + pt.xc - pt.ys, y: p.y + oy + pt.xs + pt.yc });
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
const px = Math.cos(p.ang+Math.PI/2)*18, py = Math.sin(p.ang+Math.PI/2)*18;
[[px,py],[-px,-py]].forEach((off, idx) => w.dual[idx].forEach(st => {
for (let i=1; i<st.points.length; i++) segs.push({ p1: tr(st.points[i-1],off[0],off[1]), p2: tr(st.points[i],off[0],off[1]), r: st.size/2+4 });
}));
} else {
w.rel.forEach(st => {
for (let i=1; i<st.points.length; i++) segs.push({ p1: tr(st.points[i-1],0,0), p2: tr(st.points[i],0,0), r: st.size/2+4 });
});
}
return segs;
}
function hitSegs(segs, en) {
for (const sg of segs) {
const l2 = (sg.p2.x-sg.p1.x)**2 + (sg.p2.y-sg.p1.y)2;
let t = l2 ? ((en.x-sg.p1.x)(sg.p2.x-sg.p1.x) + (en.y-sg.p1.y)(sg.p2.y-sg.p1.y))/l2 : 0;
t = Math.max(0, Math.min(1, t));
if (Math.hypot(en.x - (sg.p1.x+t(sg.p2.x-sg.p1.x)), en.y - (sg.p1.y+t(sg.p2.y-sg.p1.y))) <= en.r + sg.r) return true;
}
return false;
}
function draw() {
const s = state, p = s.p, w = s.w;
bCtx.fillStyle = '#090d16'; bCtx.fillRect(0, 0, bCanvas.width, bCanvas.height);
s.projs.forEach(pr => { bCtx.fillStyle = pr.col; bCtx.beginPath(); bCtx.arc(pr.x, pr.y, pr.r, 0, Math.PI2); bCtx.fill(); });
s.enemies.forEach(en => {
bCtx.fillStyle = en.col; bCtx.beginPath(); bCtx.arc(en.x, en.y, en.r, 0, Math.PI2); bCtx.fill();
if (en.isBoss) { bCtx.strokeStyle = '#fbbf24'; bCtx.lineWidth = 3; bCtx.stroke(); }
});
bCtx.save();
if (p.inv > 0 && Math.floor(p.inv/4)%2 === 0) bCtx.globalAlpha = 0.4;
bCtx.fillStyle = '#38bdf8'; bCtx.beginPath(); bCtx.arc(p.x, p.y, p.r, 0, Math.PI*2); bCtx.fill();
bCtx.strokeStyle = '#fff'; bCtx.lineWidth = 2; bCtx.stroke();
bCtx.restore();
const rot = p.ang + Math.PI/2;
const drawPart = (list, ox, oy) => {
bCtx.save(); bCtx.translate(p.x+ox, p.y+oy); bCtx.rotate(rot);
bCtx.fillStyle = '#854d0e'; bCtx.fillRect(-4,-4,8,16);
bCtx.fillStyle = '#fbbf24'; bCtx.fillRect(-9,-6,18,4);
if (w.awk) { bCtx.shadowColor = w.type==='pickaxe'?'#38bdf8':'#fbbf24'; bCtx.shadowBlur = 16; }
list.forEach(st => {
if (!st.points.length) return;
bCtx.lineCap = 'round'; bCtx.lineJoin = 'round'; bCtx.lineWidth = st.size;
bCtx.strokeStyle = (w.awk && w.type==='pickaxe') ? '#38bdf8' : (w.awk && w.type==='great') ? '#fde047' : st.color;
bCtx.beginPath(); bCtx.moveTo(st.points[0].x, st.points[0].y);
for (let i=1; i<st.points.length; i++) bCtx.lineTo(st.points[i].x, st.points[i].y);
bCtx.stroke();
});
bCtx.restore();
};
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
const px = Math.cos(p.ang+Math.PI/2)*18, py = Math.sin(p.ang+Math.PI/2)*18;
drawPart(w.dual[0], px, py); drawPart(w.dual[1], -px, -py);
} else drawPart(w.rel, 0, 0);
s.parts.forEach(pt => { bCtx.fillStyle = pt.col; bCtx.fillRect(pt.x-2, pt.y-2, 4, 4); });
}
renderSpecTable();
resizeDraw();
setTimeout(resizeDraw, 150);
})();
