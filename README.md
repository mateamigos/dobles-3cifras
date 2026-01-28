<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>MISIÓN DOBLES - PRO</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@400;700&display=swap');
        body { margin: 0; background: #020205; color: white; font-family: 'Outfit', sans-serif; overflow: hidden; touch-action: none; width: 100vw; height: 100vh; }
        canvas { display: block; position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; }
        #audio-control-container { position: fixed; top: 12px; right: 12px; z-index: 300; }
        .btn-audio { background: rgba(0, 0, 0, 0.6); border: 2px solid #00d4ff; color: white; padding: 6px 12px; border-radius: 15px; cursor: pointer; font-family: 'Outfit', sans-serif; font-weight: 700; font-size: 0.75rem; backdrop-filter: blur(5px); }
        .btn-audio.off { border-color: #ff4444; color: #ff4444; }
        .stats { position: absolute; top: 0; left: 0; width: 100%; font-size: clamp(0.7rem, 2.8vw, 0.9rem); background: rgba(0, 0, 0, 0.85); padding: 12px 0 12px 15px; border-bottom: 2px solid #00d4ff; z-index: 110; display: flex; justify-content: flex-start; gap: 20px; align-items: center; box-sizing: border-box; }
        #ui { position: absolute; width: 100%; top: 65px; left: 0; display: flex; flex-direction: column; justify-content: flex-start; align-items: center; pointer-events: none; z-index: 100; padding-top: 10px; }
        .target-box { background: rgba(10, 0, 40, 0.9); padding: 0.5rem 1rem; border: 3px solid #00d4ff; border-radius: 20px; box-shadow: 0 0 30px rgba(0, 212, 255, 0.5); backdrop-filter: blur(10px); width: fit-content; max-width: 85%; }
        .target { font-size: clamp(1.2rem, 5vw, 2.5rem); color: #fff; text-shadow: 0 0 20px #00d4ff; font-weight: 700; text-align: center; }
        #start-screen, #win-screen { position: absolute; width: 100%; height: 100%; top: 0; left: 0; display: flex; flex-direction: column; justify-content: center; align-items: center; pointer-events: auto; z-index: 200; background: rgba(5, 5, 20, 0.98); padding: 20px; box-sizing: border-box; }
        .modal { background: rgba(15, 20, 50, 0.98); padding: 20px; border: 2px solid #00d4ff; border-radius: 30px; text-align: center; max-width: 450px; width: 90%; box-shadow: 0 0 80px rgba(0, 212, 255, 0.3); max-height: 90vh; overflow-y: auto; }
        h1 { font-size: clamp(1.5rem, 7vw, 3rem); margin-bottom: 10px; color: #00d4ff; text-shadow: 0 0 25px #00d4ff; }
        .btn-main { padding: 15px 45px; cursor: pointer; background: linear-gradient(45deg, #00d4ff, #0066ff); border: none; font-weight: 700; border-radius: 50px; font-size: 1.1rem; color: white; transition: all 0.3s; text-transform: uppercase; margin-top: 15px; }
        .touch-controls { position: absolute; bottom: 0; width: 100%; max-width: 1000px; left: 50%; transform: translateX(-50%); display: none; justify-content: space-between; box-sizing: border-box; pointer-events: none; z-index: 150; padding: 20px 20px calc(20px + env(safe-area-inset-bottom)); }
        .control-group { display: flex; gap: 10px; pointer-events: auto; }
        .btn-touch { width: clamp(55px, 13vw, 80px); height: clamp(55px, 13vw, 80px); border-radius: 50%; background: rgba(0, 212, 255, 0.2); border: 2px solid #00d4ff; color: white; font-size: 1.8rem; display: flex; align-items: center; justify-content: center; user-select: none; touch-action: none; backdrop-filter: blur(5px); }
        .btn-fire { background: rgba(255, 68, 68, 0.2); border-color: #ff4444; width: clamp(75px, 17vw, 100px); height: clamp(75px, 17vw, 100px); font-weight: bold; font-size: 0.9rem; }
        .btn-bomb { background: rgba(255, 165, 0, 0.2); border-color: #FFA500; width: clamp(75px, 17vw, 100px); height: clamp(75px, 17vw, 100px); font-weight: bold; font-size: 0.8rem; flex-direction: column; line-height: 1.1; }
        .controls-box { margin-top: 20px; font-size: 0.85rem; color: #aaddff; background: rgba(0, 0, 0, 0.4); padding: 15px; border-radius: 15px; text-align: left; display: inline-block; width: 100%; box-sizing: border-box; }
        .key-badge { background: rgba(255, 255, 255, 0.1); border: 1px solid #00d4ff; padding: 2px 8px; border-radius: 6px; color: white; font-weight: bold; margin: 0 4px; font-family: monospace; box-shadow: 0 0 5px rgba(0, 212, 255, 0.2); }
        .ctrl-row { margin: 8px 0; display: flex; align-items: center; }
        #playerName { background: rgba(0,0,0,0.5); border: 2px solid #00ff88; color: #00ff88; font-family: 'Outfit', sans-serif; font-size: 1.5rem; text-align: center; padding: 10px; border-radius: 15px; box-shadow: 0 0 15px rgba(0,255,136,0.3); text-transform: uppercase; width: 80%; margin-top: 15px; outline: none; }
        #highScoresList { list-style: none; padding: 0; margin: 15px 0; max-height: 150px; overflow-y: auto; background: rgba(0,0,0,0.3); border-radius: 10px; border: 1px solid rgba(0,212,255,0.2); }
        .score-entry { display: flex; justify-content: space-between; padding: 8px 15px; border-bottom: 1px solid rgba(255,255,255,0.1); font-size: 0.9rem; }
    </style>
</head>
<body>

<div id="audio-control-container">
    <button id="btnAudioToggle" class="btn-audio">🔊 AUDIO: ON</button>
</div>

<div id="start-screen">
    <div class="modal">
        <h1>MISIÓN DOBLES</h1>
        <p>🎯 ¡Calcula el DOBLE y destruye el meteorito correcto!</p>
        <div class="controls-box">
            <div style="margin-bottom:10px; text-align:center; opacity:0.9; font-weight:bold; color: #fff;">⌨️ CONTROLES TECLADO</div>
            <div class="ctrl-row"><span class="key-badge">←</span> <span class="key-badge">→</span> MOVER NAVE</div>
            <div class="ctrl-row"><span class="key-badge" style="width:60px; text-align:center;">ESPACIO</span> DISPARO LÁSER</div>
            <div class="ctrl-row"><span class="key-badge" style="width:15px; text-align:center;">B</span> DISPARO BOMBA</div>
        </div>
        <button id="btnStart" class="btn-main">COMENZAR</button>
    </div>
</div>

<div class="stats" style="display:none">
    <div>SECTOR: <span id="level" style="color:#00d4ff">1</span> / 30</div>
    <div>PUNTOS: <span id="score" style="color:#00ff88">0</span></div>
</div>

<div id="ui" style="display:none">
    <div class="target-box">
        <div style="font-size: 0.6em; letter-spacing: 1px; color: #00d4ff; font-weight: 700; text-align: center; margin-bottom: 2px;">CALCULA EL DOBLE DE</div>
        <div id="target-text" class="target">...</div>
    </div>
</div>

<div class="touch-controls" id="touchUI">
    <div class="control-group">
        <div class="btn-touch" id="btnLeft">←</div>
        <div class="btn-touch" id="btnRight">→</div>
    </div>
    <div class="control-group">
        <div class="btn-touch btn-bomb" id="btnBomb">BOMB<br><span id="bombCount" style="font-size:1.2em">0</span></div>
        <div class="btn-touch btn-fire" id="btnFire">FIRE</div>
    </div>
</div>

<div id="win-screen" style="display:none">
    <div class="modal">
        <h1 style="color: #00ff88;">¡MISIÓN CUMPLIDA!</h1>
        <p style="font-size: 1rem; color: #aaa;">PUNTUACIÓN FINAL</p>
        <p id="final-score" style="font-size: 2.5rem; color:#fff; font-weight:bold; margin: 0; text-shadow: 0 0 15px rgba(255,255,255,0.5);"></p>
        <div id="input-container">
            <input type="text" id="playerName" maxlength="15" placeholder="PILOTO" autocomplete="off">
            <button id="btnSaveScore" class="btn-main" style="margin-top: 10px; font-size: 0.8rem; padding: 10px 25px; background: #00ff88; color: #000;">GUARDAR RÉCORD</button>
        </div>
        <div style="margin-top:20px; color:#00d4ff; font-weight:bold; letter-spacing:2px; font-size:0.9rem;">🏆 CAMPEONES GALÁCTICOS 🏆</div>
        <ul id="highScoresList"></ul>
        <button onclick="location.reload()" class="btn-main" style="background: linear-gradient(45deg, #555, #777); margin-top: 15px; font-size: 0.9rem;">REINICIAR</button>
    </div>
</div>

<canvas id="gameCanvas"></canvas>

<script>
// Mantenemos toda la lógica de audio original
let audioCtx = null, audioEnabled = true, musicGain = null;
function initAudio() {
    if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        musicGain = audioCtx.createGain(); musicGain.gain.setValueAtTime(0.15, audioCtx.currentTime);
        musicGain.connect(audioCtx.destination); playSpaceMusic();
    }
}
function playSpaceMusic() {
    const notes = [130.81, 164.81, 196.00, 246.94, 261.63, 246.94, 196.00, 164.81]; let step = 0;
    function playStep() {
        if (!audioEnabled) { setTimeout(playStep, 150); return; }
        const osc = audioCtx.createOscillator(); const g = audioCtx.createGain();
        osc.type = 'sawtooth'; osc.frequency.setValueAtTime(notes[step % notes.length] / 2, audioCtx.currentTime);
        g.gain.setValueAtTime(0.1, audioCtx.currentTime); g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.5);
        const filter = audioCtx.createBiquadFilter(); filter.type = "lowpass"; filter.frequency.setValueAtTime(800, audioCtx.currentTime);
        osc.connect(filter); filter.connect(g); g.connect(musicGain); osc.start(); osc.stop(audioCtx.currentTime + 0.5);
        step++; setTimeout(playStep, 150);
    }
    playStep();
}
function playPewSound() {
    if (!audioEnabled || !audioCtx) return;
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
    osc.type = 'square'; osc.frequency.setValueAtTime(880, audioCtx.currentTime);
    osc.frequency.exponentialRampToValueAtTime(110, audioCtx.currentTime + 0.1);
    gain.gain.setValueAtTime(0.08, audioCtx.currentTime); gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.1);
    osc.connect(gain); gain.connect(audioCtx.destination); osc.start(); osc.stop(audioCtx.currentTime + 0.1);
}

const canvas = document.getElementById('gameCanvas'); const ctx = canvas.getContext('2d');
let scaleFactor = 1, score = 0, level = 1, maxLevels = 30, gameRunning = false;
let target = { correctValue: 0 }; let ship = { x: 0, y: 0, pulse: 0, laserColor: '#00ff88' };
let bullets = [], meteors = [], particles = [], missiles = [], keys = {}, stars = [];
let auxShip = null, auxFrames = 0, bombShip = null, bombShipTimer = 0, bombs = 0;
const laserColors = ['#00d4ff', '#ffff00', '#ff4444', '#cc00ff', '#ffffff', '#00ff88'];
const bgImg = new Image(); let bgReady = false;
bgImg.onload = () => { bgReady = true; };
bgImg.src = 'https://images.unsplash.com/photo-1462331940025-496dfbfc7564?auto=format&fit=crop&w=1920&q=80';
const fmt = (num) => num.toLocaleString('de-DE');

// Ranking Logic
function loadScores() { try { const data = sessionStorage.getItem('dobles_scores'); return data ? JSON.parse(data) : []; } catch(e) { return []; } }
function saveScoreList(list) { sessionStorage.setItem('dobles_scores', JSON.stringify(list)); }
function renderRanking() {
    const list = loadScores(); const ul = document.getElementById('highScoresList');
    ul.innerHTML = list.length === 0 ? '<li style="padding:10px; color:#aaa;">...</li>' : 
    list.map((entry, idx) => `<li class="score-entry"><span>${idx + 1}. ${entry.name}</span><span>${fmt(entry.score)}</span></li>`).join('');
}
document.getElementById('btnSaveScore').addEventListener('click', () => {
    const nameInput = document.getElementById('playerName'); let name = nameInput.value.trim().toUpperCase() || "ANÓNIMO";
    const list = loadScores(); list.push({ name, score }); list.sort((a, b) => b.score - a.score);
    if(list.length > 50) list.length = 50; saveScoreList(list); renderRanking();
    document.getElementById('input-container').style.display = 'none';
});

function resize() {
    canvas.width = window.innerWidth; canvas.height = window.innerHeight;
    scaleFactor = Math.max(0.5, Math.min(canvas.width / 900, canvas.height / 800));
    ship.y = canvas.height - (document.getElementById('touchUI').offsetHeight || 150) - (20 * scaleFactor);
    if (ship.x === 0 || ship.x > canvas.width) ship.x = canvas.width / 2;
    initStars();
}
function initStars() { stars = []; for(let i=0; i<150; i++) stars.push({ x: Math.random() * canvas.width, y: Math.random() * canvas.height, radius: Math.random() * 1.5 * scaleFactor, alpha: Math.random(), twinkleSpeed: (Math.random() * 0.02 + 0.005) * (Math.random() > 0.5 ? 1 : -1) }); }

// --- CAMBIO SOLICITADO: LÓGICA DE DOBLES ---
function generateLevel() {
    if (level > 31) {
        gameRunning = false; document.getElementById('win-screen').style.display = 'flex';
        document.getElementById('final-score').innerText = fmt(score); renderRanking(); return;
    }
    if (level === 31) {
        document.getElementById('level').innerText = "???"; document.getElementById('target-text').innerText = "¡EL JEFE!";
        meteors = [{ x: canvas.width / 2, y: 200 * scaleFactor, dx: (Math.random() - 0.5) * 2 * scaleFactor, dy: (Math.random() * 0.5 + 0.2) * scaleFactor, radius: 360 * scaleFactor, value: 0, correct: true, pulse: 0, secret: true, generation: 0 }];
        return;
    }
    document.getElementById('level').innerText = fmt(level);
    
    // Generar número de 3 cifras (100 a 499 para que el doble no exceda las 3-4 cifras cómodamente)
    const numeroBase = Math.floor(Math.random() * 400) + 100;
    target.correctValue = numeroBase * 2;
    document.getElementById('target-text').innerText = numeroBase;

    meteors = [];
    const baseSpeed = (2.2 + (level * 0.1)) * scaleFactor;
    
    // Crear distractores que sean otros números de 3 cifras
    let distractores = new Set();
    while(distractores.size < 5) {
        let d = Math.floor(Math.random() * 800) + 100;
        if(d !== target.correctValue) distractores.add(d);
    }
    let listaValores = [target.correctValue, ...distractores].sort(() => Math.random() - 0.5);

    listaValores.forEach((val, i) => {
        meteors.push({
            x: Math.random() * (canvas.width - 130 * scaleFactor) + 65 * scaleFactor,
            y: Math.random() * (canvas.height * 0.20) + 200 * scaleFactor,
            dx: (Math.random() - 0.5) * baseSpeed * 2, dy: (Math.random() - 0.5) * baseSpeed * 2,
            radius: 60 * scaleFactor, value: val, correct: (val === target.correctValue), pulse: 0, secret: false
        });
    });
}

// Mantenemos toda la lógica de movimiento, dibujo y colisiones igual
function fireBullet() { if(!gameRunning) return; if(bullets.length < 5) { bullets.push({ x: ship.x, y: ship.y - 40 * scaleFactor, color: ship.laserColor }); playPewSound(); } }
function fireMissile() {
    if(!gameRunning || bombs <= 0) return;
    const m = meteors.find(met => met.correct);
    if(m) { bombs--; document.getElementById('bombCount').innerText = bombs; missiles.push({ x: ship.x, y: ship.y - 30 * scaleFactor, target: m, speed: 8 * scaleFactor, trailTimer: 0 }); playPewSound(); }
}
function explode(x, y) { for(let i = 0; i < 15; i++) particles.push({ x, y, vx: (Math.random() - 0.5) * 12 * scaleFactor, vy: (Math.random() - 0.5) * 12 * scaleFactor, life: 1.0, color: Math.random() > 0.5 ? '#ff9900' : '#ffffff', size: (Math.random() * 5 + 3) * scaleFactor }); }

function update() {
    if(!gameRunning) return;
    const speed = 10 * scaleFactor; const safetyMargin = ship.y - 100 * scaleFactor;
    if(keys['ArrowLeft'] && ship.x > 35 * scaleFactor) ship.x -= speed;
    if(keys['ArrowRight'] && ship.x < canvas.width - 35 * scaleFactor) ship.x += speed;
    stars.forEach(s => { s.alpha += s.twinkleSpeed; if (s.alpha > 1 || s.alpha < 0.2) s.twinkleSpeed *= -1; });

    // Powerups (Aux y Bomb ships)
    if(!auxShip) { auxFrames++; if(auxFrames > 1200) { auxShip = { x: Math.random()>0.5?50:canvas.width-50, y: canvas.height*0.5, vx: 4*scaleFactor, vy: 2*scaleFactor, color: laserColors[Math.floor(Math.random()*laserColors.length)], life: 0 }; auxFrames=0; } }
    else { auxShip.x += auxShip.vx; auxShip.y += auxShip.vy; auxShip.life++; if(auxShip.x<20||auxShip.x>canvas.width-20) auxShip.vx*=-1; if(auxShip.life>1200) auxShip=null; if(auxShip && Math.hypot(auxShip.x-ship.x, auxShip.y-ship.y)<50*scaleFactor){ ship.laserColor=auxShip.color; auxShip=null; } }
    
    if(!bombShip) { bombShipTimer++; if(bombShipTimer > 1500) { bombShip = { x: Math.random()>0.5?50:canvas.width-50, y: canvas.height*0.4, vx: 3*scaleFactor, vy: 2*scaleFactor }; bombShipTimer=0; } }
    else { bombShip.x += bombShip.vx; bombShip.y += bombShip.vy; if(bombShip.x<20||bombShip.x>canvas.width-20) bombShip.vx*=-1; if(Math.hypot(bombShip.x-ship.x, bombShip.y-ship.y)<50*scaleFactor){ bombs++; document.getElementById('bombCount').innerText=bombs; bombShip=null; } }

    bullets.forEach((b, bi) => { b.y -= 15*scaleFactor; if(b.y < 0) bullets.splice(bi,1); });
    missiles.forEach((m, mi) => {
        if(!meteors.includes(m.target)) m.y -= 20*scaleFactor;
        else { let dx = m.target.x-m.x, dy = m.target.y-m.y, dist = Math.hypot(dx,dy); m.x+=(dx/dist)*m.speed; m.y+=(dy/dist)*m.speed; if(dist<m.target.radius){ missiles.splice(mi,1); explode(m.target.x,m.target.y); if(m.target.secret){ meteors.splice(meteors.indexOf(m.target),1); if(meteors.length===0) {level++; generateLevel();} } else {score+=10; level++; generateLevel(); document.getElementById('score').innerText=fmt(score); } } }
    });

    meteors.forEach((m, mi) => {
        m.x += m.dx; m.y += m.dy; m.pulse += 0.1;
        if(m.x-m.radius<0 || m.x+m.radius>canvas.width) m.dx *= -1;
        if(m.y-m.radius<180*scaleFactor || m.y+m.radius>safetyMargin) m.dy *= -1;
        bullets.forEach((b, bi) => {
            if(Math.hypot(b.x-m.x, b.y-m.y)<m.radius){
                bullets.splice(bi,1); explode(m.x, m.y);
                if(m.secret){ meteors.splice(mi,1); if(meteors.length===0){level++; generateLevel();} }
                else { if(m.correct){ score+=10; level++; generateLevel(); } else { score=Math.max(0,score-5); meteors.splice(mi,1); } document.getElementById('score').innerText=fmt(score); }
            }
        });
    });
    particles.forEach((p, pi) => { p.x += (p.vx||0); p.y += (p.vy||-1); p.life -= 0.03; if(p.life<=0) particles.splice(pi,1); });
}

function draw() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    if(bgReady) { const s = Math.max(canvas.width/bgImg.width, canvas.height/bgImg.height); ctx.drawImage(bgImg,0,0,bgImg.width*s, bgImg.height*s); }
    stars.forEach(s => { ctx.globalAlpha=s.alpha; ctx.beginPath(); ctx.arc(s.x,s.y,s.radius,0,Math.PI*2); ctx.fillStyle='white'; ctx.fill(); });
    ctx.globalAlpha=1;

    bullets.forEach(b => { ctx.fillStyle=b.color; ctx.fillRect(b.x-2*scaleFactor, b.y, 4*scaleFactor, 28*scaleFactor); });
    missiles.forEach(m => { ctx.fillStyle='#FFA500'; ctx.beginPath(); ctx.arc(m.x,m.y,8*scaleFactor,0,Math.PI*2); ctx.fill(); });

    if(auxShip) { ctx.save(); ctx.translate(auxShip.x, auxShip.y); ctx.shadowBlur=20; ctx.shadowColor=auxShip.color; ctx.fillStyle=auxShip.color; ctx.beginPath(); ctx.moveTo(0,-10*scaleFactor); ctx.lineTo(12*scaleFactor,10*scaleFactor); ctx.lineTo(-12*scaleFactor,10*scaleFactor); ctx.fill(); ctx.restore(); }
    if(bombShip) { ctx.save(); ctx.translate(bombShip.x, bombShip.y); ctx.shadowBlur=20; ctx.shadowColor='#FF00FF'; ctx.fillStyle='#FF00FF'; ctx.beginPath(); ctx.arc(0,0,15*scaleFactor,0,Math.PI*2); ctx.fill(); ctx.fillStyle='white'; ctx.font='bold 12px Arial'; ctx.textAlign='center'; ctx.fillText('B',0,4); ctx.restore(); }

    meteors.forEach(m => {
        ctx.save(); const grad = ctx.createRadialGradient(m.x, m.y, 0, m.x, m.y, m.radius);
        grad.addColorStop(0, m.secret?'#fff':'#fffbde'); grad.addColorStop(0.4, m.secret?'#ff0055':'#ff9900'); grad.addColorStop(1, 'transparent');
        ctx.fillStyle=grad; ctx.beginPath(); ctx.arc(m.x, m.y, m.radius + Math.sin(m.pulse)*4, 0, Math.PI*2); ctx.fill();
        if(!m.secret){ ctx.fillStyle='white'; ctx.font=`700 ${20*scaleFactor}px Outfit`; ctx.textAlign='center'; ctx.fillText(m.value, m.x, m.y+6); }
        ctx.restore();
    });
    particles.forEach(p => { ctx.fillStyle=p.color; ctx.globalAlpha=p.life; ctx.fillRect(p.x,p.y,p.size,p.size); });
    
    // Dibujar Nave
    const s = scaleFactor; ship.pulse+=0.2;
    ctx.save(); ctx.translate(ship.x, ship.y); ctx.shadowBlur=15; ctx.shadowColor=ship.laserColor;
    ctx.fillStyle=ship.laserColor; ctx.beginPath(); ctx.ellipse(-12*s, 20*s, 5*s, 10*s*(1+Math.sin(ship.pulse)*0.2), 0,0,Math.PI*2); ctx.ellipse(12*s, 20*s, 5*s, 10*s*(1+Math.sin(ship.pulse)*0.2), 0,0,Math.PI*2); ctx.fill();
    const shipGrad = ctx.createLinearGradient(0, -45*s, 0, 15*s); shipGrad.addColorStop(0, '#fff'); shipGrad.addColorStop(0.5, ship.laserColor); shipGrad.addColorStop(1, '#666');
    ctx.fillStyle=shipGrad; ctx.beginPath(); ctx.moveTo(0,-45*s); ctx.lineTo(10*s,-10*s); ctx.lineTo(28*s,15*s); ctx.lineTo(0,15*s); ctx.lineTo(-28*s,15*s); ctx.lineTo(-10*s,-10*s); ctx.fill(); ctx.restore();
}

function loop() { if(!gameRunning) return; update(); draw(); requestAnimationFrame(loop); }

document.getElementById('btnStart').addEventListener('click', () => {
    initAudio(); if(audioCtx.state==='suspended') audioCtx.resume();
    gameRunning=true; document.getElementById('start-screen').style.display='none';
    document.getElementById('ui').style.display='flex'; document.querySelector('.stats').style.display='flex';
    document.getElementById('touchUI').style.display='flex'; resize(); generateLevel(); loop();
});

window.onkeydown = e => { if(e.code==='Space') fireBullet(); if(e.code==='KeyB') fireMissile(); keys[e.code]=true; };
window.onkeyup = e => keys[e.code]=false;
const setupTouch = (id, key, action) => {
    const btn = document.getElementById(id);
    btn.addEventListener('touchstart', (e) => { e.preventDefault(); if(action) action(); keys[key] = true; }, {passive: false});
    btn.addEventListener('touchend', (e) => { e.preventDefault(); keys[key] = false; }, {passive: false});
};
setupTouch('btnLeft', 'ArrowLeft'); setupTouch('btnRight', 'ArrowRight'); setupTouch('btnFire', 'Space', fireBullet); setupTouch('btnBomb', 'KeyB', fireMissile);
resize(); window.addEventListener('resize', resize);
</script>
</body>
</html>
