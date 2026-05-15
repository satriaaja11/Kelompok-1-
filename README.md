<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Personality Color</title>

  <style>

    *{
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body{
      height: 100vh;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(to bottom, #cdefff, #9ed8f7);
      transition: 1s;
      position: relative;
      color: #ffffff;
    }

    /* kartu utama */
    .container{
      width: 380px;
      padding: 35px;
      border-radius: 25px;
      text-align: center;
      background: rgba(255,255,255,0.15);
      backdrop-filter: blur(10px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      z-index: 2;
    }

    h1{
      margin-bottom: 15px;
      font-size: 32px;
    }

    p{
      margin-bottom: 20px;
      font-size: 17px;
    }

    input{
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 12px;
      outline: none;
      font-size: 16px;
      text-align: center;
      margin-bottom: 15px;
    }

    button{
      padding: 12px 28px;
      border: none;
      border-radius: 12px;
      background: #7ccfff;
      color: white;
      font-size: 16px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover{
      transform: scale(1.05);
    }

    #hasil{
      margin-top: 18px;
      font-size: 18px;
      font-weight: bold;
    }

    /* stiker */
    .sticker{
      position: absolute;
      font-size: 45px;
      opacity: 0.9;
      z-index: 1;
    }

    .s1{
      top: 8%;
      left: 10%;
      transform: rotate(-10deg);
    }

    .s2{
      top: 12%;
      right: 10%;
      transform: rotate(10deg);
    }

    .s3{
      bottom: 10%;
      left: 12%;
    }

    .s4{
      bottom: 10%;
      right: 12%;
    }

    /* mode marah */
    .marah{
      background: linear-gradient(to bottom, #ff2e2e, #7a0000);
      animation: api 1s infinite alternate;
    }

    @keyframes api{
      from{
        filter: brightness(1);
      }
      to{
        filter: brightness(1.2);
      }
    }

    /* mode tenang */
    .tenang{
      background: linear-gradient(to bottom, #4fc3f7, #01579b);
    }

    .wave{
      position: absolute;
      width: 200%;
      height: 220px;
      background: rgba(255,255,255,0.25);
      bottom: -40px;
      left: -50%;
      border-radius: 45%;
      animation: ombak 8s linear infinite;
    }

    .wave2{
      animation-duration: 12s;
      opacity: 0.5;
      bottom: -60px;
    }

    @keyframes ombak{
      from{
        transform: rotate(0deg);
      }
      to{
        transform: rotate(360deg);
      }
    }

  </style>
</head>

<body>

  <!-- stiker -->
  <div class="sticker s1">💙</div>
  <div class="sticker s2">🌊</div>
  <div class="sticker s3">☁️</div>
  <div class="sticker s4">✨</div>

  <!-- ombak -->
  <div class="wave"></div>
  <div class="wave wave2"></div>

  <div class="container">

    <h1>The Personality Color</h1>

    <p>Ketik satu kata tentang perasaanmu hari ini 💭</p>

    <input type="text" id="mood" placeholder="contoh: marah / tenang">

    <button onclick="ubahWarna()">Lihat Warna</button>

    <div id="hasil"></div>

  </div>

  <script>

    function ubahWarna(){

      const mood = document.getElementById("mood").value.toLowerCase();
      const body = document.body;
      const hasil = document.getElementById("hasil");

      body.classList.remove("marah");
      body.classList.remove("tenang");

      if(mood === "marah"){

        body.classList.add("marah");

        hasil.innerHTML =
        "🔥 Hari ini emosimu seperti api yang membara.";

      }

      else if(mood === "tenang"){

        body.classList.add("tenang");

        hasil.innerHTML =
        "🌊 Hatimu terasa damai seperti lautan biru.";

      }

      else{

        hasil.innerHTML =
        "✨ Perasaanmu punya warna yang unik hari ini.";

      }

    }

  </script>

</body>
</html>
