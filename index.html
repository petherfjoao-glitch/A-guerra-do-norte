<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>A Guerra do Fim</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: #141518;
      color: #f4f4f6;
      font-family: 'Segoe UI', Roboto, Arial, sans-serif;
      overflow: hidden;
    }

    #gameContainer {
      position: relative;
      width: 100vw;
      height: 100dvh;
      overflow: hidden;
      background: #2b2d31;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* HUD */
    #hud {
      position: absolute;
      inset: 0;
      pointer-events: none;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 12px;
      z-index: 10;
    }

    .hud-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      flex-wrap: wrap;
    }

    .panel {
      background: rgba(20, 22, 26, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 12px;
      padding: 10px 14px;
      backdrop-filter: blur(6px);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
    }

    .rank-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 6px;
      font-weight: 700;
      font-size: 14px;
    }

    .lv-badge {
      background: linear-gradient(135deg, #f59e0b, #d97706);
      color: #111;
      padding: 2px 8px;
      border-radius: 6px;
      font-weight: 800;
      font-size: 12px;
    }

    .hearts {
      font-size: 18px;
      letter-spacing: 2px;
      margin-bottom: 6px;
    }

    .bar-wrap {
      width: 190px;
      height: 12px;
      background: #111317;
      border-radius: 6px;
      overflow: hidden;
      border: 1px solid rgba(255,255,255,0.12);
      position: relative;
      margin-bottom: 5px;
    }

    .bar-fill {
      height: 100%;
      transition: width 0.15s ease;
    }

    #hpFill { background: linear-gradient(90deg, #ef4444, #22c55e); width: 100%; }
    #xpFill { background: linear-gradient(90deg, #3b82f6, #60a5fa); width: 0%; }

    .bar-text {
      position: absolute;
      inset: 0;
      font-size: 10px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      text-shadow: 0 1px 2px #000;
    }

    .top-right {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 6px;
    }

    .stats-row {
      display: flex;
      gap: 8px;
      pointer-events: auto;
      flex-wrap: wrap;
    }

    .chip {
      background: rgba(20, 22, 26, 0.88);
      border: 1px solid rgba(255,255,255,0.16);
      border-radius: 10px;
      padding: 6px 10px;
      font-size: 13px;
      font-weight: 700;
    }

    .btn-mini {
      pointer-events: auto;
      cursor: pointer;
      background: #2d3139;
      color: #fff;
      border: 1px solid rgba(255,255,255,0.2);
      border-radius: 8px;
      padding: 6px 10px;
      font-weight: 700;
      font-size: 12px;
    }

    .btn-mini:active { transform: scale(0.95); }

    /* Boss Bar */
    #bossHud {
      align-self: center;
      width: min(460px, 90vw);
      display: none;
      text-align: center;
    }

    #bossName {
      font-weight: 800;
      font-size: 14px;
      color: #fca5a5;
      margin-bottom: 4px;
      text-transform: uppercase;
      letter-spacing: 0.6px;
    }

    #bossBarWrap {
      width: 100%;
      height: 14px;
      background: #140c0c;
      border: 1px solid #ef4444;
      border-radius: 7px;
      overflow: hidden;
    }

    #bossHpFill {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, #991b1b, #ef4444);
    }

    #statusBanner {
      align-self: center;
      background: rgba(15, 17, 21, 0.88);
      border: 1px solid rgba(255, 255, 255, 0.2);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      color: #fde047;
      display: none;
    }

    /* Barra de habilidades e controles */
    .hud-bottom {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 10px;
    }

    .skills-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      pointer-events: auto;
      max-width: 72vw;
    }

    .skill-btn {
      background: rgba(24, 26, 32, 0.92);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #fff;
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      min-width: 66px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .skill-btn.locked {
      opacity: 0.35;
      pointer-events: none;
    }

    .skill-btn.active-weapon {
      border-color: #f59e0b;
      box-shadow: 0 0 10px rgba(245, 158, 11, 0.5);
    }

    .skill-btn:active { transform: scale(0.94); }

    /* Controles Touch */
    #touchMoveArea {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.08);
      border: 2px solid rgba(255, 255, 255, 0.2);
      position: relative;
      pointer-events: auto;
      flex-shrink: 0;
    }

    #touchKnob {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.45);
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
    }

    /* Overlay QTE */
    #qteOverlay {
      position: absolute;
      inset: 0;
      background: rgba(0, 0, 0, 0.58);
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 30;
      gap: 14px;
      text-align: center;
      padding: 20px;
    }

    #qteTitle {
      font-size: 22px;
      font-weight: 900;
      color: #facc15;
      text-shadow: 0 2px 8px #000;
    }

    #qteBtn {
      pointer-events: auto;
      padding: 18px 34px;
      font-size: 20px;
      font-weight: 900;
      border-radius: 16px;
      border: 3px solid #fff;
      background: linear-gradient(135deg, #ef4444, #b91c1c);
      color: #fff;
      cursor: pointer;
      box-shadow: 0 0 25px rgba(239, 68, 68, 0.8);
      animation: pulse 0.45s infinite alternate;
    }

    @keyframes pulse {
      from { transform: scale(0.96); }
      to { transform: scale(1.06); }
    }

    /* Menu Inicial e Game Over */
    .modal-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(38, 40, 46, 0.94), rgba(14, 15, 18, 0.98));
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
      overflow-y: auto;
    }

    .modal-card {
      width: min(560px, 95vw);
      background: #1c1e24;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 18px;
      padding: 22px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.7);
      text-align: center;
    }

    .modal-card h1 {
      font-size: 26px;
      margin-bottom: 6px;
      background: linear-gradient(90deg, #f97316, #facc15);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      font-size: 13px;
      color: #9ca3af;
      margin-bottom: 16px;
    }

    .custom-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 16px;
      text-align: left;
    }

    .custom-item {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #252830;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid rgba(255,255,255,0.08);
    }

    .custom-item input {
      width: 16px;
      height: 16px;
      accent-color: #f59e0b;
    }

    .audio-box {
      background: #252830;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 16px;
      font-size: 12px;
      color: #d1d5db;
    }

    .audio-box input[type="file"] {
      margin-top: 6px;
      width: 100%;
      font-size: 12px;
    }

    .play-btn {
      width: 100%;
      padding: 15px;
      font-size: 18px;
      font-weight: 900;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, #f97316, #ea580c);
      color: #fff;
      cursor: pointer;
      letter-spacing: 1px;
      box-shadow: 0 8px 20px rgba(234, 88, 12, 0.45);
    }

    .play-btn:active { transform: scale(0.98); }

    .controls-hint {
      margin-top: 12px;
      font-size: 11px;
      color: #9ca3af;
      line-height: 1.4;
    }
  </style>
