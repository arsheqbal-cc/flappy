<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hand Flappy Bird</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Orbitron:wght@400;700;900&display=swap');

  :root {
    --neon-yellow: #FFE600;
    --neon-cyan: #00F5FF;
    --neon-pink: #FF2D78;
    --neon-green: #39FF14;
    --dark-bg: #050810;
    --pipe-color: #1AFF8C;
    --pipe-glow: #00FF66;
    --bird-color: #FFE600;
    --grid-color: rgba(0, 245, 255, 0.04);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--dark-bg);
    font-family: 'Press Start 2P', monospace;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    overflow: hidden;
    color: white;
  }

  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(var(--grid-color) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid-color) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  #app {
    position: relative;
    display: flex;
    gap: 20px;
    align-items: flex-start;
    z-index: 1;
  }

  #gameCanvas {
    border: 2px solid var(--neon-cyan);
    border-radius: 4px;
    box-shadow:
      0 0 20px var(--neon-cyan),
      0 0 60px rgba(0, 245, 255, 0.2),
      inset 0 0 30px rgba(0, 245, 255, 0.05);
    display: block;
    cursor: none;
  }

  #camPanel {
    display: flex;
    flex-direction: column;
    gap: 12px;
    align-items: center;
  }

  #camLabel {
    font-size: 8px;
    color: var(--neon-cyan);
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  #camContainer {
    position: relative;
    width: 220px;
    height: 165px;
    border: 1px solid var(--neon-cyan);
    border-radius: 4px;
    overflow: hidden;
    box-shadow: 0 0 15px rgba(0,245,255,0.3);
  }

  #webcam {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transform: scaleX(-1);
    opacity: 0.85;
  }

  #handCanvas {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    transform: scaleX(-1);
  }

  .panel-stat {
    width: 220px;
    background: rgba(0,245,255,0.04);
    border: 1px solid rgba(0,245,255,0.2);
    border-radius: 4px;
    padding: 10px 14px;
    font-size: 7px;
    color: rgba(255,255,255,0.5);
    letter-spacing: 1px;
    line-height: 2.2;
  }

  .stat-val {
    color: var(--neon-green);
    float: right;
  }

  #statusDot {
    display: inline-block;
    width: 8px; height: 8px;
    border-radius: 50%;
    background: #ff4444;
    box-shadow: 0 0 8px #ff4444;
    margin-right: 6px;
    vertical-align: middle;
    transition: all 0.3s;
  }
  #statusDot.active {
    background: var(--neon-green);
    box-shadow: 0 0 8px var(--neon-green);
  }

  #overlay {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(5, 8, 16, 0.88);
    backdrop-filter: blur(4px);
    z-index: 10;
    gap: 20px;
    pointer-events: none;
  }

  #overlay.hidden { display: none; }

  .overlay-title {
    font-family: 'Orbitron', monospace;
    font-size: 28px;
    font-weight: 900;
    color: var(--neon-yellow);
    text-shadow: 0 0 20px var(--neon-yellow), 0 0 50px rgba(255,230,0,0.4);
    letter-spacing: 4px;
    text-align: center;
    line-height: 1.4;
  }

  .overlay-sub {
    font-size: 8px;
    color: var(--neon-cyan);
    letter-spacing: 3px;
    text-align: center;
    line-height: 2.5;
    opacity: 0.9;
  }

  .score-display {
    font-family: 'Orbitron', monospace;
    font-size: 48px;
    font-weight: 900;
    color: white;
    text-shadow: 0 0 30px var(--neon-pink), 0 0 60px rgba(255,45,120,0.3);
  }

  .best-label {
    font-size: 8px;
    color: var(--neon-pink);
    letter-spacing: 2px;
  }

  .start-btn {
    font-family: 'Press Start 2P', monospace;
    font-size: 10px;
    color: var(--dark-bg);
    background: var(--neon-yellow);
    border: none;
    padding: 14px 28px;
    cursor: pointer;
    letter-spacing: 2px;
    transition: all 0.2s;
    box-shadow: 0 0 20px var(--neon-yellow);
    pointer-events: all;
    margin-top: 8px;
  }
  .start-btn:hover {
    background: white;
    box-shadow: 0 0 30px white;
    transform: scale(1.05);
  }

  #scoreHud {
    position: absolute;
    top: 16px;
    left: 0; right: 0;
    display: flex;
    justify-content: center;
    gap: 40px;
    z-index: 5;
    pointer-events: none;
  }

  .hud-item {
    text-align: center;
    font-size: 8px;
    color: rgba(255,255,255,0.5);
    letter-spacing: 1px;
  }

  .hud-val {
    font-family: 'Orbitron', monospace;
    font-size: 26px;
    color: white;
    text-shadow: 0 0 15px rgba(255,255,255,0.5);
    display: block;
    margin-top: 4px;
  }

  #gesture-hint {
    font-size: 7px;
    color: rgba(255,230,0,0.7);
    text-align: center;
    letter-spacing: 1px;
    line-height: 2;
  }
