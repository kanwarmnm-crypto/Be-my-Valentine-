<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Tejasvini ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Comic Sans MS', Arial, sans-serif;
    overflow: hidden;
}
.card {
    background: white;
    padding: 35px;
    border-radius: 25px;
    text-align: center;
    box-shadow: 0 15px 40px rgba(0,0,0,0.25);
    max-width: 90%;
}
h1 {
    color: #ff3b6f;
}
button {
    font-size: 18px;
    padding: 12px 30px;
    margin: 15px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
}
#yes {
    background: #ff3b6f;
    color: white;
}
#no {
    background: #e0e0e0;
    position: absolute;
}
.heart {
    position: absolute;
    font-size: 20px;
    animation: float 4s infinite;
}
@keyframes float {
    0% { transform: translateY(0); opacity: 1; }
    100% { transform: translateY(-150px); opacity: 0; }
}
#error {
    display: none;
    color: red;
    font-weight: bold;
}
</style>
</head>

<body>

<div class="card" id="card">
    <h1>Tejasvini 💖</h1>
    <p>Will you be my Valentine? 😌</p>
    <button id="yes" onclick="yesClicked()">YES 😍</button>
    <button id="no" onmouseover="moveNo()">NO 🙄</button>
    <p id="error">⚠️ Error 404: NO not found 😏</p>
</div>

<audio id="music" loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
let countdown = 5;

function moveNo() {
    document.getElementById("error").style.display = "block";
    const noBtn = document.getElementById("no");
    const x = Math.random() * (window.innerWidth - 120);
    const y = Math.random() * (window.innerHeight - 60);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
}

function yesClicked() {
    document.getElementById("music").play();
    document.body.innerHTML = `
        <div style="text-align:center; margin-top:15%;">
            <h1 style="color:#ff3b6f;">HAHA YOU'RE STUCK WITH ME 😜❤️</h1>
            <h2>I love you my BOOBS 😘</h2>
            <p id="count">Redirecting to forever in 5...</p>
            <img src="https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif" width="200"/>
        </div>
    `;
    hearts();
    timer();
}

function timer() {
    const interval = setInterval(() => {
        countdown--;
        document.getElementById("count").innerText =
            "Redirecting to forever in " + countdown + "...";
        if (countdown === 0) {
            document.getElementById("count").innerText =
            "Forever confirmed 💍💖 Happy Valentine’s Day, Tejasvini!";
            clearInterval(interval);
        }
    }, 1000);
}

function hearts() {
    for (let i = 0; i < 40; i++) {
        const heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * window.innerWidth + "px";
        heart.style.top = "100%";
        heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
        document.body.appendChild(heart);
    }
}
</script>

</body>
</html>
