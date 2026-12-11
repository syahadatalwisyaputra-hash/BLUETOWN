# BLUETOWN
GAME KUDA 
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mini Pony Town - Winter Edition</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Courier New', Courier, monospace;
      user-select: none;
    }
    body {
      background-color: #1e2433;
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      padding: 10px;
    }
    #game-wrapper {
      position: relative;
      border: 4px solid #4a5878;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
      background: #cfdcf0;
    }
    canvas {
      display: block;
      image-rendering: pixelated;
    }
    /* Panel Kustomisasi Atas */
    #top-ui {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(25, 30, 45, 0.75);
      padding: 8px 12px;
      border-radius: 8px;
      backdrop-filter: blur(4px);
      font-size: 13px;
    }
    .color-group {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    input[type="color"] {
      border: none;
      width: 26px;
      height: 26px;
      cursor: pointer;
      background: none;
    }
    /* Panel Aksi & Chat Bawah */
    #bottom-ui {
      width: 100%;
      max-width: 800px;
      margin-top: 10px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: space-between;
      background: #283147;
      padding: 10px;
      border-radius: 8px;
    }
    .pose-buttons {
      display: flex;
      gap: 6px;
    }
    button {
      background: #4e6394;
      color: white;
      border: none;
      padding: 8px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: bold;
      transition: background 0.2s;
    }
    button:hover {
      background: #647db8;
    }
    button.active {
      background: #e09f3e;
      color: #1e2433;
    }
    .chat-box {
      display: flex;
      flex: 1;
      min-width: 220px;
      gap: 6px;
    }
    input[type="text"] {
      flex: 1;
      padding: 8px 10px;
      border-radius: 6px;
      border: none;
      outline: none;
      background: #1b2232;
      color: #fff;
    }
  </style>
