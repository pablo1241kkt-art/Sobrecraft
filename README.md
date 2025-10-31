<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>🌈 PRISMARA MOBILE</title>
  <script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/simplex-noise@2.4.0/simplex-noise.min.js"></script>
  <style>
    body { margin:0; overflow:hidden; background:#000; font-family:monospace; touch-action:none; }
    #hud { position:absolute; top:10px; left:10px; color:#fff; background:rgba(0,0,0,0.7); padding:10px; border-radius:8px; font-size:12px; z-index:100; }
    #login, #sala, #adm { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); background:rgba(0,0,0,0.9); padding:20px; border-radius:12px; text-align:center; z-index:200; display:none; width:90%; max-width:300px; }
    input, button { margin:8px; padding:10px; width:100%; font-size:16px; }
    button { background:linear-gradient(45deg,#f00,#f70,#ff0,#0f0,#00f,#4b0082,#9400d3); color:#000; border:none; cursor:pointer; border-radius:8px; }
    .prisma { background:linear-gradient(45deg,#f00,#f70,#ff0,#0f0,#00f,#4b0082,#9400d3); -webkit-background-clip:text; color:transparent; }
    #joystick { position:absolute; bottom:30px; left:30px; width:80px; height:80px; background:rgba(255,255,255,0.2); border-radius:50%; display:none; }
    #knob { position:absolute; width:40px; height:40px; background:#fff; border-radius:50%; top:50%; left:50%; transform:translate(-50%,-50%); }
  </style>
</head>
<body>
  <div id="hud">
    ❤️ <span id="vida">100</span>% | 🍖 <span id="fome">100</span>% | 💧 <span id="sede">100</span>%<br>
    🕐 <span id="hora">06:00</span> | 🌸 <span id="estacao">Primavera</span>
  </div>

  <div id="login">
    <h1 class="prisma">🌈 PRISMARA</h1>
    <input type="text" id="nome" placeholder="Seu nome..." />
    <button onclick="entrar()">ENTRAR NO PRISMA</button>
  </div>

  <div id="sala">
    <h2>🛡️ MULTIPLAYER</h2>
    <button onclick="criarSala()">CRIAR SALA (5 jogadores)</button>
    <div id="codigo" style="font-size:20px; margin:15px; display:none;"></div>
    <input type="text" id="codeInput" placeholder="Código de 5 letras/números" />
    <button onclick="entrarSala()">ENTRAR NA SALA</button>
  </div>

  <div id="adm">
    <h2 class="prisma">🌀 MODO CRIADOR</h2>
    <input type="password" id="senha" placeholder="Senha secreta..." />
    <button onclick="ativarADM()">ATIVAR</button>
  </div>

  <div id="joystick"><div id="knob"></div></div>

  <script>
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, innerWidth/innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({antialias: true});
    renderer.setSize(innerWidth, innerHeight);
    document.body.appendChild(renderer.domElement);

    const noise = new SimplexNoise();
    let player = { x:0, y:5, z:0, vida:100, fome:100, sede:100, admin:false };
    let tempo = 360, estacao = 0;
    let mundo = {}, blocos = {};
    let emJogo = false, salaCodigo = "";

    // GERA MUNDO
    function gerarMundo() {
      for (let x = -50; x < 50; x++) {
        for (let z = -50; z < 50; z++) {
          const y = Math.floor(noise.noise2D(x*0.05, z*0.05)*10) + 3;
          const geo = new THREE.BoxGeometry(1,1,1);
          const mat = new THREE.MeshStandardMaterial({color: y > 6 ? 0x228B22 : y > 3 ? 0xF4A460 : 0x1E90FF});
          const cubo = new THREE.Mesh(geo, mat);
          cubo.position.set(x, y/2, z);
          scene.add(cubo);
          blocos[`${x},${Math.floor(y)},${z}`] = cubo;
        }
      }
      const light = new THREE.HemisphereLight(0xffffff, 0x444444, 1);
      scene.add(light);
      camera.position.set(0, 10, 10);
    }

    // HUD
    function atualizarHUD() {
      document.getElementById('vida').textContent = Math.floor(player.vida);
      document.getElementById('fome').textContent = Math.floor(player.fome);
      document.getElementById('sede').textContent = Math.floor(player.sede);
      const h = Math.floor(tempo/60)%24, m = Math.floor(tempo%60);
      document.getElementById('hora').textContent = `${h.toString().padStart(2,'0')}:${m.toString().padStart(2,'0')}`;
      document.getElementById('estacao').textContent = ['Primavera','Verão','Outono','Inverno'][estacao];
    }

    // LOOP
    function loop() {
      if (!emJogo) return;
      tempo = (tempo + 0.1) % 1440;
      if (tempo % 360 === 0) estacao = (estacao + 1) % 4;
      player.fome = Math.max(0, player.fome - 0.01);
      player.sede = Math.max(0, player.sede - 0.015);
      if (player.fome < 30) player.vida -= 0.02;
      if (Math.random() < 0.001) alert("⚡ EVENTO: Chuva de Meteoros!");
      atualizarHUD();
      renderer.render(scene, camera);
      requestAnimationFrame(loop);
    }

    // CONTROLES TOUCH
    const joystick = document.getElementById('joystick'), knob = document.getElementById('knob');
    let touchId = null;
    joystick.addEventListener('touchstart', e => { touchId = e.changedTouches[0].identifier; });
    joystick.addEventListener('touchmove', e => {
      if (touchId === null) return;
      const touch = Array.from(e.changedTouches).find(t => t.identifier === touchId);
      const rect = joystick.getBoundingClientRect();
      const dx = (touch.clientX - rect.left - 40) / 40;
      const dz = (touch.clientY - rect.top - 40) / 40;
      camera.position.x += dx * 0.1;
      camera.position.z += dz * 0.1;
      knob.style.transform = `translate(${dx*20}px, ${dz*20}px)`;
    });
    joystick.addEventListener('touchend', () => { touchId = null; knob.style.transform = 'translate(-50%, -50%)'; });

    // FUNÇÕES
    function entrar() {
      const nome = document.getElementById('nome').value.trim();
      if (!nome) return alert("Digite seu nome!");
      document.getElementById('login').style.display = 'none';
      document.getElementById('sala').style.display = 'block';
      gerarMundo();
      emJogo = true;
      document.getElementById('joystick').style.display = 'block';
      loop();
    }

    function criarSala() {
      salaCodigo = Math.random().toString(36).substring(2,7).toUpperCase();
      document.getElementById('codigo').textContent = salaCodigo;
      document.getElementById('codigo').style.display = 'block';
      alert(`Sala criada! Código: ${salaCodigo}\nLink: https://prismara-mobile.netlify.app/?sala=${salaCodigo}`);
    }

    function entrarSala() {
      const code = document.getElementById('codeInput').value.toUpperCase();
      if (code.length !== 5) return alert("Código inválido!");
      alert(`Entrando na sala ${code}...`);
      window.location.href = `?sala=${code}`;
    }

    function ativarADM() {
      if (document.getElementById('senha').value === 'Pablo_nacsimento123') {
        player.admin = true;
        alert('🌀 MODO CRIADOR ATIVADO! Toque 2x na tela pra voar.');
        document.getElementById('adm').style.display = 'none';
      } else {
        alert('Senha incorreta.');
      }
    }

    // Toque duplo = ADM
    let toque = 0;
    renderer.domElement.addEventListener('touchstart', () => {
      toque++;
      setTimeout(() => toque = 0, 500);
      if (toque === 2 && player.admin) {
        camera.position.y += 10;
      }
    });

    // Inicia
    document.getElementById('login').style.display = 'block';
  </script>
</body>
</html>
