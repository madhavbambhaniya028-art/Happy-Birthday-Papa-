# Happy-Birthday-Papa-
Wishing you happiest Birthday Shastri ji
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Birthday Papa 🎂</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', sans-serif;
    }

    body {
      height: 100vh;
      background: linear-gradient(135deg, #1d2671, #c33764);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-align: center;
    }

    .card {
      background: rgba(255, 255, 255, 0.15);
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 0 30px rgba(0,0,0,0.4);
      animation: zoomIn 2s ease;
      max-width: 350px;
    }

    h1 {
      font-size: 2.2rem;
      animation: glow 2s infinite alternate;
    }

    h2 {
      margin-top: 10px;
      font-size: 1.4rem;
    }

    p {
      margin-top: 15px;
      font-size: 1.1rem;
    }

    .heart {
      font-size: 40px;
      animation: beat 1s infinite;
      margin: 15px 0;
    }

    @keyframes beat {
      0% { transform: scale(1); }
      50% { transform: scale(1.3); }
      100% { transform: scale(1); }
    }

    @keyframes glow {
      from { text-shadow: 0 0 10px #fff; }
      to { text-shadow: 0 0 25px #ffdd00; }
    }

    @keyframes zoomIn {
      from { transform: scale(0); }
      to { transform: scale(1); }
    }

    .balloon {
      position: absolute;
      bottom: -100px;
      font-size: 30px;
      animation: floatUp 6s linear infinite;
    }

    @keyframes floatUp {
      from { transform: translateY(0); }
      to { transform: translateY(-120vh); }
    }
  </style>
</head>

<body>

  <!-- 🎵 Birthday Song -->
  <audio autoplay loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mp3">
  </audio>

  <div class="card">
    <h1>🎉 Happy Birthday Papa 🎂</h1>
    <h2>World’s Best Father 💪❤️</h2>
    <div class="heart">❤️</div>
    <p>
      Thank you for your love, support and guidance.  
      May God bless you with long life, happiness and good health. 🙏✨
    </p>
    <p>— With Love, Your Son 💙</p>
  </div>

  <!-- 🎈 Balloons -->
  <script>
    const emojis = ["🎈", "🎉", "🎂", "🎁"];
    for (let i = 0; i < 25; i++) {
      const b = document.createElement("div");
      b.className = "balloon";
      b.style.left = Math.random() * 100 + "vw";
      b.style.animationDuration = (4 + Math.random() * 4) + "s";
      b.innerText = emojis[Math.floor(Math.random() * emojis.length)];
      document.body.appendChild(b);
    }
  </script>

</body>
</html>
