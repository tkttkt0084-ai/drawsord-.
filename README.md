<script>
window.onload = function() {
  var STORAGE_KEY = 'draw_sword_save_v7';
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
    var rows = [
      { k: 'dual', n: '双剣', d: '左右に離して2パーツ以上', s: '連撃乱舞 / 覚醒:日月双刀' },
      { k: 'great', n: '大剣', d: '面積・横幅が大きい重量型', s: '衝撃波 / 覚醒:エクスカリバー' },
      { k: 'katana', n: '太刀', d: '長さがあり細身なバランス型', s: '真空斬撃 / 覚醒:無限刃' },
      { k: 'dagger', n: '短剣', d: '全体的にコンパクトで短い', s: '高速突進 / 覚醒:フラガラッハ' }
    ];
    var h = '<table class="spec-table"><thead><tr><th>種類</th><th>基準</th><th>スキル / 覚醒</th><th>500W</th></tr></thead><tbody>';
    for (var i = 0; i < rows.length; i++) {
      var r = rows[i];
      var w = saveData.maxWave[r.k] || 0;
      var a = saveData.awakened[r.k] ? '★' : '';
      var rec = w >= 500 ? '<span class="badge-cleared">済' + w + 'W' + a + '</span>' : (w + '/500' + a);
      h += '<tr><td><b>' + r.n + '</b></td><td>' + r.d + '</td><td>' + r.s + '</td><td>' + rec + '</td></tr>';
    }
    c.innerHTML = h + '</tbody></table>';
    if (isWiiUnlocked()) {
      var box = document.getElementById('wii-unlock-status');
      box.innerHTML = '<b style="color:#38bdf8">珍武器（Wiiリモコン）解放済！</b> 長方形の中に十字で変化！';
      box.style.borderColor = '#38bdf8';
    }
  }

  var drawCanvas = document.getElementById('draw-canvas');
  var dCtx = drawCanvas.getContext('2d');
  var wrapper = document.getElementById('canvas-wrapper');
  var strokes = [], curStroke = null, drawing = false, brushColor = '#38bdf8', brushSize = 8, isEraser = false;

  function getGrip() { return { x: drawCanvas.width * 0.5, y: drawCanvas.height * 0.82 }; }

  function resizeDraw() {
    var r = wrapper.getBoundingClientRect();
    drawCanvas.width = Math.max(300, Math.floor(r.width));
    drawCanvas.height = Math.max(240, Math.floor(r.height));
    renderDraw();
  }
  window.addEventListener('resize', resizeDraw);

  document.querySelectorAll('.color-btn').forEach(function(b) {
    b.onclick = function(e) {
      e.stopPropagation(); isEraser = false;
      document.getElementById('btn-eraser').classList.remove('active');
      document.querySelectorAll('.color-btn').forEach(function(x) { x.classList.remove('active'); });
      b.classList.add('active'); brushColor = b.dataset.color;
    };
  });

  document.querySelectorAll('.size-btn[data-size]').forEach(function(b) {
    b.onclick = function(e) {
      e.stopPropagation(); isEraser = false;
      document.getElementById('btn-eraser').classList.remove('active');
      document.querySelectorAll('.size-btn[data-size]').forEach(function(x) { x.classList.remove('active'); });
      b.classList.add('active'); brushSize = parseInt(b.dataset.size, 10);
    };
  });

  document.getElementById('btn-eraser').onclick = function(e) { e.stopPropagation(); isEraser = !isEraser; this.classList.toggle('active', isEraser); };
  document.getElementById('btn-undo').onclick = function(e) { e.stopPropagation(); strokes.pop(); renderDraw(); analyze(); };
  document.getElementById('btn-clear').onclick = function(e) { e.stopPropagation(); strokes = []; renderDraw(); analyze(); };

  function getPt(e) {
    var r = drawCanvas.getBoundingClientRect();
    var cx = e.touches ? e.touches[0].clientX : e.clientX;
    var cy = e.touches ? e.touches[0].clientY : e.clientY;
    return { x: (cx - r.left) * (drawCanvas.width / r.width), y: (cy - r.top) * (drawCanvas.height / r.height) };
  }

  function startStroke(e) {
    if (e.target !== drawCanvas) return;
    if (e.cancelable) e.preventDefault();
    drawing = true;
    curStroke = { points: [getPt(e)], color: isEraser ? '#0b1120' : brushColor, size: brushSize, isEraser: isEraser };
    strokes.push(curStroke); renderDraw();
  }
  function moveStroke(e) {
    if (!drawing || !curStroke) return;
    if (e.cancelable) e.preventDefault();
    curStroke.points.push(getPt(e)); renderDraw();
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
    for (var x = 0; x < drawCanvas.width; x += 30) { dCtx.beginPath(); dCtx.moveTo(x, 0); dCtx.lineTo(x, drawCanvas.height); dCtx.stroke(); }
    for (var y = 0; y < drawCanvas.height; y += 30) { dCtx.beginPath(); dCtx.moveTo(0, y); dCtx.lineTo(drawCanvas.width, y); dCtx.stroke(); }
    strokes.forEach(function(s) {
      if (!s.points.length) return;
      dCtx.save(); dCtx.lineCap = 'round'; dCtx.lineJoin = 'round'; dCtx.strokeStyle = s.color; dCtx.lineWidth = s.size;
      dCtx.beginPath(); dCtx.moveTo(s.points[0].x, s.points[0].y);
      for (var i = 1; i < s.points.length; i++) dCtx.lineTo(s.points[i].x, s.points[i].y);
      if (s.points.length === 1) dCtx.lineTo(s.points[0].x + 0.5, s.points[0].y);
      dCtx.stroke(); dCtx.restore();
    });
    var g = getGrip();
    dCtx.save(); dCtx.fillStyle = '#22c55e'; dCtx.beginPath(); dCtx.arc(g.x, g.y, 12, 0, Math.PI * 2); dCtx.fill();
    dCtx.strokeStyle = '#fff'; dCtx.lineWidth = 2; dCtx.stroke();
    dCtx.fillStyle = '#fff'; dCtx.font = 'bold 11px sans-serif'; dCtx.textAlign = 'center';
    dCtx.fillText('持ち手', g.x, g.y + 25); dCtx.restore();
  }

  function analyze() {
    var vs = strokes.filter(function(s) { return !s.isEraser && s.points.length > 0; });
    var badge = document.getElementById('detected-badge');
    if (!vs.length) { badge.textContent = '判定: 未描画'; return null; }
    var minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity, len = 0, area = 0;
    vs.forEach(function(s) {
      s.points.forEach(function(p, i) {
        if (p.x < minX) minX = p.x; if (p.x > maxX) maxX = p.x;
        if (p.y < minY) minY = p.y; if (p.y > maxY) maxY = p.y;
        if (i > 0) { var seg = Math.hypot(p.x - s.points[i - 1].x, p.y - s.points[i - 1].y); len += seg; area += seg * s.size; }
      });
    });
    var w = Math.max(10, maxX - minX), h = Math.max(10, maxY - minY);

    if (isWiiUnlocked() && vs.length >= 2) {
      var cx = (minX + maxX) / 2, cy = (minY + maxY) / 2, hasH = false, hasV = false;
      vs.forEach(function(s) {
        var xs = s.points.map(function(p) { return p.x; }), ys = s.points.map(function(p) { return p.y; });
        var sx1 = Math.min.apply(null, xs), sx2 = Math.max.apply(null, xs), sy1 = Math.min.apply(null, ys), sy2 = Math.max.apply(null, ys);
        var sw = sx2 - sx1, sh = sy2 - sy1;
        if (sw < w * 0.85 && sh < h * 0.85) {
          if (sw > sh * 1.4 && Math.abs((sy1 + sy2) / 2 - cy) < h * 0.35) hasH = true;
          if (sh > sw * 1.4 && Math.abs((sx1 + sx2) / 2 - cx) < w * 0.35) hasV = true;
        }
      });
      if (hasH && hasV) { badge.innerHTML = '判定: <b style="color:#38bdf8">珍武器・Wiiリモコン</b>'; return { type: 'wii', name: 'Wiiリモコン', awkName: 'Wiiリモコンプラス' }; }
    }

    var topP = 0, botP = 0, tMinX = Infinity, tMaxX = -Infinity, bMinX = Infinity, bMaxX = -Infinity, splitY = minY + h * 0.38;
    vs.forEach(function(s) {
      s.points.forEach(function(p) {
        if (p.y <= splitY) { topP++; if (p.x < tMinX) tMinX = p.x; if (p.x > tMaxX) tMaxX = p.x; }
        else { botP++; if (p.x < bMinX) bMinX = p.x; if (p.x > bMaxX) bMaxX = p.x; }
      });
    });
    var topSpan = topP ? tMaxX - tMinX : 0, botSpan = botP ? bMaxX - bMinX : 0;
    if (h > 90 && topSpan > 90 && topSpan > botSpan * 2.1 && botP >= 4) {
      badge.innerHTML = '判定: <b style="color:#a855f7">？？？</b>';
      return { type: 'pickaxe', name: 'つるはし', awkName: 'ダイヤつるはし' };
    }

    var clusters = getClusters(vs);
    if (clusters.length >= 2) {
      clusters.sort(function(a, b) { return b.count - a.count; });
      if (Math.hypot(clusters[0].cx - clusters[1].cx, clusters[0].cy - clusters[1].cy) > 45 && clusters[1].count >= 2) {
        badge.innerHTML = '判定: <b style="color:#f43f5e">双剣</b>';
        return { type: 'dual', name: '双剣', awkName: '日月双刀', clusters: [clusters[0], clusters[1]] };
      }
    }

    if (area > 3600 || (w > 85 && h > 120)) { badge.innerHTML = '判定: <b style="color:#fbbf24">大剣</b>'; return { type: 'great', name: '大剣', awkName: 'エクスカリバー' }; }
    if (Math.max(w, h) < 115 && len < 160) { badge.innerHTML = '判定: <b style="color:#22c55e">短剣</b>'; return { type: 'dagger', name: '短剣', awkName: 'フラガラッハ' }; }
    badge.innerHTML = '判定: <b style="color:#38bdf8">太刀</b>';
    return { type: 'katana', name: '太刀', awkName: '無限刃' };
  }

  function getClusters(vs) {
    var boxes = vs.map(function(s) {
      var xs = s.points.map(function(p) { return p.x; }), ys = s.points.map(function(p) { return p.y; });
      return { s: s, x1: Math.min.apply(null, xs) - 16, x2: Math.max.apply(null, xs) + 16, y1: Math.min.apply(null, ys) - 16, y2: Math.max.apply(null, ys) + 16 };
    });
var vis = boxes.map(function() { return false; }), res = [];
for (var i = 0; i < boxes.length; i++) {
if (vis[i]) continue;
var q = [boxes[i]], grp = []; vis[i] = true;
while (q.length) {
var c = q.shift(); grp.push(c.s);
for (var j = 0; j < boxes.length; j++) {
if (!vis[j] && !(c.x2 < boxes[j].x1 || c.x1 > boxes[j].x2 || c.y2 < boxes[j].y1 || c.y1 > boxes[j].y2)) { vis[j] = true; q.push(boxes[j]); }
}
}
var sx = 0, sy = 0, cnt = 0, maxY = -Infinity, bx = 0;
grp.forEach(function(st) { st.points.forEach(function(p) { sx += p.x; sy += p.y; cnt++; if (p.y > maxY) { maxY = p.y; bx = p.x; } }); });
res.push({ strokes: grp, cx: sx / cnt, cy: sy / cnt, gx: bx, gy: maxY, count: cnt });
}
return res;
}
var bCanvas = document.getElementById('battle-canvas'), bCtx = bCanvas.getContext('2d'), rafId = null, state = null;
function resizeBattle() { bCanvas.width = window.innerWidth; bCanvas.height = window.innerHeight; }
window.addEventListener('resize', resizeBattle);
var keys = {}, mouse = { x: 400, y: 300 }, tId = null, tOrig = { x: 0, y: 0 }, tDel = { x: 0, y: 0 };
window.addEventListener('keydown', function(e) { keys[e.code] = true; if (e.code === 'Space' && state && state.run) { e.preventDefault(); doSkill(); } });
window.addEventListener('keyup', function(e) { keys[e.code] = false; });
bCanvas.addEventListener('mousemove', function(e) { mouse.x = e.clientX; mouse.y = e.clientY; });
bCanvas.addEventListener('mousedown', function(e) { if (e.button === 0 && state && state.run) doSpin(); });
bCanvas.addEventListener('touchstart', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) {
var t = e.changedTouches[i];
if (t.clientX < window.innerWidth * 0.65 && tId === null) { tId = t.identifier; tOrig = { x: t.clientX, y: t.clientY }; tDel = { x: 0, y: 0 }; }
}
});
bCanvas.addEventListener('touchmove', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) {
var t = e.changedTouches[i];
if (t.identifier === tId) tDel = { x: t.clientX - tOrig.x, y: t.clientY - tOrig.y };
}
});
bCanvas.addEventListener('touchend', function(e) {
for (var i = 0; i < e.changedTouches.length; i++) if (e.changedTouches[i].identifier === tId) { tId = null; tDel = { x: 0, y: 0 }; }
});
document.getElementById('btn-spin').onclick = doSpin;
document.getElementById('btn-skill').onclick = doSkill;
document.getElementById('btn-retire').onclick = function() { if (state) state.run = false; cancelAnimationFrame(rafId); switchScreen('draw-screen'); };
document.getElementById('btn-retry').onclick = function() { document.getElementById('gameover-modal').classList.remove('active'); switchScreen('draw-screen'); };
document.getElementById('btn-continue-endless').onclick = function() { document.getElementById('ending-modal').classList.remove('active'); if (state) state.run = false; switchScreen('draw-screen'); };
function switchScreen(id) {
document.querySelectorAll('.screen').forEach(function(s) { s.classList.remove('active'); });
document.getElementById(id).classList.add('active');
if (id === 'draw-screen') resizeDraw(); else resizeBattle();
}
document.getElementById('btn-start').onclick = function() {
var info = analyze();
if (!info) { alert('キャンバスに剣を描いてください！'); return; }
switchScreen('battle-screen'); startBattle(info);
};
function startBattle(info) {
resizeBattle();
var g = getGrip(), sc = 0.72, vs = strokes.filter(function(s) { return !s.isEraser && s.points.length > 0; });
var rel = vs.map(function(s) { return { color: s.color, size: Math.max(3, s.size * sc), points: s.points.map(function(p) { return { x: (p.x - g.x) * sc, y: (p.y - g.y) * sc }; }) }; });
var dual = null;
if (info.type === 'dual' && info.clusters) {
dual = info.clusters.map(function(cl) { return cl.strokes.map(function(s) { return { color: s.color, size: Math.max(3, s.size * sc), points: s.points.map(function(p) { return { x: (p.x - cl.gx) * sc, y: (p.y - cl.gy) * sc }; }) }; }); });
}
state = {
run: true,
p: { x: bCanvas.width / 2, y: bCanvas.height / 2, r: 18, spd: info.type === 'dagger' ? 5.2 : info.type === 'great' ? 3.4 : 4.2, ang: -Math.PI / 2, hp: 5, maxHp: 5, inv: 0, reg: 0, spin: 0, spinSpd: 0, cd: 0, dash: 0 },
w: Object.assign({}, info, { awk: !!saveData.awakened[info.type], rel: rel, dual: dual }),
wave: 1, noBoss: 0, boss: false, toSpawn: 6, spawnT: 0, enemies: [], projs: [], parts: [], grabbed: []
};
showBanner('WAVE 1', '', false);
if (rafId) cancelAnimationFrame(rafId);
rafId = requestAnimationFrame(loop);
}
var banT = null;
function showBanner(t, sub, isBoss) {
var ov = document.getElementById('banner-overlay'), te = document.getElementById('banner-title');
te.textContent = t; te.style.color = isBoss ? '#f43f5e' : '#38bdf8';
document.getElementById('banner-sub').textContent = sub;
ov.classList.add('show'); clearTimeout(banT);
banT = setTimeout(function() { ov.classList.remove('show'); }, 1500);
}
function doSpin() {
if (!state || !state.run || state.p.spin > 0) return;
if (state.w.type === 'pickaxe' && state.w.awk) { state.p.spin = 36; state.p.spinSpd = (Math.PI * 4) / 36; }
else { state.p.spin = 18; state.p.spinSpd = (Math.PI * 2) / 18; }
}
function doSkill() {
if (!state || !state.run || state.p.cd > 0) return;
var p = state.p, w = state.w; p.cd = 240;
if (w.type === 'great') {
var n = w.awk ? 3 : 1;
for (var i = 0; i < n; i++) {
var sp = (i - (n - 1) / 2) * 0.25;
state.projs.push({ x: p.x, y: p.y, vx: Math.cos(p.ang + sp) * 9, vy: Math.sin(p.ang + sp) * 9, r: w.awk ? 40 : 26, dmg: w.awk ? 15 : 8, life: 60, ally: true, col: w.awk ? '#fbbf24' : '#38bdf8', pierce: true });
}
} else if (w.type === 'katana') {
var n = w.awk ? 12 : 6;
for (var i = 0; i < n; i++) {
var a = p.ang + (Math.PI * 2 * i) / n;
state.projs.push({ x: p.x, y: p.y, vx: Math.cos(a) * 11, vy: Math.sin(a) * 11, r: 15, dmg: w.awk ? 10 : 5, life: 45, ally: true, col: w.awk ? '#f43f5e' : '#e2e8f0', pierce: true });
}
} else if (w.type === 'dual') {
p.spin = w.awk ? 50 : 32; p.spinSpd = 0.48; p.inv = Math.max(p.inv, 40);
} else if (w.type === 'dagger') {
p.dash = 14; p.inv = 25;
for (var i = 0; i < (w.awk ? 8 : 4); i++) {
var a = p.ang + (Math.random() - 0.5) * 0.6;
state.projs.push({ x: p.x, y: p.y, vx: Math.cos(a) * 14, vy: Math.sin(a) * 14, r: 10, dmg: w.awk ? 9 : 4, life: 40, ally: true, col: '#22c55e', pierce: false });
}
} else if (w.type === 'wii') {
p.spin = 45; p.spinSpd = 0.55;
for (var i = -2; i <= 2; i++) {
var a = p.ang + i * 0.15;
state.projs.push({ x: p.x, y: p.y, vx: Math.cos(a) * 15, vy: Math.sin(a) * 15, r: 18, dmg: 25, life: 70, ally: true, col: '#38bdf8', pierce: true });
}
} else if (w.type === 'pickaxe') {
p.spin = 36; p.spinSpd = (Math.PI * 4) / 36;
}
}
function loop() {
if (!state || !state.run) return;
update(); draw(); rafId = requestAnimationFrame(loop);
}
function update() {
var s = state, p = s.p, mx = 0, my = 0;
if (keys.KeyW || keys.ArrowUp) my -= 1;
if (keys.KeyS || keys.ArrowDown) my += 1;
if (keys.KeyA || keys.ArrowLeft) mx -= 1;
if (keys.KeyD || keys.ArrowRight) mx += 1;
if (tId !== null && Math.hypot(tDel.x, tDel.y) > 8) { var d = Math.hypot(tDel.x, tDel.y); mx = tDel.x / d; my = tDel.y / d; }
if (mx || my) {
var l = Math.hypot(mx, my); mx /= l; my /= l;
var spd = p.spd * (p.dash > 0 ? 2.6 : 1);
p.x += mx * spd; p.y += my * spd;
if (tId !== null && p.spin <= 0) {
var near = null, bd = 260;
s.enemies.forEach(function(e) { var dist = Math.hypot(e.x - p.x, e.y - p.y); if (dist < bd) { bd = dist; near = e; } });
p.ang = near ? Math.atan2(near.y - p.y, near.x - p.x) : Math.atan2(my, mx);
}
}
p.x = Math.max(24, Math.min(bCanvas.width - 24, p.x));
p.y = Math.max(24, Math.min(bCanvas.height - 24, p.y));
if (p.spin > 0) {
p.ang += p.spinSpd; p.spin--;
if (p.spin === 0 && s.grabbed.length) {
s.grabbed.forEach(function(en) {
if (en.hp > 0) { en.grabbed = false; var ta = p.ang + (Math.random() - 0.5) * 0.5; en.vx = Math.cos(ta) * 18; en.vy = Math.sin(ta) * 18; en.thrown = 30; en.hp -= 12; boom(en.x, en.y, '#38bdf8', 10); }
});
s.grabbed = [];
}
} else if (tId === null) p.ang = Math.atan2(mouse.y - p.y, mouse.x - p.x);
if (p.inv > 0) p.inv--; if (p.cd > 0) p.cd--; if (p.dash > 0) p.dash--;
if (p.hp < p.maxHp) { p.reg++; if (p.reg >= 360) { p.hp++; p.reg = 0; boom(p.x, p.y, '#22c55e', 12); } } else p.reg = 0;
if (s.toSpawn > 0) {
s.spawnT--;
if (s.spawnT <= 0) { spawn(false); s.toSpawn--; s.spawnT = Math.max(8, 26 - Math.floor(s.wave * 0.3)); }
} else if (s.enemies.length === 0 && !s.boss) {
saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type] || 0, s.wave);
if (s.w.awk) saveData.awakened[s.w.type] = true;
writeSave();
if (s.wave >= 1000 && ['great', 'katana', 'dual', 'dagger', 'wii'].every(function(k) { return saveData.awakened[k]; }) && isWiiUnlocked()) {
s.run = false; document.getElementById('ending-modal').classList.add('active'); return;
}
s.wave++; s.noBoss++;
if (!s.boss && (Math.random() < 0.03 || s.noBoss >= 100)) {
s.boss = true; s.noBoss = 0; spawn(true);
showBanner('BOSS APPEARED', 'WAVE ' + s.wave + ' - 撃破で武器覚醒！', true);
} else showBanner('WAVE ' + s.wave, '', false);
s.toSpawn = 6 + Math.min(45, Math.floor(s.wave * 0.8)); s.spawnT = 10;
}
var segs = getSegments(), dmg = (s.w.awk ? 3.2 : 1.5) * (p.spin > 0 ? 1.5 : 1);
for (var i = s.enemies.length - 1; i >= 0; i--) {
var en = s.enemies[i];
if (en.grabbed) {
var tip = segs.length ? segs[segs.length - 1].p2 : { x: p.x, y: p.y };
en.x = tip.x; en.y = tip.y; en.hp -= 0.15;
if (en.hp <= 0) kill(i);
continue;
}
if (en.thrown > 0) {
en.x += en.vx; en.y += en.vy; en.thrown--;
s.enemies.forEach(function(o, j) { if (i !== j && !o.grabbed && Math.hypot(en.x - o.x, en.y - o.y) < en.r + o.r) { o.hp -= 6; boom(o.x, o.y, '#38bdf8', 5); } });
if (en.hp <= 0) kill(i);
continue;
}
var dx = p.x - en.x, dy = p.y - en.y, dist = Math.hypot(dx, dy) || 1;
en.x += (dx / dist) * en.spd; en.y += (dy / dist) * en.spd;
if (en.shoot) {
en.st--;
if (en.st <= 0) {
en.st = en.isBoss ? 75 : 140;
var cnt = en.isBoss ? 5 : 1;
for (var k = 0; k < cnt; k++) {
var a = Math.atan2(dy, dx) + (k - (cnt - 1) / 2) * 0.22;
s.projs.push({ x: en.x, y: en.y, vx: Math.cos(a) * 4.5, vy: Math.sin(a) * 4.5, r: en.isBoss ? 9 : 6, dmg: 1, life: 160, ally: false, col: '#ef4444' });
}
}
}
if (en.hitCd > 0) en.hitCd--;
if (en.hitCd <= 0 && hitSegs(segs, en)) {
en.hp -= dmg; en.hitCd = p.spin > 0 ? 6 : 10;
en.x -= (dx / dist) * (en.isBoss ? 4 : 14); en.y -= (dy / dist) * (en.isBoss ? 4 : 14);
boom(en.x, en.y, s.w.awk ? '#fbbf24' : '#38bdf8', 5);
if (s.w.type === 'pickaxe' && s.w.awk && p.spin > 0 && !en.isBoss && s.grabbed.length < 5) { en.grabbed = true; s.grabbed.push(en); }
if (en.hp <= 0) { kill(i); continue; }
}
if (dist < p.r + en.r && p.inv <= 0) {
p.hp--; p.inv = 55; p.reg = 0; boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) {
s.run = false; saveData.maxWave[s.w.type] = Math.max(saveData.maxWave[s.w.type] || 0, s.wave); writeSave();
document.getElementById('gameover-summary').textContent = '使用武器: ' + (s.w.awk ? s.w.awkName : s.w.name) + ' / 到達: WAVE ' + s.wave;
document.getElementById('gameover-modal').classList.add('active');
}
}
}
for (var i = s.projs.length - 1; i >= 0; i--) {
var pr = s.projs[i]; pr.x += pr.vx; pr.y += pr.vy; pr.life--;
if (pr.life <= 0) { s.projs.splice(i, 1); continue; }
if (pr.ally) {
for (var j = s.enemies.length - 1; j >= 0; j--) {
var en = s.enemies[j];
if (Math.hypot(pr.x - en.x, pr.y - en.y) < pr.r + en.r) {
en.hp -= pr.dmg; boom(en.x, en.y, pr.col, 5);
if (en.hp <= 0) kill(j);
if (!pr.pierce) { s.projs.splice(i, 1); break; }
}
}
} else if (Math.hypot(pr.x - p.x, pr.y - p.y) < pr.r + p.r) {
if (p.inv <= 0) {
p.hp--; p.inv = 55; p.reg = 0; boom(p.x, p.y, '#ef4444', 16);
if (p.hp <= 0) { s.run = false; document.getElementById('gameover-modal').classList.add('active'); }
}
s.projs.splice(i, 1);
}
}
for (var i = s.parts.length - 1; i >= 0; i--) {
var pt = s.parts[i]; pt.x += pt.vx; pt.y += pt.vy; pt.life--;
if (pt.life <= 0) s.parts.splice(i, 1);
}
var hs = ''; for (var i = 0; i < p.maxHp; i++) hs += i < p.hp ? '♥' : '♡';
document.getElementById('hearts-display').textContent = hs;
document.getElementById('regen-fill').style.width = (p.hp < p.maxHp ? (p.reg / 360) * 100 : 100) + '%';
document.getElementById('battle-weapon-info').innerHTML = s.w.awk ? '武器: ★' + s.w.awkName + '' : '武器: ' + s.w.name;
document.getElementById('wave-display').textContent = 'WAVE ' + s.wave;
document.getElementById('pity-display').textContent = s.boss ? 'BOSS BATTLE' : 'ボス天井まで: ' + Math.max(0, 100 - s.noBoss) + 'W';
var sb = document.getElementById('btn-skill');
sb.disabled = p.cd > 0; sb.textContent = p.cd > 0 ? Math.ceil(p.cd / 60) + 's' : '固有スキル';
}
function kill(idx) {
var s = state, en = s.enemies[idx];
boom(en.x, en.y, en.isBoss ? '#fbbf24' : '#f43f5e', en.isBoss ? 30 : 8);
if (en.isBoss) { s.boss = false; s.noBoss = 0; s.w.awk = true; saveData.awakened[s.w.type] = true; writeSave(); showBanner('武器覚醒進化！', '【' + s.w.awkName + '】に進化！', false); }
s.enemies.splice(idx, 1);
}
function spawn(isBoss) {
var s = state, side = Math.floor(Math.random() * 4);
var x = side === 1 ? bCanvas.width + 30 : side === 3 ? -30 : Math.random() * bCanvas.width;
var y = side === 0 ? -30 : side === 2 ? bCanvas.height + 30 : Math.random() * bCanvas.height;
if (isBoss) s.enemies.push({ x: x, y: y, r: 38, hp: 65 + s.wave * 2.5, maxHp: 65 + s.wave * 2.5, spd: 1.5, col: '#dc2626', isBoss: true, shoot: true, st: 60, hitCd: 0 });
else {
var sh = s.wave >= 3 && Math.random() < 0.25, hp = 2.5 + s.wave * 0.18;
s.enemies.push({ x: x, y: y, r: 14, hp: hp, maxHp: hp, spd: (sh ? 1.5 : 2.1) + Math.min(1.8, s.wave * 0.01), col: sh ? '#a855f7' : '#f43f5e', isBoss: false, shoot: sh, st: 100, hitCd: 0 });
}
}
function boom(x, y, col, n) {
for (var i = 0; i < n; i++) { var a = Math.random() * Math.PI * 2, sp = 1.5 + Math.random() * 4; state.parts.push({ x: x, y: y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 20, col: col }); }
}
function getSegments() {
var p = state.p, w = state.w, segs = [], rot = p.ang + Math.PI / 2, c = Math.cos(rot), s = Math.sin(rot);
function tr(pt, ox, oy) { return { x: p.x + ox + pt.x * c - pt.y * s, y: p.y + oy + pt.x * s + pt.y * c }; }
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
var px = Math.cos(p.ang + Math.PI / 2) * 18, py = Math.sin(p.ang + Math.PI / 2) * 18;
[[px, py], [-px, -py]].forEach(function(off, idx) {
w.dual[idx].forEach(function(st) { for (var i = 1; i < st.points.length; i++) segs.push({ p1: tr(st.points[i - 1], off[0], off[1]), p2: tr(st.points[i], off[0], off[1]), r: st.size / 2 + 4 }); });
});
} else w.rel.forEach(function(st) { for (var i = 1; i < st.points.length; i++) segs.push({ p1: tr(st.points[i - 1], 0, 0), p2: tr(st.points[i], 0, 0), r: st.size / 2 + 4 }); });
return segs;
}
function hitSegs(segs, en) {
for (var i = 0; i < segs.length; i++) {
var sg = segs[i], dx = sg.p2.x - sg.p1.x, dy = sg.p2.y - sg.p1.y, l2 = dx * dx + dy * dy;
var t = l2 ? ((en.x - sg.p1.x) * dx + (en.y - sg.p1.y) * dy) / l2 : 0; t = Math.max(0, Math.min(1, t));
if (Math.hypot(en.x - (sg.p1.x + t * dx), en.y - (sg.p1.y + t * dy)) <= en.r + sg.r) return true;
}
return false;
}
function draw() {
var s = state, p = s.p, w = s.w;
bCtx.fillStyle = '#090d16'; bCtx.fillRect(0, 0, bCanvas.width, bCanvas.height);
s.projs.forEach(function(pr) { bCtx.fillStyle = pr.col; bCtx.beginPath(); bCtx.arc(pr.x, pr.y, pr.r, 0, Math.PI * 2); bCtx.fill(); });
s.enemies.forEach(function(en) {
bCtx.fillStyle = en.col; bCtx.beginPath(); bCtx.arc(en.x, en.y, en.r, 0, Math.PI * 2); bCtx.fill();
if (en.isBoss) { bCtx.strokeStyle = '#fbbf24'; bCtx.lineWidth = 3; bCtx.stroke(); }
});
bCtx.save();
if (p.inv > 0 && Math.floor(p.inv / 4) % 2 === 0) bCtx.globalAlpha = 0.4;
bCtx.fillStyle = '#38bdf8'; bCtx.beginPath(); bCtx.arc(p.x, p.y, p.r, 0, Math.PI * 2); bCtx.fill();
bCtx.strokeStyle = '#fff'; bCtx.lineWidth = 2; bCtx.stroke(); bCtx.restore();
var rot = p.ang + Math.PI / 2;
function drawPart(list, ox, oy) {
bCtx.save(); bCtx.translate(p.x + ox, p.y + oy); bCtx.rotate(rot);
bCtx.fillStyle = '#854d0e'; bCtx.fillRect(-4, -4, 8, 16);
bCtx.fillStyle = '#fbbf24'; bCtx.fillRect(-9, -6, 18, 4);
if (w.awk) { bCtx.shadowColor = w.type === 'pickaxe' ? '#38bdf8' : '#fbbf24'; bCtx.shadowBlur = 16; }
list.forEach(function(st) {
if (!st.points.length) return;
bCtx.lineCap = 'round'; bCtx.lineJoin = 'round'; bCtx.lineWidth = st.size;
bCtx.strokeStyle = (w.awk && w.type === 'pickaxe') ? '#38bdf8' : (w.awk && w.type === 'great') ? '#fde047' : st.color;
bCtx.beginPath(); bCtx.moveTo(st.points[0].x, st.points[0].y);
for (var i = 1; i < st.points.length; i++) bCtx.lineTo(st.points[i].x, st.points[i].y);
bCtx.stroke();
});
bCtx.restore();
}
if (w.type === 'dual' && w.dual && w.dual.length >= 2) {
var px = Math.cos(p.ang + Math.PI / 2) * 18, py = Math.sin(p.ang + Math.PI / 2) * 18;
drawPart(w.dual[0], px, py); drawPart(w.dual[1], -px, -py);
} else drawPart(w.rel, 0, 0);
s.parts.forEach(function(pt) { bCtx.fillStyle = pt.col; bCtx.fillRect(pt.x - 2, pt.y - 2, 4, 4); });
}
renderSpecTable(); resizeDraw(); setTimeout(resizeDraw, 150);
};