</head>
<body>
  <div id="gameContainer">
    <canvas id="gameCanvas"></canvas>

    <!-- HUD -->
    <div id="hud">
      <div class="hud-top">
        <div class="panel">
          <div class="rank-row">
            <span class="lv-badge" id="lvText">LV. 1</span>
            <span id="rankText">Guerreiro Iniciante</span>
          </div>
          <div class="hearts" id="heartsText">❤️❤️❤️</div>
          <div class="bar-wrap">
            <div class="bar-fill" id="hpFill"></div>
            <div class="bar-text" id="hpText">50 / 50 HP</div>
          </div>
          <div class="bar-wrap" style="margin-bottom:0;">
            <div class="bar-fill" id="xpFill"></div>
            <div class="bar-text" id="xpText">0 / 100 EXP</div>
          </div>
        </div>

        <div id="bossHud" class="panel">
          <div id="bossName">BOSS</div>
          <div id="bossBarWrap"><div id="bossHpFill"></div></div>
        </div>

        <div class="top-right">
          <div class="stats-row">
            <div class="chip">Ouro: <span id="beliText">0</span></div>
            <div class="chip" id="bossTimerChip">Próximo Boss: Branco</div>
            <button class="btn-mini" id="noClimbBtn" type="button">🚫 Subir: ON</button>
            <button class="btn-mini" id="muteBtn" type="button">🔊 Som</button>
          </div>
        </div>
      </div>

      <div id="statusBanner"></div>

      <div class="hud-bottom">
        <div id="touchMoveArea">
          <div id="touchKnob"></div>
        </div>

        <div class="skills-bar">
          <button class="skill-btn active-weapon" id="btnPunch" type="button">👊 Soco<br><small>[Espaço]</small></button>
          <button class="skill-btn" id="btnShot" type="button">🔫 Tiro<br><small>[T] 30</small></button>
          <button class="skill-btn" id="btnAxe" type="button">🪓 Machado<br><small>[G] 22</small></button>
          <button class="skill-btn locked" id="btnMachete" type="button">🗡️ Manchete<br><small>[M] Bloq</small></button>
          <button class="skill-btn locked" id="btnChainsaw" type="button">🪚 Serra<br><small>[V] 30</small></button>
          <button class="skill-btn locked" id="btnLaser" type="button">🔴 Laser<br><small>[E] 20</small></button>
          <button class="skill-btn locked" id="btnHammer" type="button">🔨 Martelo<br><small>[Q] 10</small></button>
          <button class="skill-btn locked" id="btnLightning" type="button">⚡ Raio<br><small>[R] 40</small></button>
          <button class="skill-btn" id="btnEarth" type="button">🪨 Chão<br><small>[F] 30</small></button>
        </div>
      </div>
    </div>

    <!-- QTE Overlay -->
    <div id="qteOverlay">
      <div id="qteTitle">BLOQUEIO DE MOTOSSERRA! CLIQUE RÁPIDO!</div>
      <div id="qteProgress" style="font-weight:800;font-size:16px;">0 / 8</div>
      <button id="qteBtn" type="button">CONTRA-ATACAR!</button>
    </div>

    <!-- Menu Inicial -->
    <div class="modal-overlay" id="startModal">
      <div class="modal-card">
        <h1>A GUERRA DO FIM</h1>
        <p class="subtitle">Ilha das Cinzas • Solo vulcânico cinza, 3 corações, +5 HP/5s e 10 Bosses!</p>

        <div class="custom-grid">
          <label class="custom-item"><input type="checkbox" id="optSuit" checked> Terno</label>
          <label class="custom-item"><input type="checkbox" id="optHat" checked> Chapéu de Cowboy</label>
          <label class="custom-item"><input type="checkbox" id="optMask"> Máscara</label>
          <label class="custom-item"><input type="checkbox" id="optBackpack" checked> Mochila nas costas</label>
          <label class="custom-item"><input type="checkbox" id="optShield" checked> Escudo nas costas (estilo)</label>
          <label class="custom-item"><input type="checkbox" id="optSmile" checked> Rosto :)</label>
        </div>

        <div class="audio-box">
          <div>🎵 Música de fundo opcional (MP3 / WAV / OGG do seu aparelho):</div>
          <input type="file" id="musicInput" accept="audio/*" />
        </div>

        <button class="play-btn" id="startBtn" type="button">JOGAR AGORA</button>

        <div class="controls-hint">
          PC: WASD / Setas para mover • Espaço/Clique: Atacar • T: Tiro (30) • G: Machado • M: Manchete • V: Motosserra • E: Laser • Q: Martelo • R: Raio • F: Pegar o Chão
        </div>
      </div>
    </div>

    <!-- Game Over -->
    <div class="modal-overlay" id="gameOverModal" style="display:none;">
      <div class="modal-card">
        <h1>VOCÊ CAIU EM BATALHA</h1>
        <p class="subtitle" id="gameOverStats">Nível alcançado: 1 • Bosses derrotados: 0</p>
        <button class="play-btn" id="restartBtn" type="button">JOGAR NOVAMENTE</button>
      </div>
    </div>
  </div>

  <audio id="bgMusic" loop></audio>

  <script>
    (function () {
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      // UI refs
      const startModal = document.getElementById('startModal');
      const gameOverModal = document.getElementById('gameOverModal');
      const startBtn = document.getElementById('startBtn');
      const restartBtn = document.getElementById('restartBtn');
      const muteBtn = document.getElementById('muteBtn');
      const noClimbBtn = document.getElementById('noClimbBtn');
      const musicInput = document.getElementById('musicInput');
      const bgMusic = document.getElementById('bgMusic');

      const hpFill = document.getElementById('hpFill');
      const hpText = document.getElementById('hpText');
      const xpFill = document.getElementById('xpFill');
      const xpText = document.getElementById('xpText');
      const lvText = document.getElementById('lvText');
      const rankText = document.getElementById('rankText');
      const heartsText = document.getElementById('heartsText');
      const beliText = document.getElementById('beliText');
      const bossTimerChip = document.getElementById('bossTimerChip');
      const bossHud = document.getElementById('bossHud');
      const bossName = document.getElementById('bossName');
      const bossHpFill = document.getElementById('bossHpFill');
      const statusBanner = document.getElementById('statusBanner');

      const qteOverlay = document.getElementById('qteOverlay');
      const qteTitle = document.getElementById('qteTitle');
      const qteProgress = document.getElementById('qteProgress');
      const qteBtn = document.getElementById('qteBtn');

      // Skill buttons
      const skillBtns = {
        punch: document.getElementById('btnPunch'),
        shot: document.getElementById('btnShot'),
        axe: document.getElementById('btnAxe'),
        machete: document.getElementById('btnMachete'),
        chainsaw: document.getElementById('btnChainsaw'),
        laser: document.getElementById('btnLaser'),
        hammer: document.getElementById('btnHammer'),
        lightning: document.getElementById('btnLightning'),
        earth: document.getElementById('btnEarth')
      };

      // Audio Web API simples para efeitos e som de motosserra
      let audioCtx = null;
      let muted = false;

      function ensureAudio() {
        if (!audioCtx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) audioCtx = new AC();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(() => {});
        }
      }

      function playTone(freq, type, duration, vol = 0.12) {
        if (muted || !audioCtx) return;
        try {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
          gain.gain.setValueAtTime(vol, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + duration);
        } catch (e) {}
      }

      function playChainsawSound() {
        if (muted || !audioCtx) return;
        playTone(95, 'sawtooth', 0.35, 0.18);
        setTimeout(() => playTone(125, 'sawtooth', 0.3, 0.15), 90);
      }

      muteBtn.addEventListener('click', () => {
        muted = !muted;
        muteBtn.textContent = muted ? '🔇 Mudo' : '🔊 Som';
        bgMusic.muted = muted;
      });

      musicInput.addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (file) {
          bgMusic.src = URL.createObjectURL(file);
          bgMusic.play().catch(() => {});
        }
      });

      // Resize canvas
      let W = 900;
      let H = 600;
      function resize() {
        W = canvas.width = window.innerWidth;
        H = canvas.height = window.innerHeight;
      }
      window.addEventListener('resize', resize);
      resize();

      // Definição dos 10 Bosses pós-Branco
      const BOSS_LIST = [
        { id: 1, name: 'Boss 1: Carniceiro da Motosserra', hp: 180, dmg: 39, speed: 1.9, color: '#b91c1c', type: 'chainsaw', grant: 'laser' },
        { id: 2, name: 'Boss 2: Zumbi Veloz do Abismo', hp: 200, dmg: 40, speed: 3.1, color: '#15803d', type: 'zombie', grant: 'hammer' },
        { id: 3, name: 'Boss 3: Colosso do Martelo', hp: 230, dmg: 37, speed: 1.7, color: '#b45309', type: 'normal', grant: 'lightning' },
        { id: 4, name: 'Boss 4: Arquimago do Raio', hp: 250, dmg: 50, speed: 2.0, color: '#4338ca', type: 'normal', grant: 'laser' },
        { id: 5, name: 'Boss 5: Senhor das Cinzas', hp: 280, dmg: 50, speed: 2.1, color: '#9a3412', type: 'normal', grant: 'hammer' },
        { id: 6, name: 'Boss 6: Carrasco de Ferro', hp: 310, dmg: 50, speed: 2.2, color: '#52525b', type: 'chainsaw', grant: 'lightning' },
        { id: 7, name: 'Boss 7: Predador Sombrio', hp: 330, dmg: 30, speed: 3.3, color: '#3f6212', type: 'zombie', grant: 'laser' },
        { id: 8, name: 'Boss 8: A Escuridão', hp: 360, dmg: 40, speed: 1.8, color: '#09090b', type: 'darkness', grant: 'chainsaw' },
        { id: 9, name: 'Boss 9: O Vovô', hp: 380, dmg: 30, speed: 1.3, color: '#d4d4d8', type: 'grandpa', grant: 'lightning' },
        { id: 10, name: 'Boss 10: Imperador Supremo das Cinzas', hp: 480, dmg: 50, speed: 2.4, color: '#7f1d1d', type: 'normal', grant: 'all' }
      ];

      // Estado do jogo
      let running = false;
      let animId = null;
      let lastTime = 0;

      const state = {
        noClimb: true,
        player: {
          x: 450,
          y: 300,
          r: 18,
          hp: 50,
          maxHp: 50,
          hearts: 3,
          lv: 1,
          xp: 0,
          nextXp: 100,
          beli: 0,
          speed: 3.4,
          facingX: 1,
          facingY: 0,
          weapon: 'punch',
          attackTimer: 0,
          invuln: 0,
          skyDropY: 0,
          regenTimer: 0,
          custom: {
            suit: true,
            hat: true,
            mask: false,
            backpack: true,
            shield: true,
            smile: true
          },
          unlocked: {
            punch: true,
            shot: true,
            axe: true,
            machete: false,
            chainsaw: false,
            laser: false,
            hammer: false,
            lightning: false,
            earth: true
          },
          cooldowns: {
            shot: 0,
            laser: 0,
            hammer: 0,
            lightning: 0,
            earth: 0
          }
        },
        enemies: [],
        projectiles: [],
        particles: [],
        smoke: [],
        cracks: [],
        boss: null,
        whiteDefeated: false,
        bossIndex: 0,
        bossSpawnTimer: 0,
        enemySpawnTimer: 0,
        qte: {
          active: false,
          clicks: 0,
          target: 8,
          timer: 0,
          type: ''
        },
        grandpaState: {
          phase: 'walking',
          timer: 0
        },
        bannerTimer: 0
      };

      noClimbBtn.addEventListener('click', () => {
        state.noClimb = !state.noClimb;
        noClimbBtn.textContent = state.noClimb ? '🚫 Subir: ON' : '⬆️ Subir: OFF';
        showBanner(state.noClimb ? 'Bloqueio ativado: você não pode subir!' : 'Subir liberado!', 2);
      });

      function showBanner(msg, duration = 2.6) {
        statusBanner.textContent = msg;
        statusBanner.style.display = 'block';
        state.bannerTimer = duration;
      }

      function updateRank() {
        const lv = state.player.lv;
        let title = 'Guerreiro Iniciante';
        if (lv >= 10) title = 'Lenda das Cinzas';
        else if (lv >= 7) title = 'Mestre Guerreiro';
        else if (lv >= 4) title = 'Guerreiro Veterano';
        else if (lv >= 2) title = 'Guerreiro Aprendiz';
        lvText.textContent = `LV. ${lv}`;
        rankText.textContent = title;
      }

      function syncHud() {
        const p = state.player;
        hpFill.style.width = `${Math.max(0, (p.hp / p.maxHp) * 100)}%`;
        hpText.textContent = `${Math.ceil(p.hp)} / ${p.maxHp} HP`;
        xpFill.style.width = `${Math.min(100, (p.xp / p.nextXp) * 100)}%`;
        xpText.textContent = `${p.xp} / ${p.nextXp} EXP`;
        heartsText.textContent = '❤️'.repeat(Math.max(0, p.hearts)) + '🖤'.repeat(Math.max(0, 3 - p.hearts));
        beliText.textContent = p.beli;
        updateRank();

        Object.keys(skillBtns).forEach((key) => {
          const btn = skillBtns[key];
          btn.classList.toggle('locked', !p.unlocked[key]);
          btn.classList.toggle('active-weapon', p.weapon === key);
        });

        if (state.boss) {
          bossHud.style.display = 'block';
          bossName.textContent = state.boss.name;
          bossHpFill.style.width = `${Math.max(0, (state.boss.hp / state.boss.maxHp) * 100)}%`;
          bossTimerChip.textContent = 'Boss Ativo!';
        } else {
          bossHud.style.display = 'none';
          if (!state.whiteDefeated) {
            bossTimerChip.textContent = 'Derrote o Branco!';
          } else if (state.bossIndex < BOSS_LIST.length) {
            bossTimerChip.textContent = `Boss em: ${Math.ceil(state.bossSpawnTimer)}s`;
          } else {
            bossTimerChip.textContent = 'Todos Bosses Vencidos!';
          }
        }
      }

      function generateEnvironment() {
        state.smoke = [];
        state.cracks = [];
        for (let i = 0; i < 45; i++) {
          state.smoke.push({
            x: Math.random() * W,
            y: Math.random() * H,
            r: 14 + Math.random() * 26,
            vy: -0.25 - Math.random() * 0.45,
            vx: (Math.random() - 0.5) * 0.3,
            alpha: 0.08 + Math.random() * 0.14
          });
        }
        for (let i = 0; i < 24; i++) {
          state.cracks.push({
            x: Math.random() * W,
            y: Math.random() * H,
            len: 25 + Math.random() * 55,
            ang: Math.random() * Math.PI * 2
          });
        }
      }

      function spawnParticles(x, y, color, count = 12, speed = 3.5) {
        for (let i = 0; i < count; i++) {
          const ang = Math.random() * Math.PI * 2;
          const spd = 0.8 + Math.random() * speed;
          state.particles.push({
            x, y,
            vx: Math.cos(ang) * spd,
            vy: Math.sin(ang) * spd,
            life: 0.35 + Math.random() * 0.35,
            maxLife: 0.7,
            color,
            r: 2 + Math.random() * 3.5
          });
        }
      }

      function spawnEnemy(forceKind = null) {
        const edge = Math.floor(Math.random() * 4);
        let x = 40, y = 40;
        if (edge === 0) { x = Math.random() * W; y = 25; }
        if (edge === 1) { x = W - 25; y = Math.random() * H; }
        if (edge === 2) { x = Math.random() * W; y = H - 25; }
        if (edge === 3) { x = 25; y = Math.random() * H; }

        let kind = forceKind;
        if (!kind) {
          const r = Math.random();
          if (r < 0.42) kind = 'blue';
          else if (r < 0.72) kind = 'red';
          else if (r < 0.88) kind = 'brown';
          else kind = 'white';
        }

        const templates = {
          blue: { name: 'Azul', color: '#2563eb', hp: 35, dmg: 10, speed: 1.6, r: 16, xp: 25, beli: 15 },
          red: { name: 'Vermelho', color: '#dc2626', hp: 55, dmg: 25, speed: 1.8, r: 18, xp: 45, beli: 30 },
          brown: { name: 'Bixo Marrom', color: '#78350f', hp: 45, dmg: 10, speed: 2.0, r: 16, xp: 35, beli: 25 },
          white: { name: 'Branco', color: '#f8fafc', hp: 110, dmg: 40, speed: 1.65, r: 22, xp: 100, beli: 80 }
        };

        const t = templates[kind];
        state.enemies.push({
          kind,
          name: t.name,
          color: t.color,
          x, y,
          r: t.r,
          hp: t.hp,
          maxHp: t.hp,
          dmg: t.dmg,
          baseSpeed: t.speed,
          xp: t.xp,
          beli: t.beli,
          stunTimer: 0,
          vx: 0,
          vy: 0
        });
      }

      function clearNonWhiteEnemiesOnBossSpawn() {
        state.enemies = state.enemies.filter((e) => {
          if (e.kind === 'white') return true;
          spawnParticles(e.x, e.y, '#9ca3af', 14, 3);
          return false;
        });
      }

      function spawnNextBoss() {
        if (state.bossIndex >= BOSS_LIST.length) return;
        const def = BOSS_LIST[state.bossIndex];
        clearNonWhiteEnemiesOnBossSpawn();

        state.boss = {
          ...def,
          x: W / 2,
          y: 85,
          r: 28,
          maxHp: def.hp,
          stunTimer: 0,
          vx: 0,
          vy: 0,
          jumpCooldown: 3.5
        };

        if (def.type === 'chainsaw') {
          state.player.unlocked.machete = true;
          state.player.weapon = 'machete';
          playChainsawSound();
          showBanner('Motosserra chegou! Manchete equipada para bloquear!', 3.5);
        } else if (def.type === 'darkness') {
          showBanner('A ESCURIDÃO caiu! Use sua Lanterna Lumina!', 3.5);
        } else if (def.type === 'grandpa') {
          state.grandpaState = { phase: 'walking', timer: 0 };
          showBanner('O VOVÔ acordou! Não se mexa nem ataque enquanto ele anda!', 4);
        } else {
          showBanner(`${def.name} entrou na arena!`, 3);
        }
      }

      function gainXpAndBeli(xp, beli) {
        const p = state.player;
        p.xp += xp;
        p.beli += beli;
        while (p.xp >= p.nextXp) {
          p.xp -= p.nextXp;
          p.lv++;
          p.nextXp = Math.round(p.nextXp * 1.35);
          p.hp = p.maxHp;
          spawnParticles(p.x, p.y, '#facc15', 22, 4);
          showBanner(`Subiu para Nível ${p.lv}! Vida restaurada!`);
        }
      }

      function damagePlayer(amount) {
        const p = state.player;
        if (p.invuln > 0 || p.skyDropY > 0) return;
        p.hp = Math.max(0, p.hp - amount);
        p.invuln = 0.7;
        playTone(140, 'square', 0.18, 0.15);
        spawnParticles(p.x, p.y, '#ef4444', 10, 3);

        if (p.hp <= 0) {
          p.hearts--;
          if (p.hearts > 0) {
            p.hp = p.maxHp;
            p.skyDropY = 340;
            p.invuln = 2.0;
            playTone(320, 'triangle', 0.35, 0.16);
            showBanner(`Você perdeu 1 coração! Caindo do céu (${p.hearts} restantes)...`, 2.5);
          } else {
            endGame();
          }
        }
      }

      function startQte(type, clicksNeeded = 8, label = 'BLOQUEIO! CLIQUE RÁPIDO!') {
        state.qte.active = true;
        state.qte.type = type;
        state.qte.clicks = 0;
        state.qte.target = clicksNeeded;
        state.qte.timer = 4.2;
        qteTitle.textContent = label;
        qteProgress.textContent = `0 / ${clicksNeeded}`;
        qteOverlay.style.display = 'flex';
      }

      qteBtn.addEventListener('click', () => {
        if (!state.qte.active) return;
        state.qte.clicks++;
        playTone(260 + state.qte.clicks * 35, 'sawtooth', 0.08, 0.14);
        spawnParticles(state.player.x, state.player.y, '#facc15', 8, 4);
        qteProgress.textContent = `${state.qte.clicks} / ${state.qte.target}`;

        if (state.qte.clicks >= state.qte.target) {
          state.qte.active = false;
          qteOverlay.style.display = 'none';
          if (state.boss) {
            state.boss.hp -= 55;
            state.boss.stunTimer = 1.4;
            spawnParticles(state.boss.x, state.boss.y, '#f97316', 24, 5);
            showBanner('Contra-ataque perfeito! -55 HP no Boss!', 2.2);
            checkBossDefeated();
          }
        }
      });

      function checkBossDefeated() {
        const b = state.boss;
        if (!b || b.hp > 0) return;
        spawnParticles(b.x, b.y, '#facc15', 35, 5);
        gainXpAndBeli(180, 150);

        if (b.grant === 'laser') state.player.unlocked.laser = true;
        if (b.grant === 'hammer') state.player.unlocked.hammer = true;
        if (b.grant === 'lightning') state.player.unlocked.lightning = true;
        if (b.grant === 'chainsaw') state.player.unlocked.chainsaw = true;
        if (b.grant === 'all') {
          state.player.unlocked.laser = true;
          state.player.unlocked.hammer = true;
          state.player.unlocked.lightning = true;
          state.player.unlocked.chainsaw = true;
        }

        showBanner(`${b.name} derrotado! Próximo Boss em 40s!`, 3.5);
        state.boss = null;
        state.bossIndex++;
        state.bossSpawnTimer = 40;
      }

      function meleeAttack() {
        const p = state.player;
        if (p.attackTimer > 0 || state.qte.active) return;
        p.attackTimer = 0.28;
        playTone(210, 'triangle', 0.12, 0.12);

        const dmgMap = { punch: 15, axe: 22, machete: 25, chainsaw: 30 };
        const dmg = dmgMap[p.weapon] || 15;
        const reach = p.weapon === 'chainsaw' ? 76 : 64;

        if (state.boss && state.boss.type === 'grandpa' && state.grandpaState.phase !== 'sleeping') {
          p.hp = 0;
          damagePlayer(999);
          showBanner('Você atacou O Vovô acordado! Hit Kill!', 3);
          return;
        }

        for (let i = state.enemies.length - 1; i >= 0; i--) {
          const e = state.enemies[i];
          const d = Math.hypot(e.x - p.x, e.y - p.y);
          if (d <= reach + e.r) {
            e.hp -= dmg;
            const ang = Math.atan2(e.y - p.y, e.x - p.x);
            e.vx = Math.cos(ang) * 7;
            e.vy = Math.sin(ang) * 7;
            e.stunTimer = 0.45;
            spawnParticles(e.x, e.y, '#fbbf24', 10, 3);

            if (e.hp <= 0) {
              spawnParticles(e.x, e.y, e.color, 18, 4);
              gainXpAndBeli(e.xp, e.beli);
              if (e.kind === 'white' && !state.whiteDefeated) {
                state.whiteDefeated = true;
                state.bossSpawnTimer = 40;
                showBanner('Branco derrotado! Primeiro Boss em 40 segundos!', 3.5);
              }
              state.enemies.splice(i, 1);
            }
          }
        }

        if (state.boss) {
          const b = state.boss;
          const d = Math.hypot(b.x - p.x, b.y - p.y);
          if (d <= reach + b.r) {
            b.hp -= dmg;
            const ang = Math.atan2(b.y - p.y, b.x - p.x);

            if (p.weapon === 'machete' && b.type === 'chainsaw') {
              b.vx = Math.cos(ang) * 9;
              b.vy = Math.sin(ang) * 9;
              b.stunTimer = 0.6;
              p.x -= Math.cos(ang) * 26;
              p.y -= Math.sin(ang) * 26;
              playChainsawSound();
              spawnParticles((p.x + b.x) / 2, (p.y + b.y) / 2, '#fef08a', 26, 6);
            } else {
              b.vx = Math.cos(ang) * 5;
              b.vy = Math.sin(ang) * 5;
              b.stunTimer = 0.35;
              spawnParticles(b.x, b.y, '#f97316', 12, 3.5);
            }
            checkBossDefeated();
          }
        }
      }

      function castPower(type) {
        const p = state.player;
        if (!p.unlocked[type] || state.qte.active) return;

        if (['punch', 'axe', 'machete', 'chainsaw'].includes(type)) {
          p.weapon = type;
          meleeAttack();
          return;
        }

        if (p.cooldowns[type] > 0) return;

        if (state.boss && state.boss.type === 'grandpa' && state.grandpaState.phase !== 'sleeping') {
          damagePlayer(999);
          showBanner('Você atacou O Vovô acordado! Hit Kill!', 3);
          return;
        }

        const spec = {
          shot: { dmg: 30, color: '#fde047', speed: 12, r: 7, cd: 0.65 },
          laser: { dmg: 20, color: '#ef4444', speed: 11, r: 8, cd: 1.4 },
          hammer: { dmg: 10, color: '#f59e0b', speed: 8, r: 13, cd: 1.1 },
          lightning: { dmg: 40, color: '#38bdf8', speed: 13, r: 11, cd: 2.4 },
          earth: { dmg: 30, color: '#78716c', speed: 7.5, r: 16, cd: 2.0 }
        }[type];

        if (!spec) return;
        p.cooldowns[type] = spec.cd;
        playTone(type === 'shot' ? 390 : (type === 'lightning' ? 520 : 280), 'sawtooth', 0.18, 0.14);

        state.projectiles.push({
          x: p.x + p.facingX * 22,
          y: p.y + p.facingY * 22,
          vx: p.facingX * spec.speed,
          vy: p.facingY * spec.speed,
          dmg: spec.dmg,
          color: spec.color,
          r: spec.r,
          life: 1.5
        });
      }

      // Controles Teclado e Touch
      const keys = {};
      window.addEventListener('keydown', (e) => {
        const k = e.key.toLowerCase();
        keys[k] = true;
        if (!running) return;
        if (k === ' ') { e.preventDefault(); meleeAttack(); }
        if (k === 't') castPower('shot');
        if (k === 'g') castPower('axe');
        if (k === 'm') castPower('machete');
        if (k === 'v') castPower('chainsaw');
        if (k === 'e') castPower('laser');
        if (k === 'q') castPower('hammer');
        if (k === 'r') castPower('lightning');
        if (k === 'f') castPower('earth');
      });
      window.addEventListener('keyup', (e) => { keys[e.key.toLowerCase()] = false; });

      canvas.addEventListener('pointerdown', (e) => {
        if (!running || state.qte.active) return;
        const rect = canvas.getBoundingClientRect();
        const tx = e.clientX - rect.left;
        const ty = e.clientY - rect.top;
        const ang = Math.atan2(ty - state.player.y, tx - state.player.x);
        state.player.facingX = Math.cos(ang);
        state.player.facingY = Math.sin(ang);
        meleeAttack();
      });

      Object.entries(skillBtns).forEach(([key, btn]) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          castPower(key);
        });
      });

      // Joystick Touch
      const touchArea = document.getElementById('touchMoveArea');
      const touchKnob = document.getElementById('touchKnob');
      let joyVec = { x: 0, y: 0 };
      let joyActive = false;

      function handleJoy(clientX, clientY) {
        const rect = touchArea.getBoundingClientRect();
        const cx = rect.left + rect.width / 2;
        const cy = rect.top + rect.height / 2;
        let dx = clientX - cx;
        let dy = clientY - cy;
        const maxR = rect.width * 0.42;
        const dist = Math.hypot(dx, dy);
        if (dist > maxR) {
          dx = (dx / dist) * maxR;
          dy = (dy / dist) * maxR;
        }
        touchKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
        joyVec.x = dx / maxR;
        joyVec.y = dy / maxR;
      }

      touchArea.addEventListener('pointerdown', (e) => {
        e.stopPropagation();
        joyActive = true;
        handleJoy(e.clientX, e.clientY);
      });
      window.addEventListener('pointermove', (e) => {
        if (joyActive) handleJoy(e.clientX, e.clientY);
      });
      window.addEventListener('pointerup', () => {
        joyActive = false;
        joyVec = { x: 0, y: 0 };
        touchKnob.style.transform = 'translate(-50%, -50%)';
      });

      // Loop Principal
      function update(dt) {
        const p = state.player;

        if (state.bannerTimer > 0) {
          state.bannerTimer -= dt;
          if (state.bannerTimer <= 0) statusBanner.style.display = 'none';
        }

        state.smoke.forEach((s) => {
          s.x += s.vx;
          s.y += s.vy;
          if (s.y < -30) { s.y = H + 30; s.x = Math.random() * W; }
        });

        if (state.qte.active) {
          state.qte.timer -= dt;
          if (state.qte.timer <= 0) {
            state.qte.active = false;
            qteOverlay.style.display = 'none';
            if (state.boss) damagePlayer(state.boss.dmg);
          }
          return;
        }

        p.regenTimer += dt;
        if (p.regenTimer >= 5) {
          p.regenTimer = 0;
          if (p.hp < p.maxHp) {
            p.hp = Math.min(p.maxHp, p.hp + 5);
            spawnParticles(p.x, p.y, '#22c55e', 8, 2.2);
          }
        }

        if (p.attackTimer > 0) p.attackTimer -= dt;
        if (p.invuln > 0) p.invuln -= dt;
        if (p.skyDropY > 0) {
          p.skyDropY = Math.max(0, p.skyDropY - 520 * dt);
          if (p.skyDropY === 0) {
            spawnParticles(p.x, p.y, '#e5e7eb', 20, 4);
          }
        }

        Object.keys(p.cooldowns).forEach((k) => {
          if (p.cooldowns[k] > 0) p.cooldowns[k] = Math.max(0, p.cooldowns[k] - dt);
        });

        let mx = joyVec.x;
        let my = joyVec.y;
        if (keys['w'] || keys['arrowup']) my -= 1;
        if (keys['s'] || keys['arrowdown']) my += 1;
        if (keys['a'] || keys['arrowleft']) mx -= 1;
        if (keys['d'] || keys['arrowright']) mx += 1;

        if (state.noClimb && my < 0) {
          my = 0;
        }

        const mag = Math.hypot(mx, my);
        if (mag > 0.05) {
          mx /= Math.max(1, mag);
          my /= Math.max(1, mag);

          if (state.boss && state.boss.type === 'grandpa' && state.grandpaState.phase !== 'sleeping') {
            damagePlayer(30);
          } else {
            p.facingX = mx;
            p.facingY = my;
            p.x = Math.max(24, Math.min(W - 24, p.x + mx * p.speed));
            p.y = Math.max(24, Math.min(H - 24, p.y + my * p.speed));
          }
        }

        state.enemySpawnTimer -= dt;
        if (state.enemySpawnTimer <= 0 && state.enemies.length < 7) {
          state.enemySpawnTimer = 3.2;
          if (state.boss) {
            spawnEnemy('white');
          } else {
            spawnEnemy();
          }
        }

        if (state.whiteDefeated && !state.boss && state.bossIndex < BOSS_LIST.length) {
          state.bossSpawnTimer -= dt;
          if (state.bossSpawnTimer <= 0) {
            spawnNextBoss();
          }
        }

        const hasBrownBuff = state.enemies.some((e) => e.kind === 'brown');
        const speedMult = hasBrownBuff ? 1.45 : 1.0;

        state.enemies.forEach((e) => {
          if (e.stunTimer > 0) {
            e.stunTimer -= dt;
            e.x += e.vx;
            e.y += e.vy;
            e.vx *= 0.85;
            e.vy *= 0.85;
            return;
          }

          const ang = Math.atan2(p.y - e.y, p.x - e.x);
          const spd = e.baseSpeed * speedMult;
          e.x += Math.cos(ang) * spd;
          e.y += Math.sin(ang) * spd;

          if (Math.hypot(p.x - e.x, p.y - e.y) <= p.r + e.r) {
            damagePlayer(e.dmg);
            e.vx = -Math.cos(ang) * 7.5;
            e.vy = -Math.sin(ang) * 7.5;
            e.stunTimer = 0.55;
          }
        });

        if (state.boss) {
          const b = state.boss;
          if (b.stunTimer > 0) {
            b.stunTimer -= dt;
            b.x += b.vx;
            b.y += b.vy;
            b.vx *= 0.85;
            b.vy *= 0.85;
          } else if (b.type === 'grandpa') {
            state.grandpaState.timer += dt;
            if (state.grandpaState.phase === 'walking') {
              const ang = Math.atan2(H / 2 - b.y, W / 2 - b.x);
              b.x += Math.cos(ang) * 1.4;
              b.y += Math.sin(ang) * 1.4;
              if (Math.hypot(W / 2 - b.x, H / 2 - b.y) < 12) {
                state.grandpaState.phase = 'sleeping';
                state.grandpaState.timer = 0;
                showBanner('O Vovô dormiu no meio! Ataque agora!', 2.5);
              }
            } else if (state.grandpaState.phase === 'sleeping') {
              if (state.grandpaState.timer >= 5.5) {
                state.grandpaState.phase = 'awake';
                state.grandpaState.timer = 0;
                showBanner('O Vovô acordou! PARE DE SE MEXER!', 2.5);
              }
            } else if (state.grandpaState.phase === 'awake') {
              if (state.grandpaState.timer >= 3.5) {
                state.grandpaState.phase = 'walking';
                state.grandpaState.timer = 0;
              }
            }
          } else {
            const ang = Math.atan2(p.y - b.y, p.x - b.x);
            let spd = b.speed * speedMult;

            if (b.type === 'zombie') {
              b.jumpCooldown -= dt;
              if (b.jumpCooldown <= 0) {
                b.jumpCooldown = 4.5;
                b.x += Math.cos(ang) * 110;
                b.y += Math.sin(ang) * 110;
                startQte('zombie', 7, 'SALTO DO ZUMBI! CLIQUE RÁPIDO!');
                return;
              }
            }

            b.x += Math.cos(ang) * spd;
            b.y += Math.sin(ang) * spd;

            if (Math.hypot(p.x - b.x, p.y - b.y) <= p.r + b.r) {
              if (b.type === 'chainsaw' && p.weapon === 'machete') {
                playChainsawSound();
                startQte('chainsaw', 8, 'BLOQUEIO DE MOTOSSERRA! CLIQUE RÁPIDO!');
              } else {
                damagePlayer(b.dmg);
              }
              b.vx = -Math.cos(ang) * 8;
              b.vy = -Math.sin(ang) * 8;
              b.stunTimer = 0.6;
            }
          }
        }

        for (let i = state.projectiles.length - 1; i >= 0; i--) {
          const pr = state.projectiles[i];
          pr.x += pr.vx;
          pr.y += pr.vy;
          pr.life -= dt;

          let hit = false;
          for (let j = state.enemies.length - 1; j >= 0; j--) {
            const e = state.enemies[j];
            if (Math.hypot(pr.x - e.x, pr.y - e.y) <= pr.r + e.r) {
              e.hp -= pr.dmg;
              e.stunTimer = 0.35;
              spawnParticles(e.x, e.y, pr.color, 12, 3);
              if (e.hp <= 0) {
                gainXpAndBeli(e.xp, e.beli);
                if (e.kind === 'white' && !state.whiteDefeated) {
                  state.whiteDefeated = true;
                  state.bossSpawnTimer = 40;
                  showBanner('Branco derrotado! Primeiro Boss em 40 segundos!', 3.5);
                }
                state.enemies.splice(j, 1);
              }
              hit = true;
              break;
            }
          }

          if (!hit && state.boss && Math.hypot(pr.x - state.boss.x, pr.y - state.boss.y) <= pr.r + state.boss.r) {
            state.boss.hp -= pr.dmg;
            spawnParticles(state.boss.x, state.boss.y, pr.color, 14, 3.5);
            checkBossDefeated();
            hit = true;
          }

          if (hit || pr.life <= 0) state.projectiles.splice(i, 1);
        }

        for (let i = state.particles.length - 1; i >= 0; i--) {
          const pt = state.particles[i];
          pt.x += pt.vx;
          pt.y += pt.vy;
          pt.life -= dt;
          if (pt.life <= 0) state.particles.splice(i, 1);
        }
      }

      function drawPlayer(p) {
        const drawY = p.y - p.skyDropY;

        if (p.skyDropY > 0) {
          ctx.fillStyle = 'rgba(0,0,0,0.45)';
          ctx.beginPath();
          ctx.ellipse(p.x, p.y + 14, 16, 7, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.save();
        ctx.translate(p.x, drawY);
        if (p.invuln > 0 && Math.floor(p.invuln * 14) % 2 === 0) ctx.globalAlpha = 0.5;

        if (p.custom.shield) {
          ctx.fillStyle = '#94a3b8';
          ctx.strokeStyle = '#334155';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(-p.facingX * 10, -p.facingY * 10, 12, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        }

        if (p.custom.backpack) {
          ctx.fillStyle = '#b45309';
          ctx.fillRect(-p.facingX * 12 - 6, -p.facingY * 12 - 6, 12, 12);
        }

        ctx.fillStyle = p.custom.suit ? '#18181b' : '#3b82f6';
        ctx.beginPath();
        ctx.arc(0, 0, p.r, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = '#e5e7eb';
        ctx.stroke();

        if (p.custom.suit) {
          ctx.fillStyle = '#dc2626';
          ctx.fillRect(-2, -2, 4, 11);
        }

        if (p.custom.mask) {
          ctx.fillStyle = '#111827';
          ctx.fillRect(-10, -3, 20, 9);
        }

        if (p.custom.smile) {
          ctx.fillStyle = '#fff';
          ctx.fillRect(-6, -7, 3, 3);
          ctx.fillRect(3, -7, 3, 3);
          ctx.strokeStyle = '#fff';
          ctx.lineWidth = 1.8;
          ctx.beginPath();
          ctx.arc(0, -1, 6, 0.15 * Math.PI, 0.85 * Math.PI);
          ctx.stroke();
        }

        if (p.custom.hat) {
          ctx.fillStyle = '#92400e';
          ctx.beginPath();
          ctx.ellipse(0, -14, 17, 5, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillRect(-9, -22, 18, 9);
        }

        const ang = Math.atan2(p.facingY, p.facingX);
        ctx.rotate(ang);
        if (p.attackTimer > 0) ctx.rotate(0.55);

        if (p.weapon === 'axe') {
          ctx.fillStyle = '#78350f';
          ctx.fillRect(12, -2, 22, 4);
          ctx.fillStyle = '#cbd5e1';
          ctx.fillRect(28, -9, 8, 14);
        } else if (p.weapon === 'machete') {
          ctx.fillStyle = '#e2e8f0';
          ctx.fillRect(14, -3, 28, 6);
        } else if (p.weapon === 'chainsaw') {
          ctx.fillStyle = '#ea580c';
          ctx.fillRect(12, -6, 14, 12);
          ctx.fillStyle = '#94a3b8';
          ctx.fillRect(26, -4, 22, 8);
        }

        ctx.restore();
      }

      function render() {
        ctx.fillStyle = '#3f4248';
        ctx.fillRect(0, 0, W, H);

        ctx.strokeStyle = 'rgba(20, 22, 25, 0.45)';
        ctx.lineWidth = 2;
        state.cracks.forEach((c) => {
          ctx.beginPath();
          ctx.moveTo(c.x, c.y);
          ctx.lineTo(c.x + Math.cos(c.ang) * c.len, c.y + Math.sin(c.ang) * c.len);
          ctx.stroke();
        });

        if (state.boss) {
          ctx.save();
          ctx.strokeStyle = 'rgba(239, 68, 68, 0.85)';
          ctx.lineWidth = 14;
          ctx.shadowColor = '#ef4444';
          ctx.shadowBlur = 24;
          ctx.strokeRect(7, 7, W - 14, H - 14);
          ctx.restore();
        }

        state.enemies.forEach((e) => {
          ctx.fillStyle = e.color;
          ctx.beginPath();
          ctx.arc(e.x, e.y, e.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#111';
          ctx.lineWidth = 2;
          ctx.stroke();

          ctx.fillStyle = '#111';
          ctx.fillRect(e.x - 16, e.y - e.r - 10, 32, 4);
          ctx.fillStyle = '#22c55e';
          ctx.fillRect(e.x - 16, e.y - e.r - 10, 32 * (e.hp / e.maxHp), 4);
        });

        if (state.boss) {
          const b = state.boss;
          ctx.fillStyle = b.color;
          ctx.beginPath();
          ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#facc15';
          ctx.lineWidth = 3;
          ctx.stroke();

          if (b.type === 'grandpa') {
            ctx.fillStyle = '#fff';
            ctx.font = 'bold 12px sans-serif';
            ctx.textAlign = 'center';
            const tag = state.grandpaState.phase === 'sleeping' ? '💤 DORMINDO' : '👁️ ACORDADO';
            ctx.fillText(tag, b.x, b.y - b.r - 8);
          }
        }

        drawPlayer(state.player);

        state.projectiles.forEach((pr) => {
          ctx.fillStyle = pr.color;
          ctx.beginPath();
          ctx.arc(pr.x, pr.y, pr.r, 0, Math.PI * 2);
          ctx.fill();
        });

        state.particles.forEach((pt) => {
          ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
          ctx.fillStyle = pt.color;
          ctx.beginPath();
          ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.globalAlpha = 1;
        });

        state.smoke.forEach((s) => {
          ctx.fillStyle = `rgba(210, 214, 220, ${s.alpha})`;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        });

        if (state.boss && state.boss.type === 'darkness') {
          ctx.save();
          ctx.fillStyle = 'rgba(0, 0, 0, 0.94)';
          ctx.beginPath();
          ctx.rect(0, 0, W, H);
          ctx.arc(state.player.x, state.player.y, 145, 0, Math.PI * 2, true);
          ctx.fill();
          ctx.restore();
        }
      }

      function loop(ts) {
        if (!running) return;
        const dt = Math.min(0.05, (ts - lastTime) / 1000 || 0.016);
        lastTime = ts;
        update(dt);
        render();
        syncHud();
        animId = requestAnimationFrame(loop);
      }

      function startGame() {
        ensureAudio();
        if (animId) cancelAnimationFrame(animId);

        const p = state.player;
        p.custom.suit = document.getElementById('optSuit').checked;
        p.custom.hat = document.getElementById('optHat').checked;
        p.custom.mask = document.getElementById('optMask').checked;
        p.custom.backpack = document.getElementById('optBackpack').checked;
        p.custom.shield = document.getElementById('optShield').checked;
        p.custom.smile = document.getElementById('optSmile').checked;

        p.x = W / 2;
        p.y = H / 2;
        p.hp = 50;
        p.maxHp = 50;
        p.hearts = 3;
        p.lv = 1;
        p.xp = 0;
        p.nextXp = 100;
        p.beli = 0;
        p.weapon = 'punch';
        p.invuln = 0;
        p.skyDropY = 0;
        p.regenTimer = 0;
        state.noClimb = true;
        noClimbBtn.textContent = '🚫 Subir: ON';
        p.unlocked = {
          punch: true,
          shot: true,
          axe: true,
          machete: false,
          chainsaw: false,
          laser: false,
          hammer: false,
          lightning: false,
          earth: true
        };

        state.enemies = [];
        state.projectiles = [];
        state.particles = [];
        state.boss = null;
        state.whiteDefeated = false;
        state.bossIndex = 0;
        state.bossSpawnTimer = 40;
        state.enemySpawnTimer = 1.5;
        state.qte.active = false;
        qteOverlay.style.display = 'none';

        generateEnvironment();
        spawnEnemy('blue');
        spawnEnemy('red');
        spawnEnemy('brown');
        spawnEnemy('white');

        startModal.style.display = 'none';
        gameOverModal.style.display = 'none';
        running = true;
        lastTime = performance.now();
        syncHud();
        animId = requestAnimationFrame(loop);
      }

      function endGame() {
        running = false;
        if (animId) cancelAnimationFrame(animId);
        document.getElementById('gameOverStats').textContent =
          `Nível alcançado: ${state.player.lv} • Bosses derrotados: ${state.bossIndex}`;
        gameOverModal.style.display = 'flex';
      }

      startBtn.addEventListener('click', startGame);
      restartBtn.addEventListener('click', startGame);
    })();
  </script>
</body>
</html>