</style>
</head>
<body>

<div id="app">
  <div style="position:relative; width:400px; height:600px;">
    <canvas id="gameCanvas" width="400" height="600"></canvas>

    <div id="scoreHud">
      <div class="hud-item">SCORE <span class="hud-val" id="scoreVal">0</span></div>
      <div class="hud-item">BEST <span class="hud-val" id="bestVal">0</span></div>
    </div>

    <div id="overlay">
      <div class="overlay-title" id="overlayTitle">HAND<br>FLAPPY</div>
      <div class="overlay-sub" id="overlaySub">
        RAISE HAND UP → BIRD FLIES UP<br>
        LOWER HAND → BIRD DROPS<br>
        PINCH FINGERS → BOOST FLAP
      </div>
      <div class="score-display" id="overlayScore" style="display:none">0</div>
      <div class="best-label" id="overlayBest" style="display:none"></div>
      <button class="start-btn" id="startBtn" onclick="startGame()">START GAME</button>
    </div>
  </div>

  <div id="camPanel">
    <div id="camLabel"><span id="statusDot"></span>HAND TRACKING</div>
    <div id="camContainer">
      <video id="webcam" autoplay playsinline muted></video>
      <canvas id="handCanvas"></canvas>
    </div>
    <div class="panel-stat">
      HAND Y POS<span class="stat-val" id="statHandY">—</span><br>
      PINCH DIST<span class="stat-val" id="statPinch">—</span><br>
      GESTURE<span class="stat-val" id="statGesture">—</span><br>
      BIRD VEL<span class="stat-val" id="statVel">—</span>
    </div>
    <div id="gesture-hint">
      ✋ OPEN HAND → GLIDE<br>
      👌 PINCH → FLAP BOOST<br>
      🤚 RAISE HIGH → FLY UP
    </div>
  </div>
</div>

<!-- MediaPipe -->
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/control_utils/control_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

<script>
// ─── GAME CONFIG ────────────────────────────────────────────────
const CFG = {
  W: 400, H: 600,
  gravity: 0.38,
  flapPower: -7.5,
  pipeSpeed: 2.8,
  pipeGap: 160,
  pipeSpawn: 1600,
  handInfluence: 0.18,
  smoothing: 0.12,
  maxVel: 9,
  birdX: 90,
  birdR: 16,
};

// ─── STATE ──────────────────────────────────────────────────────
const state = {
  running: false,
  bird: { y: 300, vy: 0, angle: 0, wingAngle: 0 },
  pipes: [],
  score: 0,
  best: parseInt(localStorage.getItem('hfb_best') || '0'),
  frame: 0,
  lastPipe: 0,
  handY: 0.5,        // normalized 0–1, 0=top
  handYSmooth: 0.5,
  pinch: false,
  pinchDist: 1,
  handDetected: false,
  particles: [],
  bgOffset: 0,
  deathTimer: 0,
};

// ─── CANVAS ─────────────────────────────────────────────────────
const gc = document.getElementById('gameCanvas');
const ctx = gc.getContext('2d');

