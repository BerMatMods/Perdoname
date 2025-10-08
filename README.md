
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>¡Perdóname! 🥺</title>
  <!-- Fuentes: Poppins para el cuerpo, Dancing Script para créditos -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@700&family=Dancing+Script:wght@700&display=swap" rel="stylesheet">
  <style>
    /* === FONDO ESPACIAL === */
    #space-bg {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: -2;
      background: linear-gradient(to bottom, #0b0c2a, #1a1b3a, #2a1f4d);
      overflow: hidden;
    }

    /* === CRÉDITOS === */
    .credits {
      position: fixed;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      color: white;
      font-family: 'Dancing Script', cursive;
      font-size: 1.5em;
      font-weight: 700;
      text-shadow:
        0 0 6px #ff66cc,
        0 0 12px #ff3399,
        0 0 18px #ff0066;
      z-index: 5;
      pointer-events: none;
      user-select: none;
    }

    /* === ESTILOS ORIGINALES (SIN CAMBIOS FUNCIONALES) === */
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@700&display=swap');

    @keyframes shake {
      0% { transform: translateX(0); }
      20% { transform: translateX(-8px); } 
      40% { transform: translateX(8px); }
      60% { transform: translateX(-8px); }
      80% { transform: translateX(8px); }
      100% { transform: translateX(0); }
    }

    @keyframes blink-animation {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }

    @keyframes fall {
      0% { transform: translateY(-100vh); opacity: 0; }
      10% { opacity: 1; }
      80% { opacity: 0.8; }
      100% { transform: translateY(100vh); opacity: 0; }
    }

    body {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      background-color: transparent; /* Fondo ahora es el canvas */
      font-family: 'Poppins', sans-serif;
      text-align: center;
      color: #333;
      padding: 10px;
      overflow: hidden; 
      position: relative; 
      user-select: none; 
      -webkit-user-select: none; 
      -moz-user-select: none; 
      -ms-user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .falling-hearts-container {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none; 
      overflow: hidden; 
      z-index: 0; 
    }

    .falling-heart {
      position: absolute;
      color: #ff3399; 
      font-size: 0.8em; 
      opacity: 0;
      animation: fall linear infinite;
      pointer-events: none;
    }

    .container {
      max-width: 280px; 
      width: 100%;
      position: relative; 
      z-index: 1; 
    }

    .cat-image {
      width: 120px; 
      height: auto;
      margin-bottom: 10px;
      border-radius: 10px;
    }

    .question {
      font-size: 1.3em; 
      font-weight: 700;
      color: #000000;
      margin-bottom: 15px;
      line-height: 1.2;
    }

    .subtitle {
      font-size: 0.9em; 
      font-weight: 400;
      color: #ec0d6d;
      margin-bottom: 20px;
    }

    .buttons-container {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      margin-top: 10px;
    }

    .button {
      padding: 10px 18px; 
      border-radius: 50px; 
      border: none;
      cursor: pointer;
      font-size: 1em;
      font-weight: 700;
      color: white;
      text-transform: uppercase;
      width: 110px; 
      box-shadow: 0 0 10px rgba(255, 51, 153, 0.6), 
                  0 0 20px rgba(255, 51, 153, 0.4); 
      flex-grow: 1;
      transition: all 0.2s ease-out; 
      user-select: none; 
      -webkit-user-select: none; 
      -moz-user-select: none; 
      -ms-user-select: none;
      -webkit-tap-highlight-color: transparent; 
    }
    
    .button:focus { 
      outline: none; 
      box-shadow: 0 0 15px #ff3399, 
                  0 0 30px #ff3399,
                  0 0 45px rgba(255, 51, 153, 0.3); 
    }

    .button.si, .button.no {
      background-color: #ff3399; 
      box-shadow: 0 0 10px rgba(255, 51, 153, 0.6), 
                  0 0 20px rgba(255, 51, 153, 0.4);
    }

    .emoji-sad {
      font-size: 1.3em;
      display: block;
      margin: 5px auto 5px; 
    }

    body.mode-no-sad-cat {
      background-color: transparent; 
      color: #000000; 
    }
    body.mode-no-sad-cat .cat-image { width: 130px; margin-bottom: 25px; } 
    body.mode-no-sad-cat .question { color: #000000; font-size: 1.2em; margin-bottom: 10px; } 
    body.mode-no-sad-cat .subtitle { color: #ec0d6d; font-size: 0.7em; margin-bottom: 20px; } 
    
    .heart-blink {
      font-size: 1.3em; 
      color: #ff3399; 
      animation: blink-animation 1.5s infinite; 
    }

    body.mode-seras-mia {
      background-color: transparent;
      color: #000000;
    }

    body.mode-seras-mia .cat-image { 
      width: 120px; 
      margin-top: 20px; 
      margin-bottom: 10px; 
    }
    body.mode-seras-mia .question { font-size: 1.1em; margin-bottom: 10px; }
    
    .seras-mia-buttons { 
      display: flex;
      flex-direction: column; 
      align-items: center; 
      gap: 10px;
      margin-top: 10px;
      width: 100%;
    }

    .button-no-wrapper {
      position: relative; 
      width: 100%; 
      max-width: 280px; 
      height: 40px; 
      display: flex;
      justify-content: flex-end; 
      transition: all 0.2s ease-out; 
    }

    .seras-mia-buttons .button.si,
    .seras-mia-buttons .button.no {
      position: static; 
      width: 100%;
      max-width: 130px; 
      font-size: 0.9em;
      flex-grow: 0; 
    }

    .button-no-wrapper .button.no {
      margin: 0;
      position: absolute;
      right: 0;
      top: 0;
      transition: transform 0.2s ease-out; 
    }

    .button-no-wrapper .shake-animation {
      animation: shake 0.3s cubic-bezier(.36,.07,.19,.97) both;
      transform: translate3d(0, 0, 0);
      backface-visibility: hidden;
      perspective: 1000px;
    }

    .emojis-flex { font-size: 1.3em; margin-bottom: 8px; }

    .accepted-image {
      width: 100px; 
      height: auto;
      margin: 20px 0 10px 0;
    }
    
    body.mode-accepted .question {
      color: #000000; 
      font-size: 1.3em; 
      margin-top: 10px;
    }
    body.mode-accepted .subtitle {
      color: #ff3399;
      font-size: 0.9em; 
    }
  </style>
</head>
<body>
  <!-- FONDO ESPACIAL -->
  <canvas id="space-bg"></canvas>

  <!-- CONTENIDO PRINCIPAL -->
  <div class="falling-hearts-container"></div>
  <div class="container">
    <img src="https://www.dropbox.com/scl/fi/zgkkgwdmc8wl1dwylw3hj/GIF_20251001_220116_010.gif?rlkey=pclrb4f24t2w68prj8j22wyh0&raw=1"
         alt="GIF de disculpa" class="cat-image">
    <div class="question">
      POR FAVOR PERDÓNAME 🌹 <span class="emoji-sad">🥺</span>
    </div>
    <p class="subtitle">Te Extraño Mucho Mi Amor 💕</p>
    <div class="buttons-container">
      <button class="button si" onclick="handleYesAccepted();">SI</button>
      <button class="button no" onclick="handleNoSadCat();">NO</button>
    </div>
  </div>

  <!-- CRÉDITOS -->
  <div class="credits">By AnthZz Berrocal BerMatMods</div>

  <script>
    // === FONDO ESPACIAL: ESTRELLAS + METEORITOS ===
    const canvas = document.getElementById('space-bg');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const stars = [];
    const meteors = [];
    const numStars = 180;

    // Crear estrellas
    for (let i = 0; i < numStars; i++) {
      stars.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        size: Math.random() * 1.8,
        baseOpacity: 0.4 + Math.random() * 0.6,
        twinkle: Math.random() * 0.03,
        phase: Math.random() * Math.PI * 2
      });
    }

    // Meteoritos cada 4-7 segundos
    function spawnMeteor() {
      if (meteors.length < 2) {
        meteors.push({
          x: -30,
          y: Math.random() * canvas.height * 0.6,
          length: 25 + Math.random() * 35,
          speed: 2.5 + Math.random() * 2.5,
          angle: Math.PI / 4 + Math.random() * 0.3,
          life: 80,
          maxLife: 80
        });
      }
      setTimeout(spawnMeteor, 4000 + Math.random() * 3000);
    }
    spawnMeteor();

    function drawSpace() {
      // Fondo oscuro suave
      ctx.fillStyle = 'rgba(10, 10, 30, 0.1)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // Estrellas parpadeantes
      stars.forEach(star => {
        const opacity = star.baseOpacity + Math.sin(Date.now() * star.twinkle + star.phase) * 0.3;
        ctx.beginPath();
        ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${Math.max(0.2, opacity)})`;
        ctx.fill();
      });

      // Meteoritos
      for (let i = meteors.length - 1; i >= 0; i--) {
        const m = meteors[i];
        m.x += m.speed * Math.cos(m.angle);
        m.y += m.speed * Math.sin(m.angle);
        m.life--;

        if (m.life <= 0 || m.x > canvas.width + 50) {
          meteors.splice(i, 1);
          continue;
        }

        const alpha = m.life / m.maxLife;
        // Cuerpo
        ctx.beginPath();
        ctx.moveTo(m.x, m.y);
        ctx.lineTo(
          m.x - m.length * Math.cos(m.angle),
          m.y - m.length * Math.sin(m.angle)
        );
        ctx.strokeStyle = `rgba(255, 255, 220, ${alpha})`;
        ctx.lineWidth = 1.8;
        ctx.stroke();

        // Brillo suave
        const gradient = ctx.createLinearGradient(m.x, m.y, m.x - m.length * Math.cos(m.angle), m.y - m.length * Math.sin(m.angle));
        gradient.addColorStop(0, `rgba(255, 255, 255, ${alpha})`);
        gradient.addColorStop(1, 'rgba(255, 220, 180, 0)');
        ctx.strokeStyle = gradient;
        ctx.lineWidth = 1;
        ctx.stroke();
      }
    }

    function animateSpace() {
      drawSpace();
      requestAnimationFrame(animateSpace);
    }
    animateSpace();

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });

    // === FUNCIONES ORIGINALES (SIN CAMBIOS) ===
    function createFallingHearts(baseDuration = 10) {
      const existingContainer = document.querySelector('.falling-hearts-container');
      if (existingContainer) {
        existingContainer.innerHTML = '';
      } else {
        const container = document.createElement('div');
        container.classList.add('falling-hearts-container');
        document.body.appendChild(container);
      }
      const container = document.querySelector('.falling-hearts-container');
      const numberOfHearts = 25;
      for (let i = 0; i < numberOfHearts; i++) {
        const heart = document.createElement('span');
        heart.classList.add('falling-heart');
        heart.textContent = '❤️';
        const randomLeft = Math.random() * 100;
        heart.style.left = `${randomLeft}vw`;
        const randomDelay = Math.random() * (baseDuration * 0.7);
        heart.style.animationDelay = `${randomDelay}s`;
        const randomDuration = baseDuration * 0.8 + Math.random() * (baseDuration * 0.4);
        heart.style.animationDuration = `${randomDuration}s`;
        const randomSize = 0.6 + Math.random() * 0.4;
        heart.style.fontSize = `${randomSize}em`;
        container.appendChild(heart);
      }
    }

    function moveNoButton(buttonElement) {
      const wrapperElement = buttonElement.parentNode;
      buttonElement.classList.add('shake-animation');
      setTimeout(() => {
        buttonElement.classList.remove('shake-animation');
      }, 300);
      const wrapperWidth = 280;
      const buttonWidth = 130;
      const maxTranslation = wrapperWidth - buttonWidth;
      const newX = Math.floor(Math.random() * maxTranslation);
      const newY = Math.floor(Math.random() * 20);
      buttonElement.style.transform = `translateX(-${newX}px) translateY(${newY}px)`;
    }

    function handleYesAccepted() {
      const FAST_DURATION = 3;
      const HAPPY_GIF = "https://www.dropbox.com/scl/fi/9ewcjm71lci7d6rn76fta/GIF_20251001_224120_068.gif?rlkey=62ydfi3h0xf78e081ue0g8fxw&raw=1";
      const newContent = `
        <canvas id="space-bg"></canvas>
        <div class="falling-hearts-container"></div> 
        <div class="container">
          <img src="${HAPPY_GIF}" alt="GIF de gatito feliz saltando" class="accepted-image">
          <div class="question">"GRACIAS POR DECIR QUE SÍ" 🌹❤️</div>
          <p class="subtitle">"Te amo mucho" ❤️😍</p>
        </div>
        <div class="credits">By AnthZz Berrocal BerMatMods</div>
      `;
      document.body.innerHTML = newContent;
      document.body.className = 'mode-accepted';
      document.title = "¡Me Perdonaste! 🎉";
      createFallingHearts(FAST_DURATION);
      // Reiniciar animación espacial
      eval(`(${animateSpace.toString()})()`);
    }

    function handleSerasMia() {
      const RAPID_DURATION = 5;
      const newContent = `
        <canvas id="space-bg"></canvas>
        <div class="falling-hearts-container"></div> 
        <div class="container">
          <img src="https://www.dropbox.com/scl/fi/v2fxssep5ib0vqjkq0fgp/GIF_20251001_224340_812.gif?rlkey=0jt7dsecia23vrs7z35vuymgy&raw=1" 
               alt="GIF de gatito malvado" class="cat-image">
          <div class="question">"SERÁS MÍA...QUIERAS O NO"</div>
          <div class="emojis-flex">❤️😝❤️</div>
          <div class="seras-mia-buttons">
            <button class="button si" onclick="handleYesAccepted();">SI</button>
            <div class="button-no-wrapper">
              <button class="button no" onclick="moveNoButton(this);">NO</button>
            </div>
          </div>
        </div>
        <div class="credits">By AnthZz Berrocal BerMatMods</div>
      `;
      document.body.innerHTML = newContent;
      document.body.className = 'mode-seras-mia';
      document.title = "¡No Tienes Opción! 😏";
      createFallingHearts(RAPID_DURATION);
      eval(`(${animateSpace.toString()})()`);
    }

    function handleNoSadCat() {
      const MEDIUM_DURATION = 7;
      const P2_GIF = "https://www.dropbox.com/scl/fi/9ewcjm71lci7d6rn76fta/GIF_20251001_224120_068.gif?rlkey=62ydfi3h0xf78e081ue0g8fxw&raw=1";
      const newContent = `
        <canvas id="space-bg"></canvas>
        <div class="falling-hearts-container"></div> 
        <div class="container">
          <img src="${P2_GIF}" alt="GIF de gatito feliz saltando" class="cat-image">
          <div class="question">"POR FAVOR PERDÓNAME" <span class="heart-blink">❤️</span></div>
          <p class="subtitle">"Me Haces Tanta Falta" 🥺❤️</p>
          <div class="buttons-container">
            <button class="button si" onclick="handleYesAccepted();">SI</button>
            <button class="button no" onclick="handleSerasMia();">NO</button>
          </div>
        </div>
        <div class="credits">By AnthZz Berrocal BerMatMods</div>
      `;
      document.body.innerHTML = newContent;
      document.body.className = 'mode-no-sad-cat';
      document.title = "¡Me Rompiste el Corazón! 💔";
      createFallingHearts(MEDIUM_DURATION);
      eval(`(${animateSpace.toString()})()`);
    }

    document.addEventListener('DOMContentLoaded', () => {
      createFallingHearts(10);
    });
  </script>
</body>
</html>
