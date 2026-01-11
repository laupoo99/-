<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Bacon Tiny Survival - Official Site</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        :root { --rbx-gold: #f1c40f; --rbx-red: #e74c3c; --rbx-blue: #3498db; }
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Segoe UI', Arial, sans-serif; touch-action: none; user-select: none; -webkit-user-select: none; }
        #ui-layer { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 10; }
        .top-bar { display: flex; align-items: center; padding: 10px; pointer-events: auto; }
        .rbx-icon { width: 44px; height: 44px; background: rgba(0,0,0,0.5); border-radius: 8px; border: 1px solid rgba(255,255,255,0.2); display: flex; justify-content: center; align-items: center; color: white; cursor: pointer; margin-right: 8px; font-size: 20px; backdrop-filter: blur(5px); }
        #stats { position: absolute; top: 65px; left: 10px; color: white; background: rgba(0,0,0,0.5); padding: 12px; border-radius: 10px; font-size: 14px; border-left: 4px solid var(--rbx-gold); }
        #controls { position: absolute; bottom: 40px; width: 100%; display: flex; justify-content: space-between; padding: 0 40px; box-sizing: border-box; pointer-events: none; }
        .joy-base { width: 120px; height: 120px; background: rgba(255,255,255,0.1); border: 2px solid rgba(255,255,255,0.3); border-radius: 50%; position: relative; pointer-events: auto; }
        .joy-stick { width: 50px; height: 50px; background: rgba(255,255,255,0.7); border-radius: 50%; position: absolute; top: 35px; left: 35px; }
        .btn-group { display: flex; gap: 15px; align-items: flex-end; }
        .action-btn { width: 80px; height: 80px; border-radius: 50%; background: rgba(0,0,0,0.5); border: 3px solid white; color: white; font-weight: bold; pointer-events: auto; display: flex; justify-content: center; align-items: center; }
        .overlay { position: fixed; inset: 0; background: radial-gradient(circle, #333, #000); display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 100; color: white; text-align: center; }
        .start-btn { padding: 15px 60px; font-size: 24px; background: var(--rbx-gold); border: none; border-radius: 50px; font-weight: bold; cursor: pointer; margin-top: 20px; box-shadow: 0 5px 0 #b7950b; }
        .shaking { animation: shake 0.3s infinite; }
        @keyframes shake { 0% { transform: translate(2px, 2px); } 50% { transform: translate(-3px, -2px); } 100% { transform: translate(2px, 2px); } }
    </style>
</head>
<body>

<div id="ui-layer">
    <div class="top-bar">
        <div class="rbx-icon" onclick="togglePause()">☰</div>
    </div>
    <div id="stats" style="display:none;">
        <b id="t-title">BACON SURVIVAL</b><br>
        HP: <span id="hp-val">100</span> | Day: <span id="day-val">0</span>
    </div>
</div>

<div id="lobby" class="overlay">
    <h1 style="letter-spacing:10px; font-size: 45px;">BACON SURVIVAL</h1>
    <p>5-Inch Tiny World</p>
    <button class="start-btn" onclick="initGame()">PLAY NOW</button>
</div>

<div id="controls" style="display:none;">
    <div class="joy-base" id="joy-base"><div class="joy-stick" id="joy-stick"></div></div>
    <div class="btn-group">
        <button class="action-btn" style="background:var(--rbx-blue);" ontouchstart="doJump()">JUMP</button>
    </div>
</div>

<script>
let scene, camera, renderer, player, gameRunning = false;
let moveX = 0, moveZ = 0, vY = 0, isJumping = false;
let hp = 100, days = 0, nukeSize = 4, nukes = [];

function initGame() {
    document.getElementById('lobby').style.display = 'none';
    document.getElementById('stats').style.display = 'block';
    document.getElementById('controls').style.display = 'flex';
    
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    const light = new THREE.DirectionalLight(0xffffff, 1);
    light.position.set(10, 20, 10); light.castShadow = true;
    scene.add(light, new THREE.AmbientLight(0x777777));

    const ground = new THREE.Mesh(new THREE.PlaneGeometry(500, 500), new THREE.MeshStandardMaterial({color: 0x2d5a27}));
    ground.rotation.x = -Math.PI/2; ground.receiveShadow = true; scene.add(ground);

    player = new THREE.Group();
    const body = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.28, 0.12), new THREE.MeshStandardMaterial({color:0x0055ff}));
    body.position.y = 0.26; player.add(body);
    const head = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 0.16), new THREE.MeshStandardMaterial({color:0xffdbac}));
    head.position.y = 0.48; player.add(head);
    scene.add(player);

    gameRunning = true;
    update();
    setInterval(() => { if(gameRunning) { days++; nukeSize += 0.5; spawnNuke(); document.getElementById('day-val').innerText = days; } }, 5000);
}

function spawnNuke() {
    const n = new THREE.Mesh(new THREE.SphereGeometry(nukeSize, 32, 32), new THREE.MeshStandardMaterial({color:0x222222, emissive:0xff0000}));
    n.position.set(player.position.x + (Math.random()-0.5)*40, 60, player.position.z + (Math.random()-0.5)*40);
    scene.add(n); nukes.push(n);
}

function update() {
    requestAnimationFrame(update);
    if(!gameRunning) return;

    player.position.x += moveX * 0.12;
    player.position.z += moveZ * 0.12;
    if(moveX!==0 || moveZ!==0) player.rotation.y = Math.atan2(moveX, moveZ);

    player.position.y += vY;
    if(player.position.y > 0) vY -= 0.015; else { player.position.y = 0; vY = 0; isJumping = false; }

    camera.position.lerp(new THREE.Vector3(player.position.x, player.position.y + 3, player.position.z + 6), 0.1);
    camera.lookAt(player.position);

    nukes.forEach((n, i) => {
        n.position.y -= 1.0;
        if(n.position.y <= 0) {
            const mark = new THREE.Mesh(new THREE.CircleGeometry(nukeSize*1.2, 32), new THREE.MeshBasicMaterial({color:0x000000, transparent:true, opacity:0.6}));
            mark.rotation.x = -Math.PI/2; mark.position.set(n.position.x, 0.01, n.position.z); scene.add(mark);
            document.body.classList.add('shaking'); setTimeout(()=>document.body.classList.remove('shaking'), 300);
            if(player.position.distanceTo(n.position) < nukeSize*2) { hp -= 20; document.getElementById('hp-val').innerText = hp; }
            scene.remove(n); nukes.splice(i,1);
        }
    });
    renderer.render(scene, camera);
}

function doJump() { if(!isJumping) { vY = 0.25; isJumping = true; } }
function togglePause() { location.reload(); }

const jb = document.getElementById('joy-base');
const js = document.getElementById('joy-stick');
jb.addEventListener('touchmove', (e) => {
    e.preventDefault(); const t = e.touches[0]; const r = jb.getBoundingClientRect();
    let dx = t.clientX - (r.left + 60), dy = t.clientY - (r.top + 60);
    const dist = Math.sqrt(dx*dx + dy*dy); if(dist > 40) { dx *= 40/dist; dy *= 40/dist; }
    js.style.transform = `translate(${dx}px, ${dy}px)`; moveX = dx/40; moveZ = dy/40;
});
jb.addEventListener('touchend', () => { js.style.transform = 'translate(0,0)'; moveX = 0; moveZ = 0; });
</script>
</body>
</html>