</head>
<body>

  <div id="game-wrapper">
    <div id="top-ui">
      <div class="color-group">
        <label>Tubuh: <input type="color" id="bodyColor" value="#f4a261"></label>
        <label>Rambut: <input type="color" id="maneColor" value="#2a9d8f"></label>
      </div>
      <div>Gunakan <b>WASD / Panah</b> untuk jalan</div>
    </div>
    <canvas id="gameCanvas" width="800" height="500"></canvas>
  </div>

  <div id="bottom-ui">
    <div class="pose-buttons">
      <button id="btn-stand" class="active" onclick="setPose('stand')">Berdiri</button>
      <button id="btn-sit" onclick="setPose('sit')">Duduk</button>
      <button id="btn-sleep" onclick="setPose('sleep')">Tidur</button>
    </div>
    <form class="chat-box" onsubmit="sendChat(event)">
      <input type="text" id="chatInput" placeholder="Ketik pesan di sini..." maxlength="40">
      <button type="submit">Kirim</button>
    </form>
  </div>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // Data Pemain
    const player = {
      name: "Kamu",
      x: 400,
      y: 280,
      speed: 2.5,
      dir: 1, // 1 = kanan, -1 = kiri
      pose: 'stand', // stand, sit, sleep
      bodyColor: '#f4a261',
      maneColor: '#2a9d8f',
      chat: "Halo semuanya!",
      chatTimer: 240,
      walkFrame: 0
    };

    // Data NPC (Karakter lain di kota)
    const npcs = [
      { name: "San", x: 250, y: 160, dir: 1, pose: 'sit', bodyColor: '#222222', maneColor: '#111111', chat: "berapa trs san", chatTimer: 300 },
      { name: "Luna", x: 340, y: 240, dir: -1, pose: 'sit', bodyColor: '#f8c8dc', maneColor: '#ff69b4', chat: "Iyee iyeee", chatTimer: 200 },
      { name: "Woody", x: 460, y: 370, dir: 1, pose: 'stand', bodyColor: '#f5f5f5', maneColor: '#ffd166', chat: "Howdy woody! #wlw", chatTimer: 350 },
      { name: "Shadow", x: 560, y: 210, dir: -1, pose: 'sleep', bodyColor: '#3d405b', maneColor: '#e07a5f', chat: "Zzz...", chatTimer: 400 },
      { name: "Mint", x: 180, y: 330, dir: 1, pose: 'stand', bodyColor: '#a8dadc', maneColor: '#457b9d', chat: "Dingin banget hari ini!", chatTimer: 180 }
    ];

    const npcQuotes = [
      "Halo!", "Lagi ngapain?", "Cuacanya bersalju ya", "Keren banget skin-nya!",
      "Iyee iyeee", "Sini duduk bareng", "Wkwkwk", "Howdy!"
    ];

    // Dekorasi Kota Salju
    const trees = [
      { x: 110, y: 120 }, { x: 680, y: 140 }, { x: 130, y: 410 },
      { x: 690, y: 390 }, { x: 480, y: 130 }
    ];

    // Input Keyboard
    const keys = {};
    window.addEventListener('keydown', e => keys[e.key.toLowerCase()] = true);
    window.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);

    // Kustomisasi Warna
    document.getElementById('bodyColor').addEventListener('input', e => player.bodyColor = e.target.value);
    document.getElementById('maneColor').addEventListener('input', e => player.maneColor = e.target.value);

    // Ubah Pose
    function setPose(newPose) {
      player.pose = newPose;
      document.querySelectorAll('.pose-buttons button').forEach(btn => btn.classList.remove('active'));
      document.getElementById('btn-' + newPose).classList.add('active');
    }

    // Kirim Pesan Chat
    function sendChat(e) {
      e.preventDefault();
      const input = document.getElementById('chatInput');
      if (input.value.trim() !== "") {
        player.chat = input.value.trim();
        player.chatTimer = 300; // Tampil sekitar 5 detik
        input.value = "";
      }
    }

    // Update Logika Game
    function update() {
      let moving = false;
      let dx = 0, dy = 0;

      if (keys['w'] || keys['arrowup']) { dy -= 1; moving = true; }
      if (keys['s'] || keys['arrowdown']) { dy += 1; moving = true; }
      if (keys['a'] || keys['arrowleft']) { dx -= 1; player.dir = -1; moving = true; }
      if (keys['d'] || keys['arrowright']) { dx += 1; player.dir = 1; moving = true; }

      if (moving) {
        if (player.pose !== 'stand') setPose('stand');
        // Normalisasi kecepatan diagonal
        const len = Math.hypot(dx, dy);
        player.x += (dx / len) * player.speed;
        player.y += (dy / len) * player.speed;

        // Batas area kanvas
        player.x = Math.max(30, Math.min(canvas.width - 30, player.x));
        player.y = Math.max(70, Math.min(canvas.height - 30, player.y));
        player.walkFrame += 0.2;
      } else {
        player.walkFrame = 0;
      }

      if (player.chatTimer > 0) player.chatTimer--;

      // Update Chat NPC Acak
      npcs.forEach(npc => {
        if (npc.chatTimer > 0) {
          npc.chatTimer--;
        } else if (Math.random() < 0.005) {
          npc.chat = npcQuotes[Math.floor(Math.random() * npcQuotes.length)];
          npc.chatTimer = 250;
        }
      });
    }

    // Menggambar Pohon Salju
    function drawSnowTree(x, y) {
      // Bayangan
      ctx.fillStyle = "rgba(100, 120, 150, 0.3)";
      ctx.beginPath();
      ctx.ellipse(x, y + 10, 26, 10, 0, 0, Math.PI * 2);
      ctx.fill();

      // Batang
      ctx.fillStyle = "#5c4033";
      ctx.fillRect(x - 5, y - 10, 10, 20);

      // Daun & Salju bertingkat
      const layers = [
        { yOff: -10, w: 32, h: 25 },
        { yOff: -28, w: 26, h: 22 },
        { yOff: -44, w: 18, h: 18 }
      ];
      layers.forEach(l => {
        ctx.fillStyle = "#2d5a4c";
        ctx.beginPath();
        ctx.moveTo(x - l.w, y + l.yOff);
        ctx.lineTo(x + l.w, y + l.yOff);
        ctx.lineTo(x, y + l.yOff - l.h);
        ctx.fill();

        // Tumpukan salju di ujung pohon
        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.moveTo(x - l.w * 0.6, y + l.yOff - l.h * 0.4);
        ctx.lineTo(x + l.w * 0.6, y + l.yOff - l.h * 0.4);
        ctx.lineTo(x, y + l.yOff - l.h);
        ctx.fill();
      });
    }

    // Menggambar Karakter Kuda Poni (Pixel Style)
    function drawPony(p) {
      ctx.save();
      ctx.translate(p.x, p.y);

      // Bayangan di salju
      ctx.fillStyle = "rgba(80, 100, 130, 0.35)";
      ctx.beginPath();
      ctx.ellipse(0, 14, 18, 7, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.scale(p.dir, 1);

      const bounce = p.walkFrame > 0 ? Math.abs(Math.sin(p.walkFrame)) * 3 : 0;
      const yOffset = p.pose === 'sit' ? 5 : (p.pose === 'sleep' ? 10 : -bounce);

      // Ekor
      ctx.fillStyle = p.maneColor;
      ctx.fillRect(-20, -2 + yOffset, 8, 12);

      // Kaki
      ctx.fillStyle = p.bodyColor;
      if (p.pose === 'stand') {
        const legSwing = Math.sin(p.walkFrame) * 3;
        ctx.fillRect(-10 - legSwing, 4, 5, 10);
        ctx.fillRect(6 + legSwing, 4, 5, 10);
      } else if (p.pose === 'sit') {
        ctx.fillRect(6, 7, 8, 6);
      }

      // Badan
      ctx.fillStyle = p.bodyColor;
      if (p.pose === 'sleep') {
        ctx.fillRect(-16, 2, 30, 11);
      } else {
        ctx.fillRect(-13, -5 + yOffset, 24, 13);
      }

      // Kepala
      const headX = p.pose === 'sleep' ? 8 : 6;
      const headY = p.pose === 'sleep' ? -2 : -17 + yOffset;
      ctx.fillRect(headX, headY, 15, 14);

      // Telinga
      ctx.fillRect(headX + 1, headY - 4, 4, 5);

      // Surai / Rambut
      ctx.fillStyle = p.maneColor;
      ctx.fillRect(headX - 3, headY - 2, 16, 6);
      ctx.fillRect(headX - 4, headY + 2, 6, 10);

      // Mata
      ctx.fillStyle = "#111";
      if (p.pose === 'sleep') {
        ctx.fillRect(headX + 9, headY + 7, 4, 2); // Mata tertutup
      } else {
