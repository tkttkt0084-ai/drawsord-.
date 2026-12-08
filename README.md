<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>描いた剣で戦うゲーム</title>
<style>
* { box-sizing: border-box; user-select: none; -webkit-user-select: none; margin: 0; padding: 0; }
html, body { width: 100%; height: 100%; background: #0f172a; color: #f8fafc; font-family: sans-serif; overflow: hidden; }
button { cursor: pointer; border: none; border-radius: 8px; font-weight: bold; }
button:active { transform: scale(0.95); }
.screen { display: none; width: 100%; height: 100%; position: fixed; inset: 0; }
.screen.active { display: flex; flex-direction: column; }
#draw-screen { padding: 10px; gap: 8px; overflow-y: auto; }
.header-bar { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; z-index: 30; }
.title-area h1 { font-size: 1.15rem; color: #38bdf8; }
.top-actions { display: flex; gap: 8px; z-index: 40; }
.btn-clear { background: #ef4444; color: #fff; padding: 8px 12px; }
.btn-undo { background: #475569; color: #fff; padding: 8px 12px; }
.btn-start { background: #10b981; color: #fff; padding: 9px 18px; font-size: 1rem; }
.toolbar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; background: #1e293b; padding: 8px; border-radius: 10px; border: 1px solid #334155; }
.tool-group { display: flex; align-items: center; gap: 5px; }
.color-btn { width: 24px; height: 24px; border-radius: 50%; border: 2px solid transparent; }
.color-btn.active { border-color: #fff; transform: scale(1.15); }
.size-btn { background: #334155; color: #e2e8f0; padding: 4px 8px; font-size: 0.8rem; }
.size-btn.active { background: #38bdf8; color: #0f172a; }
.draw-main { display: flex; flex: 1; gap: 10px; min-height: 250px; }
@media (max-width: 768px) { .draw-main { flex-direction: column; } }
.canvas-wrapper { position: relative; flex: 2; background: #0b1120; border: 2px solid #38bdf8; border-radius: 12px; overflow: hidden; min-height: 250px; touch-action: none; }
#draw-canvas { width: 100%; height: 100%; display: block; cursor: crosshair; }
.grip-hint { position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%); background: rgba(15, 23, 42, 0.85); padding: 4px 10px; border-radius: 20px; font-size: 0.72rem; color: #cbd5e1; pointer-events: none; white-space: nowrap; }
.detected-badge { position: absolute; top: 10px; left: 10px; background: rgba(15, 23, 42, 0.85); border: 1px solid #38bdf8; padding: 5px 10px; border-radius: 8px; font-size: 0.82rem; pointer-events: none; }
.spec-panel { flex: 1; background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 10px; overflow-y: auto; font-size: 0.76rem; }
.spec-panel h2 { font-size: 0.88rem; margin-bottom: 6px; color: #38bdf8; }
.spec-table { width: 100%; border-collapse: collapse; margin-bottom: 8px; }
.spec-table th, .spec-table td { border: 1px solid #334155; padding: 4px; text-align: left; }
.spec-table th { background: #0f172a; color: #94a3b8; }
.badge-cleared { color: #fbbf24; font-weight: bold; }
.unlock-box { background: #0f172a; padding: 7px; border-radius: 8px; border: 1px dashed #475569; font-size: 0.74rem; color: #cbd5e1; }
#battle-screen { background: #090d16; touch-action: none; }
#battle-canvas { width: 100%; height: 100%; display: block; }
.hud-top { position: absolute; top: 10px; left: 10px; right: 10px; display: flex; justify-content: space-between; align-items: flex-start; pointer-events: none; z-index: 10; }
.hearts-bar { font-size: 1.3rem; letter-spacing: 2px; }
.regen-bar-wrap { width: 130px; height: 6px; background: #1e293b; border-radius: 3px; overflow: hidden; margin: 4px 0; }
.regen-bar-fill { height: 100%; width: 0%; background: #22c55e; }
.weapon-status { background: rgba(15, 23, 42, 0.85); border: 1px solid #334155; padding: 5px 9px; border-radius: 8px; font-size: 0.82rem; }
.awakened-text { color: #fbbf24; font-weight: bold; }
.hud-center { text-align: center; }
.wave-pill { background: rgba(30, 41, 59, 0.9); border: 1px solid #38bdf8; padding: 5px 14px; border-radius: 20px; font-weight: bold; }
.pity-text { font-size: 0.72rem; color: #94a3b8; margin-top: 2px; }
.hud-right { pointer-events: auto; }
.btn-retire { background: #ef4444; color: #fff; padding: 7px 12px; font-size: 0.82rem; }
#banner-overlay { position: absolute; top: 30%; left: 50%; transform: translate(-50%, -50%); pointer-events: none; text-align: center; z-index: 15; opacity: 0; transition: opacity 0.25s; }
#banner-overlay.show { opacity: 1; }
.banner-title { font-size: 2.1rem; font-weight: 900; color: #f8fafc; text-shadow: 0 0 18px #38bdf8, 0 4px 10px #000; }
.banner-sub { font-size: 1rem; color: #fbbf24; font-weight: bold; }
.battle-controls { position: absolute; bottom: 16px; right: 16px; display: flex; gap: 12px; z-index: 20; }
.action-btn { width: 66px; height: 66px; border-radius: 50%; font-size: 0.8rem; color: #fff; display: flex; flex-direction: column; align-items: center; justify-content: center; border: 2px solid rgba(255, 255, 255, 0.3); }
.btn-spin { background: #2563eb; }
.btn-skill { background: #d97706; }
.btn-skill:disabled { background: #334155; opacity: 0.6; }
.control-hint { position: absolute; bottom: 16px; left: 16px; background: rgba(15, 23, 42, 0.8); padding: 6px 10px; border-radius: 8px; font-size: 0.7rem; color: #cbd5e1; pointer-events: none; }
.modal-overlay { display: none; position: fixed; inset: 0; background: rgba(2, 6, 23, 0.9); z-index: 50; align-items: center; justify-content: center; padding: 20px; text-align: center; }
.modal-overlay.active { display: flex; }
.modal-card { background: #1e293b; border: 2px solid #38bdf8; border-radius: 16px; padding: 24px; max-width: 440px; width: 100%; }
.modal-card h2 { font-size: 1.6rem; margin-bottom: 12px; }
.modal-card p { color: #cbd5e1; margin-bottom: 18px; line-height: 1.5; }
.ending-card { border-color: #fbbf24; background: #1e1b4b; }
.ending-card h2 { color: #fbbf24; }
</style>
</head>
<body>
<div id="draw-screen" class="screen active">
  <div class="header-bar">
    <div class="title-area"><h1>描いた剣で戦うゲーム</h1></div>
    <div class="top-actions">
      <button type="button" class="btn-undo" id="btn-undo">戻す</button>
      <button type="button" class="btn-clear" id="btn-clear">全消し</button>
      <button type="button" class="btn-start" id="btn-start">バトル開始</button>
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
    <button type="button" class="size-btn" id="btn-eraser">消しゴム</button>
  </div>
  <div class="draw-main">
    <div class="canvas-wrapper" id="canvas-wrapper">
      <canvas id="draw-canvas"></canvas>
      <div class="detected-badge" id="detected-badge">判定: 未描画</div>
      <div class="grip-hint">下の緑の丸（持ち手）から上に向かって剣を描こう！離して2本で双剣！</div>
    </div>
    <div class="spec-panel">
      <h2>武器の判定基準と固有スキル</h2>
      <div id="spec-list-container"></div>
      <div class="unlock-box" id="wii-unlock-status">珍武器（Wiiリモコン）: 大剣・太刀・双剣・短剣のすべてで500W到達で解放（解放後、長方形の中に十字で変化）</div>
    </div>
  </div>
</div>
<div id="battle-screen" class="screen">
  <canvas id="battle-canvas"></canvas>
  <div class="hud-top">
    <div class="hud-left">
      <div class="hearts-bar" id="hearts-display"></div>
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
    <h2>GAME OVER</h2>
    <p id="gameover-summary">到達ウェーブ: WAVE 1</p>
    <button type="button" class="btn-start" id="btn-retry">新しい剣を描く</button>
  </div>
</div>
<div id="ending-modal" class="modal-overlay">
  <div class="modal-card ending-card">
    <h2>TRUE ENDING</h2>
    <p>すべての武器を極め、覚醒の力を手に入れ、前人未到の <strong>1000 WAVE</strong> を制覇しました！</p>
    <button type="button" class="btn-start" id="btn-continue-endless">タイトルへ戻る</button>
  </div>
</div>
<script>
window.onload = function() {
  var STORAGE_KEY = 'draw_sword_save_v6';
  var saveData = {
    maxWave: { great: 0, katana: 0, dual: 0, dagger: 0, wii: 0, pickaxe: 0 },
    awakened: { great: false, katana: false, dual: false, dagger: false, wii: false, pickaxe: false }
  };
  try {
var raw = localStorage.getItem(STORAGE_KEY);
if (raw) {
var parsed = JSON.parse(raw);
if (parsed.maxWave) Object.assign(saveData.maxWave, parsed.maxWave);
if (parsed.awakened) Object.assign(saveData.awakened, parsed.awakened);
}
} catch (e) {}
function writeSave() {
try { localStorage.setItem(STORAGE_KEY, JSON.stringify(saveData)); } catch (e) {}
renderSpecTable();
}
function isWiiUnlocked() {
return saveData.maxWave.great >= 500 && saveData.maxWave.katana >= 500 && saveData.maxWave.dual >= 500 && saveData.maxWave.dagger >= 500;
}
function renderSpecTable() {
var c = document.getElementById('spec-list-container');
var rows = new Array(
{ k: 'dual', n: '双剣', d: '左右に離して2パーツ以上', s: '連撃乱舞 / 覚醒:日月双刀' },
{ k: 'great', n: '大剣', d: '面積・横幅が大きい重量型', s: '衝撃波 / 覚醒:エクスカリバー' },
{ k: 'katana', n: '太刀', d: '長さがあり細身なバランス型', s: '真空斬撃 / 覚醒:無限刃' },
{ k: 'dagger', n: '短剣', d: '全体的にコンパクトで短い', s: '高速突進 / 覚醒:フラガラッハ' }
);
var h = '種類基準スキル / 覚醒500W';
for (var i = 0; i < rows.length; i++) {
var r = rows.at(i);
var w = saveData.maxWave[r.k] || 0;
var a = saveData.awakened[r.k] ? '★' : '';
var rec = w >= 500 ? '済' + w + 'W' + a + '' : (w + '/500' + a);
h += '' + r.n + '' + r.d + '' + r.s + '' + rec + '';
}
h += '';
c.innerHTML = h;
if (isWiiUnlocked()) {
var box = document.getElementById('wii-unlock-status');
box.innerHTML = '珍武器（Wiiリモコン）解放済！ 長方形の中に十字で変化！';
box.style.borderColor = '#38bdf8';
}
}
var drawCanvas = document.getElementById('draw-canvas');
var dCtx = drawCanvas.getContext('2d');
var wrapper = document.getElementById('canvas-wrapper');
var strokes = new Array();
var curStroke = null;
var drawing = false;
var brushColor = '#38bdf8';
var brushSize = 8;
var isEraser = false;
function getGrip() {
return { x: drawCanvas.width * 0.5, y: drawCanvas.height * 0.82 };
}
function resizeDraw() {
var r = wrapper.getBoundingClientRect();
drawCanvas.width = Math.max(300, Math.floor(r.width));
drawCanvas.height = Math.max(240, Math.floor(r.height));
renderDraw();
}
window.addEventListener('resize', resizeDraw);
var colorBtns = document.querySelectorAll('.color-btn');
for (var i = 0; i < colorBtns.length; i++) {
colorBtns.item(i).onclick = function(e) {
e.stopPropagation();
isEraser = false;
document.getElementById('btn-eraser').classList.remove('active');
for (var j = 0; j < colorBtns.length; j++) colorBtns.item(j).classList.remove('active');
this.classList.add('active');
brushColor = this.dataset.color;
};
}
var sizeBtns = document.querySelectorAll('.size-btn');
for (var i = 0; i < sizeBtns.length; i++) {
if (!sizeBtns.item(i).dataset.size) continue;
sizeBtns.item(i).onclick = function(e) {
e.stopPropagation();
isEraser = false;
document.getElementById('btn-eraser').classList.remove('active');
for (var j = 0; j < sizeBtns.length; j++) sizeBtns.item(j).classList.remove('active');
this.classList.add('active');
brushSize = parseInt(this.dataset.size, 10);
};
}
document.getElementById('btn-eraser').onclick = function(e) {
e.stopPropagation();
isEraser = !isEraser;
this.classList.toggle('active', isEraser);
};
document.getElementById('btn-undo').onclick = function(e) {
e.stopPropagation();
strokes.pop();
renderDraw();
analyze();
};
document.getElementById('btn-clear').onclick = function(e) {
e.stopPropagation();
strokes = new Array();
renderDraw();
analyze();
};
function getPt(e) {
var r = drawCanvas.getBoundingClientRect();
var cx = e.touches ? e.touches.item(0).clientX : e.clientX;
var cy = e.touches ? e.touches.item(0).clientY : e.clientY;
return { x: (cx - r.left) * (drawCanvas.width / r.width), y: (cy - r.top) * (drawCanvas.height / r.height) };
}
function startStroke(e) {
if (e.target !== drawCanvas) return;
if (e.cancelable) e.preventDefault();
drawing = true;
var pts = new Array();
pts.push(getPt(e));
curStroke = { points: pts, color: isEraser ? '#0b1120' : brushColor, size: brushSize, isEraser: isEraser };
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
drawing = false;
curStroke = null;
analyze();
}
drawCanvas.addEventListener('mousedown', startStroke);
window.addEventListener('mousemove', moveStroke);
window.addEventListener('mouseup', endStroke);
drawCanvas.addEventListener('touchstart', startStroke, { passive: false });
window.addEventListener('touchmove', moveStroke, { passive: false });
window.addEventListener('touchend', endStroke);
function renderDraw() {
dCtx.clearRect(0, 0, drawCanvas.width, drawCanvas.height);
dCtx.strokeStyle = 'rgba(56,189,248,0.08)';
dCtx.lineWidth = 1;
for (var x = 0; x < drawCanvas.width; x += 30) {
dCtx.beginPath(); dCtx.moveTo(x, 0); dCtx.lineTo(x, drawCanvas.height); dCtx.stroke();
}
for (var y = 0; y < drawCanvas.height; y += 30) {
dCtx.beginPath(); dCtx.moveTo(0, y); dCtx.lineTo(drawCanvas.width, y); dCtx.stroke();
}
for (var i = 0; i < strokes.length; i++) {
var s = strokes.at(i);
if (s.points.length === 0) continue;
dCtx.save();
dCtx.lineCap = 'round';
dCtx.lineJoin = 'round';
dCtx.strokeStyle = s.color;
dCtx.lineWidth = s.size;
dCtx.beginPath();
var p0 = s.points.at(0);
dCtx.moveTo(p0.x, p0.y);
for (var j = 1; j < s.points.length; j++) {
var pj = s.points.at(j);
dCtx.lineTo(pj.x, pj.y);
}
if (s.points.length === 1) dCtx.lineTo(p0.x + 0.5, p0.y);
dCtx.stroke();
dCtx.restore();
}
var g = getGrip();
dCtx.save();
dCtx.fillStyle = '#22c55e';
dCtx.beginPath();
dCtx.arc(g.x, g.y, 12, 0, Math.PI * 2);
dCtx.fill();
dCtx.strokeStyle = '#fff';
dCtx.lineWidth = 2;
dCtx.stroke();
dCtx.fillStyle = '#fff';
dCtx.font = 'bold 11px sans-serif';
dCtx.textAlign = 'center';
dCtx.fillText('持ち手', g.x, g.y + 25);
dCtx.restore();
}
function analyze() {
var vs = new Array();
for (var i = 0; i < strokes.length; i++) {
var st = strokes.at(i);
if (!st.isEraser && st.points.length > 0) vs.push(st);
}
var badge = document.getElementById('detected-badge');
if (vs.length === 0) {
badge.textContent = '判定: 未描画';
return null;
}
var minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity, len = 0, area = 0;
for (var i = 0; i < vs.length; i++) {
var s = vs.at(i);
for (var j = 0; j < s.points.length; j++) {
var p = s.points.at(j);
if (p.x < minX) minX = p.x;
if (p.x > maxX) maxX = p.x;
if (p.y < minY) minY = p.y;
if (p.y > maxY) maxY = p.y;
if (j > 0) {
var prev = s.points.at(j - 1);
var seg = Math.hypot(p.x - prev.x, p.y - prev.y);
len += seg;
area += seg * s.size;
}
}
}
var w = Math.max(10, maxX - minX);
var h = Math.max(10, maxY - minY);
if (isWiiUnlocked() && vs.length >= 2) {
var cx = (minX + maxX) / 2;
var cy = (minY + maxY) / 2;
var hasH = false, hasV = false;
for (var i = 0; i < vs.length; i++) {
var s = vs.at(i);
var sx1 = Infinity, sx2 = -Infinity, sy1 = Infinity, sy2 = -Infinity;
for (var j = 0; j < s.points.length; j++) {
var p = s.points.at(j);
if (p.x < sx1) sx1 = p.x; if (p.x > sx2) sx2 = p.x;
if (p.y < sy1) sy1 = p.y; if (p.y > sy2) sy2 = p.y;
}
var sw = sx2 - sx1, sh = sy2 - sy1;
if (sw < w * 0.85 && sh < h * 0.85) {
if (sw > sh * 1.4 && Math.abs((sy1 + sy2) / 2 - cy) < h * 0.35) hasH = true;
if (sh > sw * 1.4 && Math.abs((sx1 + sx2) / 2 - cx) < w * 0.35) hasV = true;
}
}
if (hasH && hasV) {
badge.innerHTML = '判定: 珍武器・Wiiリモコン';
return { type: 'wii', name: 'Wiiリモコン', awkName: 'Wiiリモコンプラス' };
}
}
var topP = 0, botP = 0, tMinX = Infinity, tMaxX = -Infinity, bMinX = Infinity, bMaxX = -Infinity;
var splitY = minY + h * 0.38;
for (var i = 0; i < vs.length; i++) {
var s = vs.at(i);
for (var j = 0; j < s.points.length; j++) {
var p = s.points.at(j);
if (p.y <= splitY) {
topP++;
if (p.x < tMinX) tMinX = p.x;
if (p.x > tMaxX) tMaxX = p.x;
} else {
botP++;
if (p.x < bMinX) bMinX = p.x;
if (p.x > bMaxX) bMaxX = p.x;
}
}
}
var topSpan = topP > 0 ? (tMaxX - tMinX) : 0;
var botSpan = botP > 0 ? (bMaxX - bMinX) : 0;
if (h > 90 && topSpan > 90 && topSpan > botSpan * 2.1 && botP >= 4) {
badge.innerHTML = '判定: ？？？';
return { type: 'pickaxe', name: 'つるはし', awkName: 'ダイヤつるはし' };
}
var clusters = getClusters(vs);
if (clusters.length >= 2) {
clusters.sort(function(a, b) { return b.count - a.count; });
var c0 = clusters.at(0);
var c1 = clusters.at(1);
if (Math.hypot(c0.cx - c1.cx, c0.cy - c1.cy) > 45 && c1.count >= 2) {
badge.innerHTML = '判定: 双剣';
var pair = new Array(c0, c1);
return { type: 'dual', name: '双剣', awkName: '日月双刀', clusters: pair };
}
}
if (area > 3600 || (w > 85 && h > 120)) {
badge.innerHTML = '判定: 大剣';
return { type: 'great', name: '大剣', awkName: 'エクスカリバー' };
}
if (Math.max(w, h) < 115 && len < 160) {
badge.innerHTML = '判定: 短剣';
return { type: 'dagger', name: '短剣', awkName: 'フラガラッハ' };
}
badge.innerHTML = '判定: 太刀';
return { type: 'katana', name: '太刀', awkName: '無限刃' };
}
function getClusters(vs) {
var boxes = new Array();
for (var i = 0; i < vs.length; i++) {
var s = vs.at(i);
var x1 = Infinity, x2 = -Infinity, y1 = Infinity, y2 = -Infinity;
for (var j = 0; j < s.points.length; j++) {
var p = s.points.at(j);
if (p.x < x1) x1 = p.x; if (p.x > x2) x2 = p.x;
if (p.y < y1) y1 = p.y; if (p.y > y2) y2 = p.y;
}
boxes.push({ s: s, x1: x1 - 16, x2: x2 + 16, y1: y1 - 16, y2: y2 + 16 });
}
var vis = new Array();
for (var i = 0; i < boxes.length; i++) vis.push(false);
var res = new Array();
for (var i = 0; i < boxes.length; i++) {
if (vis.at(i)) continue;
var q = new Array(boxes.at(i));
var grp = new Array();
vis.splice(i, 1, true);
while (q.length > 0) {
var c = q.shift();
grp.push(c.s);
for (var j = 0; j < boxes.length; j++) {
if (vis.at(j)) continue;
var b = boxes.at(j);
if (!(c.x2 < b.x1 || c.x1 > b.x2 || c.y2 < b.y1 || c.y1 > b.y2)) {
vis.splice(j, 1, true);
q.push(b);
}
}
}
var sx = 0, sy = 0, cnt = 0, maxY = -Infinity, bx = 0;
for (var g = 0; g < grp.length; g++) {
var st = grp.at(g);
for (var k = 0; k < st.points.length; k++) {
var p = st.points.at(k);
sx += p.x; sy += p.y; cnt++;
if (p.y > maxY) { maxY = p.y; bx = p.x; }
}
}
res.push({ strokes: grp, cx: sx / cnt, cy: sy / cnt, gx: bx, gy: maxY, count: cnt });
}
return res;
}
var bCanvas = document.getElementById('battle-canvas');
var bCtx = bCanvas.getContext('2d');
var rafId = null;
var state = null;
function resizeBattle() {
bCanvas.width = window.innerWidth;
bCanvas.height = window.innerHeight;
}
window.addEventListener('resize', resizeBattle);
var keys = {};
var mouse = { x: 400, y: 300 };
var tId = null, tOrig = { x: 0, y: 0 }, tDel = { x: 0, y: 0 };
window.addEventListener('keydown', function(e) {
keys[e.code] = true;
if (e.code === 'Space' && state && state.run) {
e.preventDefault();
doSkill();
}
});
window.addEventListener('keyup', function(e) { keys[e.code] = false; });
bCanvas.addEventListener('mousemove', function(e) {
mouse.x = e.clientX;
mouse.y = e.clientY;
});
bCanvas.addEventListener('mousedown', function(e) {
if (e.button === 0 && state && state.run) doSpin();
});
bCanvas.addEventListener('touchstart', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) {
var t = e.changedTouches.item(i);
if (t.clientX < window.innerWidth * 0.65 && tId === null) {
tId = t.identifier;
tOrig = { x: t.clientX, y: t.clientY };
tDel = { x: 0, y: 0 };
}
}
});
bCanvas.addEventListener('touchmove', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) {
var t = e.changedTouches.item(i);
if (t.identifier === tId) {
tDel = { x: t.clientX - tOrig.x, y: t.clientY - tOrig.y };
}
}
});
bCanvas.addEventListener('touchend', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) {
var t = e.changedTouches.item(i);
if (t.identifier === tId) {
tId = null;
tDel = { x: 0, y: 0 };
}
}
});
document.getElementById('btn-spin').onclick = doSpin;
document.getElementById('btn-skill').onclick = doSkill;
document.getElementById('btn-retire').onclick = function() {
if (state) state.run = false;
cancelAnimationFrame(rafId);
switchScreen('draw-screen');
};
document.getElementById('btn-retry').onclick = function() {
document.getElementById('gameover-modal').classList.remove('active');
switchScreen('draw-screen');
};
document.getElementById('btn-continue-endless').onclick = function() {
document.getElementById('ending-modal').classList.remove('active');
if (state) state.run = false;
switchScreen('draw-screen');
};
function switchScreen(id) {
var screens = document.querySelectorAll('.screen');
for (var i = 0; i < screens.length; i++) screens.item(i).classList.remove('active');
document.getElementById(id).classList.add('active');
if (id === 'draw-screen') resizeDraw();
else resizeBattle();
}
document.getElementById('btn-start').onclick = function() {
var info = analyze();
if (!info) {
alert('キャンバスに剣を描いてください！');
return;
}
switchScreen('battle-screen');
startBattle(info);
};
function toRelStrokes(strokeList, gx, gy, sc) {
var out = new Array();
for (var i = 0; i < strokeList.length; i++) {
var s = strokeList.at(i);
var pts = new Array();
for (var j = 0; j < s.points.length; j++) {
var p = s.points.at(j);
pts.push({ x: (p.x - gx) * sc, y: (p.y - gy) * sc });
}
out.push({ color: s.color, size: Math.max(3, s.size * sc), points: pts });
}
return out;
}
function startBattle(info) {
resizeBattle();
var g = getGrip();
var sc = 0.72;
var vs = new Array();
for (var i = 0; i < strokes.length; i++) {
var st = strokes.at(i);
if (!st.isEraser && st.points.length > 0) vs.push(st);
}
var rel = toRelStrokes(vs, g.x, g.y, sc);
var dual = null;
if (info.type === 'dual' && info.clusters && info.clusters.length >= 2) {
var c0 = info.clusters.at(0);
var c1 = info.clusters.at(1);
dual = new Array(
toRelStrokes(c0.strokes, c0.gx, c0.gy, sc),
toRelStrokes(c1.strokes, c1.gx, c1.gy, sc)
);
}
state = {
run: true,
p: {
x: bCanvas.width / 2, y: bCanvas.height / 2, r: 18,
spd: info.type === 'dagger' ? 5.2 : info.type === 'great' ? 3.4 : 4.2,
ang: -Math.PI / 2, hp: 5, maxHp: 5,
inv: 0, reg: 0, spin: 0, spinSpd: 0, cd: 0, dash: 0
},
w: Object.assign({}, info, { awk: !!saveData.awakened[info.type], rel: rel, dual: dual }),
wave: 1, noBoss: 0, boss: false, toSpawn: 6, spawnT: 0,
enemies: new Array(), projs: new Array(), parts: new Array(), grabbed: new Array()
};
showBanner('WAVE 1', '', false);
if (rafId) cancelAnimationFrame(rafId);
rafId = requestAnimationFrame(loop);
}
var banT = null;
function showBanner(t, sub, isBoss) {
var ov = document.getElementById('banner-overlay');
var te = document.getElementById('banner-title');
te.textContent = t;
te.style.color = isBoss ? '#f43f5e' : '#38bdf8';
document.getElementById('banner-sub').textContent = sub;
ov.classList.add('show');
clearTimeout(banT);
banT = setTimeout(function() { ov.classList.remove('show'); }, 1500);
}
function doSpin() {
if (!state || !state.run || state.p.spin > 0) return;
if (state.w.type === 'pickaxe' && state.w.awk) {
state.p.spin = 36;
state.p.spinSpd = (Math.PI * 4) / 36;
} else {
state.p.spin = 18;
state.p.spinSpd = (Math.PI * 2) / 18;
}
}
function doSkill() {
if (!state || !state.run || state.p.cd > 0) return;
var p = state.p;
var w = state.w;
p.cd = 240;
if (w.type === 'great') {
var n = w.awk ? 3 : 1;
for (var i = 0; i < n; i++) {
var sp = (i - (n - 1) / 2) * 0.25;
state.projs.push({
x: p.x, y: p.y, vx: Math.cos(p.ang + sp) * 9, vy: Math.sin(p.ang + sp) * 9,
r: w.awk ? 40 : 26, dmg: w.awk ? 15 : 8, life: 60, ally: true,
col: w.awk ? '#fbbf24' : '#38bdf8', pierce: true
});
}
} else if (w.type === 'katana') {
var n = w.awk ? 12 : 6;
for (var i = 0; i < n; i++) {
var a = p.ang + (Math.PI * 2 * i) / n;
state.projs.push({
x: p.x, y: p.y, vx: Math.cos(a) * 11, vy: Math.sin(a) * 11,
r: 15, dmg: w.awk ? 10 : 5, life: 45, ally: true,
col: w.awk ? '#f43f5e' : '#e2e8f0', pierce: true
});
}
} else if (w.type === 'dual') {
p.spin = w.awk ? 50 : 32;
p.spinSpd = 0.48;
p.inv = Math.max(p.inv, 40);
} else if (w.type === 'dagger') {
p.dash = 14;
p.inv = 25;
var shots = w.awk ? 8 : 4;
for (var i = 0; i < shots; i++) {
var a = p.ang + (Math.random() - 0.5) * 0.6;
state.projs.push({
x: p.x, y: p.y, vx: Math.cos(a) * 14, vy: Math.sin(a) * 14,
r: 10, dmg: w.awk ? 9 : 4, life: 40, ally: true, col: '#22c55e', pierce: false
});
}
} else if (w.type === 'wii') {
p.spin = 45;
p.spinSpd = 0.55;
for (var i = -2; i <= 2; i++) {
var a = p.ang + i * 0.15;
state.projs.push({
x: p.x, y: p.y, vx: Math.cos(a) * 15, vy: Math.sin(a) * 15,
r: 18, dmg: 25, life: 70, ally: true, col: '#38bdf8', pierce: true
});
}
} else if (w.type === 'pickaxe') {
p.spin = 36;
p.spinSpd = (Math.PI * 4) / 36;
}
}
function loop() {
if (!state || !state.run) return;
update();
draw();
rafId = requestAnimationFrame(loop);
}
function update() {
var s = state;
var p = s.p;
var mx = 0, my = 0;
if (keys.KeyW || keys.ArrowUp) my -= 1;
if (keys.KeyS || keys.ArrowDown) my += 1;
if (keys.KeyA || keys.ArrowLeft) mx -= 1;
if (keys.KeyD || keys.ArrowRight) mx += 1;
if (tId !== null && Math.hypot(tDel.x, tDel.y) > 8) {
var d = Math.hypot(tDel.x, tDel.y);
mx = tDel.x / d;
my = tDel.y / d;
}
if (mx || my) {
var l = Math.hypot(mx, my);
mx /= l;
my /= l;
var spd = p.spd * (p.dash > 0 ? 2.6 : 1);
p.x += mx * spd;
p.y += my * spd;
if (tId !== null && p.spin <= 0) {
var near = null, bd = 260;
for (var i = 0; i < s.enemies.length; i++) {
var e = s.enemies.at(i);
var dist = Math.hypot(e.x - p.x, e.y - p.y);
if (dist < bd) { bd = dist; near = e; }
}
p.ang = near ? Math.atan2(near.y - p.y, near.x - p.x) : Math.atan2(my, mx);
}
}
p.x = Math.max(24, Math.min(bCanvas.width - 24, p.x));
p.y = Math.max(24, Math.min(bCanvas.height - 24, p.y));
if (p.spin > 0) {
p.ang += p.spinSpd;
p.spin--;
if (p.spin === 0 && s.grabbed.length > 0) {
for (var i = 0; i < s.grabbed.length; i++) {
var en = s.grabbed.at(i);
if (en.hp > 0) {
en.grabbed = false;
var ta = p.ang + (Math.random() - 0.5) * 0.5;
en.vx = Math.cos(ta) * 18;
en.vy = Math.sin(ta) * 18;
en.thrown = 30;
en.hp -= 12;
boom(en.x, en.y, '#38bdf8', 10);
}
}
s.grabbed = new Array();
}
} else if (tId === null) {
p.ang = Math.atan2(mouse.y - p.y, mouse.x - p.x);
}
if (p.inv > 0) p.inv--;
if (p.cd > 0) p.cd--;
if (p.dash > 0) p.dash--;
if (p.hp < p.maxHp) {
p.reg++;
if (p.reg >= 360) {
p.hp++;
p.reg = 0;
boom(p.x, p.y, '#22c55e', 12);
}
} else {
p.reg = 0;
}
if (s.toSpawn > 0) {
s.spawnT--;
if (s.spawnT <= 0) {
spawn(false);
s.toSpawn--;
s.spawnT = Math.max(8, 26 - Math.floor(s.wave * 0.3));
}
} else if (s.enemies.length === 0 && !s.boss) {
saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type] || 0, s.wave);
if (s.w.awk) saveData.awakened[s.w.type] = true;
writeSave();
if (
s.wave >= 1000 &&
saveData.awakened.great && saveData.awakened.katana &&
saveData.awakened.dual && saveData.awakened.dagger &&
saveData.awakened.wii && isWiiUnlocked()
) {
s.run = false;
document.getElementById('ending-modal').classList.add('active');
return;
}
s.wave++;
s.noBoss++;
if (!s.boss && (Math.random() < 0.03 || s.noBoss >= 100)) {
s.boss = true;
s.noBoss = 0;
spawn(true);
showBanner('BOSS APPEARED', 'WAVE ' + s.wave + ' - 撃破で武器覚醒！', true);
} else {
showBanner('WAVE ' + s.wave, '', false);
}
s.toSpawn = 6 + Math.min(45, Math.floor(s.wave * 0.8));
s.spawnT = 10;
}
var segs = getSegments();
var dmg = (s.w.awk ? 3.2 : 1.5) * (p.spin > 0 ? 1.5 : 1);
for (var i = s.enemies.length - 1; i >= 0; i--) {
var en = s.enemies.at(i);
if (en.grabbed) {
var tip = segs.length > 0 ? segs.at(segs.length - 1).p2 : { x: p.x, y: p.y };
en.x = tip.x;
en.y = tip.y;
en.hp -= 0.15;
if (en.hp <= 0) kill(i);
continue;
}
if (en.thrown > 0) {
en.x += en.vx;
en.y += en.vy;
en.thrown--;
for (var j = 0; j < s.enemies.length; j++) {
var o = s.enemies.at(j);
if (i !== j && !o.grabbed && Math.hypot(en.x - o.x, en.y - o.y) < en.r + o.r) {
o.hp -= 6;
boom(o.x, o.y, '#38bdf8', 5);
}
}
if (en.hp <= 0) kill(i);
continue;
}
var dx = p.x - en.x;
var dy = p.y - en.y;
var dist = Math.hypot(dx, dy) || 1;
en.x += (dx / dist) * en.spd;
en.y += (dy / dist) * en.spd;
if (en.shoot) {
en.st--;
if (en.st <= 0) {
en.st = en.isBoss ? 75 : 140;
var cnt = en.isBoss ? 5 : 1;
for (var k = 0; k < cnt; k++) {
var a = Math.atan2(dy, dx) + (k - (cnt - 1) / 2) * 0.22;
s.projs.push({
x: en.x, y: en.y, vx: Math.cos(a) * 4.5, vy: Math.sin(a) * 4.5,
r: en.isBoss ? 9 : 6, dmg: 1, life: 160, ally: false, col: '#ef4444'
});
}
}
}
if (en.hitCd > 0) en.hitCd--;
if (en.hitCd <= 0 && hitSegs(segs, en)) {
en.hp -= dmg;
en.hitCd = p.spin > 0 ? 6 : 10;
en.x -= (dx / dist) * (en.isBoss ? 4 : 14);
en.y -= (dy / dist) * (en.isBoss ? 4 : 14);
boom(en.x, en.y, s.w.awk ? '#fbbf24' : '#38bdf8', 5);
if (s.w.type === 'pickaxe' && s.w.awk && p.spin > 0 && !en.isBoss && s.grabbed.length < 5) {
en.grabbed = true;
s.grabbed.push(en);
}
if (en.hp <= 0) {
kill(i);
continue;
}
}
if (dist < p.r + en.r && p.inv <= 0) {
p.hp--;
p.inv = 55;
p.reg = 0;
boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) {
s.run = false;
saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type] || 0, s.wave);
writeSave();
document.getElementById('gameover-summary').textContent = '使用武器: ' + (s.w.awk ? s.w.awkName : s.w.name) + ' / 到達: WAVE ' + s.wave;
document.getElementById('gameover-modal').classList.add('active');
}
}
}
for (var i = s.projs.length - 1; i >= 0; i--) {
var pr = s.projs.at(i);
pr.x += pr.vx;
pr.y += pr.vy;
pr.life--;
if (pr.life <= 0) {
s.projs.splice(i, 1);
continue;
}
if (pr.ally) {
for (var j = s.enemies.length - 1; j >= 0; j--) {
var en = s.enemies.at(j);
if (Math.hypot(pr.x - en.x, pr.y - en.y) < pr.r + en.r) {
en.hp -= pr.dmg;
boom(en.x, en.y, pr.col, 5);
if (en.hp <= 0) kill(j);
if (!pr.pierce) {
s.projs.splice(i, 1);
break;
}
}
}
} else if (Math.hypot(pr.x - p.x, pr.y - p.y) < pr.r + p.r) {
if (p.inv <= 0) {
p.hp--;
p.inv = 55;
p.reg = 0;
boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) {
s.run = false;
document.getElementById('gameover-modal').classList.add('active');
}
}
s.projs.splice(i, 1);
}
}
for (var i = s.parts.length - 1; i >= 0; i--) {
var pt = s.parts.at(i);
pt.x += pt.vx;
pt.y += pt.vy;
pt.life--;
if (pt.life <= 0) s.parts.splice(i, 1);
}
var hs = '';
for (var i = 0; i < p.maxHp; i++) hs += i < p.hp ? '♥' : '♡';
document.getElementById('hearts-display').textContent = hs;
document.getElementById('regen-fill').style.width = (p.hp < p.maxHp ? (p.reg / 360) * 100 : 100) + '%';
document.getElementById('battle-weapon-info').innerHTML = s.w.awk ? '武器: ★' + s.w.awkName + '' : '武器: ' + s.w.name;
document.getElementById('wave-display').textContent = 'WAVE ' + s.wave;
document.getElementById('pity-display').textContent = s.boss ? 'BOSS BATTLE' : 'ボス天井まで: ' + Math.max(0, 100 - s.noBoss) + 'W';
var sb = document.getElementById('btn-skill');
sb.disabled = p.cd > 0;
sb.textContent = p.cd > 0 ? Math.ceil(p.cd / 60) + 's' : '固有スキル';
}
function kill(idx) {
var s = state;
var en = s.enemies.at(idx);
boom(en.x, en.y, en.isBoss ? '#fbbf24' : '#f43f5e', en.isBoss ? 30 : 8);
if (en.isBoss) {
s.boss = false;
s.noBoss = 0;
s.w.awk = true;
saveData.awakened[s.w.type] = true;
writeSave();
showBanner('武器覚醒進化！', '【' + s.w.awkName + '】に進化！', false);
}
s.enemies.splice(idx, 1);
}
function spawn(isBoss) {
var s = state;
var side = Math.floor(Math.random() * 4);
var x = side === 1 ? bCanvas.width + 30 : side === 3 ? -30 : Math.random() * bCanvas.width;
var y = side === 0 ? -30 : side === 2 ? bCanvas.height + 30 : Math.random() * bCanvas.height;
if (isBoss) {
s.enemies.push({
x: x, y: y, r: 38, hp: 65 + s.wave * 2.5, maxHp: 65 + s.wave * 2.5,
spd: 1.5, col: '#dc2626', isBoss: true, shoot: true, st: 60, hitCd: 0
});
} else {
var sh = s.wave >= 3 && Math.random() < 0.25;
var hp = 2.5 + s.wave * 0.18;
s.enemies.push({
x: x, y: y, r: 14, hp: hp, maxHp: hp,
spd: (sh ? 1.5 : 2.1) + Math.min(1.8, s.wave * 0.01),
col: sh ? '#a855f7' : '#f43f5e', isBoss: false, shoot: sh, st: 100, hitCd: 0
});
}
}
function boom(x, y, col, n) {
for (var i = 0; i < n; i++) {
var a = Math.random() * Math.PI * 2;
var sp = 1.5 + Math.random() * 4;
state.parts.push({ x: x, y: y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 20, col: col });
}
}
function addStrokeSegs(strokeList, ox, oy, tr, segs) {
for (var i = 0; i < strokeList.length; i++) {
var st = strokeList.at(i);
for (var j = 1; j < st.points.length; j++) {
segs.push({
p1: tr(st.points.at(j - 1), ox, oy),
p2: tr(st.points.at(j), ox, oy),
r: st.size / 2 + 4
});
}
}
}
function getSegments() {
var p = state.p;
var w = state.w;
var segs = new Array();
var rot = p.ang + Math.PI / 2;
var c = Math.cos(rot);
var s = Math.sin(rot);
function tr(pt, ox, oy) {
return { x: p.x + ox + pt.x * c - pt.y * s, y: p.y + oy + pt.x * s + pt.y * c };
}
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
var px = Math.cos(p.ang + Math.PI / 2) * 18;
var py = Math.sin(p.ang + Math.PI / 2) * 18;
addStrokeSegs(w.dual.at(0), px, py, tr, segs);
addStrokeSegs(w.dual.at(1), -px, -py, tr, segs);
} else {
addStrokeSegs(w.rel, 0, 0, tr, segs);
}
return segs;
}
function hitSegs(segs, en) {
for (var i = 0; i < segs.length; i++) {
var sg = segs.at(i);
var dx = sg.p2.x - sg.p1.x;
var dy = sg.p2.y - sg.p1.y;
var l2 = dx * dx + dy * dy;
var t = l2 > 0 ? ((en.x - sg.p1.x) * dx + (en.y - sg.p1.y) * dy) / l2 : 0;
t = Math.max(0, Math.min(1, t));
if (Math.hypot(en.x - (sg.p1.x + t * dx), en.y - (sg.p1.y + t * dy)) <= en.r + sg.r) return true;
}
return false;
}
function draw() {
var s = state;
var p = s.p;
var w = s.w;
bCtx.fillStyle = '#090d16';
bCtx.fillRect(0, 0, bCanvas.width, bCanvas.height);
for (var i = 0; i < s.projs.length; i++) {
var pr = s.projs.at(i);
bCtx.fillStyle = pr.col;
bCtx.beginPath();
bCtx.arc(pr.x, pr.y, pr.r, 0, Math.PI * 2);
bCtx.fill();
}
for (var i = 0; i < s.enemies.length; i++) {
var en = s.enemies.at(i);
bCtx.fillStyle = en.col;
bCtx.beginPath();
bCtx.arc(en.x, en.y, en.r, 0, Math.PI * 2);
bCtx.fill();
if (en.isBoss) {
bCtx.strokeStyle = '#fbbf24';
bCtx.lineWidth = 3;
bCtx.stroke();
}
}
bCtx.save();
if (p.inv > 0 && Math.floor(p.inv / 4) % 2 === 0) bCtx.globalAlpha = 0.4;
bCtx.fillStyle = '#38bdf8';
bCtx.beginPath();
bCtx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
bCtx.fill();
bCtx.strokeStyle = '#fff';
bCtx.lineWidth = 2;
bCtx.stroke();
bCtx.restore();
var rot = p.ang + Math.PI / 2;
function drawPart(list, ox, oy) {
bCtx.save();
bCtx.translate(p.x + ox, p.y + oy);
bCtx.rotate(rot);
bCtx.fillStyle = '#854d0e';
bCtx.fillRect(-4, -4, 8, 16);
bCtx.fillStyle = '#fbbf24';
bCtx.fillRect(-9, -6, 18, 4);
if (w.awk) {
bCtx.shadowColor = w.type === 'pickaxe' ? '#38bdf8' : '#fbbf24';
bCtx.shadowBlur = 16;
}
for (var i = 0; i < list.length; i++) {
var st = list.at(i);
if (st.points.length === 0) continue;
bCtx.lineCap = 'round';
bCtx.lineJoin = 'round';
bCtx.lineWidth = st.size;
bCtx.strokeStyle = (w.awk && w.type === 'pickaxe') ? '#38bdf8' : (w.awk && w.type === 'great') ? '#fde047' : st.color;
bCtx.beginPath();
var p0 = st.points.at(0);
bCtx.moveTo(p0.x, p0.y);
for (var j = 1; j < st.points.length; j++) {
var pj = st.points.at(j);
bCtx.lineTo(pj.x, pj.y);
}
bCtx.stroke();
}
bCtx.restore();
}
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
var px = Math.cos(p.ang + Math.PI / 2) * 18;
var py = Math.sin(p.ang + Math.PI / 2) * 18;
drawPart(w.dual.at(0), px, py);
drawPart(w.dual.at(1), -px, -py);
} else {
drawPart(w.rel, 0, 0);
}
for (var i = 0; i < s.parts.length; i++) {
var pt = s.parts.at(i);
bCtx.fillStyle = pt.col;
bCtx.fillRect(pt.x - 2, pt.y - 2, 4, 4);
}
}
renderSpecTable();
resizeDraw();
setTimeout(resizeDraw, 150);
};
