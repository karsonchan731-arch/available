<!DOCTYPE html>
<html lang="zh-HK">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>一千萬格領土爭霸戰 - 多人連線版</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    body, html { width: 100%; height: 100%; overflow: hidden; background: #0f172a; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; color: #f8fafc; }
    #gameCanvas { display: block; width: 100vw; height: 100vh; cursor: crosshair; touch-action: none; }

    /* UI Overlay */
    .panel {
      position: fixed;
      background: rgba(15, 23, 42, 0.85); backdrop-filter: blur(8px);
      border: 1px solid rgba(255,255,255,0.15); border-radius: 10px;
      padding: 10px 14px; font-size: 13px; z-index: 10;
      box-shadow: 0 4px 16px rgba(0,0,0,0.4);
    }
    #topLeft { top: 12px; left: 12px; }
    #topRight { top: 12px; right: 12px; max-width: 280px; }
    #bottomLeft { bottom: 12px; left: 12px; display: flex; flex-direction: column; gap: 8px; }
    #bottomRight { bottom: 12px; right: 12px; padding: 8px; }

    .status-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; margin-right: 6px; background: #ef4444; }
    .status-dot.online { background: #22c55e; box-shadow: 0 0 8px #22c55e; }
    #coords { font-family: monospace; color: #94a3b8; margin-top: 4px; font-size: 12px; }

    .nation-btn, .ctrl-btn {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 6px 10px; margin: 4px 4px 0 0; border-radius: 6px;
      border: 2px solid transparent; cursor: pointer; font-weight: 600; font-size: 12px;
      color: #fff; background: rgba(255,255,255,0.1); transition: 0.15s;
    }
    .nation-btn:hover, .ctrl-btn:hover { background: rgba(255,255,255,0.2); }
    .nation-btn.active { border-color: #facc15; background: rgba(250, 204, 21, 0.25); }
    .nation-btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .color-swatch { width: 12px; height: 12px; border-radius: 3px; border: 1px solid #000; }

    #cooldownTimer { color: #fbbf24; font-size: 12px; margin-top: 6px; display: none; }
    #minimapCanvas { display: block; border-radius: 6px; border: 1px solid rgba(255,255,255,0.2); cursor: pointer; background: #0f172a; }

    /* Ban Overlay */
    #banScreen {
      position: fixed; inset: 0; background: rgba(127, 29, 29, 0.96);
      display: none; flex-direction: column; justify-content: center; align-items: center;
      z-index: 9999; text-align: center; padding: 20px;
    }
    #banScreen h1 { font-size: 36px; margin-bottom: 12px; color: #fecaca; }
    #banScreen p { font-size: 18px; color: #fff; }
  </style>
</head>
<body>

  <canvas id="gameCanvas"></canvas>

  <div id="topLeft" class="panel">
    <div><span id="connDot" class="status-dot"></span><span id="connText">正在連線至雲端...</span></div>
    <div id="coords">座標: (2000, 1250) | 縮放: 6.0x</div>
  </div>

  <div id="topRight" class="panel">
    <div style="font-weight:bold; margin-bottom:4px;">選擇勢力</div>
    <div id="nationButtons"></div>
    <div id="cooldownTimer"></div>
  </div>

  <div id="bottomLeft" class="panel">
    <div style="font-weight:bold; font-size:12px;">快速傳送首都 / 縮放</div>
    <div id="teleportButtons"></div>
    <div>
      <button class="ctrl-btn" id="zoomInBtn">＋ 放大</button>
      <button class="ctrl-btn" id="zoomOutBtn">－ 縮小</button>
    </div>
  </div>

  <div id="bottomRight" class="panel">
    <canvas id="minimapCanvas" width="160" height="100"></canvas>
  </div>

  <div id="banScreen">
    <h1>帳號已被永久封鎖</h1>
    <p id="banReason">原因：你開連點外掛</p>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
    import { getFirestore, doc, setDoc, getDoc, collection, onSnapshot, serverTimestamp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyCXoo0AAZGLdbh46-XDUeg3yCGMhuS-xeg",
      authDomain: "karson-f8609.firebaseapp.com",
      projectId: "karson-f8609",
      storageBucket: "karson-f8609.firebasestorage.app",
      messagingSenderId: "676333743337",
      appId: "1:676333743337:web:7a3259da397f2aec7f5478",
      measurementId: "G-Q4EG7RP7TN"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    const MAP_W = 4000;
    const MAP_H = 2500;
    const mapData = new Uint16Array(MAP_W * MAP_H);

    const NATIONS = [
      { id: 0, name: "中立", color: "#1e293b" },
      { id: 1, name: "赤焰帝國", color: "#ef4444", capX: 1200, capY: 900 },
      { id: 2, name: "蒼藍聯邦", color: "#3b82f6", capX: 2800, capY: 900 },
      { id: 3, name: "翡翠王國", color: "#10b981", capX: 2000, capY: 1700 },
      { id: 4, name: "黃金同盟", color: "#eab308", capX: 2000, capY: 700 }
    ];

    NATIONS.forEach(n => {
      if (n.id === 0) return;
      for (let dy = -3; dy <= 3; dy++) {
        for (let dx = -3; dx <= 3; dx++) {
          const x = n.capX + dx, y = n.capY + dy;
          if (x >= 0 && x < MAP_W && y >= 0 && y < MAP_H) {
            mapData[y * MAP_W + x] = n.id;
          }
        }
      }
    });

    let currentUser = null;
    let selectedNation = 1;
    let lastSwitchTime = Number(localStorage.getItem("lastNationSwitch") || 0);
    const COOLDOWN_MS = 60 * 60 * 1000;
    let clickTimestamps = [];
    const BAN_LIMIT = 1000;

    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d", { alpha: false });
    const miniCanvas = document.getElementById("minimapCanvas");
    const miniCtx = miniCanvas.getContext("2d");

    let camX = 2000, camY = 1250, zoom = 6;
    let isDragging = false, lastMX = 0, lastMY = 0, movedDist = 0;

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      render();
    }
    window.addEventListener("resize", resize);

    function renderMinimap() {
      const mw = miniCanvas.width, mh = miniCanvas.height;
      miniCtx.fillStyle = "#0f172a";
      miniCtx.fillRect(0, 0, mw, mh);

      NATIONS.forEach(n => {
        if (n.id === 0) return;
        miniCtx.fillStyle = n.color;
        const mx = (n.capX / MAP_W) * mw;
        const my = (n.capY / MAP_H) * mh;
        miniCtx.beginPath();
        miniCtx.arc(mx, my, 4, 0, Math.PI * 2);
        miniCtx.fill();
      });

      const vw = (canvas.width / zoom) * (mw / MAP_W);
      const vh = (canvas.height / zoom) * (mh / MAP_H);
      const vx = (camX / MAP_W) * mw - vw / 2;
      const vy = (camY / MAP_H) * mh - vh / 2;
      miniCtx.strokeStyle = "#facc15";
      miniCtx.lineWidth = 1.5;
      miniCtx.strokeRect(vx, vy, Math.max(4, vw), Math.max(4, vh));
    }

    function render() {
      const w = canvas.width, h = canvas.height;
      ctx.fillStyle = "#0f172a";
      ctx.fillRect(0, 0, w, h);

      const tileSize = zoom;
      const startX = Math.max(0, Math.floor(camX - w / (2 * tileSize)));
      const endX = Math.min(MAP_W - 1, Math.ceil(camX + w / (2 * tileSize)));
      const startY = Math.max(0, Math.floor(camY - h / (2 * tileSize)));
      const endY = Math.min(MAP_H - 1, Math.ceil(camY + h / (2 * tileSize)));

      for (let y = startY; y <= endY; y++) {
        const sy = Math.floor((y - camY) * tileSize + h / 2);
        const rowOffset = y * MAP_W;
        for (let x = startX; x <= endX; x++) {
          const nid = mapData[rowOffset + x];
          if (nid === 0) continue;
          const sx = Math.floor((x - camX) * tileSize + w / 2);
          ctx.fillStyle = NATIONS[nid].color;
          ctx.fillRect(sx, sy, Math.ceil(tileSize), Math.ceil(tileSize));

          if (tileSize >= 4) {
            ctx.fillStyle = "#000000";
            if (x > 0 && mapData[rowOffset + x - 1] !== nid) ctx.fillRect(sx, sy, 1, Math.ceil(tileSize));
            if (x < MAP_W - 1 && mapData[rowOffset + x + 1] !== nid) ctx.fillRect(sx + Math.ceil(tileSize) - 1, sy, 1, Math.ceil(tileSize));
            if (y > 0 && mapData[rowOffset - MAP_W + x] !== nid) ctx.fillRect(sx, sy, Math.ceil(tileSize), 1);
            if (y < MAP_H - 1 && mapData[rowOffset + MAP_W + x] !== nid) ctx.fillRect(sx, sy + Math.ceil(tileSize) - 1, Math.ceil(tileSize), 1);
          }
        }
      }

      ctx.font = "bold 13px sans-serif";
      ctx.textAlign = "center";
      NATIONS.forEach(n => {
        if (n.id === 0) return;
        if (mapData[n.capY * MAP_W + n.capX] !== n.id) return;
        const sx = (n.capX - camX) * tileSize + w / 2;
        const sy = (n.capY - camY) * tileSize + h / 2;
        if (sx < -100 || sx > w + 100 || sy < -50 || sy > h + 50) return;
        ctx.fillStyle = "rgba(0,0,0,0.75)";
        ctx.fillRect(sx - 42, sy - 26, 84, 20);
        ctx.fillStyle = "#fff";
        ctx.fillText(`👑 ${n.name}`, sx, sy - 11);
      });

      document.getElementById("coords").textContent = `座標: (${Math.round(camX)}, ${Math.round(camY)}) | 縮放: ${zoom.toFixed(1)}x`;
      renderMinimap();
    }

    async function checkAntiCheat() {
      const now = Date.now();
      clickTimestamps.push(now);
      clickTimestamps = clickTimestamps.filter(t => now - t <= 10000);
      if (clickTimestamps.length >= BAN_LIMIT) {
        await banUser("你開連點外掛");
        return true;
      }
      return false;
    }

    async function banUser(reason) {
      document.getElementById("banReason").textContent = `原因：${reason}`;
      document.getElementById("banScreen").style.display = "flex";
      localStorage.setItem("bannedReason", reason);
      if (currentUser) {
        try {
          await setDoc(doc(db, "bans", currentUser.uid), { reason, bannedAt: serverTimestamp() });
        } catch (e) {}
      }
    }

    async function claimTile(tx, ty) {
      if (tx < 0 || tx >= MAP_W || ty < 0 || ty >= MAP_H) return;
      if (await checkAntiCheat()) return;
      const idx = ty * MAP_W + tx;
      if (mapData[idx] === selectedNation) return;

      mapData[idx] = selectedNation;
      render();

      if (currentUser) {
        try {
          await setDoc(doc(db, "tiles", `${tx}_${ty}`), {
            x: tx, y: ty, nation: selectedNation, uid: currentUser.uid, updatedAt: serverTimestamp()
          });
        } catch (e) {
          console.error("寫入雲端失敗:", e);
        }
      }
    }

    canvas.addEventListener("pointerdown", e => {
      isDragging = true; movedDist = 0; lastMX = e.clientX; lastMY = e.clientY;
    });
    window.addEventListener("pointermove", e => {
      if (!isDragging) return;
      const dx = e.clientX - lastMX, dy = e.clientY - lastMY;
      movedDist += Math.hypot(dx, dy);
      camX = Math.max(0, Math.min(MAP_W, camX - dx / zoom));
      camY = Math.max(0, Math.min(MAP_H, camY - dy / zoom));
      lastMX = e.clientX; lastMY = e.clientY;
      render();
    });
    window.addEventListener("pointerup", e => {
      if (!isDragging) return;
      isDragging = false;
      if (movedDist < 6) {
        const tx = Math.floor((e.clientX - canvas.width / 2) / zoom + camX);
        const ty = Math.floor((e.clientY - canvas.height / 2) / zoom + camY);
        claimTile(tx, ty);
      }
    });
    canvas.addEventListener("wheel", e => {
      e.preventDefault();
      zoom = Math.max(0.4, Math.min(30, zoom * (e.deltaY < 0 ? 1.15 : 0.87)));
      render();
    }, { passive: false });

    function teleportTo(e) {
      const rect = miniCanvas.getBoundingClientRect();
      const x = Math.max(0, Math.min(rect.width, e.clientX - rect.left));
      const y = Math.max(0, Math.min(rect.height, e.clientY - rect.top));
      camX = (x / rect.width) * MAP_W;
      camY = (y / rect.height) * MAP_H;
      render();
    }
    miniCanvas.addEventListener("pointerdown", teleportTo);

    document.getElementById("zoomInBtn").onclick = () => { zoom = Math.min(30, zoom * 1.3); render(); };
    document.getElementById("zoomOutBtn").onclick = () => { zoom = Math.max(0.4, zoom * 0.75); render(); };

    const tpBox = document.getElementById("teleportButtons");
    NATIONS.filter(n => n.id > 0).forEach(n => {
      const btn = document.createElement("button");
      btn.className = "ctrl-btn";
      btn.innerHTML = `<span class="color-swatch" style="background:${n.color}"></span>${n.name.slice(0,2)}`;
      btn.onclick = () => { camX = n.capX; camY = n.capY; zoom = 8; render(); };
      tpBox.appendChild(btn);
    });

    function updateNationUI() {
      const box = document.getElementById("nationButtons");
      const timer = document.getElementById("cooldownTimer");
      const now = Date.now();
      const remain = Math.max(0, COOLDOWN_MS - (now - lastSwitchTime));
      const inCooldown = lastSwitchTime > 0 && remain > 0;

      box.innerHTML = "";
      NATIONS.filter(n => n.id > 0).forEach(n => {
        const btn = document.createElement("button");
        btn.className = "nation-btn" + (selectedNation === n.id ? " active" : "");
        btn.disabled = inCooldown && selectedNation !== n.id;
        btn.innerHTML = `<span class="color-swatch" style="background:${n.color}"></span>${n.name}`;
        btn.onclick = () => {
          if (selectedNation === n.id || inCooldown) return;
          selectedNation = n.id;
          lastSwitchTime = Date.now();
          localStorage.setItem("lastNationSwitch", String(lastSwitchTime));
          updateNationUI();
        };
        box.appendChild(btn);
      });

      if (inCooldown) {
        const mins = Math.floor(remain / 60000);
        const secs = Math.floor((remain % 60000) / 1000);
        timer.style.display = "block";
        timer.textContent = `切換冷卻中：${mins} 分 ${secs} 秒`;
      } else {
        timer.style.display = "none";
      }
    }
    setInterval(updateNationUI, 1000);

    async function initCloud() {
      const localBan = localStorage.getItem("bannedReason");
      if (localBan) { banUser(localBan); return; }

      try {
        await signInAnonymously(auth);
      } catch (err) {
        document.getElementById("connText").textContent = "雲端連線失敗（單機模式）";
        console.error(err);
      }

      onAuthStateChanged(auth, async user => {
        if (!user) return;
        currentUser = user;
        document.getElementById("connDot").classList.add("online");
        document.getElementById("connText").textContent = `雲端已連線 (${user.uid.slice(0, 6)})`;

        const banDoc = await getDoc(doc(db, "bans", user.uid));
        if (banDoc.exists()) {
          banUser(banDoc.data().reason || "你開連點外掛");
          return;
        }

        onSnapshot(collection(db, "tiles"), snapshot => {
          snapshot.docChanges().forEach(change => {
            if (change.type === "added" || change.type === "modified") {
              const d = change.doc.data();
              if (d.x >= 0 && d.x < MAP_W && d.y >= 0 && d.y < MAP_H) {
                mapData[d.y * MAP_W + d.x] = d.nation;
              }
            }
          });
          render();
        });
      });
    }

    updateNationUI();
    resize();
    initCloud();
  </script>
</body>
</html>
