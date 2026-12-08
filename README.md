<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Draw Sword Action - 描いた剣で戦うゲーム</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      margin: 0;
      padding: 0;
    }
    body {
      background-color: #0f172a;
      color: #f8fafc;
      font-family: 'Segoe UI', 'Hiragino Kaku Gothic ProN', 'Meiryo', sans-serif;
      overflow: hidden;
      width: 100vw;
      height: 100vh;
      display: flex;
      flex-direction: column;
    }
    button {
      cursor: pointer;
      border: none;
      border-radius: 8px;
      font-weight: bold;
      transition: transform 0.1s, opacity 0.2s, background-color 0.2s;
    }
    button:active {
      transform: scale(0.95);
    }

    .screen {
      display: none;
      width: 100%;
      height: 100%;
      position: relative;
    }
    .screen.active {
      display: flex;
      flex-direction: column;
    }

    /* 描画画面 */
    #draw-screen {
      background: radial-gradient(circle at center, #1e293b 0%, #0f172a 100%);
      padding: 12px;
      gap: 10px;
      overflow-y: auto;
    }
    .header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      z-index: 20;
    }
    .title-area h1 {
      font-size: 1.3rem;
      color: #38bdf8;
    }
    .top-actions {
      display: flex;
      gap: 8px;
      z-index: 30;
    }
    .btn-clear {
      background: #ef4444;
      color: white;
      padding: 8px 14px;
      font-size: 0.9rem;
    }
    .btn-undo {
      background: #475569;
      color: white;
      padding: 8px 14px;
      font-size: 0.9rem;
    }
    .btn-start {
      background: linear-gradient(135deg, #10b981, #059669);
      color: white;
      padding: 8px 20px;
      font-size: 1rem;
      box-shadow: 0 4px 12px rgba(16, 185, 129, 0.4);
    }

    /* ツールバー */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      background: rgba(30, 41, 59, 0.9);
      padding: 8px 12px;
      border-radius: 10px;
      border: 1px solid #334155;
      z-index: 20;
    }
    .tool-group {
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .tool-label {
      font-size: 0.8rem;
      color: #94a3b8;
    }
    .color-btn {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 2px solid transparent;
    }
    .color-btn.active {
      border-color: #ffffff;
      transform: scale(1.15);
    }
    .size-btn {
      background: #334155;
      color: #e2e8f0;
      padding: 4px 8px;
      font-size: 0.8rem;
    }
    .size-btn.active {
      background: #38bdf8;
      color: #0f172a;
    }

    /* メイン描画エリアと基準表 */
    .draw-main {
      display: flex;
      flex: 1;
      gap: 12px;
      min-height: 300px;
    }
    @media (max-width: 768px) {
      .draw-main {
        flex-direction: column;
      }
    }
    .canvas-wrapper {
      position: relative;
      flex: 2;
      background: #0b1120;
      border: 2px solid #38bdf8;
      border-radius: 12px;
      overflow: hidden;
      min-height: 280px;
      touch-action: none;
    }
    #draw-canvas {
      width: 100%;
      height: 100%;
      display: block;
      cursor: crosshair;
    }
    .grip-hint {
      position: absolute;
      bottom: 8px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 23, 42, 0.85);
      padding: 4px 12px;
      border-radius: 20px;
      font-size: 0.78rem;
      color: #cbd5e1;
      pointer-events: none;
      white-space: nowrap;
    }
    .detected-badge {
      position: absolute;
      top: 10px;
      left: 10px;
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid #38bdf8;
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.85rem;
      pointer-events: none;
    }

    /* 武器基準表 */
    .spec-panel {
      flex: 1;
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 10px;
      overflow-y: auto;
      font-size: 0.8rem;
    }
    .spec-panel h2 {
      font-size: 0.95rem;
      margin-bottom: 6px;
      color: #38bdf8;
    }
    table.spec-table {
      width: 100%;
      border-collapse: collapse;
      margin-bottom: 8px;
    }
    table.spec-table th, table.spec-table td {
      border: 1px solid #334155;
      padding: 5px 6px;
      text-align: left;
    }
    table.spec-table th {
      background: #1e293b;
      color: #94a3b8;
    }
    .badge-cleared {
      color: #fbbf24;
      font-weight: bold;
    }
    .unlock-box {
      background: #0f172a;
      padding: 8px;
      border-radius: 8px;
      border: 1px dashed #475569;
      font-size: 0.78rem;
      color: #cbd5e1;
    }

    /* バトル画面 */
    #battle-screen {
      background: #090d16;
      touch-action: none;
    }
    #battle-canvas {
      width: 100%;
      height: 100%;
      display: block;
    }
    .hud-top {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 10;
    }
    .hud-left {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .hearts-bar {
      font-size: 1.4rem;
      letter-spacing: 2px;
      text-shadow: 0 2px 4px rgba(0,0,0,0.8);
    }
    .regen-bar-wrap {
      width: 140px;
      height: 6px;
      background: #1e293b;
      border-radius: 3px;
      overflow: hidden;
    }
    .regen-bar-fill {
      height: 100%;
      width: 0%;
      background: #22c55e;
      transition: width 0.1s linear;
    }
    .weapon-status {
      background: rgba(15, 23, 42, 0.8);
      border: 1px solid #334155;
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 0.85rem;
    }
    .awakened-text {
      color: #fbbf24;
      font-weight: bold;
      text-shadow: 0 0 8px rgba(251, 191, 36, 0.6);
    }
    .hud-center {
      text-align: center;
    }
    .wave-pill {
      background: rgba(30, 41, 59, 0.9);
      border: 1px solid #38bdf8;
      padding: 6px 16px;
      border-radius: 20px;
      font-weight: bold;
      font-size: 1rem;
    }
    .pity-text {
      font-size: 0.75rem;
      color: #94a3b8;
      margin-top: 2px;
    }
    .hud-right {
      pointer-events: auto;
      display: flex;
      gap: 8px;
    }
    .btn-retire {
      background: rgba(239, 68, 68, 0.85);
      color: white;
      padding: 6px 12px;
      font-size: 0.85rem;
    }

    /* ウェーブ・ボス演出バナー */
    #banner-overlay {
      position: absolute;
      top: 32%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
      text-align: center;
      z-index: 15;
      opacity: 0;
      transition: opacity 0.25s;
    }
    #banner-overlay.show {
      opacity: 1;
    }
    .banner-title {
      font-size: 2.5rem;
      font-weight: 900;
      letter-spacing: 3px;
      color: #f8fafc;
      text-shadow: 0 0 20px #38bdf8, 0 4px 10px #000;
    }
    .banner-sub {
      font-size: 1.1rem;
      color: #fbbf24;
      font-weight: bold;
      text-shadow: 0 2px 6px #000;
    }

    /* 下部操作ボタン */
    .battle-controls {
      position: absolute;
      bottom: 16px;
      right: 16px;
      display: flex;
      gap: 12px;
      z-index: 15;
    }
    .action-btn {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      font-size: 0.85rem;
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 15px rgba(0,0,0,0.6);
      border: 2px solid rgba(255,255,255,0.3);
    }
    .btn-spin {
      background: linear-gradient(135deg, #3b82f6, #1d4ed8);
    }
    .btn-skill {
      background: linear-gradient(135deg, #f59e0b, #d97706);
    }
    .btn-skill:disabled {
      background: #334155;
      opacity: 0.6;
      cursor: not-allowed;
    }
    .control-hint {
      position: absolute;
      bottom: 16px;
      left: 16px;
      background: rgba(15, 23, 42, 0.75);
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 0.75rem;
      color: #cbd5e1;
      pointer-events: none;
    }

    /* モーダル */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.9);
      z-index: 50;
      align-items: center;
      justify-content: center;
      padding: 20px;
      text-align: center;
    }
    .modal-overlay.active {
      display: flex;
    }
    .modal-card {
      background: #1e293b;
      border: 2px solid #38bdf8;
      border-radius: 16px;
      padding: 28px;
      max-width: 480px;
      width: 100%;
      box-shadow: 0 10px 30px rgba(0,0,0,0.8);
    }
    .modal-card h2 {
      font-size: 1.8rem;
      margin-bottom: 12px;
      color: #f8fafc;
    }
    .modal-card p {
      color: #cbd5e1;
      margin-bottom: 20px;
      line-height: 1.6;
    }
    .ending-card {
      border-color: #fbbf24;
      background: radial-gradient(circle at top, #312e81, #0f172a);
    }
    .ending-card h2 {
      color: #fbbf24;
      font-size: 2rem;
    }
  </style>
</head>
<body>

  <!-- 1. 剣の描画画面 -->
  <div id="draw-screen" class="screen active">
    <div class="header-bar">
      <div class="title-area">
        <h1>⚔️ 描いた剣で戦うゲーム</h1>
      </div>
      <div class="top-actions">
        <button type="button" class="btn-undo" id="btn-undo">↩ 1画戻す</button>
        <button type="button" class="btn-clear" id="btn-clear">🗑 全消し</button>
        <button type="button" class="btn-start" id="btn-start">▶ バトル開始</button>
      </div>
    </div>

    <div class="toolbar">
      <div class="tool-group">
        <span class="tool-label">色:</span>
