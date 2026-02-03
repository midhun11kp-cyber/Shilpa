<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine 💖</title>

<style>
    body {
        margin: 0;
        height: 100vh;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: 'Poppins', sans-serif;
        overflow: hidden;
    }

    .card {
        background: #fff;
        padding: 35px 25px;
        border-radius: 20px;
        text-align: center;
        box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        width: 320px;
        position: relative;
    }

    h1 {
        color: #e91e63;
        margin-bottom: 10px;
    }

    p {
        color: #555;
        margin-bottom: 25px;
    }

    .btns {
        display: flex;
        justify-content: center;
        gap: 15px;
    }

    button {
        padding: 12px 22px;
        border: none;
        border-radius: 25px;
        font-size: 16px;
        cursor: pointer;
        transition: 0.3s;
    }

    #yes {
        background: #e91e63;
        color: white;
    }

    #yes:hover {
        transform: scale(1.1);
    }

    #no {
        background: #f1f1f1;
        color: #333;
        position: absolute;
    }

    .heart {
        position: fixed;
        font-size: 20px;
        animation: float 4s linear infinite;
        color: #e91e63;
    }

    @keyframes float {
        0% { transform: translateY(0); opacity: 1; }
        100% { transform: translateY(-800px); opacity: 0; }
    }
</style>
</head>

<body>

<div class="card">
    <h1>💖 Will you be my Valentine, Shilpa? 💖</h1>
    <p>Choose wisely… 😉</p>

    <div class="btns">
        <button id="yes">Yes 💘</button>
        <button id="no">No 😶</button>
    </div>
</div>

<script>
    const noBtn = document.getElementById("no");

    noBtn.addEventListener("mouseover", () => {
        const x = Math.random() * (window.innerWidth - 100);
        const y = Math.random() * (window.innerHeight - 50);
        noBtn.style.left = `${x}px`;
        noBtn.style.top = `${y}px`;
    });

    document.getElementById("yes").addEventListener("click", () => {
        document.body.innerHTML = `
            <div style="text-align:center;color:white;">
                <h1>🥰 Yayyy! She said YES! 💖</h1>
                <p>Best Valentine ever 🌹</p>
            </div>`;
        for (let i = 0; i < 40; i++) {
            const heart = document.createElement("div");
            heart.className = "heart";
            heart.innerHTML = "❤️";
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.bottom = "-20px";
            heart.style.animationDuration = (Math.random() * 2 + 3) + "s";
            document.body.appendChild(heart);
        }
    });
</script>

</body>
</html>