// ─── WEBCAM / MEDIAPIPE ─────────────────────────────────────────
const videoEl = document.getElementById('webcam');
const hCanvas = document.getElementById('handCanvas');
const hCtx = hCanvas.getContext('2d');

let hands, camera;

async function initHandTracking() {
  hands = new Hands({ locateFile: f => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${f}` });
  hands.setOptions({
    maxNumHands: 1,
    modelComplexity: 1,
    minDetectionConfidence: 0.7,
    minTrackingConfidence: 0.6,
  });
  hands.onResults(onHandResults);

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { width: 320, height: 240, facingMode: 'user' } });
    videoEl.srcObject = stream;
    await videoEl.play();

    camera = new Camera(videoEl, {
      onFrame: async () => { await hands.send({ image: videoEl }); },
      width: 320, height: 240,
    });
    camera.start();
  } catch (e) {
    console.warn('Camera error:', e);
    // Fallback: mouse control
    gc.addEventListener('mousemove', e => {
      const r = gc.getBoundingClientRect();
      state.handY = (e.clientY - r.top) / r.height;
      state.handDetected = true;
      document.getElementById('statusDot').classList.add('active');
    });
    gc.addEventListener('click', () => { state.pinch = true; setTimeout(() => state.pinch = false, 100); });
    document.getElementById('camLabel').innerHTML = '<span id="statusDot" class="active"></span>MOUSE MODE';
  }
}

function onHandResults(results) {
  hCanvas.width = hCanvas.offsetWidth;
  hCanvas.height = hCanvas.offsetHeight;
  hCtx.clearRect(0, 0, hCanvas.width, hCanvas.height);

  if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
    const lm = results.multiHandLandmarks[0];
    drawStyledHand(hCtx, lm, hCanvas.width, hCanvas.height);

    // Wrist Y (landmark 0), normalized
    state.handY = lm[0].y;
    state.handDetected = true;
    document.getElementById('statusDot').classList.add('active');

    // Pinch: thumb tip (4) vs index tip (8)
    const dx = lm[4].x - lm[8].x;
    const dy = lm[4].y - lm[8].y;
    state.pinchDist = Math.sqrt(dx*dx + dy*dy);
    state.pinch = state.pinchDist < 0.06;

    // Stats
    document.getElementById('statHandY').textContent = (state.handY * 100).toFixed(0) + '%';
    document.getElementById('statPinch').textContent = state.pinchDist.toFixed(3);
    document.getElementById('statGesture').textContent = state.pinch ? 'PINCH ✓' : 'OPEN';
  } else {
    state.handDetected = false;
    document.getElementById('statusDot').classList.remove('active');
    document.getElementById('statHandY').textContent = '—';
    document.getElementById('statGesture').textContent = 'NONE';
  }
}

function drawStyledHand(ctx, lm, w, h) {
  const CONNECTIONS = [
    [0,1],[1,2],[2,3],[3,4],
    [0,5],[5,6],[6,7],[7,8],
    [5,9],[9,10],[10,11],[11,12],
    [9,13],[13,14],[14,15],[15,16],
    [13,17],[17,18],[18,19],[19,20],
    [0,17],
  ];

  ctx.shadowBlur = 12;
  ctx.shadowColor = '#00F5FF';
  ctx.strokeStyle = 'rgba(0,245,255,0.7)';
  ctx.lineWidth = 2;

  for (const [a, b] of CONNECTIONS) {
    ctx.beginPath();
    ctx.moveTo(lm[a].x * w, lm[a].y * h);
    ctx.lineTo(lm[b].x * w, lm[b].y * h);
    ctx.stroke();
  }

  for (const pt of lm) {
    ctx.shadowColor = '#39FF14';
    ctx.fillStyle = '#39FF14';
    ctx.beginPath();
    ctx.arc(pt.x * w, pt.y * h, 3, 0, Math.PI * 2);
    ctx.fill();
  }

  // Thumb & Index tips highlighted
  for (const i of [4, 8]) {
    ctx.shadowColor = state.pinch ? '#FF2D78' : '#FFE600';
    ctx.fillStyle = state.pinch ? '#FF2D78' : '#FFE600';
    ctx.beginPath();
    ctx.arc(lm[i].x * w, lm[i].y * h, 5, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.shadowBlur = 0;
}

// ─── GAME LOGIC ─────────────────────────────────────────────────
function startGame() {
  state.running = true;
  state.bird = { y: 300, vy: 0, angle: 0, wingAngle: 0 };
  state.pipes = [];
  state.score = 0;
  state.frame = 0;
  state.lastPipe = 0;
  state.particles = [];
  state.deathTimer = 0;

  document.getElementById('overlay').classList.add('hidden');
  document.getElementById('scoreVal').textContent = '0';
  loop();
}

function spawnPipe() {
  const gap = CFG.pipeGap;
  const minTop = 80;
  const maxTop = CFG.H - gap - 80;
  const topH = minTop + Math.random() * (maxTop - minTop);
  state.pipes.push({
    x: CFG.W + 20,
    topH,
    botY: topH + gap,
    passed: false,
    glow: Math.random() * 0.5 + 0.5,
  });
}

function gameUpdate(ts) {
  if (!state.running) return;
  state.frame++;
  state.bgOffset = (state.bgOffset + 0.3) % 40;

  // Smooth hand input
  if (state.handDetected) {
    state.handYSmooth += (state.handY - state.handYSmooth) * CFG.smoothing * 3;
  }

  // Bird physics — blend gravity + hand Y influence
  const targetY = state.handYSmooth * CFG.H;
  const diff = targetY - state.bird.y;
  const handForce = diff * CFG.handInfluence;

  state.bird.vy += CFG.gravity;
  state.bird.vy += handForce;

  // Pinch = flap boost
  if (state.pinch) {
    state.bird.vy += CFG.flapPower * 0.06;
    spawnFlapParticles();
  }

  state.bird.vy = Math.max(-CFG.maxVel, Math.min(CFG.maxVel, state.bird.vy));
  state.bird.y += state.bird.vy;
  state.bird.angle = Math.max(-30, Math.min(70, state.bird.vy * 4));
  state.bird.wingAngle = Math.sin(state.frame * 0.25) * 0.5;

  // Ceiling / floor
  if (state.bird.y < CFG.birdR) { state.bird.y = CFG.birdR; state.bird.vy = 0; }
  if (state.bird.y > CFG.H - CFG.birdR) { die(); return; }

  // Pipes
  if (ts - state.lastPipe > CFG.pipeSpawn) { spawnPipe(); state.lastPipe = ts; }

  for (let i = state.pipes.length - 1; i >= 0; i--) {
    const p = state.pipes[i];
    p.x -= CFG.pipeSpeed;

    if (!p.passed && p.x + 30 < CFG.birdX) {
      p.passed = true;
      state.score++;
      document.getElementById('scoreVal').textContent = state.score;
      spawnScoreParticles();
    }

    // Collision
    const bx = CFG.birdX, by = state.bird.y, br = CFG.birdR - 4;
    const px = p.x, pw = 52;
    if (bx + br > px && bx - br < px + pw) {
      if (by - br < p.topH || by + br > p.botY) { die(); return; }
    }

    if (p.x < -60) state.pipes.splice(i, 1);
  }

  // Particles
  for (let i = state.particles.length - 1; i >= 0; i--) {
    const p = state.particles[i];
    p.x += p.vx; p.y += p.vy;
    p.vy += 0.1; p.life--;
    if (p.life <= 0) state.particles.splice(i, 1);
  }

  // HUD
  document.getElementById('statVel').textContent = state.bird.vy.toFixed(2);
}

function die() {
  state.running = false;
  if (state.score > state.best) {
    state.best = state.score;
    localStorage.setItem('hfb_best', state.best);
  }
  document.getElementById('bestVal').textContent = state.best;

  const ov = document.getElementById('overlay');
  ov.classList.remove('hidden');
  document.getElementById('overlayTitle').textContent = 'GAME OVER';
  const sc = document.getElementById('overlayScore');
  sc.style.display = 'block';
  sc.textContent = state.score;
  const bl = document.getElementById('overlayBest');
  bl.style.display = 'block';
  bl.textContent = 'BEST: ' + state.best;
  document.getElementById('overlaySub').style.display = 'none';
  document.getElementById('startBtn').textContent = 'RETRY';

  // Death particles
  for (let i = 0; i < 30; i++) {
    state.particles.push({
      x: CFG.birdX, y: state.bird.y,
      vx: (Math.random() - 0.5) * 8,
      vy: (Math.random() - 0.5) * 8,
      life: 40 + Math.random() * 20,
      color: ['#FFE600','#FF2D78','#00F5FF'][Math.floor(Math.random()*3)],
      size: 2 + Math.random() * 4,
    });
  }
}

function spawnFlapParticles() {
  for (let i = 0; i < 4; i++) {
    state.particles.push({
      x: CFG.birdX - 10, y: state.bird.y,
      vx: -2 - Math.random() * 2,
      vy: (Math.random() - 0.5) * 3,
      life: 15 + Math.random() * 10,
      color: '#39FF14', size: 2 + Math.random() * 2,
    });
  }
}

function spawnScoreParticles() {
  for (let i = 0; i < 8; i++) {
    state.particles.push({
      x: CFG.birdX, y: state.bird.y,
      vx: (Math.random() - 0.5) * 5,
      vy: -2 - Math.random() * 3,
      life: 25, color: '#FFE600', size: 3,
    });
  }
}

// ─── DRAWING ────────────────────────────────────────────────────
function draw() {
  ctx.clearRect(0, 0, CFG.W, CFG.H);

  // Background gradient
  const bg = ctx.createLinearGradient(0, 0, 0, CFG.H);
  bg.addColorStop(0, '#060A14');
  bg.addColorStop(1, '#0A0F20');
  ctx.fillStyle = bg;
  ctx.fillRect(0, 0, CFG.W, CFG.H);

  // Scrolling grid
  ctx.strokeStyle = 'rgba(0,245,255,0.04)';
  ctx.lineWidth = 1;
  for (let x = -state.bgOffset; x < CFG.W; x += 40) {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, CFG.H); ctx.stroke();
  }
  for (let y = 0; y < CFG.H; y += 40) {
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(CFG.W, y); ctx.stroke();
  }

  // Stars
  ctx.fillStyle = 'rgba(255,255,255,0.4)';
  for (let i = 0; i < 30; i++) {
    const sx = ((i * 137 + state.bgOffset * 0.5) % CFG.W);
    const sy = (i * 73) % CFG.H;
    const ss = 0.5 + (Math.sin(state.frame * 0.05 + i) * 0.5 + 0.5);
    ctx.beginPath();
    ctx.arc(sx, sy, ss, 0, Math.PI * 2);
    ctx.fill();
  }

  // Pipes
  for (const p of state.pipes) {
    drawPipe(p);
  }

  // Particles
  for (const pt of state.particles) {
    ctx.save();
    ctx.globalAlpha = pt.life / 50;
    ctx.shadowBlur = 10;
    ctx.shadowColor = pt.color;
    ctx.fillStyle = pt.color;
    ctx.beginPath();
    ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }

  // Bird
  if (state.running || state.particles.length > 0) drawBird();

  // Hand guide line
  if (state.handDetected && state.running) {
    const ty = state.handYSmooth * CFG.H;
    ctx.strokeStyle = 'rgba(57,255,20,0.15)';
    ctx.lineWidth = 1;
    ctx.setLineDash([4, 8]);
    ctx.beginPath();
    ctx.moveTo(0, ty); ctx.lineTo(CFG.W, ty);
    ctx.stroke();
    ctx.setLineDash([]);

    ctx.shadowBlur = 8;
    ctx.shadowColor = '#39FF14';
    ctx.fillStyle = '#39FF14';
    ctx.beginPath();
    ctx.arc(CFG.birdX, ty, 4, 0, Math.PI * 2);
    ctx.fill();
    ctx.shadowBlur = 0;
  }
}

function drawPipe(p) {
  const pw = 52, x = p.x;
  const glow = 0.6 + Math.sin(state.frame * 0.04) * 0.4;

  // Shadow glow
  ctx.shadowBlur = 20 * glow;
  ctx.shadowColor = '#1AFF8C';

  // Top pipe
  const topGrad = ctx.createLinearGradient(x, 0, x + pw, 0);
  topGrad.addColorStop(0, '#0D3D25');
  topGrad.addColorStop(0.3, '#1AFF8C');
  topGrad.addColorStop(1, '#0A2E1C');
  ctx.fillStyle = topGrad;
  ctx.fillRect(x, 0, pw, p.topH);

  // Top cap
  ctx.fillRect(x - 6, p.topH - 22, pw + 12, 22);

  // Bottom pipe
  ctx.fillRect(x, p.botY, pw, CFG.H - p.botY);
  ctx.fillRect(x - 6, p.botY, pw + 12, 22);

  // Highlight stripe
  ctx.fillStyle = 'rgba(255,255,255,0.07)';
  ctx.fillRect(x + 8, 0, 6, p.topH - 22);
  ctx.fillRect(x + 8, p.botY + 22, 6, CFG.H - p.botY - 22);

  ctx.shadowBlur = 0;
}

function drawBird() {
  const { y, angle, wingAngle } = state.bird;
  const x = CFG.birdX, r = CFG.birdR;

  ctx.save();
  ctx.translate(x, y);
  ctx.rotate((angle * Math.PI) / 180);

  // Glow
  ctx.shadowBlur = 25;
  ctx.shadowColor = '#FFE600';

  // Body
  const bodyGrad = ctx.createRadialGradient(-2, -2, 2, 0, 0, r);
  bodyGrad.addColorStop(0, '#FFF176');
  bodyGrad.addColorStop(0.6, '#FFE600');
  bodyGrad.addColorStop(1, '#FF9500');
  ctx.fillStyle = bodyGrad;
  ctx.beginPath();
  ctx.ellipse(0, 0, r, r * 0.85, 0, 0, Math.PI * 2);
  ctx.fill();

  // Wing
  ctx.shadowBlur = 10;
  ctx.shadowColor = '#FFE600';
  ctx.fillStyle = '#FF9500';
  ctx.save();
  ctx.rotate(wingAngle);
  ctx.beginPath();
  ctx.ellipse(-4, 0, r * 0.7, r * 0.35, -0.4, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // Eye
  ctx.shadowBlur = 0;
  ctx.fillStyle = '#1a1a2e';
  ctx.beginPath();
  ctx.arc(7, -5, 5, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = 'white';
  ctx.beginPath();
  ctx.arc(8, -6, 2, 0, Math.PI * 2);
  ctx.fill();

  // Beak
  ctx.fillStyle = '#FF6B35';
  ctx.beginPath();
  ctx.moveTo(r - 2, 0);
  ctx.lineTo(r + 8, -3);
  ctx.lineTo(r + 8, 3);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

// ─── LOOP ───────────────────────────────────────────────────────
let lastTs = 0;
function loop(ts = 0) {
  gameUpdate(ts);
  draw();
  if (state.running) requestAnimationFrame(loop);
  else {
    // Keep drawing particles after death
    if (state.particles.length > 0) {
      for (let i = state.particles.length - 1; i >= 0; i--) {
        const p = state.particles[i];
        p.x += p.vx; p.y += p.vy;
        p.vy += 0.1; p.life--;
        if (p.life <= 0) state.particles.splice(i, 1);
      }
      draw();
      requestAnimationFrame(loop);
    }
  }
}

// ─── INIT ───────────────────────────────────────────────────────
document.getElementById('bestVal').textContent = state.best;
draw(); // static first frame

initHandTracking();
</script>
</body>
</html>
