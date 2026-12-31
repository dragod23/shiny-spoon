<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>🎄   С Новым годом!</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body {
    width: 100%; height: 100%; overflow: hidden;
    background: #0a1a3a;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  canvas {
    position: fixed; top: 0; left: 0;
    width: 100%; height: 100%;
    display: block;
  }
  .overlay {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    padding: 16px 20px 28px;
    text-align: center;
    color: #fff;
    z-index: 10;
    background: linear-gradient(180deg,
      transparent 0%,
      rgba(5, 15, 40, 0.55) 30%,
      rgba(5, 15, 40, 0.92) 100%);
  }
  .overlay h1 {
    font-size: clamp(22px, 6vw, 32px);
    font-weight: 800;
    margin-bottom: 10px;
    background: linear-gradient(90deg, #ffd700, #ff6b9d, #7dd3fc, #ffd700);
    background-size: 200% auto;
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: shimmer 3s linear infinite;
    filter: drop-shadow(0 0 12px rgba(255, 215, 0, 0.4));
  }
  @keyframes shimmer { to { background-position: 200% center; } }
  .overlay p {
    font-size: clamp(13px, 3.5vw, 16px);
    line-height: 1.5;
    color: rgba(255, 255, 255, 0.92);
    margin-bottom: 18px;
  }
  #btn {
    background: linear-gradient(135deg, #ff4757, #ff6b9d);
    color: #fff;
    border: none;
    padding: 14px 34px;
    border-radius: 999px;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 8px 24px rgba(255, 71, 87, 0.45);
    transition: transform 0.15s, box-shadow 0.15s;
  }
  #btn:active {
    transform: scale(0.95);
    box-shadow: 0 4px 12px rgba(255, 71, 87, 0.4);
  }
</style>
</head>
<body>

<canvas id="scene"></canvas>

<div class="overlay">
  <h1>🎄   С Новым годом! 🎄  </h1>
  <p>Пусть этот год принесёт счастье, удачу<br>и исполнение желаний!</p>
  <button id="btn">🎁   Поздравить друзей</button>
</div>

