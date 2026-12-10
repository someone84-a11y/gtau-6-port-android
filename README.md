```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>PIXEL QUEST: KURCACI HAMA</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0c0d14;
      --panel-bg: rgba(14, 17, 29, 0.94);
      --border-gold: #f5b942;
      --border-light: #e2e8f0;
      --accent-red: #ef4444;
      --accent-green: #22c55e;
      --accent-purple: #8b5cf6;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: 'VT323', monospace;
      overflow: hidden;
    }

    .pixel-font {
      font-family: 'Press Start 2P', monospace;
    }

    #app-wrapper {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #1a1f35 0%, #090a0f 100%);
      padding: 8px;
    }

    #game-frame {
      position: relative;
      width: 100%;
      max-width: 960px;
      height: 100%;
      max-height: 620px;
      border: 4px solid var(--border-gold);
      box-shadow: 0 0 0 4px #1e1b2e, 0 20px 50px rgba(0, 0, 0, 0.85);
      border-radius: 8px;
      overflow: hidden;
      background: #000;
      display: flex;
      flex-direction: column;
    }

    #canvas-container {
      position: relative;
      flex: 1;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      image-rendering: pixelated;
      image-rendering: crisp-edges;
    }

    /* Top HUD */
    #top-hud {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      padding: 10px 12px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 10;
      gap: 8px;
      flex-wrap: wrap;
    }

    .party-cards {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .char-badge {
      background: rgba(12, 15, 26, 0.85);
      border: 2px solid #475569;
      border-radius: 4px;
      padding: 4px 8px;
      min-width: 102px;
      box-shadow: 2px 2px 0 #000;
    }

    .char-badge.active-player {
      border-color: var(--border-gold);
      box-shadow: 0 0 10px rgba(245, 185, 66, 0.45), 2px 2px 0 #000;
    }

    .char-badge-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 14px;
      font-weight: bold;
      letter-spacing: 0.5px;
    }

    .role-tag {
      font-size: 11px;
      padding: 1px 4px;
      border-radius: 2px;
      background: #334155;
      color: #e2e8f0;
    }

    .hp-bar-outer {
      width: 100%;
      height: 8px;
      background: #1e293b;
      border: 1px solid #000;
      margin-top: 3px;
    }

    .hp-bar-inner {
      height: 100%;
      background: linear-gradient(90deg, #16a34a, #4ade80);
      transition: width 0.15s ease;
    }

    .hud-right {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 6px;
      pointer-events: auto;
    }

    .chapter-pill {
      background: rgba(12, 15, 26, 0.88);
      border: 2px solid var(--border-gold);
      padding: 5px 10px;
      font-family: 'Press Start 2P', monospace;
      font-size: 9px;
      color: #fde047;
      border-radius: 4px;
      text-shadow: 1px 1px 0 #000;
    }

    .sound-btn {
      background: #1e293b;
      color: #f8fafc;
      border: 2px solid #94a3b8;
      border-radius: 4px;
      padding: 5px 10px;
      font-family: 'Press Start 2P', monospace;
      font-size: 9px;
      cursor: pointer;
      box-shadow: 2px 2px 0 #000;
    }

    .sound-btn:active {
      transform: translate(1px, 1px);
    }

    /* Boss HP Bar */
    #boss-hud {
      position: absolute;
      top: 66px;
      left: 50%;
      transform: translateX(-50%);
      width: min(88%, 480px);
      background: rgba(18, 10, 28, 0.92);
      border: 3px solid #a855f7;
      padding: 6px 10px;
      border-radius: 4px;
      z-index: 10;
      display: none;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.8);
    }

    #boss-name {
      font-family: 'Press Start 2P', monospace;
      font-size: 10px;
      color: #e9d5ff;
      margin-bottom: 5px;
      display: flex;
      justify-content: space-between;
    }

    #boss-hp-outer {
      width: 100%;
      height: 12px;
      background: #27153b;
      border: 2px solid #000;
    }

    #boss-hp-inner {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, #9333ea, #22c55e);
      transition: width 0.12s ease;
    }

    /* Overlay Screens (Title, Character Select, Ending) */
    .modal-overlay {
      position: absolute;
      inset: 0;
      background: rgba(8, 10, 18, 0.88);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 30;
      text-align: center;
      overflow-y: auto;
    }

    .hidden {
      display: none !important;
    }

    .retro-box {
      background: var(--panel-bg);
      border: 4px solid var(--border-gold);
      box-shadow: inset 0 0 0 3px #1e293b, 0 12px 30px rgba(0, 0, 0, 0.9);
      border-radius: 6px;
      padding: 20px;
      max-width: 720px;
      width: 100%;
    }

    .game-title {
      font-family: 'Press Start 2P', monospace;
      font-size: clamp(16px, 3.2vw, 26px);
      line-height: 1.5;
      color: #fde047;
      text-shadow: 3px 3px 0 #b91c1c, 5px 5px 0 #000;
      margin: 0 0 10px;
    }

    .subtitle {
      font-size: 20px;
      color: #cbd5e1;
      margin-bottom: 18px;
    }

    .retro-btn {
      font-family: 'Press Start 2P', monospace;
      font-size: 12px;
      padding: 13px 20px;
      background: linear-gradient(180deg, #f59e0b 0%, #d97706 100%);
      color: #0f172a;
      border: 3px solid #fef08a;
      border-radius: 4px;
      cursor: pointer;
      box-shadow: 0 4px 0 #78350f;
      transition: transform 0.08s;
      margin: 6px;
    }

    .retro-btn:hover {
      filter: brightness(1.08);
    }

    .retro-btn:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 #78350f;
    }

    .retro-btn.secondary {
      background: linear-gradient(180deg, #3b82f6 0%, #1d4ed8 100%);
      color: #fff;
      border-color: #93c5fd;
      box-shadow: 0 4px 0 #1e3a8a;
    }

    .retro-btn.danger {
      background: linear-gradient(180deg, #7e22ce 0%, #581c87 100%);
      color: #f3e8ff;
      border-color: #d8b4fe;
      box-shadow: 0 4px 0 #3b0764;
    }

    /* Character Selection Grid */
    .char-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin: 16px 0;
    }

      canvas {
        display: block;
        width: 100%;
        height: 100%;
      }
      .retro-box {
        padding: 12px;
      }
    }

    .hero-card {
      background: #131829;
      border: 3px solid #475569;
      border-radius: 6px;
      padding: 12px 10px;
      cursor: pointer;
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .hero-card:hover, .hero-card:focus {
      border-color: #fde047;
      transform: translateY(-3px);
      background: #1b223a;
      box-shadow: 0 0 16px rgba(253, 224, 71, 0.3);
    }

    .hero-preview-canvas {
      width: 72px;
      height: 72px;
      image-rendering: pixelated;
      margin-bottom: 6px;
    }

    .hero-name {
      font-family: 'Press Start 2P', monospace;
      font-size: 12px;
      color: #fde047;
      margin: 4px 0;
    }

    .hero-class {
      font-size: 16px;
      color: #38bdf8;
      font-weight: bold;
    }

    .hero-desc {
      font-size: 15px;
      color: #cbd5e1;
      line-height: 1.25;
      margin-top: 6px;
    }

    /* RPG Dialogue Box */
    #dialogue-box {
      position: absolute;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 24px);
      max-width: 880px;
      background: rgba(10, 13, 24, 0.96);
      border: 4px solid #f8fafc;
      box-shadow: inset 0 0 0 3px #334155, 0 8px 25px rgba(0, 0, 0, 0.9);
      border-radius: 6px;
      padding: 12px 16px;
      z-index: 25;
      display: none;
      cursor: pointer;
    }

    .dialogue-top {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 6px;
    }

    #dialogue-portrait {
      width: 48px;
      height: 48px;
      border: 2px solid var(--border-gold);
      background: #1e293b;
      border-radius: 4px;
      flex-shrink: 0;
    }

    #dialogue-speaker {
      font-family: 'Press Start 2P', monospace;
      font-size: 11px;
      color: #fde047;
    }

    #dialogue-chapter-sub {
      font-size: 15px;
      color: #94a3b8;
    }

    #dialogue-text {
      font-size: 21px;
      line-height: 1.35;
      color: #f8fafc;
      min-height: 54px;
    }

    .dialogue-next-hint {
      text-align: right;
      font-family: 'Press Start 2P', monospace;
      font-size: 9px;
      color: #fde047;
      animation: blink 0.9s infinite;
      margin-top: 4px;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.25; }
    }

    /* Choice Buttons inside Dialogue */
    #choice-container {
      display: none;
      gap: 10px;
      margin-top: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    /* On-Screen Touch / Action Controls */
    #controls-bar {
      background: #0f1322;
      border-top: 3px solid #334155;
      padding: 10px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      z-index: 20;
    }

    .ctrl-group {
      display: flex;
      gap: 10px;
    }

    .ctrl-btn {
      font-family: 'Press Start 2P', monospace;
      font-size: 11px;
      padding: 14px 16px;
      background: linear-gradient(180deg, #334155 0%, #1e293b 100%);
      color: #f8fafc;
      border: 3px solid #64748b;
      border-radius: 8px;
      box-shadow: 0 4px 0 #090d16;
      cursor: pointer;
      min-width: 86px;
      text-align: center;
    }

    .ctrl-btn:active, .ctrl-btn.pressed {
      transform: translateY(3px);
      box-shadow: 0 1px 0 #090d16;
      border-color: #fde047;
      background: #475569;
    }

    .ctrl-btn.jump-btn {
      background: linear-gradient(180deg, #0284c7 0%, #0369a1 100%);
      border-color: #7dd3fc;
    }

    .ctrl-btn.atk-btn {
      background: linear-gradient(180deg, #dc2626 0%, #991b1b 100%);
      border-color: #fca5a5;
    }

    @media (max-width: 520px) {
      .ctrl-btn {
        font-size: 9px;
        padding: 12px 10px;
        min-width: 68px;
      }
      #dialogue-text {
        font-size: 18px;
      }
    }
  </style>
</head>
<body>
  <div id="app-wrapper">
    <div id="game-frame">
      <div id="canvas-container">
        <canvas id="gameCanvas"></canvas>

        <!-- HUD Atas -->
        <div id="top-hud" class="hidden">
          <div class="party-cards" id="party-hud-cards"></div>
          <div class="hud-right">
            <div class="chapter-pill" id="hud-chapter-label">CHAPTER 1</div>
            <button class="sound-btn" id="btn-toggle-sound">♪ BGM: ON</button>
          </div>
        </div>

        <!-- Boss HP Bar -->
        <div id="boss-hud">
          <div id="boss-name">
            <span>KURCACI HAMA (FERR TERKUTUK)</span>
            <span id="boss-hp-num">300/300</span>
          </div>
          <div id="boss-hp-outer">
            <div id="boss-hp-inner"></div>
          </div>
        </div>

        <!-- Kotak Dialog RPG -->
        <div id="dialogue-box">
          <div class="dialogue-top">
            <canvas id="dialogue-portrait" width="48" height="48"></canvas>
            <div>
              <div id="dialogue-speaker">NARATOR</div>
              <div id="dialogue-chapter-sub">Chapter 1: "Game Opo Iki Wokk"</div>
            </div>
          </div>
          <div id="dialogue-text"></div>
          <div id="choice-container">
            <button class="retro-btn" id="btn-choice-leave">1. Pergi Keluar dari Dunia Pixel</button>
            <button class="retro-btn danger" id="btn-choice-stay">2. Tetap di Dunia Pixel</button>
          </div>
          <div class="dialogue-next-hint" id="dialogue-hint">▼ KLIK / TEKAN ENTER UNTUK LANJUT</div>
        </div>

        <!-- Layar Judul -->
        <div class="modal-overlay" id="screen-title">
          <div class="retro-box">
            <div style="font-size: 14px; color: #38bdf8; margin-bottom: 8px;" class="pixel-font">★ 2D PIXEL STORY RPG ★</div>
            <h1 class="game-title">PIXEL QUEST:<br>KURCACI HAMA</h1>
            <p class="subtitle">Petualangan Ruww, Riss, dan Zamm menyelamatkan Ferr dari kutukan dunia piksel!</p>
            <p style="font-size: 16px; color: #94a3b8; margin-bottom: 16px;">
              Kontrol: <b>A/D</b> atau <b>Panah</b> (Gerak) • <b>W/Spasi</b> (Lompat) • <b>J/Z/Enter</b> (Serang) • atau Tombol Layar
            </p>
            <button class="retro-btn" id="btn-start-game">▶ MULAI PETUALANGAN</button>
          </div>
        </div>

        <!-- Layar Pilih Karakter -->
        <div class="modal-overlay hidden" id="screen-select">
          <div class="retro-box">
            <h2 class="pixel-font" style="font-size: 15px; color: #fde047; margin-top: 0;">PILIH KSATRIA UTAMAMU</h2>
            <p style="font-size: 18px; color: #cbd5e1; margin: 4px 0 10px;">
              Dua ksatria lainnya akan otomatis mengikuti & membantumu bertarung!
            </p>
            <div class="char-grid">
              <div class="hero-card" data-hero="ruww">
                <canvas class="hero-preview-canvas" id="preview-ruww" width="48" height="48"></canvas>
                <div class="hero-name">RUWW</div>
                <div class="hero-class">⚔️ SWORDSMAN</div>
                <div class="hero-desc">Zirah perak berhias merah. Tebasan pedang cepat & gelombang energi jarak dekat.</div>
              </div>
              <div class="hero-card" data-hero="riss">
                <canvas class="hero-preview-canvas" id="preview-riss" width="48" height="48"></canvas>
                <div class="hero-name">RISS</div>
                <div class="hero-class">🏹 ARCHER</div>
                <div class="hero-desc">Bertudung gesit dengan busur. Menembakkan anak panah cepat dari jarak aman.</div>
              </div>
              <div class="hero-card" data-hero="zamm">
                <canvas class="hero-preview-canvas" id="preview-zamm" width="48" height="48"></canvas>
                <div class="hero-name">ZAMM</div>
                <div class="hero-class">🛡️ TANK</div>
                <div class="hero-desc">Zirah emas-perak kokoh. HP tebal & hantaman tombak-perisai berdaya dorong tinggi.</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Layar Ending -->
        <div class="modal-overlay hidden" id="screen-ending">
          <div class="retro-box" id="ending-box">
            <div id="ending-badge" class="pixel-font" style="font-size: 12px; margin-bottom: 10px;">ENDING</div>
            <h2 id="ending-title" class="game-title" style="font-size: 18px;">HAPPY END</h2>
            <p id="ending-desc" style="font-size: 20px; line-height: 1.45; color: #f1f5f9; margin: 14px 0 20px;"></p>
            <div>
              <button class="retro-btn" id="btn-replay-ending">↺ COBA ENDING LAIN</button>
              <button class="retro-btn secondary" id="btn-restart-all">⌂ MAIN DARI AWAL</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Kontrol Sentuh / On-Screen -->
      <div id="controls-bar">
        <div class="ctrl-group">
          <button class="ctrl-btn" id="ctrl-left">◀ MUNDUR</button>
          <button class="ctrl-btn" id="ctrl-right">MAJU ▶</button>
        </div>
        <div class="ctrl-group">
          <button class="ctrl-btn jump-btn" id="ctrl-jump">▲ LOMPAT</button>
          <button class="ctrl-btn atk-btn" id="ctrl-attack">⚔ SERANG</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /**
     * PIXEL QUEST: KURCACI HAMA
     * 2D Pixel Art RPG Action-Story dengan 4 Chapter, 2 Ending, Party AI,
     * Rendering Pixel Art Prosedural + Dukungan Aset Unggahan, dan Chiptune Audio Engine.
     */

    // =========================================================================
    // 1. RETRO CHIPTUNE AUDIO ENGINE (Web Audio API - Tanpa File Eksternal)
    // =========================================================================
    class RetroAudio {
      constructor() {
        this.ctx = null;
        this.muted = false;
        this.bgmTimer = null;
        this.currentTrack = null;
        this.step = 0;
      }

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          this.ctx = new AudioCtx();
        }
        if (this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }

      toggleMute() {
        this.muted = !this.muted;
        const btn = document.getElementById('btn-toggle-sound');
        btn.textContent = this.muted ? '♪ BGM: OFF' : '♪ BGM: ON';
        if (this.muted) {
          this.stopBGM();
        } else if (this.currentTrack) {
          const t = this.currentTrack;
          this.currentTrack = null;
          this.playBGM(t);
        }
      }

      playTone(freq, duration, type = 'square', volume = 0.08, slideTo = null) {
        if (this.muted) return;
        this.init();
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideTo) {
          osc.frequency.exponentialRampToValueAtTime(slideTo, now + duration);
        }
        gain.gain.setValueAtTime(volume, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + duration);
      }

      sfxBlip() {
        this.playTone(540 + Math.random() * 90, 0.045, 'square', 0.04);
      }

      sfxJump() {
        this.playTone(220, 0.16, 'square', 0.07, 520);
      }

      sfxSword() {
        this.playTone(460, 0.11, 'sawtooth', 0.09, 140);
      }

      sfxArrow() {
        this.playTone(760, 0.09, 'triangle', 0.08, 320);
      }

      sfxShield() {
        this.playTone(170, 0.18, 'square', 0.11, 75);
      }

      sfxHit() {
        this.playTone(130, 0.12, 'sawtooth', 0.1, 55);
      }

      sfxPurify() {
        const notes = [523.25, 659.25, 783.99, 1046.5, 1318.5];
        notes.forEach((n, i) => {
          setTimeout(() => this.playTone(n, 0.22, 'triangle', 0.09), i * 110);
        });
      }

      stopBGM() {
        if (this.bgmTimer) {
          clearInterval(this.bgmTimer);
          this.bgmTimer = null;
        }
      }

      playBGM(trackName) {
        if (this.currentTrack === trackName && this.bgmTimer) return;
        this.currentTrack = trackName;
        this.stopBGM();
        if (this.muted) return;

        const tracks = {
          mystery: {
            tempo: 260,
            notes: [220, 0, 261.6, 246.9, 196, 0, 220, 164.8]
          },
          adventure: {
            tempo: 185,
            notes: [261.6, 329.6, 392.0, 523.3, 392.0, 329.6, 349.2, 440.0, 392.0, 329.6, 293.7, 392.0]
          },
          boss: {
            tempo: 145,
            notes: [146.8, 146.8, 174.6, 155.6, 146.8, 220.0, 207.7, 174.6, 130.8, 146.8, 164.8, 130.8]
          },
          happy: {
            tempo: 190,
            notes: [392.0, 440.0, 493.9, 523.3, 587.3, 523.3, 493.9, 523.3]
          },
          dark: {
            tempo: 300,
            notes: [130.8, 123.5, 110.0, 103.8, 98.0, 0, 110.0, 98.0]
          }
        };

        const tr = tracks[trackName] || tracks.adventure;
        this.step = 0;
        this.bgmTimer = setInterval(() => {
          if (this.muted) return;
          const freq = tr.notes[this.step % tr.notes.length];
          if (freq > 0) {
            this.playTone(freq, (tr.tempo / 1000) * 0.85, trackName === 'boss' ? 'sawtooth' : 'triangle', 0.035);
          }
          this.step++;
        }, tr.tempo);
      }
    }

    const audio = new RetroAudio();

    // =========================================================================
    // 2. PEMUATAN ASET GAMBAR UNGGAHAN (Dengan Fallback Prosedural Otomatis)
    // =========================================================================
    const assetPaths = {
      narratorBg: '80709.jpg',
      introTv: 'image_39b60c.png',
      spriteRiss: '80701.png',
      spriteRuww: '80703.png',
      spriteZamm: '80705.png',
      spriteBoss: '80702.png',
      mapGrass: '80710.jpg',
      mapKingdom: 'b8f7fcb2.jpeg'
    };

    const loadedImages = {};
    Object.entries(assetPaths).forEach(([key, src]) => {
      const img = new Image();
      img.onload = () => { loadedImages[key] = img; };
      img.onerror = () => { loadedImages[key] = null; };
      img.src = src;
    });

    // Helper menggambar 80709.jpg secara utuh tanpa modifikasi piksel/proporsi/filter
    function drawUnmodifiedNarratorImage(ctx, w, h) {
      ctx.save();
      ctx.imageSmoothingEnabled = true;
      ctx.imageSmoothingQuality = 'high';
      ctx.filter = 'none';
      ctx.globalAlpha = 1;
      ctx.fillStyle = '#000000';
      ctx.fillRect(0, 0, w, h);

      const img = loadedImages.narratorBg;
      if (img && img.naturalWidth > 0 && img.naturalHeight > 0) {
        const scale = Math.min(w / img.naturalWidth, h / img.naturalHeight);
        const drawW = img.naturalWidth * scale;
        const drawH = img.naturalHeight * scale;
        const offsetX = (w - drawW) / 2;
        const offsetY = (h - drawH) / 2;
        ctx.drawImage(img, offsetX, offsetY, drawW, drawH);
      }
      ctx.restore();
    }

    function isNarratorSpeaking() {
      const diagBox = document.getElementById('dialogue-box');
      if (!diagBox || diagBox.style.display !== 'block') return false;
      const line = GAME.dialogueQueue[GAME.dialogueIndex];
      return Boolean(line && line.speaker && line.speaker.toUpperCase() === 'NARATOR');
    }

    /**
     * Menggambar karakter piksel lengkap dengan animasi:
     * state: 'idle' | 'walk' | 'jump' | 'attack'
     */
    function drawPixelCharacter(ctx, type, x, y, facing, state, animTimer, atkProgress = 0) {
      ctx.save();
      ctx.translate(Math.round(x), Math.round(y));

      // Bayangan bawah
      ctx.fillStyle = 'rgba(0, 0, 0, 0.38)';
      ctx.beginPath();
      ctx.ellipse(0, 2, 16, 5, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.scale(facing, 1);

      // Kalkulasi offset animasi
      let bobY = 0;
      let legOffset = 0;
      let tilt = 0;

      if (state === 'idle') {
        bobY = Math.sin(animTimer * 5) * 1.5;
      } else if (state === 'walk') {
        bobY = Math.abs(Math.sin(animTimer * 14)) * -3;
        legOffset = Math.sin(animTimer * 14) * 4;
        tilt = Math.sin(animTimer * 14) * 0.06;
      } else if (state === 'jump') {
        bobY = -3;
        legOffset = 3;
        tilt = -0.08;
      } else if (state === 'attack') {
        tilt = 0.14 * Math.sin(atkProgress * Math.PI);
        bobY = -1;
      }

      ctx.rotate(tilt);
      ctx.translate(0, bobY);

      if (type === 'ruww') {
        // --- RUWW: SWORDSMAN (Zirah perak, jambul merah, perisai kecil, pedang lurus) ---
        // Kaki
        drawPixelRect(ctx, -8 + legOffset, -10, 5, 10, '#7f1d1d');
        drawPixelRect(ctx, 3 - legOffset, -10, 5, 10, '#450a0a');
        // Badan Zirah
        drawPixelRect(ctx, -10, -24, 20, 15, '#cbd5e1');
        drawPixelRect(ctx, -8, -22, 16, 11, '#94a3b8');
        drawPixelRect(ctx, -10, -15, 20, 3, '#b91c1c'); // Sabuk merah
        // Helm Ksatria
        drawPixelRect(ctx, -11, -40, 22, 17, '#e2e8f0');
        drawPixelRect(ctx, -9, -38, 18, 13, '#94a3b8');
        // Visor gelap
        drawPixelRect(ctx, -2, -34, 11, 6, '#0f172a');
        drawPixelRect(ctx, 1, -34, 2, 6, '#64748b');
        drawPixelRect(ctx, 5, -34, 2, 6, '#64748b');
        // Bulu / Jambul Merah di atas helm
        drawPixelRect(ctx, -14, -46, 12, 6, '#ef4444');
        drawPixelRect(ctx, -17, -44, 6, 5, '#b91c1c');

        // Perisai kecil di tangan belakang
        drawPixelRect(ctx, -15, -24, 8, 11, '#e2e8f0');
        drawPixelRect(ctx, -13, -22, 4, 7, '#d97706');

        // Pedang Lurus (Berayun saat attack)
        ctx.save();
        ctx.translate(8, -17);
        const swingAngle = state === 'attack'
          ? -1.3 + atkProgress * 2.5
          : (state === 'walk' ? Math.sin(animTimer * 14) * 0.2 : -0.1);
        ctx.rotate(swingAngle);
        // Gagang & Pelindung
        drawPixelRect(ctx, 0, -2, 5, 4, '#78350f');
        drawPixelRect(ctx, 4, -6, 3, 12, '#f59e0b');
        // Bilah Pedang
        drawPixelRect(ctx, 7, -3, 22, 6, '#f8fafc');
        drawPixelRect(ctx, 7, 0, 20, 3, '#94a3b8');
        drawPixelRect(ctx, 29, -2, 3, 4, '#f8fafc');
        ctx.restore();

        // Efek Slash Arc saat attack
        if (state === 'attack' && atkProgress > 0.2 && atkProgress < 0.85) {
          ctx.strokeStyle = 'rgba(248, 250, 252, 0.85)';
          ctx.lineWidth = 4;
          ctx.beginPath();
          ctx.arc(10, -18, 28, -0.9, 0.8);
          ctx.stroke();
          ctx.strokeStyle = 'rgba(239, 68, 68, 0.75)';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(10, -18, 32, -0.7, 0.6);
          ctx.stroke();
        }

      } else if (type === 'riss') {
        // --- RISS: ARCHER (Tudung abu gelap, jubah cokelat, busur & panah) ---
        // Kaki
        drawPixelRect(ctx, -7 + legOffset, -9, 5, 9, '#3f2e21');
        drawPixelRect(ctx, 2 - legOffset, -9, 5, 9, '#291d15');
        // Tabung anak panah di punggung
        drawPixelRect(ctx, -13, -27, 5, 14, '#78350f');
        drawPixelRect(ctx, -14, -30, 3, 3, '#f8fafc');
        drawPixelRect(ctx, -11, -31, 3, 4, '#f8fafc');
        // Badan / Tunik Cokelat
        drawPixelRect(ctx, -9, -23, 18, 14, '#7c2d12');
        drawPixelRect(ctx, -6, -21, 12, 10, '#9a3412');
        // Wajah & Tudung Abu-abu
        drawPixelRect(ctx, -9, -37, 18, 14, '#fde68a');
        drawPixelRect(ctx, 3, -32, 3, 3, '#451a03'); // Mata tajam
        // Tudung / Rambut Abu-abu
        drawPixelRect(ctx, -11, -41, 22, 10, '#64748b');
        drawPixelRect(ctx, -12, -37, 7, 13, '#475569');
        drawPixelRect(ctx, -6, -43, 14, 4, '#94a3b8');

        // Busur Kayu di tangan depan
        const pull = state === 'attack' ? Math.sin(atkProgress * Math.PI) * 5 : 0;
        ctx.save();
        ctx.translate(9, -18);
        // Lengkungan Busur
        drawPixelRect(ctx, 2, -12, 3, 24, '#b45309');
        drawPixelRect(ctx, -1, -14, 4, 3, '#78350f');
        drawPixelRect(ctx, -1, 11, 4, 3, '#78350f');
        // Tali Busur
        ctx.strokeStyle = '#e2e8f0';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(0, -13);
        ctx.lineTo(-pull, 0);
        ctx.lineTo(0, 13);
        ctx.stroke();
        // Anak panah siap tembak
        if (state === 'attack' && atkProgress < 0.65) {
          drawPixelRect(ctx, -pull, -1, 16, 2, '#fde047');
          drawPixelRect(ctx, 15 - pull, -2, 4, 4, '#e2e8f0');
        }
        ctx.restore();

      } else if (type === 'zamm') {
        // --- ZAMM: TANK (Zirah perak kotak, aksen salib emas, perisai merah-emas, tombak) ---
        // Kaki tebal
        drawPixelRect(ctx, -10 + legOffset * 0.7, -9, 7, 9, '#334155');
        drawPixelRect(ctx, 3 - legOffset * 0.7, -9, 7, 9, '#1e293b');
        // Badan Zirah Berat
        drawPixelRect(ctx, -12, -25, 24, 16, '#cbd5e1');
        drawPixelRect(ctx, -10, -23, 20, 12, '#64748b');
        // Helm Kotak Besar dengan Aksen Emas
        drawPixelRect(ctx, -12, -43, 24, 19, '#94a3b8');
        drawPixelRect(ctx, -10, -41, 20, 15, '#cbd5e1');
        drawPixelRect(ctx, -12, -35, 24, 3, '#facc15'); // Garis emas horizontal
        drawPixelRect(ctx, 2, -41, 3, 15, '#facc15');   // Garis emas vertikal
        drawPixelRect(ctx, -4, -35, 14, 3, '#0f172a');  // Celah mata

        // Tombak / Gada Panjang
        const thrust = state === 'attack' ? Math.sin(atkProgress * Math.PI) * 14 : 0;
        drawPixelRect(ctx, -4 + thrust, -17, 28, 4, '#78350f');
        drawPixelRect(ctx, 24 + thrust, -21, 4, 12, '#cbd5e1');
        drawPixelRect(ctx, 28 + thrust, -19, 8, 8, '#f8fafc');

        // Perisai Besar Merah-Emas di sisi depan/samping
        const shieldPush = state === 'attack' ? Math.sin(atkProgress * Math.PI) * 6 : 0;
        drawPixelRect(ctx, -15 + shieldPush, -26, 13, 17, '#e2e8f0');
        drawPixelRect(ctx, -13 + shieldPush, -24, 9, 13, '#b91c1c');
        drawPixelRect(ctx, -10 + shieldPush, -22, 3, 9, '#facc15');
        drawPixelRect(ctx, -12 + shieldPush, -19, 7, 3, '#facc15');

        if (state === 'attack' && atkProgress > 0.25 && atkProgress < 0.8) {
          ctx.strokeStyle = 'rgba(250, 204, 21, 0.8)';
          ctx.lineWidth = 3;
          ctx.strokeRect(22 + thrust, -25, 16, 20);
        }

      } else if (type === 'boss') {
        // --- KURCACI HAMA: Monster berjubah gelap, tanduk melengkung, mata hijau, sabit panjang ---
        const auraPulse = 0.55 + Math.sin(animTimer * 8) * 0.3;
        ctx.fillStyle = `rgba(34, 197, 94, ${auraPulse * 0.28})`;
        ctx.beginPath();
        ctx.arc(0, -24, 28, 0, Math.PI * 2);
        ctx.fill();

        // Jubah Gelap Melayang
        drawPixelRect(ctx, -13, -30, 26, 24, '#1e1b2e');
        drawPixelRect(ctx, -10, -28, 20, 20, '#312e47');
        // Ujung jubah robek
        drawPixelRect(ctx, -12, -6, 5, 4, '#1e1b2e');
        drawPixelRect(ctx, -3, -6, 6, 5, '#1e1b2e');
        drawPixelRect(ctx, 7, -6, 5, 4, '#1e1b2e');

        // Kepala & Tudung Gelap + Tanduk Putih
        drawPixelRect(ctx, -10, -44, 20, 15, '#27243b');
        // Tanduk kiri & kanan
        drawPixelRect(ctx, -13, -51, 4, 9, '#e2e8f0');
        drawPixelRect(ctx, 9, -51, 4, 9, '#e2e8f0');
        // Wajah bayangan & Mata hijau menyala
        drawPixelRect(ctx, -6, -39, 13, 9, '#090d16');
        drawPixelRect(ctx, 0, -37, 5, 4, '#22c55e');

        // Sabit Panjang (Scythe)
        ctx.save();
        ctx.translate(10, -20);
        const scytheSwing = state === 'attack'
          ? -1.2 + atkProgress * 2.6
          : Math.sin(animTimer * 4) * 0.12;
        ctx.rotate(scytheSwing);
        // Gagang kayu panjang
        drawPixelRect(ctx, -2, -26, 4, 46, '#78350f');
        // Bilah sabit melengkung
        drawPixelRect(ctx, -18, -28, 22, 5, '#94a3b8');
        drawPixelRect(ctx, -22, -24, 8, 5, '#cbd5e1');
        drawPixelRect(ctx, -24, -20, 5, 4, '#22c55e');
        ctx.restore();

      } else if (type === 'ferr') {
        // --- FERR (Wujud Normal setelah roh jahat keluar) ---
        drawPixelRect(ctx, -7 + legOffset, -9, 5, 9, '#1e3a8a');
        drawPixelRect(ctx, 2 - legOffset, -9, 5, 9, '#172554');
        // Kaos hijau cerah
        drawPixelRect(ctx, -9, -23, 18, 14, '#22c55e');
        drawPixelRect(ctx, -7, -21, 14, 10, '#4ade80');
        // Kepala & Rambut cokelat
        drawPixelRect(ctx, -9, -37, 18, 14, '#fde68a');
        drawPixelRect(ctx, -10, -41, 20, 6, '#451a03');
        drawPixelRect(ctx, 2, -33, 3, 3, '#0f172a');
        drawPixelRect(ctx, 2, -28, 5, 2, '#b91c1c'); // Senyum cerah

      } else if (type === 'minion') {
        // --- HAMA KECIL (Slime / Roh Hama di Chapter 2) ---
        const squish = Math.sin(animTimer * 10) * 2;
        drawPixelRect(ctx, -11 - squish * 0.5, -14 + squish, 22 + squish, 14 - squish, '#4c1d95');
        drawPixelRect(ctx, -8, -11 + squish, 16, 9 - squish * 0.5, '#6d28d9');
        drawPixelRect(ctx, -5, -9 + squish, 3, 3, '#4ade80');
        drawPixelRect(ctx, 2, -9 + squish, 3, 3, '#4ade80');
      }

      ctx.restore();
    }

    /**
     * Menggambar Latar Dunia Piksel sesuai Chapter:
     * 'intro' | 'grassland' | 'kingdom' | 'village_peace' | 'village_ruin'
     */
    function drawSceneBackground(ctx, w, h, scene, cameraX, time) {
      // Prioritas mutlak: saat NARATOR berbicara, tampilkan 80709.jpg secara utuh tanpa diubah
      if (isNarratorSpeaking()) {
        drawUnmodifiedNarratorImage(ctx, w, h);
        return;
      }

      const groundY = h - 64;

      if (scene === 'intro') {
        // Adegan Ruangan Gelap dengan TV Menyala Terang (Chapter 1)
        ctx.fillStyle = '#07080d';
        ctx.fillRect(0, 0, w, h);

        // Jika gambar unggahan tersedia, tampilkan dengan vignette lembut
        if (loadedImages.introTv) {
          const img = loadedImages.introTv;
          const scale = Math.max(w / img.width, h / img.height);
          const iw = img.width * scale;
          const ih = img.height * scale;
          ctx.globalAlpha = 0.78;
          ctx.drawImage(img, (w - iw) / 2, (h - ih) / 2, iw, ih);
          ctx.globalAlpha = 1;
        }

        // Efek Cahaya Layar TV Berkedip & Menyedot
        const pulse = 0.85 + Math.sin(time * 8) * 0.15;
        const tvX = w * 0.5;
        const tvY = h * 0.34;
        const grad = ctx.createRadialGradient(tvX, tvY, 10, tvX, tvY, w * 0.45);
        grad.addColorStop(0, `rgba(255, 255, 255, ${0.95 * pulse})`);
        grad.addColorStop(0.35, `rgba(147, 197, 253, ${0.42 * pulse})`);
        grad.addColorStop(1, 'rgba(7, 8, 13, 0)');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, h);

        // Layar TV Piksel di tengah
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(tvX - 68, tvY - 42, 136, 84);
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 4;
        ctx.strokeRect(tvX - 68, tvY - 42, 136, 84);

        // Siluet 4 anak di depan TV
        ctx.fillStyle = '#0f172a';
        const kids = [-115, -45, 45, 115];
        kids.forEach((kx, idx) => {
          const sway = Math.sin(time * 3 + idx) * 2;
          ctx.beginPath();
          ctx.arc(tvX + kx, tvY + 75 + sway, 18, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillRect(tvX + kx - 22, tvY + 92 + sway, 44, 55);
        });
        return;
      }

      if (scene === 'grassland' || scene === 'village_peace') {
        // --- LATAR PADANG RUMPUT CERAH (Referensi 80710.jpg) ---
        const skyGrad = ctx.createLinearGradient(0, 0, 0, groundY * 0.72);
        skyGrad.addColorStop(0, '#60a5fa');
        skyGrad.addColorStop(1, '#bae6fd');
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, w, groundY);

        // Awan Piksel Bergerak
        ctx.fillStyle = '#f8fafc';
        for (let i = 0; i < 6; i++) {
          const cx = ((i * 230 - cameraX * 0.15 + time * 12) % (w + 180)) - 90;
          const cy = 55 + (i % 3) * 38;
          ctx.fillRect(cx, cy, 76, 18);
          ctx.fillRect(cx + 14, cy - 10, 46, 12);
          ctx.fillStyle = '#cbd5e1';
          ctx.fillRect(cx, cy + 14, 76, 5);
          ctx.fillStyle = '#f8fafc';
        }

        // Laut Biru di Cakrawala
        const seaY = groundY - 68;
        ctx.fillStyle = '#3b82f6';
        ctx.fillRect(0, seaY, w, 28);
        ctx.fillStyle = '#93c5fd';
        ctx.fillRect(0, seaY, w, 5);

        // Perbukitan Rumput Hijau
        ctx.fillStyle = '#84cc16';
        ctx.fillRect(0, seaY + 26, w, 16);
        ctx.fillStyle = '#65a30d';
        ctx.fillRect(0, seaY + 40, w, 30);

        // Rumah Desa jika di Epilog
        if (scene === 'village_peace') {
          for (let i = 0; i < 3; i++) {
            const hx = 140 + i * 260;
            ctx.fillStyle = '#fef3c7';
            ctx.fillRect(hx, groundY - 58, 74, 58);
            ctx.fillStyle = '#dc2626';
            ctx.beginPath();
            ctx.moveTo(hx - 8, groundY - 58);
            ctx.lineTo(hx + 37, groundY - 94);
            ctx.lineTo(hx + 82, groundY - 58);
            ctx.fill();
            ctx.fillStyle = '#78350f';
            ctx.fillRect(hx + 28, groundY - 30, 18, 30);
          }
        }

        // Tanah & Semak Bawah
        ctx.fillStyle = '#4d7c0f';
        ctx.fillRect(0, groundY, w, 14);
        ctx.fillStyle = '#3f6212';
        ctx.fillRect(0, groundY + 14, w, h - groundY - 14);

        // Detail rumput piksel berulang
        for (let gx = -(cameraX % 32); gx < w; gx += 32) {
          ctx.fillStyle = '#a3e635';
          ctx.fillRect(gx + 4, groundY - 4, 8, 4);
          ctx.fillRect(gx + 18, groundY - 3, 6, 3);
        }

      } else if (scene === 'kingdom' || scene === 'village_ruin') {
        // --- LATAR KERAJAAN KURCACI HAMA (Referensi b8f7fcb2.jpeg) ---
        const darkSky = ctx.createLinearGradient(0, 0, 0, groundY);
        darkSky.addColorStop(0, '#1e1b2e');
        darkSky.addColorStop(0.6, '#3b3355');
        darkSky.addColorStop(1, '#263832');
        ctx.fillStyle = darkSky;
        ctx.fillRect(0, 0, w, groundY);

        // Kabut Aurora Hijau Mistis di Langit
        ctx.fillStyle = 'rgba(34, 197, 94, 0.14)';
        for (let i = 0; i < 4; i++) {
          const ax = ((i * 260 + Math.sin(time + i) * 30) % (w + 200)) - 100;
          ctx.fillRect(ax, 45 + i * 24, 180, 10);
        }

        // Awan Gelap Keunguan
        ctx.fillStyle = '#2a243d';
        for (let i = 0; i < 6; i++) {
          const cx = ((i * 220 - cameraX * 0.1 + time * 8) % (w + 200)) - 100;
          const cy = 50 + (i % 3) * 36;
          ctx.fillRect(cx, cy, 92, 22);
          ctx.fillRect(cx + 18, cy - 12, 54, 14);
        }

        // Laut Gelap Cakrawala
        const seaY = groundY - 72;
        ctx.fillStyle = '#131b2e';
        ctx.fillRect(0, seaY, w, 30);
        ctx.fillStyle = 'rgba(74, 222, 128, 0.25)';
        ctx.fillRect(w * 0.35, seaY + 6, w * 0.3, 3);

        // Siluet Kastel Bertanduk Kurcaci Hama dengan Jendela Hijau
        const castleX = w * 0.62 - (cameraX * 0.08);
        const castleBase = seaY + 6;
        ctx.fillStyle = '#0f101a';
        // Menara Utama
        ctx.fillRect(castleX - 24, castleBase - 86, 48, 86);
        // Tanduk Kastel
        ctx.fillRect(castleX - 26, castleBase - 104, 8, 20);
        ctx.fillRect(castleX + 18, castleBase - 104, 8, 20);
        // Menara Kiri & Kanan
        ctx.fillRect(castleX - 68, castleBase - 58, 32, 58);
        ctx.fillRect(castleX + 36, castleBase - 58, 32, 58);
        ctx.fillRect(castleX - 96, castleBase - 42, 22, 42);
        ctx.fillRect(castleX + 74, castleBase - 42, 22, 42);

        // Cahaya Obor & Jendela Hijau Mistis
        const glow = 0.7 + Math.sin(time * 6) * 0.3;
        ctx.fillStyle = `rgba(74, 222, 128, ${glow})`;
        ctx.fillRect(castleX - 6, castleBase - 72, 12, 12);
        ctx.fillRect(castleX - 56, castleBase - 44, 7, 9);
        ctx.fillRect(castleX + 49, castleBase - 44, 7, 9);
        ctx.fillRect(castleX - 88, castleBase - 50, 6, 8);
        ctx.fillRect(castleX + 82, castleBase - 50, 6, 8);

        // Tanah Gelap & Semak Berduri
        ctx.fillStyle = '#2d232e';
        ctx.fillRect(0, seaY + 28, w, 24);
        ctx.fillStyle = '#36453b';
        ctx.fillRect(0, groundY - 18, w, 18);

        // Tanah Pijakan Gelap
        ctx.fillStyle = '#1f2923';
        ctx.fillRect(0, groundY, w, 14);
        ctx.fillStyle = '#111814';
        ctx.fillRect(0, groundY + 14, w, h - groundY - 14);

        // Duri Piksel di sepanjang pijakan
        for (let tx = -(cameraX % 48); tx < w; tx += 48) {
          ctx.fillStyle = '#4d7c0f';
          ctx.fillRect(tx + 8, groundY - 5, 10, 5);
          ctx.fillStyle = '#166534';
          ctx.fillRect(tx + 26, groundY - 4, 8, 4);
        }
      }
    }

    // =========================================================================
    // 4. DATA CERITA & DIALOG (4 CHAPTER + 2 ENDING)
    // =========================================================================
    const STORY_SCRIPTS = {
      chapter1: [
        {
          speaker: 'NARATOR',
          portrait: 'intro',
          sub: 'Chapter 1: "Game Opo Iki Wokk"',
          text: 'Pada suatu hari, ada 4 anak yang sedang bermain game pixel—Ruww, Riss, Zamm, dan Ferr. Mereka menemukan kaset game misterius itu di sebuah toko game terbengkalai.'
        },
        {
          speaker: 'FERR',
          portrait: 'ferr',
          sub: 'Chapter 1: "Game Opo Iki Wokk"',
          text: '"Wokk, game opo iki? Layar TV-nya tiba-tiba terang banget, cahayanya nyedot kita!!"'
        },
        {
          speaker: 'RUWW',
          portrait: 'ruww',
          sub: 'Chapter 1: "Game Opo Iki Wokk"',
          text: '"Pegangan semuanya! Kita tersedot masuk ke dalam dunia pixel!!"'
        }
      ],
      chapter2_intro: [
        {
          speaker: 'NARATOR',
          portrait: 'boss',
          sub: 'Chapter 2: "Ferr Dadi Jahat"',
          text: 'Saat memasuki dunia pixel, kekuatan iblis merasuki tubuh Ferr hingga ia berubah menjadi sosok monster jahat bernama KURCACI HAMA!'
        },
        {
          speaker: 'ZAMM',
          portrait: 'zamm',
          sub: 'Chapter 2: "Ferr Dadi Jahat"',
          text: '"Gawat! Ferr dikendalikan kekuatan gelap. Ayo maju menuju kerajaan milik Kurcaci Hama dan selamatkan dia!"'
        },
        {
          speaker: 'RISS',
          portrait: 'riss',
          sub: 'Chapter 2: "Ferr Dadi Jahat"',
          text: '"Hati-hati, hama-hama bayangan mulai menghadang di depan. Bersiap bertarung!"'
        }
      ],
      chapter3_intro: [
        {
          speaker: 'NARATOR',
          portrait: 'boss',
          sub: 'Chapter 3: "Opo Seng Ferr Rasakno"',
          text: 'Ketiga ksatria akhirnya tiba di Kerajaan Kurcaci Hama yang diselimuti kabut hijau dan duri gelap...'
        },
        {
          speaker: 'RUWW',
          portrait: 'ruww',
          sub: 'Chapter 3: "Opo Seng Ferr Rasakno"',
          text: '"Ferr! Sadarlah! Mengalahlah dan ayo kita cepat keluar dari game pixel ini!"'
        },
        {
          speaker: 'KURCACI HAMA',
          portrait: 'boss',
          sub: 'Chapter 3: "Opo Seng Ferr Rasakno"',
          text: '"Cih! Kalian cuma berpura-pura peduli agar bisa merebut kekuatan besarku! Rasakan sabitku!!"'
        }
      ],
      chapter3_purified: [
        {
          speaker: 'NARATOR',
          portrait: 'ferr',
          sub: 'Chapter 3: "Opo Seng Ferr Rasakno"',
          text: 'BRAAAK! Kurcaci Hama tumbang! Roh-roh jahat keluar dari tubuhnya, dan wujudnya pun kembali normal menjadi Ferr!'
        },
        {
          speaker: 'FERR',
          portrait: 'ferr',
          sub: 'Chapter 4: "Yeyy Ferr Dadi Anak Baik 🥰"',
          text: '"Uhuk... Ruww? Riss? Zamm? Maafkan aku... tadi pikiranku dikuasai roh jahat. Terima kasih sudah menyelamatkanku!"'
        },
        {
          speaker: 'RISS',
          portrait: 'riss',
          sub: 'Chapter 4: "Yeyy Ferr Dadi Anak Baik 🥰"',
          text: '"Yeyy, Ferr sudah jadi anak baik lagi! Lihat, portal jalan pulang terbuka di depan kita. Kita mau keluar sekarang atau tetap di sini?"',
          isChoice: true
        }
      ]
    };

    // =========================================================================
    // 5. STATE UTAMA GAME & LOGIKA PERTARUNGAN + PARTY AI
    // =========================================================================
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    const GAME = {
      phase: 'title', // 'title' | 'dialogue' | 'select' | 'play_ch2' | 'play_ch3' | 'ending'
      sceneBg: 'intro',
      selectedHero: 'ruww',
      cameraX: 0,
      worldWidth: 1650,
      time: 0,
      shakeTimer: 0,
      party: [],
      enemies: [],
      projectiles: [],
      particles: [],
      floatingTexts: [],
      dialogueQueue: [],
      dialogueIndex: 0,
      charIndex: 0,
      typeTimer: 0,
      onDialogueComplete: null,
      portalActive: false
    };

    const KEYS = { left: false, right: false, jump: false, attack: false };

    function resizeCanvas() {
      const rect = document.getElementById('canvas-container').getBoundingClientRect();
      canvas.width = Math.max(320, Math.floor(rect.width));
      canvas.height = Math.max(240, Math.floor(rect.height));
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    // Render Potret Dialog & Preview Kartu Karakter
    function renderPortrait(targetCanvas, type) {
      const pctx = targetCanvas.getContext('2d');
      pctx.clearRect(0, 0, targetCanvas.width, targetCanvas.height);
      pctx.fillStyle = '#1e293b';
      pctx.fillRect(0, 0, targetCanvas.width, targetCanvas.height);
      if (type === 'intro') {
        pctx.fillStyle = '#ffffff';
        pctx.fillRect(10, 12, 28, 20);
        pctx.strokeStyle = '#38bdf8';
        pctx.lineWidth = 2;
        pctx.strokeRect(10, 12, 28, 20);
      } else {
        drawPixelCharacter(pctx, type, 24, 44, 1, 'idle', 0);
      }
    }

    ['ruww', 'riss', 'zamm'].forEach(hero => {
      renderPortrait(document.getElementById(`preview-${hero}`), hero);
    });

    // Sistem Dialog RPG
    function startDialogue(lines, onComplete) {
      GAME.dialogueQueue = lines;
      GAME.dialogueIndex = 0;
      GAME.onDialogueComplete = onComplete;
      const box = document.getElementById('dialogue-box');
      box.style.display = 'block';
      document.getElementById('choice-container').style.display = 'none';
      document.getElementById('dialogue-hint').style.display = 'block';
      showCurrentDialogueLine();
    }

    function showCurrentDialogueLine() {
      const line = GAME.dialogueQueue[GAME.dialogueIndex];
      if (!line) return;
      document.getElementById('dialogue-speaker').textContent = line.speaker;
      document.getElementById('dialogue-chapter-sub').textContent = line.sub || '';
      document.getElementById('hud-chapter-label').textContent = (line.sub || '').split(':')[0].toUpperCase();
      renderPortrait(document.getElementById('dialogue-portrait'), line.portrait);
      GAME.charIndex = 0;
      GAME.typeTimer = 0;
      document.getElementById('dialogue-text').textContent = '';

      if (line.isChoice) {
        document.getElementById('dialogue-hint').style.display = 'none';
      } else {
        document.getElementById('dialogue-hint').style.display = 'block';
      }
    }

    function advanceDialogue() {
      const line = GAME.dialogueQueue[GAME.dialogueIndex];
      if (!line) return;

      // Selesaikan ketikan instan jika masih berjalan
      if (GAME.charIndex < line.text.length) {
        GAME.charIndex = line.text.length;
        document.getElementById('dialogue-text').textContent = line.text;
        if (line.isChoice) {
          document.getElementById('choice-container').style.display = 'flex';
        }
        return;
      }

      if (line.isChoice) return; // Tunggu pemain klik tombol ending

      GAME.dialogueIndex++;
      if (GAME.dialogueIndex < GAME.dialogueQueue.length) {
        showCurrentDialogueLine();
      } else {
        document.getElementById('dialogue-box').style.display = 'none';
        if (GAME.onDialogueComplete) {
          const cb = GAME.onDialogueComplete;
          GAME.onDialogueComplete = null;
          cb();
        }
      }
    }

    document.getElementById('dialogue-box').addEventListener('click', (e) => {
      if (e.target.tagName === 'BUTTON') return;
      advanceDialogue();
    });

    // Pembuatan Party (1 Player + 2 AI Followers)
    function initParty(chosenHero) {
      GAME.selectedHero = chosenHero;
      const configs = {
        ruww: { name: 'RUWW', role: 'SWORDSMAN', maxHp: 130, speed: 235, atkCooldown: 0.42, range: 64, dmg: 26 },
        riss: { name: 'RISS', role: 'ARCHER', maxHp: 105, speed: 255, atkCooldown: 0.55, range: 310, dmg: 22 },
        zamm: { name: 'ZAMM', role: 'TANK', maxHp: 185, speed: 205, atkCooldown: 0.62, range: 68, dmg: 30 }
      };

      const order = [chosenHero, ...['ruww', 'riss', 'zamm'].filter(h => h !== chosenHero)];
      GAME.party = order.map((id, idx) => ({
        id,
        isPlayer: idx === 0,
        followOrder: idx,
        ...configs[id],
        hp: configs[id].maxHp,
        x: 130 - idx * 46,
        y: 0,
        vx: 0,
        vy: 0,
        facing: 1,
        onGround: true,
        state: 'idle',
        animTimer: idx * 0.7,
        atkTimer: 0,
        atkDuration: 0.32,
        cooldownTimer: 0,
        invulnTimer: 0
      }));

      updatePartyHUD();
    }

    function updatePartyHUD() {
      const container = document.getElementById('party-hud-cards');
      container.innerHTML = '';
      GAME.party.forEach(member => {
        const pct = Math.max(0, Math.min(100, (member.hp / member.maxHp) * 100));
        const div = document.createElement('div');
        div.className = 'char-badge' + (member.isPlayer ? ' active-player' : '');
        div.innerHTML = `
          <div class="char-badge-header">
            <span style="color:${member.isPlayer ? '#fde047' : '#f8fafc'}">${member.name}</span>
            <span class="role-tag">${member.isPlayer ? 'P1' : 'AI'}</span>
          </div>
          <div class="hp-bar-outer">
            <div class="hp-bar-inner" style="width:${pct}%"></div>
          </div>
        `;
        container.appendChild(div);
      });
    }

    // Spawn Musuh & Bos
    function setupChapter2() {
      GAME.phase = 'play_ch2';
      GAME.sceneBg = 'grassland';
      GAME.worldWidth = 1450;
      GAME.cameraX = 0;
      GAME.projectiles = [];
      GAME.portalActive = false;
      document.getElementById('boss-hud').style.display = 'none';
      document.getElementById('hud-chapter-label').textContent = 'CHAPTER 2';

      const groundY = canvas.height - 64;
      GAME.party.forEach((m, i) => {
        m.x = 130 - i * 44;
        m.y = groundY;
        m.vy = 0;
        m.hp = m.maxHp;
      });
      updatePartyHUD();

      // 4 Minion Hama sebelum gerbang kerajaan
      GAME.enemies = [
        { type: 'minion', name: 'Hama Gelap', x: 520, y: groundY, vx: 0, vy: 0, hp: 55, maxHp: 55, facing: -1, state: 'idle', animTimer: 0, atkTimer: 0, cooldown: 1.2 },
        { type: 'minion', name: 'Hama Gelap', x: 760, y: groundY, vx: 0, vy: 0, hp: 55, maxHp: 55, facing: -1, state: 'idle', animTimer: 0.5, atkTimer: 0, cooldown: 1.2 },
        { type: 'minion', name: 'Hama Gelap', x: 1020, y: groundY, vx: 0, vy: 0, hp: 65, maxHp: 65, facing: -1, state: 'idle', animTimer: 1.1, atkTimer: 0, cooldown: 1.1 },
        { type: 'minion', name: 'Penjaga Gerbang', x: 1250, y: groundY, vx: 0, vy: 0, hp: 80, maxHp: 80, facing: -1, state: 'idle', animTimer: 0.2, atkTimer: 0, cooldown: 1.0 }
      ];

      audio.playBGM('adventure');
      startDialogue(STORY_SCRIPTS.chapter2_intro, null);
    }

    function setupChapter3() {
      GAME.phase = 'play_ch3';
      GAME.sceneBg = 'kingdom';
      GAME.worldWidth = 1050;
      GAME.cameraX = 0;
      GAME.projectiles = [];
      GAME.portalActive = false;
      document.getElementById('hud-chapter-label').textContent = 'CHAPTER 3';

      const groundY = canvas.height - 64;
      GAME.party.forEach((m, i) => {
        m.x = 160 - i * 44;
        m.y = groundY;
        m.vy = 0;
        m.hp = Math.min(m.maxHp, m.hp + 45);
      });
      updatePartyHUD();

      // Boss Utama: KURCACI HAMA
      GAME.enemies = [
        {
          type: 'boss',
          name: 'KURCACI HAMA',
          x: 740,
          y: groundY,
          vx: 0,
          vy: 0,
          hp: 340,
          maxHp: 340,
          facing: -1,
          state: 'idle',
          animTimer: 0,
          atkTimer: 0,
          atkDuration: 0.45,
          cooldown: 1.35,
          specialCooldown: 3.4
        }
      ];

      updateBossHUD();
      audio.playBGM('boss');
      startDialogue(STORY_SCRIPTS.chapter3_intro, () => {
        document.getElementById('boss-hud').style.display = 'block';
      });
    }

    function updateBossHUD() {
      const boss = GAME.enemies.find(e => e.type === 'boss');
      if (!boss) {
        document.getElementById('boss-hud').style.display = 'none';
        return;
      }
      const pct = Math.max(0, (boss.hp / boss.maxHp) * 100);
      document.getElementById('boss-hp-inner').style.width = `${pct}%`;
      document.getElementById('boss-hp-num').textContent = `${Math.max(0, Math.ceil(boss.hp))}/${boss.maxHp}`;
    }

    // Partikel & Floating Damage
    function spawnParticles(x, y, color, count = 10, speed = 130) {
      for (let i = 0; i < count; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 30 + Math.random() * speed;
        GAME.particles.push({
          x,
          y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 40,
          size: 3 + Math.floor(Math.random() * 4),
          color,
          life: 0.35 + Math.random() * 0.35,
          maxLife: 0.7
        });
      }
    }

    function addFloatingText(x, y, text, color = '#fde047') {
      GAME.floatingTexts.push({ x, y, text, color, life: 0.85 });
    }

    // Eksekusi Serangan Karakter (Berbeda untuk Ruww, Riss, Zamm)
    function triggerHeroAttack(hero) {
      if (hero.cooldownTimer > 0) return;
      hero.state = 'attack';
      hero.atkTimer = hero.atkDuration;
      hero.cooldownTimer = hero.atkCooldown;

      if (hero.id === 'ruww') {
        audio.sfxSword();
        // Tebasan Pedang + Gelombang Merah-Putih
        GAME.projectiles.push({
          owner: 'party',
          kind: 'slash',
          x: hero.x + hero.facing * 26,
          y: hero.y - 20,
          vx: hero.facing * 290,
          vy: 0,
          dmg: hero.dmg,
          knockback: 180,
          life: 0.24,
          facing: hero.facing
        });
      } else if (hero.id === 'riss') {
        audio.sfxArrow();
        // Anak Panah Cepat
        GAME.projectiles.push({
          owner: 'party',
          kind: 'arrow',
          x: hero.x + hero.facing * 20,
          y: hero.y - 20,
          vx: hero.facing * 540,
          vy: 0,
          dmg: hero.dmg,
          knockback: 90,
          life: 0.75,
          facing: hero.facing
        });
      } else if (hero.id === 'zamm') {
        audio.sfxShield();
        // Hantaman Tombak & Gelombang Kejut Perisai Emas
        hero.vx = hero.facing * 170;
        GAME.projectiles.push({
          owner: 'party',
          kind: 'shield_wave',
          x: hero.x + hero.facing * 32,
          y: hero.y - 22,
          vx: hero.facing * 220,
          vy: 0,
          dmg: hero.dmg,
          knockback: 310,
          life: 0.28,
          facing: hero.facing
        });
      }
    }

    // =========================================================================
    // 6. UPDATE LOOP PERMAINAN
    // =========================================================================
    function updateGame(dt) {
      GAME.time += dt;
      if (GAME.shakeTimer > 0) GAME.shakeTimer -= dt;

      // Typewriter dialog
      const diagBox = document.getElementById('dialogue-box');
      if (diagBox.style.display === 'block') {
        const line = GAME.dialogueQueue[GAME.dialogueIndex];
        if (line && GAME.charIndex < line.text.length) {
          GAME.typeTimer += dt;
          if (GAME.typeTimer >= 0.022) {
            GAME.typeTimer = 0;
            GAME.charIndex++;
            document.getElementById('dialogue-text').textContent = line.text.slice(0, GAME.charIndex);
            if (GAME.charIndex % 3 === 0) audio.sfxBlip();
            if (GAME.charIndex === line.text.length && line.isChoice) {
              document.getElementById('choice-container').style.display = 'flex';
            }
          }
        }
        return; // Jeda pergerakan aksi saat dialog berlangsung
      }

      if (GAME.phase !== 'play_ch2' && GAME.phase !== 'play_ch3') return;

      const groundY = canvas.height - 64;
      const leader = GAME.party[0];

      // --- UPDATE PARTY (Player 1 + 2 AI Followers) ---
      GAME.party.forEach((member, idx) => {
        member.animTimer += dt;
        if (member.cooldownTimer > 0) member.cooldownTimer -= dt;
        if (member.invulnTimer > 0) member.invulnTimer -= dt;
        if (member.atkTimer > 0) {
          member.atkTimer -= dt;
          if (member.atkTimer <= 0 && member.state === 'attack') {
            member.state = 'idle';
          }
        }

        if (member.isPlayer) {
          // Kontrol Pemain Utama
          let moveDir = 0;
          if (KEYS.left) moveDir -= 1;
          if (KEYS.right) moveDir += 1;

          if (moveDir !== 0) {
            member.vx = moveDir * member.speed;
            member.facing = moveDir;
            if (member.onGround && member.atkTimer <= 0) member.state = 'walk';
            if (member.onGround && Math.random() < 0.25) {
              spawnParticles(member.x, member.y, '#94a3b8', 1, 35);
            }
          } else {
            member.vx *= 0.78;
            if (Math.abs(member.vx) < 8) member.vx = 0;
            if (member.onGround && member.atkTimer <= 0) member.state = 'idle';
          }

          if (KEYS.jump && member.onGround) {
            member.vy = -440;
            member.onGround = false;
            member.state = 'jump';
            audio.sfxJump();
          }

          if (KEYS.attack) {
            triggerHeroAttack(member);
          }
        } else {
          // --- BOT / AI FOLLOWER LOGIC ---
          const targetSlotX = leader.x - leader.facing * (44 * idx);
          const distToSlot = targetSlotX - member.x;

          // Cari musuh terdekat dalam jangkauan
          let nearestEnemy = null;
          let minDist = 9999;
          GAME.enemies.forEach(en => {
            if (en.hp <= 0) return;
            const d = Math.abs(en.x - member.x);
            if (d < minDist) {
              minDist = d;
              nearestEnemy = en;
            }
          });

          if (nearestEnemy && minDist < member.range + 40 && Math.abs(distToSlot) < 240) {
            // Bantu serang musuh!
            member.facing = nearestEnemy.x >= member.x ? 1 : -1;
            if (minDist > member.range * 0.78) {
              member.vx = member.facing * (member.speed * 0.85);
              if (member.onGround && member.atkTimer <= 0) member.state = 'walk';
            } else {
              member.vx *= 0.7;
              if (member.onGround && member.atkTimer <= 0) member.state = 'idle';
              triggerHeroAttack(member);
            }
          } else {
            // Ikuti pemimpin dari belakang
            if (Math.abs(distToSlot) > 16) {
              const dir = Math.sign(distToSlot);
              member.facing = dir;
              member.vx = dir * (member.speed * 0.96);
              if (member.onGround && member.atkTimer <= 0) member.state = 'walk';
            } else {
              member.vx *= 0.75;
              member.facing = leader.facing;
              if (member.onGround && member.atkTimer <= 0) member.state = 'idle';
            }
          }

          // AI ikut melompat jika pemimpin melompat atau ada proyektil rendah
          if (!leader.onGround && member.onGround && Math.random() < 0.08) {
            member.vy = -425;
            member.onGround = false;
            member.state = 'jump';
          }
        }

        // Gravitasi & Pergerakan Fisik
        member.vy += 1180 * dt;
        member.x += member.vx * dt;
        member.y += member.vy * dt;

        if (member.y >= groundY) {
          member.y = groundY;
          member.vy = 0;
          member.onGround = true;
        }

        // Batas dunia
        member.x = Math.max(36, Math.min(GAME.worldWidth - 36, member.x));
      });

      // Kamera mengikuti karakter pemain
      const targetCam = leader.x - canvas.width * 0.36;
      GAME.cameraX += (Math.max(0, Math.min(GAME.worldWidth - canvas.width, targetCam)) - GAME.cameraX) * 0.12;

      // --- UPDATE MUSUH & BOS KURCACI HAMA ---
      GAME.enemies.forEach(en => {
        if (en.hp <= 0) return;
        en.animTimer += dt;
        if (en.cooldown > 0) en.cooldown -= dt;
        if (en.atkTimer > 0) {
          en.atkTimer -= dt;
          if (en.atkTimer <= 0) en.state = 'idle';
        }

        const targetHero = GAME.party[Math.floor(Math.random() * GAME.party.length)] || leader;
        const dx = targetHero.x - en.x;
        const dist = Math.abs(dx);
        en.facing = dx >= 0 ? 1 : -1;

        if (en.type === 'minion') {
          if (dist < 420 && dist > 38) {
            en.x += en.facing * 95 * dt;
            en.state = 'walk';
          } else if (dist <= 38 && en.cooldown <= 0) {
            en.cooldown = 1.45;
            if (targetHero.invulnTimer <= 0) {
              targetHero.hp = Math.max(15, targetHero.hp - 10);
              targetHero.invulnTimer = 0.8;
              audio.sfxHit();
              addFloatingText(targetHero.x, targetHero.y - 42, '-10', '#ef4444');
              updatePartyHUD();
            }
          }
        } else if (en.type === 'boss') {
          // AI Bos Kurcaci Hama
          en.specialCooldown -= dt;
          if (en.specialCooldown <= 0) {
            // Serangan Gelombang Sabit Energi Hijau
            en.specialCooldown = 3.2;
            en.state = 'attack';
            en.atkTimer = 0.45;
            audio.sfxSword();
            GAME.projectiles.push({
              owner: 'enemy',
              kind: 'dark_wave',
              x: en.x + en.facing * 24,
              y: en.y - 24,
              vx: en.facing * 310,
              vy: 0,
              dmg: 18,
              knockback: 200,
              life: 1.4,
              facing: en.facing
            });
          } else if (dist > 64) {
            en.x += en.facing * 130 * dt;
            if (en.atkTimer <= 0) en.state = 'walk';
          } else if (en.cooldown <= 0) {
            // Ayunan Sabit Jarak Dekat
            en.state = 'attack';
            en.atkTimer = 0.42;
            en.cooldown = 1.35;
            audio.sfxSword();
            GAME.party.forEach(p => {
              if (Math.abs(p.x - en.x) < 74 && p.invulnTimer <= 0) {
                const dmgTaken = p.id === 'zamm' ? 11 : 16;
                p.hp = Math.max(12, p.hp - dmgTaken);
                p.invulnTimer = 0.85;
                p.vx = en.facing * 210;
                GAME.shakeTimer = 0.16;
                addFloatingText(p.x, p.y - 45, `-${dmgTaken}`, '#ef4444');
              }
            });
            updatePartyHUD();
          }
          en.x = Math.max(80, Math.min(GAME.worldWidth - 80, en.x));
        }
      });

      // --- UPDATE PROYEKTIL & DETEKSI HIT ---
      for (let i = GAME.projectiles.length - 1; i >= 0; i--) {
        const proj = GAME.projectiles[i];
        proj.x += proj.vx * dt;
        proj.y += proj.vy * dt;
        proj.life -= dt;

        if (proj.owner === 'party') {
          for (const en of GAME.enemies) {
            if (en.hp <= 0) continue;
            if (Math.abs(proj.x - en.x) < 34 && Math.abs(proj.y - (en.y - 22)) < 36) {
              en.hp -= proj.dmg;
              en.x += proj.facing * (proj.knockback * 0.08);
              audio.sfxHit();
              GAME.shakeTimer = 0.1;
              spawnParticles(en.x, en.y - 24, proj.kind === 'shield_wave' ? '#facc15' : '#4ade80', 10);
              addFloatingText(en.x, en.y - 46, `-${proj.dmg}`, '#fde047');
              proj.life = 0;

              if (en.type === 'boss') updateBossHUD();

              if (en.hp <= 0) {
                spawnParticles(en.x, en.y - 24, '#22c55e', 28, 220);
                if (en.type === 'boss') {
                  onBossDefeated(en);
                }
              }
              break;
            }
          }
        } else if (proj.owner === 'enemy') {
          for (const p of GAME.party) {
            if (Math.abs(proj.x - p.x) < 22 && Math.abs(proj.y - (p.y - 20)) < 28 && p.invulnTimer <= 0) {
              const dmgTaken = p.id === 'zamm' ? 10 : proj.dmg;
              p.hp = Math.max(12, p.hp - dmgTaken);
              p.invulnTimer = 0.8;
              audio.sfxHit();
              spawnParticles(p.x, p.y - 20, '#22c55e', 8);
              addFloatingText(p.x, p.y - 44, `-${dmgTaken}`, '#ef4444');
              updatePartyHUD();
              proj.life = 0;
              break;
            }
          }
        }

        if (proj.life <= 0) {
          GAME.projectiles.splice(i, 1);
        }
      }

      // --- PARTIKEL & TEKS DAMAGE ---
      for (let i = GAME.particles.length - 1; i >= 0; i--) {
        const pt = GAME.particles[i];
        pt.x += pt.vx * dt;
        pt.y += pt.vy * dt;
        pt.vy += 320 * dt;
        pt.life -= dt;
        if (pt.life <= 0) GAME.particles.splice(i, 1);
      }

      for (let i = GAME.floatingTexts.length - 1; i >= 0; i--) {
        const ft = GAME.floatingTexts[i];
        ft.y -= 38 * dt;
        ft.life -= dt;
        if (ft.life <= 0) GAME.floatingTexts.splice(i, 1);
      }

      // Cek Transisi Chapter 2 -> Chapter 3
      if (GAME.phase === 'play_ch2') {
        const aliveEnemies = GAME.enemies.filter(e => e.hp > 0).length;
        if (aliveEnemies === 0 && !GAME.portalActive) {
          GAME.portalActive = true;
          addFloatingText(leader.x, leader.y - 60, 'JALAN KE KERAJAAN TERBUKA! MAJU →', '#4ade80');
        }
        if (GAME.portalActive && leader.x >= GAME.worldWidth - 110) {
          setupChapter3();
        }
      }
    }

    // Pemurnian Bos di Akhir Chapter 3
    function onBossDefeated(boss) {
      document.getElementById('boss-hud').style.display = 'none';
      audio.sfxPurify();
      audio.playBGM('happy');
      // Ubah bos menjadi wujud normal Ferr!
      boss.type = 'ferr';
      boss.name = 'FERR';
      boss.hp = 100;
      boss.state = 'idle';
      spawnParticles(boss.x, boss.y - 25, '#fde047', 40, 260);
      spawnParticles(boss.x, boss.y - 25, '#a855f7', 30, 200);

      setTimeout(() => {
        startDialogue(STORY_SCRIPTS.chapter3_purified, null);
      }, 650);
    }

    // =========================================================================
    // 7. RENDER LOOP KANVAS UTAMA
    // =========================================================================
    function renderGame() {
      const w = canvas.width;
      const h = canvas.height;
      ctx.clearRect(0, 0, w, h);

      const narratorActive = isNarratorSpeaking();

      ctx.save();
      if (!narratorActive && GAME.shakeTimer > 0) {
        const mag = GAME.shakeTimer * 28;
        ctx.translate((Math.random() - 0.5) * mag, (Math.random() - 0.5) * mag);
      }

      drawSceneBackground(ctx, w, h, GAME.sceneBg, GAME.cameraX, GAME.time);

      if (!narratorActive && (GAME.phase === 'play_ch2' || GAME.phase === 'play_ch3')) {
        ctx.save();
        ctx.translate(-Math.round(GAME.cameraX), 0);

        const groundY = h - 64;

        // Portal Gerbang Kerajaan di ujung Chapter 2
        if (GAME.phase === 'play_ch2') {
          const px = GAME.worldWidth - 85;
          ctx.fillStyle = GAME.portalActive ? 'rgba(168, 85, 247, 0.35)' : 'rgba(100, 116, 139, 0.25)';
          ctx.fillRect(px - 26, groundY - 88, 52, 88);
          ctx.strokeStyle = GAME.portalActive ? '#fde047' : '#64748b';
          ctx.lineWidth = 3;
          ctx.strokeRect(px - 26, groundY - 88, 52, 88);

          ctx.font = '12px "Press Start 2P", monospace';
          ctx.fillStyle = GAME.portalActive ? '#fde047' : '#94a3b8';
          ctx.textAlign = 'center';
          ctx.fillText(GAME.portalActive ? 'GERBANG →' : 'TERKUNCI', px, groundY - 96);
        }

        // Render Musuh / Boss / Ferr
        GAME.enemies.forEach(en => {
          if (en.hp <= 0) return;
          drawPixelCharacter(
            ctx,
            en.type,
            en.x,
            en.y,
            en.facing,
            en.state,
            en.animTimer,
            en.atkTimer > 0 ? 1 - en.atkTimer / (en.atkDuration || 0.4) : 0
          );

          // Nama di atas karakter musuh/Ferr
          ctx.font = '11px "Press Start 2P", monospace';
          ctx.textAlign = 'center';
          ctx.fillStyle = en.type === 'ferr' ? '#4ade80' : '#fca5a5';
          ctx.fillText(en.name, en.x, en.y - 56);
        });

        // Render Party (AI Followers dulu, lalu Pemain Utama di depan)
        [...GAME.party].reverse().forEach(member => {
          if (member.invulnTimer > 0 && Math.floor(GAME.time * 20) % 2 === 0) return;
          const prog = member.atkTimer > 0 ? 1 - member.atkTimer / member.atkDuration : 0;
          drawPixelCharacter(ctx, member.id, member.x, member.y, member.facing, member.state, member.animTimer, prog);

          // Label nama di atas kepala
          ctx.font = '10px "Press Start 2P", monospace';
          ctx.textAlign = 'center';
          ctx.fillStyle = member.isPlayer ? '#fde047' : '#e2e8f0';
          ctx.fillText(member.name, member.x, member.y - 52);
        });

        // Render Proyektil
        GAME.projectiles.forEach(proj => {
          ctx.save();
          ctx.translate(proj.x, proj.y);
          ctx.scale(proj.facing, 1);
          if (proj.kind === 'arrow') {
            drawPixelRect(ctx, -12, -1, 24, 3, '#fde047');
            drawPixelRect(ctx, 10, -3, 6, 7, '#f8fafc');
          } else if (proj.kind === 'slash') {
            ctx.fillStyle = 'rgba(239, 68, 68, 0.7)';
            ctx.beginPath();
            ctx.arc(0, 0, 22, -0.8, 0.8);
            ctx.fill();
          } else if (proj.kind === 'shield_wave') {
            ctx.fillStyle = 'rgba(250, 204, 21, 0.82)';
            ctx.fillRect(-6, -18, 14, 36);
          } else if (proj.kind === 'dark_wave') {
            ctx.fillStyle = '#22c55e';
            ctx.beginPath();
            ctx.arc(0, 0, 16, -1.1, 1.1);
            ctx.fill();
          }
          ctx.restore();
        });

        // Render Partikel
        GAME.particles.forEach(pt => {
          ctx.fillStyle = pt.color;
          ctx.fillRect(pt.x, pt.y, pt.size, pt.size);
        });

        // Render Floating Damage
        GAME.floatingTexts.forEach(ft => {
          ctx.font = '12px "Press Start 2P", monospace';
          ctx.textAlign = 'center';
          ctx.fillStyle = '#000';
          ctx.fillText(ft.text, ft.x + 2, ft.y + 2);
          ctx.fillStyle = ft.color;
          ctx.fillText(ft.text, ft.x, ft.y);
        });

        ctx.restore();
      }

      ctx.restore();
    }

    let lastTimestamp = 0;
    function gameLoop(timestamp) {
      const dt = Math.min(0.05, (timestamp - lastTimestamp) / 1000 || 0.016);
      lastTimestamp = timestamp;
      updateGame(dt);
      renderGame();
      requestAnimationFrame(gameLoop);
    }

    // =========================================================================
    // 8. EVENT HANDLERS (Tombol Menu, Ending, Keyboard, dan Kontrol Sentuh)
    // =========================================================================
    document.getElementById('btn-toggle-sound').addEventListener('click', () => {
      audio.toggleMute();
    });

    // Mulai Game -> Chapter 1 Intro TV
    document.getElementById('btn-start-game').addEventListener('click', () => {
      audio.init();
      audio.playBGM('mystery');
      document.getElementById('screen-title').classList.add('hidden');
      document.getElementById('top-hud').classList.remove('hidden');
      GAME.phase = 'dialogue';
      GAME.sceneBg = 'intro';

      startDialogue(STORY_SCRIPTS.chapter1, () => {
        GAME.phase = 'select';
        document.getElementById('screen-select').classList.remove('hidden');
      });
    });

    // Pilih Karakter Utama
    document.querySelectorAll('.hero-card').forEach(card => {
      card.addEventListener('click', () => {
        const hero = card.getAttribute('data-hero');
        initParty(hero);
        document.getElementById('screen-select').classList.add('hidden');
        setupChapter2();
      });
    });

    // Dua Pilihan Ending di Chapter 4
    function showEnding(type) {
      document.getElementById('dialogue-box').style.display = 'none';
      const screen = document.getElementById('screen-ending');
      const box = document.getElementById('ending-box');
      const badge = document.getElementById('ending-badge');
      const title = document.getElementById('ending-title');
      const desc = document.getElementById('ending-desc');

      screen.classList.remove('hidden');
      GAME.phase = 'ending';

      if (type === 'happy') {
        GAME.sceneBg = 'intro';
        audio.playBGM('happy');
        box.style.borderColor = '#4ade80';
        badge.style.color = '#4ade80';
        badge.textContent = '★ ENDING 1 OF 2 ★';
        title.textContent = 'HAPPY END: PULANG KE DUNIA NYATA';
        desc.textContent =
          'Cahaya hangat menyelimuti mereka berempat! Ruww, Riss, Zamm, dan Ferr kembali ke ruangan TV tepat di waktu yang sama sebelum mereka tersedot masuk. Mereka tertawa lega bersama—persahabatan mereka selamat dari kutukan game misterius!';
      } else {
        GAME.sceneBg = 'village_ruin';
        audio.playBGM('dark');
        box.style.borderColor = '#a855f7';
        badge.style.color = '#d8b4fe';
        badge.textContent = '☠ ENDING 2 OF 2 ☠';
        title.textContent = 'BAD END: RAJA DESA YANG EGOIS';
        desc.textContent =
          'Mereka memilih tetap tinggal di dunia pixel. Awalnya mereka berkeliling desa dengan riang, namun beberapa hari berlalu Ferr diangkat menjadi raja di sebuah desa. Perlahan sifat egois Ferr kembali muncul—membuat desa yang damai itu semakin hancur dan gelap...';
      }
    }

    document.getElementById('btn-choice-leave').addEventListener('click', () => showEnding('happy'));
    document.getElementById('btn-choice-stay').addEventListener('click', () => showEnding('bad'));

    // Coba Ending Lain (Kembali ke dialog pilihan Chapter 4)
    document.getElementById('btn-replay-ending').addEventListener('click', () => {
      document.getElementById('screen-ending').classList.add('hidden');
      GAME.sceneBg = 'kingdom';
      audio.playBGM('happy');
      startDialogue([STORY_SCRIPTS.chapter3_purified[2]], null);
    });

    // Ulang dari Awal
    document.getElementById('btn-restart-all').addEventListener('click', () => {
      document.getElementById('screen-ending').classList.add('hidden');
      document.getElementById('top-hud').classList.add('hidden');
      document.getElementById('boss-hud').style.display = 'none';
      GAME.phase = 'title';
      GAME.sceneBg = 'intro';
      document.getElementById('screen-title').classList.remove('hidden');
    });

    // Kontrol Keyboard
    window.addEventListener('keydown', (e) => {
      const code = e.code;
      if (document.getElementById('dialogue-box').style.display === 'block') {
        if (code === 'Enter' || code === 'Space' || code === 'KeyZ' || code === 'KeyJ') {
          e.preventDefault();
          advanceDialogue();
        }
        return;
      }

      if (code === 'ArrowLeft' || code === 'KeyA') KEYS.left = true;
      if (code === 'ArrowRight' || code === 'KeyD') KEYS.right = true;
      if (code === 'ArrowUp' || code === 'KeyW' || code === 'Space') {
        e.preventDefault();
        KEYS.jump = true;
      }
      if (code === 'KeyJ' || code === 'KeyZ' || code === 'Enter') {
        e.preventDefault();
        KEYS.attack = true;
      }
    });

    window.addEventListener('keyup', (e) => {
      const code = e.code;
      if (code === 'ArrowLeft' || code === 'KeyA') KEYS.left = false;
      if (code === 'ArrowRight' || code === 'KeyD') KEYS.right = false;
      if (code === 'ArrowUp' || code === 'KeyW' || code === 'Space') KEYS.jump = false;
      if (code === 'KeyJ' || code === 'KeyZ' || code === 'Enter') KEYS.attack = false;
    });

    // Kontrol Sentuh & Klik pada Tombol Layar
    function bindControlButton(btnId, keyName) {
      const btn = document.getElementById(btnId);
      const press = (e) => {
        e.preventDefault();
        if (document.getElementById('dialogue-box').style.display === 'block') {
          advanceDialogue();
          return;
        }
        KEYS[keyName] = true;
        btn.classList.add('pressed');
      };
      const release = (e) => {
        e.preventDefault();
        KEYS[keyName] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('mousedown', press);
      btn.addEventListener('mouseup', release);
      btn.addEventListener('mouseleave', release);
      btn.addEventListener('touchstart', press, { passive: false });
      btn.addEventListener('touchend', release, { passive: false });
      btn.addEventListener('touchcancel', release, { passive: false });
    }

    bindControlButton('ctrl-left', 'left');
    bindControlButton('ctrl-right', 'right');
    bindControlButton('ctrl-jump', 'jump');
    bindControlButton('ctrl-attack', 'attack');

    // Mulai Loop Render saat Halaman Siap
    window.onload = () => {
      resizeCanvas();
      requestAnimationFrame(gameLoop);
    };
  </script>
</body>
</html>
```
