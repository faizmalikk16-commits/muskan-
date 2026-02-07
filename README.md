<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Muskan ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  height: 100vh;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card {
  background: white;
  padding: 30px;
  border-radius: 22px;
  text-align: center;
  width: 90%;
  max-width: 410px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.3);
  animation: fadeIn 1.5s ease;
  z-index: 2;
}

h1 {
  color: #ff4d6d;
}

p {
  font-size: 16.5px;
  color: #444;
}

.buttons {
  margin-top: 25px;
  position: relative;
  height: 70px;
}

button {
  padding: 12px 28px;
  font-size: 16px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
}

#yes {
  background: #ff4d6d;
  color: white;
}

#no {
  background: #ddd;
  position: absolute;
  left: 180px;
}

#message {
  display: none;
  margin-top: 20px;
  animation: fadeIn 1.6s ease;
}

.shayari {
  margin-top: 15px;
  font-style: italic;
  color: #b4003c;
  font-size: 15.5px;
}

.playful {
  margin-top: 10px;
  font-size: 15px;
  color: #666;
}

@keyframes fadeIn {
  from {opacity: 0; transform: translateY(20px);}
  to {opacity: 1; transform: translateY(0);}
}

/* Floating items */
.floating {
  position: fixed;
  bottom: -20px;
  font-size: 22px;
  animation: floatUp 7s linear infinite;
  z-index: 1;
}

@keyframes floatUp {
  from {transform: translateY(0); opacity: 1;}
  to {transform: translateY(-900px); opacity: 0;}
}
</style>
</head>

<body>

<!-- Guitar tune (plays only after YES) -->
<audio id="guitarMusic" loop>
  <source src="guitar.mp3" type="audio/mpeg">
</audio>

<div class="card">
  <h1>Muskan ❤️</h1>

  <p>
    Tum meri pasandida aurat ho…<br>
    aur shayad isi liye dil har baar tumhari taraf hi chala jaata hai 🙈
  </p>

  <p><strong>Will you be mine?</strong></p>

  <div class="buttons">
    <button id="yes">Yes 💖</button>
    <button id="no">No 😜</button>
  </div>

  <div id="message">
    <p>
      Muskan,<br><br>
      Tum sirf meri pasand nahi ho,<br>
      tum meri aadat ban chuki ho.<br><br>

      I always wanted you to be mine,<br>
      and I promise—dil se—I'll always take care of you.<br>
      Tumhari smile ka reason banna chahta hoon… hamesha.
    </p>

    <div class="shayari">
      “Tum ‘No’ kehne ka option dhoondh rahi thi,<br>
      aur main ‘Yes’ ke sapne sajaa baitha tha.”
    </div>

    <div class="playful">
      (Waise bhi… No ka button bhaagna zaroori tha 😜)
    </div>

    <p style="margin-top:15px;">💍</p>
  </div>
</div>

<script>
const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const msg = document.getElementById("message");
const music = document.getElementById("guitarMusic");

noBtn.addEventListener("mouseover", () => {
  noBtn.style.left = Math.random() * 250 + "px";
  noBtn.style.top = Math.random() * 80 + "px";
});

yesBtn.addEventListener("click", () => {
  msg.style.display = "block";
  music.play();
});

/* Floating hearts, roses & teddies */
const items = ["❤️", "🌹", "🧸"];

function createFloatingItem() {
  const item = document.createElement("div");
  item.classList.add("floating");
  item.innerHTML = items[Math.floor(Math.random() * items.length)];
  item.style.left = Math.random() * 100 + "vw";
  item.style.fontSize = (Math.random() * 10 + 18) + "px";
  item.style.animationDuration = (Math.random() * 3 + 5) + "s";

  document.body.appendChild(item);

  setTimeout(() => item.remove(), 8000);
}

setInterval(createFloatingItem, 350);
</script>

</body>
</html>