<script>
(function () {
  const canvas = document.getElementById('scene');
  const ctx = canvas.getContext('2d');

  let W, H, dpr;
  let cx, topY, bottomY, maxW;
  let tiers = [];
  let bgStars = [];
  let snow = [];
  let ornaments = [];
  let gifts = [];

  /* ---------- Инициализация размеров ---------- */
  function resize() {
    dpr = window.devicePixelRatio || 1;
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = W * dpr;
    canvas.height = H * dpr;
    canvas.style.width = W + 'px';
    canvas.style.height = H + 'px';
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    cx = W / 2;
    topY = H * 0.08;
    bottomY = H * 0.62;
    maxW = Math.min(W * 0.75, 380, (bottomY - topY) * 1.4);

    buildTiers();
    initBgStars();
    initSnow();
    initOrnaments();
    initGifts();
  }

  function buildTiers() {
    const Ht = bottomY - topY;
    tiers = [
      { y1: topY,              y2: topY + Ht * 0.42, w: maxW * 0.42 },
      { y1: topY + Ht * 0.22,  y2: topY + Ht * 0.70, w: maxW * 0.68 },
      { y1: topY + Ht * 0.45,  y2: bottomY,          w: maxW        }
    ];
  }

  function initBgStars() {
    bgStars = [];
    for (let i = 0; i < 100; i++) {
      bgStars.push({
        x: Math.random() * W,
        y: Math.random() * H * 0.62,
        r: Math.random() * 1.6 + 0.3,
        phase: Math.random() * Math.PI * 2,
        speed: 0.5 + Math.random() * 1.6
      });
    }
  }

  function initSnow() {
    snow = [];
    const count = Math.floor((W * H) / 9000);
    for (let i = 0; i < count; i++) {
      snow.push({
        x: Math.random() * W,
        y: Math.random() * H,
        r: Math.random() * 2.4 + 0.5,
        vy: 0.35 + Math.random() * 0.9,
16:30
drift: Math.random() * Math.PI * 2,
        driftSpeed: 0.01 + Math.random() * 0.02,
        driftAmp: 0.3 + Math.random() * 0.6
      });
    }
  }

  function initOrnaments() {
    ornaments = [];
    const colors = ['#ff4757', '#ffd700', '#2ed573', '#1e90ff', '#ff6bff', '#ff8c00', '#ff3b9a'];
    const target = 34;
    let tries = 0;
    while (ornaments.length < target && tries < 2000) {
      tries++;
      const y = topY + Math.random() * (bottomY - topY) * 0.95;
      const t = (y - topY) / (bottomY - topY);
      const halfW = (maxW / 2) * t * 0.88;
      const x = cx + (Math.random() * 2 - 1) * halfW;
      let ok = true;
      for (const o of ornaments) {
        if (Math.hypot(o.x - x, o.y - y) < 16) { ok = false; break; }
      }
      if (!ok) continue;
      ornaments.push({
        x, y,
        r: 4 + Math.random() * 3.5,
        color: colors[(Math.random() * colors.length) | 0],
        phase: Math.random() * Math.PI * 2,
        speed: 0.8 + Math.random() * 2.4
      });
    }
  }

  function initGifts() {
    gifts = [
      { gx: cx - 92, w: 42, h: 34, color: '#e74c3c', ribbon: '#f1c40f' },
      { gx: cx - 40, w: 52, h: 44, color: '#3498db', ribbon: '#ffffff' },
      { gx: cx + 28, w: 46, h: 38, color: '#27ae60', ribbon: '#f1c40f' },
      { gx: cx + 82, w: 36, h: 30, color: '#9b59b6', ribbon: '#ffffff' }
    ];
  }

  /* ---------- Отрисовка ---------- */
  function drawBackground() {
    const g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0,    '#0a1a3a');
    g.addColorStop(0.5,  '#152a52');
    g.addColorStop(1,    '#2a1a4a');
    ctx.fillStyle = g;
    ctx.fillRect(0, 0, W, H);

    // Мягкое свечение за ёлкой
    const glow = ctx.createRadialGradient(
      cx, (topY + bottomY) / 2, 40,
      cx, (topY + bottomY) / 2, maxW * 1.5
    );
    glow.addColorStop(0,    'rgba(255, 215, 0, 0.09)');
    glow.addColorStop(0.5,  'rgba(100, 200, 255, 0.05)');
    glow.addColorStop(1,    'rgba(0,0,0,0)');
    ctx.fillStyle = glow;
    ctx.fillRect(0, 0, W, H);
  }

  function drawBgStars(time) {
    for (const s of bgStars) {
      const tw = 0.5 + 0.5 * Math.sin(time * s.speed + s.phase);
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(255,255,255,${0.2 + 0.75 * tw})`;
      ctx.fill();
    }
  }

  function drawGround() {
    const gy = bottomY + 30;
    const g = ctx.createRadialGradient(cx, gy, 0, cx, gy, maxW * 0.75);
    g.addColorStop(0,   'rgba(255,255,255,0.55)');
    g.addColorStop(0.6, 'rgba(255,255,255,0.15)');
    g.addColorStop(1,   'rgba(255,255,255,0)');
    ctx.beginPath();
    ctx.ellipse(cx, gy, maxW * 0.75, 18, 0, 0, Math.PI * 2);
    ctx.fillStyle = g;
    ctx.fill();
  }

  function drawStarPath(cx_, cy_, r, points, inner) {
    ctx.beginPath();
    for (let i = 0; i < points * 2; i++) {
      const angle = (Math.PI * i / points) - Math.PI / 2;
      const rad = (i % 2 === 0) ? r : r * inner;
      const x = cx_ + Math.cos(angle) * rad;
      const y = cy_ + Math.sin(angle) * rad;
      if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    ctx.closePath();
  }

  function drawTree(time) {
    // Ствол
    ctx.fillStyle = '#3d2817';
    ctx.fillRect(cx - 14, bottomY - 12, 28, 42);

    // Ярусы
    for (const tier of tiers) {
      ctx.beginPath();
      ctx.moveTo(cx, tier.y1);
      ctx.lineTo(cx - tier.w / 2, tier.y2);
      ctx.lineTo(cx + tier.w / 2, tier.y2);
      ctx.closePath();

      const grad = ctx.createLinearGradient(cx, tier.y1, cx, tier.y2);
      grad.addColorStop(0, '#0f7a3a');
      grad.addColorStop(1, '#054d1f');
      ctx.fillStyle = grad;
      ctx.fill();

      // Снег по нижней кромке
      ctx.beginPath();
      ctx.moveTo(cx - tier.w / 2, tier.y2);
      ctx.lineTo(cx + tier.w / 2, tier.y2);
      ctx.lineWidth = 3;
      ctx.strokeStyle = 'rgba(220, 240, 255, 0.75)';
      ctx.lineCap = 'round';
      ctx.stroke();
    }

    // Звезда-верхушка
    const starY = topY - 8;
16:30
const pulse = 0.85 + 0.15 * Math.sin(time * 3);
    ctx.shadowBlur = 25;
    ctx.shadowColor = '#ffd700';
    ctx.fillStyle = '#ffd700';
    drawStarPath(cx, starY, 20 * pulse, 5, 0.45);
    ctx.fill();
    ctx.shadowBlur = 0;
    ctx.fillStyle = '#fff8b0';
    drawStarPath(cx, starY, 11 * pulse, 5, 0.45);
    ctx.fill();
  }

  function drawEdgeLights(time) {
    for (let ti = 0; ti < tiers.length; ti++) {
      const tier = tiers[ti];
      const steps = 6;
      for (let side = -1; side <= 1; side += 2) {
        for (let i = 0; i <= steps; i++) {
          const t = i / steps;
          const x = cx + side * (tier.w / 2) * t;
          const y = tier.y1 + (tier.y2 - tier.y1) * t;
          const phase = ti * 0.7 + side * 0.5 + i * 0.4;
          const glow = 0.5 + 0.5 * Math.sin(time * 2.2 + phase);
          const color = ['#ffeb3b', '#ff6b9d', '#7dd3fc'][(ti + i) % 3];

          ctx.globalAlpha = 0.35 * glow;
          ctx.beginPath();
          ctx.arc(x, y, 9, 0, Math.PI * 2);
          ctx.fillStyle = color;
          ctx.fill();

          ctx.globalAlpha = 0.6 + 0.4 * glow;
          ctx.beginPath();
          ctx.arc(x, y, 3, 0, Math.PI * 2);
          ctx.fillStyle = color;
          ctx.fill();
        }
      }
    }
    ctx.globalAlpha = 1;
  }

  function drawOrnaments(time) {
    for (const o of ornaments) {
      const glow = 0.5 + 0.5 * Math.sin(time * o.speed + o.phase);

      // Свечение
      ctx.globalAlpha = 0.18 * glow;
      ctx.beginPath();
      ctx.arc(o.x, o.y, o.r * 2.4, 0, Math.PI * 2);
      ctx.fillStyle = o.color;
      ctx.fill();

      // Шарик
      ctx.globalAlpha = 1;
      ctx.beginPath();
      ctx.arc(o.x, o.y, o.r, 0, Math.PI * 2);
      ctx.fillStyle = o.color;
      ctx.fill();

      // Блик
      ctx.beginPath();
      ctx.arc(o.x - o.r * 0.32, o.y - o.r * 0.35, o.r * 0.34, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(255,255,255,0.8)';
      ctx.fill();
    }
  }

  function drawGifts() {
    const baseY = bottomY + 30;
    for (const g of gifts) {
      const x = g.gx - g.w / 2;
      const y = baseY - g.h;

      // Тень
      ctx.fillStyle = 'rgba(0,0,0,0.35)';
      ctx.beginPath();
      ctx.ellipse(g.gx, baseY + 3, g.w * 0.6, 5, 0, 0, Math.PI * 2);
      ctx.fill();

      // Коробка
      ctx.fillStyle = g.color;
      ctx.fillRect(x, y, g.w, g.h);

      // Ленточка вертикальная
      ctx.fillStyle = g.ribbon;
      ctx.fillRect(g.gx - 3, y, 6, g.h);

      // Ленточка горизонтальная
      ctx.fillRect(x, y + g.h / 2 - 3, g.w, 6);

      // Бант
      ctx.beginPath();
      ctx.arc(g.gx - 6, y, 6, 0, Math.PI * 2);
      ctx.arc(g.gx + 6, y, 6, 0, Math.PI * 2);
      ctx.fillStyle = g.ribbon;
      ctx.fill();

      // Узелок
      ctx.beginPath();
      ctx.arc(g.gx, y, 4, 0, Math.PI * 2);
      ctx.fillStyle = g.color;
      ctx.fill();
    }
  }

  function drawSnow(time) {
    for (const p of snow) {
      p.y += p.vy;
      p.x += Math.sin(time * p.driftSpeed + p.drift) * p.driftAmp;
      if (p.y > H + 10) {
        p.y = -10;
        p.x = Math.random() * W;
      }
      if (p.x < -10) p.x = W + 10;
      if (p.x > W + 10) p.x = -10;

      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(255,255,255,0.85)';
      ctx.fill();
    }
  }

  /* ---------- Главный цикл ---------- */
  let start = performance.now();
  function loop(now) {
    const time = (now - start) / 1000;

    ctx.clearRect(0, 0, W, H);

    drawBackground();
    drawBgStars(time);
    drawGround();
    drawTree(time);
    drawEdgeLights(time);
    drawOrnaments(time);
    drawGifts();
    drawSnow(time);

    requestAnimationFrame(loop);
  }

  /* ---------- Telegram SDK ---------- */
  let tg = null;
  if (window.Telegram && window.Telegram.WebApp) {
    tg = window.Telegram.WebApp;
    try {
      tg.ready();
      tg.expand();
      tg.setHeaderColor('#0a1a3a');
      tg.setBackgroundColor('#0a1a3a');
    } catch (e) { /* старые версии */ }
  }
16:30
/* ---------- Кнопка «Поздравить друзей» ---------- */
  const btn = document.getElementById('btn');
  const shareText =
    '🎄   С Новым годом! 🎄  \n\n' +
    'Пусть этот год принесёт счастье, удачу и исполнение желаний!';

  btn.addEventListener('click', () => {
    const url = location.href;

    // 1) Внутри Telegram — шарим через share-ссылку
    if (tg && tg.initData && url.startsWith('http')) {
      const shareUrl =
        'https://t.me/share/url?url=' + encodeURIComponent(url) +
        '&text=' + encodeURIComponent(shareText);
      try {
        tg.openTelegramLink(shareUrl);
        return;
      } catch (e) { /* fallback ниже */ }
    }

    // 2) В обычном браузере — системный share
    if (navigator.share) {
      navigator.share({ title: 'С Новым годом!', text: shareText, url }).catch(() => {});
      return;
    }

    // 3) Совсем fallback — копируем в буфер
    if (navigator.clipboard) {
      navigator.clipboard.writeText(shareText + '\n' + url).then(() => {
        const old = btn.textContent;
        btn.textContent = '✅   Скопировано!';
        setTimeout(() => (btn.textContent = old), 2000);
      });
    }
  });

  /* ---------- Старт ---------- */
  window.addEventListener('resize', resize);
  resize();
  requestAnimationFrame(loop);
})();
</script>

</body>
</html>
