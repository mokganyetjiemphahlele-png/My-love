# My-love
<!DOCTYPE html>
<html>
<head>
    <title>For You 💌</title>

    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: red;
            font-family: Arial, sans-serif;
            text-align: center;
            color: white;
        }

        h1 {
            margin-top: 100px;
        }

        button {
            padding: 12px 25px;
            font-size: 18px;
            background-color: pink;
            color: red;
            border: none;
            border-radius: 12px;
            cursor: pointer;
        }

        #message {
            font-size: 22px;
            margin-top: 20px;
        }

        iframe {
            margin-top: 20px;
            border-radius: 12px;
            display: none;
        }

        .heart {
            position: absolute;
            color: pink;
            font-size: 20px;
            animation: float 5s linear infinite;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh);
                opacity: 1;
            }
            100% {
                transform: translateY(-10vh);
                opacity: 0;
            }
        }
    </style>
</head>

<body>

<h1>Hi B 🥹</h1>

<button onclick="showMessage()">Click me 💌</button>

<p id="message"></p>

<!-- Spotify Player (starts at 60 seconds — you can change this) -->
<iframe id="player"
    src="https://open.spotify.com/embed/track/4kCkgD1ITALBjzBwGsf6tW?start=60"
    width="300"
    height="80"
    frameborder="0"
    allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
</iframe>

<script>
function showMessage() {
    document.getElementById("message").innerText =
        "Hey B, can you please come and see me today? 🥹";

    document.getElementById("player").style.display = "block";
}

function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerText = "💖";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 15 + "px";
    heart.style.animationDuration = Math.random() * 3 + 3 + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}

setInterval(createHeart, 300);
</script>

</body>
</html>
