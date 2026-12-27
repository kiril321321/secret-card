<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Секретный дроп</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #1f1428 0%, #0d0912 100%);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #fff;
      padding: 20px;
      overflow: hidden;
    }

    .hint {
      font-size: 14px;
      color: rgba(255, 255, 255, 0.72);
      margin-bottom: 16px;
      text-align: center;
    }

    .card-wrapper {
      position: relative;
      width: 100%;
      max-width: 340px;
      height: 460px;
      border-radius: 24px;
      overflow: hidden;
      box-shadow: 0 20px 60px rgba(255, 64, 129, 0.22), 0 0 0 1px rgba(255, 255, 255, 0.12);
      user-select: none;
    }

    .secret-content {
      position: absolute;
      inset: 0;
      background: linear-gradient(155deg, #271329 0%, #140c1a 100%);
      display: flex;
      flex-direction: column;
      padding: 14px;
      gap: 12px;
    }

    .photo-box {
      flex: 1;
      width: 100%;
      border-radius: 18px;
      overflow: hidden;
      background: #0d0912;
    }

    .photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .caption-bar {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 6px;
      padding-bottom: 2px;
    }

    .secret-title {
      font-size: 19px;
      font-weight: 700;
      background: linear-gradient(90deg, #ff7eb3, #ffd1dc);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .secret-tag {
      display: inline-block;
      padding: 7px 14px;
      border-radius: 999px;
      background: rgba(255, 126, 179, 0.18);
      border: 1px solid rgba(255, 126, 179, 0.45);
      font-size: 13px;
      color: #ffd1dc;
    }

    canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      touch-action: none;
      cursor: pointer;
      transition: opacity 0.7s ease;
    }

    canvas.cleared {
      opacity: 0;
      pointer-events: none;
    }

    .reset-btn {
      margin-top: 16px;
      background: transparent;
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: rgba(255, 255, 255, 0.65);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 13px;
      cursor: pointer;
      opacity: 0;
      transition: opacity 0.5s ease;
    }

    .reset-btn.visible {
      opacity: 1;
    }

    .heart-particle {
      position: fixed;
      font-size: 20px;
      pointer-events: none;
      animation: floatUp 2.6s ease-out forwards;
      z-index: 100;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.8); opacity: 1; }
      100% { transform: translateY(-180px) scale(1.3); opacity: 0; }
    }
  </style>
</head>
<body>

  <div class="hint">Сотри защитный слой пальцем ✨</div>

  <div class="card-wrapper" id="card">
    <div class="secret-content">
      <div class="photo-box">
        <img src="./photo.jpg" alt="Секретное фото" />
      </div>
      <div class="caption-bar">
        <div class="secret-title">Эксклюзив для тебя 🦶</div>
        <div class="secret-tag">Только по подписке на обнимашки</div>
      </div>
    </div>
    <canvas id="scratch"></canvas>
  </div>

  <button class="reset-btn" id="resetBtn">Стереть ещё раз</button>

  <script>
    const canvas = document.getElementById('scratch');
    const ctx = canvas.getContext('2d');
    const card = document.getElementById('card');
    const resetBtn = document.getElementById('resetBtn');

    let isDrawing = false;
    let isCleared = false;

    function initCanvas() {
      const rect = card.getBoundingClientRect();
      canvas.width = rect.width;
      canvas.height = rect.height;
      canvas.classList.remove('cleared');
      resetBtn.classList.remove('visible');
      isCleared = false;

      const grad = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
      grad.addColorStop(0, '#c7b8d4');
      grad.addColorStop(0.5, '#e6d8ea');
      grad.addColorStop(1, '#b5a2c7');
      ctx.globalCompositeOperation = 'source-over';
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      for (let i = 0; i < 400; i++) {
        ctx.fillStyle = `rgba(255,255,255,${Math.random() * 0.25})`;
        ctx.beginPath();
        ctx.arc(Math.random() * canvas.width, Math.random() * canvas.height, Math.random() * 2, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.fillStyle = 'rgba(40, 22, 54, 0.78)';
      ctx.font = '600 20px -apple-system, BlinkMacSystemFont, sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('Потри здесь ✨', canvas.width / 2, canvas.height / 2 - 12);
      ctx.font = '400 13px -apple-system, BlinkMacSystemFont, sans-serif';
      ctx.fillStyle = 'rgba(40, 22, 54, 0.58)';
      ctx.fillText('внутри секрет', canvas.width / 2, canvas.height / 2 + 16);
    }

    function getPos(e) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return { x: clientX - rect.left, y: clientY - rect.top };
    }

    function scratch(e) {
      if (!isDrawing || isCleared) return;
      e.preventDefault();
      const pos = getPos(e);
      ctx.globalCompositeOperation = 'destination-out';
      ctx.beginPath();
      ctx.arc(pos.x, pos.y, 26, 0, Math.PI * 2);
      ctx.fill();
      checkProgress();
    }

    function checkProgress() {
      const pixels = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
      let transparent = 0;
      const total = pixels.length / 4;
      for (let i = 3; i < pixels.length; i += 16) {
        if (pixels[i] < 128) transparent++;
      }
      const percent = (transparent / (total / 4)) * 100;
      if (percent > 48 && !isCleared) {
        isCleared = true;
        canvas.classList.add('cleared');
        resetBtn.classList.add('visible');
        spawnHearts();
      }
    }

    function spawnHearts() {
      const icons = ['💗', '🤍', '✨', '💖', '🦶'];
      const rect = card.getBoundingClientRect();
      for (let i = 0; i < 22; i++) {
        setTimeout(() => {
          const el = document.createElement('div');
          el.className = 'heart-particle';
          el.textContent = icons[Math.floor(Math.random() * icons.length)];
          el.style.left = rect.left + Math.random() * rect.width + 'px';
          el.style.top = rect.top + rect.height * 0.6 + 'px';
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 2700);
        }, i * 70);
      }
    }

    canvas.addEventListener('mousedown', () => (isDrawing = true));
    canvas.addEventListener('mousemove', scratch);
    window.addEventListener('mouseup', () => (isDrawing = false));

    canvas.addEventListener('touchstart', (e) => { isDrawing = true; scratch(e); }, { passive: false });
    canvas.addEventListener('touchmove', scratch, { passive: false });
    window.addEventListener('touchend', () => (isDrawing = false));

    resetBtn.addEventListener('click', initCanvas);
    window.addEventListener('resize', () => { if (!isCleared) initCanvas(); });

    initCanvas();
  </script>
</body>
</html>
