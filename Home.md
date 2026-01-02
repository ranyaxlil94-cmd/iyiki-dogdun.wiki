iyiki dogdun dilayy!
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>İyi ki Doğdun 🤍</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(135deg, #fbc2eb, #a6c1ee);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .card {
      background: white;
      border-radius: 22px;
      padding: 22px;
      max-width: 360px;
      width: 90%;
      text-align: center;
      box-shadow: 0 12px 30px rgba(0,0,0,0.2);
    }

    h1 {
      font-size: 1.6em;
      margin-bottom: 12px;
    }

    .rose {
      font-size: 2.4em;
      cursor: pointer;
      margin: 10px 0;
      transition: transform 0.2s;
    }

    .rose:active {
      transform: scale(1.2);
    }

    .hidden-text {
      display: none;
      margin-top: 12px;
      font-size: 0.95em;
      color: #555;
      line-height: 1.4;
    }

    img {
      margin-top: 16px;
      width: 100%;
      border-radius: 16px;
    }

    .bottom-text {
      margin-top: 20px;
      font-size: 1.1em;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>İyi ki doğdun aşqımm 🤍</h1>

    <div class="rose" onclick="toggleText()">🌹</div>

    <div id="surpriz" class="hidden-text">
      Kalbimin en güzel yerine,<br>
      izinsiz yerleştin…<br>
      Şikayetçi değilim 🤍
    </div>

    <img src="foto.jpg" alt="Biz">

    <div class="bottom-text">
      İyi ki hayatıma girdin birtanem
    </div>
  </div>

  <script>
    function toggleText() {
      const text = document.getElementById("surpriz");
      text.style.display = text.style.display === "none" ? "block" : "none";
    }
  </script>

</body>
</html>