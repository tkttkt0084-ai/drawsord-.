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
  var STORAGE_KEY = 'draw_sword_save_v5';
  var saveData = {
    maxWave: { great: 0, katana: 0, dual: 0, dagger: 0, wii: 0, pickaxe: 0 },
    awakened: { great: false, katana: false, dual: false, dagger: false, wii: false, pickaxe: false }
  };

  try {
