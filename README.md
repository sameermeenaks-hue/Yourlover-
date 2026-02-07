# Yourlover-<!DOCTYPE html>
<html>
<head>
  <title>Happy Rose Day CUTIE ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff4e50, #f9d423);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', sans-serif;
    }

    .box {
      background: rgba(255,255,255,0.15);
      padding: 35px;
      border-radius: 25px;
      text-align: center;
      color: white;
      width: 320px;
      backdrop-filter: blur(10px);
    }

    h1 {
      font-size: 28px;
      margin-bottom: 10px;
    }

    p {
      font-size: 17px;
      line-height: 1.5;
    }

    button {
      margin-top: 20px;
      padding: 12px 22px;
      border-radius: 25px;
      border: none;
      font-size: 16px;
      background: white;
      color: #ff4e50;
      cursor: pointer;
    }

    .rose {
      font-size: 40px;
      animation: float 2s infinite;
    }

    @keyframes float {
      0% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
      100% { transform: translateY(0px); }
    }
  </style>
</head>

<body>
  <div class="box">
    <div class="rose">🌹</div>

    <h1>Happy Rose Day, <br> ❤️ <b>SAMIKSHA</b> ❤️</h1>

    <p>
      This rose is for you,<br>
      not just today but forever.<br><br>
      MAYBE ONE DAY WE WILL BE TOGETHER 👀💗🌎✨
    </p>

    <button onclick="showLove()">Click for Surprise</button>
  </div>

  <script>
    function showLove() {
      alert("I love you 💖 — SAMEER");
    }
  </script>
</body>
</html>
