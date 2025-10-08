<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>I Love U Mas Elric 💖</title>
  <style>
    body {
      margin: 0;
      background-color: #ffd6e8;
      overflow: hidden;
      font-family: 'Comic Sans MS', cursive;
      color: #ff4da6;
      text-align: center;
    }
    .text {
      position: absolute;
      animation: floatText 10s linear infinite;
      font-size: 22px;
      opacity: 0.8;
    }
    @keyframes floatText {
      from { transform: translateY(100vh) rotate(0deg); opacity: 1; }
      to { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
    }
    .heart {
      position: fixed;
      bottom: 0;
      width: 20px;
      height: 20px;
      background: pink;
      transform: rotate(45deg);
      animation: fall 6s linear infinite;
    }
    .heart::before,
    .heart::after {
      content: "";
      position: absolute;
      width: 20px;
      height: 20px;
      background: pink;
      border-radius: 50%;
    }
    .heart::before { top: -10px; left: 0; }
    .heart::after { left: 10px; top: 0; }
    @keyframes fall {
      0% { transform: translateY(-10%) rotate(45deg) scale(1); opacity: 1; }
      100% { transform: translateY(110vh) rotate(45deg) scale(0.3); opacity: 0; }
    }
    .youtube-container {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      pointer-events: none;
      z-index: -1;
    }
    .youtube-container iframe {
      width: 100%;
      height: 100%;
    }
  </style>
</head>
<body>
  <div class="youtube-container">
    <iframe
      src="https://www.youtube.com/embed/MlThQTo6D8A?autoplay=1&loop=1&playlist=MlThQTo6D8A&controls=0&mute=0"
      frameborder="0"
      allow="autoplay; encrypted-media"
      allowfullscreen
    ></iframe>
  </div>
  
  <script>
    // Banyak teks "I love u mas Elric"
    for (let i = 0; i < 60; i++) {
      const text = document.createElement('div');
      text.className = 'text';
      text.innerText = 'I love u mas Elric 💖';
      text.style.left = Math.random() * 100 + 'vw';
      text.style.animationDuration = (5 + Math.random() * 10) + 's';
      text.style.fontSize = (16 + Math.random() * 20) + 'px';
      document.body.appendChild(text);
    }

    // Animasi love berjatuhan
    setInterval(() => {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (3 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }, 200);
  </script>
</body>
</html>
