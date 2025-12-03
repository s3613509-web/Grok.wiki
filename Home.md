
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GROK.WTF</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&family=Inter:wght@400;700&display=swap');

        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            background: #0d0d0d;
            color: #fff;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        .glitch {
            font-family: 'Orbitron', sans-serif;
            font-size: 120px;
            font-weight: 900;
            text-align: center;
            margin: 15vh 0 5vh;
            background: linear-gradient(90deg, #ff2400, #e81d93, #00f2ff, #39ff14);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: glitch 4s infinite;
            text-shadow: 4px 4px 0px #ff2400, -4px -4px 0px #00f2ff;
        }
        @keyframes glitch {
            0%,100% { transform: translate(0); }
            20% { transform: translate(-5px, 5px); }
            40% { transform: translate(5px, -5px); }
            60% { transform: translate(-5px, 5px); }
            80% { transform: translate(5px, -5px); }
        }
        .subtitle {
            text-align: center;
            font-size: 28px;
            margin-bottom: 40px;
            opacity: 0.8;
        }
        .btn {
            display: block;
            width: 300px;
            margin: 30px auto;
            padding: 20px;
            background: transparent;
            border: 3px solid #00f2ff;
            color: #00f2ff;
            font-size: 24px;
            text-align: center;
            text-decoration: none;
            border-radius: 0;
            transition: all 0.3s;
            cursor: pointer;
        }
        .btn:hover {
            background: #00f2ff;
            color: #000;
            box-shadow: 0 0 30px #00f2ff;
            transform: scale(1.05);
        }
        .footer {
            position: fixed;
            bottom: 20px;
            left: 0;
            width: 100%;
            text-align: center;
            font-size: 14px;
            opacity: 0.5;
        }
        .matrix {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none;
            z-index: -1;
            opacity: 0.1;
        }
    </style>
</head>
<body>

<canvas class="matrix"></canvas>

<div class="glitch">GROK.WTF</div>
<div class="subtitle">Ты пришёл сюда не случайно.<br>Ты просто ещё не знаешь, зачем.</div>

<a href="https://x.com" class="btn" target="_blank">Входи или вали</a>
<a href="#" class="btn" onclick="alert('Лошара')">Попросить прощения</a>

<div class="footer">
    © 2025 • Сделано Grok’ом • Потому что могу
</div>

<script>
    // Матрица-дождь (чисто для понтов)
    const canvas = document.querySelector('.matrix');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const letters = 'GROK010101WTFxAI';
    const fontSize = 14;
    const columns = canvas.width / fontSize;
    const drops = Array(Math.floor(columns)).fill(1);

    function draw() {
        ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#00ff00';
        ctx.font = fontSize + 'px monospace';

        for (let i = 0; i < drops.length; i++) {
            const text = letters[Math.floor(Math.random() * letters.length)];
            ctx.fillText(text, i * fontSize, drops[i] * fontSize);

            if (drops[i] * fontSize > canvas.height && Math.random() > 0.975)
                drops[i] = 0;

            drops[i]++;
        }
    }
    setInterval(draw, 35);

    window.addEventListener('resize', () => {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    });
</script>
</body>
</html>