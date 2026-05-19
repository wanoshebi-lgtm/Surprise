# Surprise
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#1a1a2e">
    <title>A Surprise for You ✨</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Lora:wght@400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            position: fixed;
            touch-action: none;
        }

        body {
            font-family: 'Lora', serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* ===== PAGE 1: SURPRISE TEASER ===== */
        #page1 {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 60px;
            opacity: 1;
            transition: opacity 0.8s ease-out;
            background: radial-gradient(circle at 20% 50%, rgba(255, 105, 180, 0.15) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(135, 206, 250, 0.15) 0%, transparent 50%),
                        linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
        }

        #page1.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .text-container {
            text-align: center;
            animation: fadeInDown 1s ease-out;
        }

        .text-container h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            color: #fff;
            text-shadow: 0 10px 40px rgba(255, 105, 180, 0.3);
            letter-spacing: 3px;
            margin-bottom: 20px;
            font-weight: 400;
        }

        .text-container p {
            font-size: 1.5rem;
            color: #e0b0ff;
            font-style: italic;
            letter-spacing: 1px;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .button {
            padding: 18px 50px;
            font-size: 1.2rem;
            font-family: 'Playfair Display', serif;
            border: 2px solid #ff69b4;
            background: rgba(255, 105, 180, 0.1);
            color: #ff69b4;
            cursor: pointer;
            border-radius: 50px;
            transition: all 0.4s ease;
            letter-spacing: 2px;
            font-weight: 600;
            box-shadow: 0 0 20px rgba(255, 105, 180, 0.3);
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% {
                box-shadow: 0 0 20px rgba(255, 105, 180, 0.3);
                transform: scale(1);
            }
            50% {
                box-shadow: 0 0 40px rgba(255, 105, 180, 0.6);
                transform: scale(1.05);
            }
        }

        .button:hover {
            background: rgba(255, 105, 180, 0.2);
            transform: scale(1.1);
            box-shadow: 0 0 50px rgba(255, 105, 180, 0.8);
        }

        /* ===== PAGE 2: HAPPY BIRTHDAY WITH FIREWORKS ===== */
        #page2 {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.8s ease-out;
            background: radial-gradient(circle at 20% 50%, rgba(255, 105, 180, 0.1) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(135, 206, 250, 0.1) 0%, transparent 50%),
                        linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            gap: 60px;
            position: relative;
            overflow: hidden;
        }

        #page2.active {
            opacity: 1;
            pointer-events: all;
        }

        canvas {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
            pointer-events: none;
        }

        .birthday-content {
            position: relative;
            z-index: 2;
            text-align: center;
            display: flex;
            flex-direction: column;
            gap: 80px;
        }

        .birthday-title {
            animation: zoomIn 0.8s ease-out;
        }

        .birthday-title h1 {
            font-family: 'Playfair Display', serif;
            font-size: 5.5rem;
            background: linear-gradient(135deg, #ff69b4, #ff1493, #ffd700);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 40px rgba(255, 105, 180, 0.5);
            filter: drop-shadow(0 0 20px rgba(255, 105, 180, 0.4));
            letter-spacing: 2px;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .birthday-title p {
            font-size: 1.8rem;
            color: #87ceeb;
            font-style: italic;
            letter-spacing: 2px;
        }

        @keyframes zoomIn {
            from {
                opacity: 0;
                transform: scale(0.5) rotateY(90deg);
            }
            to {
                opacity: 1;
                transform: scale(1) rotateY(0deg);
            }
        }

        .bottom-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
            animation: slideUp 1s ease-out 0.5s both;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message {
            font-size: 1.6rem;
            color: #fff;
            letter-spacing: 1px;
            text-shadow: 0 5px 20px rgba(0, 0, 0, 0.5);
        }

        .button-next {
            padding: 16px 45px;
            font-size: 1.1rem;
            font-family: 'Playfair Display', serif;
            border: 2px solid #ffd700;
            background: rgba(255, 215, 0, 0.1);
            color: #ffd700;
            cursor: pointer;
            border-radius: 50px;
            transition: all 0.4s ease;
            letter-spacing: 2px;
            font-weight: 600;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
        }

        .button-next:hover {
            background: rgba(255, 215, 0, 0.2);
            transform: scale(1.1);
            box-shadow: 0 0 50px rgba(255, 215, 0, 0.8);
        }

        /* ===== PAGE 3: ROSES & LOVE CARD ===== */
        #page3 {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.8s ease-out;
            background: linear-gradient(135deg, #fff5f7 0%, #ffe4e9 100%);
            position: relative;
            gap: 80px;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
        }

        #page3.active {
            opacity: 1;
            pointer-events: all;
        }

        .roses-container {
            position: relative;
            width: 400px;
            height: 500px;
            animation: rosesFadeIn 1.2s ease-out;
        }

        @keyframes rosesFadeIn {
            from {
                opacity: 0;
                transform: scale(0.8) translateX(-50px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateX(0);
            }
        }

        .bucket {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 100px;
            background: linear-gradient(135deg, #8b4513 0%, #654321 100%);
            border-radius: 0 0 20px 20px;
            border: 3px solid #5c2e0f;
            box-shadow: 
                inset -5px 0 10px rgba(0, 0, 0, 0.3),
                0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .bucket::before {
            content: '';
            position: absolute;
            top: -15px;
            left: 0;
            right: 0;
            height: 20px;
            background: linear-gradient(135deg, #a0522d 0%, #8b4513 100%);
            border-radius: 50%;
            box-shadow: inset 0 -3px 8px rgba(0, 0, 0, 0.3);
        }

        .bucket-handle {
            position: absolute;
            top: -40px;
            left: 15%;
            width: 70%;
            height: 60px;
            border: 4px solid #654321;
            border-bottom: none;
            border-radius: 50% 50% 0 0;
            box-shadow: inset -2px 0 5px rgba(0, 0, 0, 0.3);
        }

        .rose {
            position: absolute;
            bottom: 100px;
        }

        .rose-stem {
            position: absolute;
            width: 3px;
            background: linear-gradient(to top, #2d5016, #4a7c2c);
            box-shadow: 1px 0 2px rgba(0, 0, 0, 0.3);
        }

        .rose-head {
            position: absolute;
            width: 40px;
            height: 45px;
            border-radius: 50% 50% 50% 45%;
            background: radial-gradient(circle at 30% 30%, #ff1493, #c41e3a, #8b0000);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
        }

        .rose-leaf {
            position: absolute;
            width: 20px;
            height: 12px;
            background: #2d5016;
            border-radius: 50%;
            transform-origin: left center;
        }

        .card {
            background: white;
            padding: 60px 50px;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
            max-width: 400px;
            text-align: center;
            animation: cardAppear 1.2s ease-out 0.3s both;
            position: relative;
            border: 2px solid rgba(255, 105, 180, 0.2);
        }

        @keyframes cardAppear {
            from {
                opacity: 0;
                transform: scale(0.8) translateX(50px) rotateY(90deg);
            }
            to {
                opacity: 1;
                transform: scale(1) translateX(0) rotateY(0deg);
            }
        }

        .card::before {
            content: '💕';
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 1.5rem;
            animation: float 3s ease-in-out infinite;
        }

        .card::after {
            content: '💕';
            position: absolute;
            bottom: 20px;
            right: 20px;
            font-size: 1.5rem;
            animation: float 3s ease-in-out infinite 0.5s;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        .card h2 {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            color: #ff1493;
            letter-spacing: 2px;
            text-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
            margin: 20px 0;
            font-weight: 400;
        }

        .card p {
            font-size: 1.1rem;
            color: #666;
            letter-spacing: 1px;
            margin-top: 30px;
            font-style: italic;
        }

        /* Decorative line */
        .card .line {
            width: 60px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #ff69b4, transparent);
            margin: 20px auto;
        }

        @media (max-width: 1024px) {
            #page3 {
                flex-direction: column;
                gap: 40px;
            }

            .roses-container {
                width: 300px;
                height: 400px;
            }

            .card {
                padding: 40px 30px;
            }

            .birthday-title h1 {
                font-size: 4rem;
            }

            .text-container h1 {
                font-size: 3rem;
            }
        }

        @media (max-width: 768px) {
            body {
                background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            }

            #page1 {
                gap: 50px;
                padding: 20px;
            }

            .text-container h1 {
                font-size: 2.8rem;
                letter-spacing: 2px;
            }

            .text-container p {
                font-size: 1.2rem;
            }

            .button {
                padding: 16px 40px;
                font-size: 1.1rem;
                min-width: 250px;
                touch-action: manipulation;
            }

            #page2 {
                gap: 40px;
                padding: 20px;
            }

            .birthday-title h1 {
                font-size: 3.5rem;
            }

            .birthday-title p {
                font-size: 1.5rem;
            }

            .message {
                font-size: 1.3rem;
            }

            .button-next {
                padding: 14px 35px;
                font-size: 1rem;
                min-width: 200px;
                touch-action: manipulation;
            }

            #page3 {
                flex-direction: column;
                padding: 20px;
                gap: 30px;
                justify-content: flex-start;
                padding-top: 40px;
            }

            .roses-container {
                width: 280px;
                height: 380px;
            }

            .card {
                max-width: 90%;
                width: 100%;
                padding: 35px 25px;
                margin-bottom: 20px;
            }

            .card h2 {
                font-size: 2.5rem;
            }

            .card p {
                font-size: 1rem;
            }
        }

        @media (max-width: 600px) {
            html, body {
                width: 100vw;
                height: 100vh;
                overflow: hidden;
            }

            #page1 {
                gap: 40px;
                padding: 20px;
                justify-content: center;
            }

            .text-container h1 {
                font-size: 2.2rem;
                letter-spacing: 1px;
                margin-bottom: 15px;
            }

            .text-container p {
                font-size: 1rem;
                letter-spacing: 0.5px;
            }

            .button {
                padding: 14px 35px;
                font-size: 1rem;
                min-width: 220px;
                border-radius: 40px;
                touch-action: manipulation;
                -webkit-tap-highlight-color: transparent;
            }

            #page2 {
                gap: 30px;
                padding: 15px;
                justify-content: center;
            }

            .birthday-content {
                gap: 50px;
                width: 100%;
            }

            .birthday-title h1 {
                font-size: 2.5rem;
                letter-spacing: 1px;
            }

            .birthday-title p {
                font-size: 1.2rem;
                letter-spacing: 1px;
            }

            .message {
                font-size: 1.1rem;
                letter-spacing: 0.5px;
            }

            .bottom-section {
                gap: 25px;
            }

            .button-next {
                padding: 12px 30px;
                font-size: 0.95rem;
                min-width: 180px;
                touch-action: manipulation;
                -webkit-tap-highlight-color: transparent;
            }

            #page3 {
                flex-direction: column;
                padding: 15px;
                gap: 20px;
                overflow-y: auto;
                -webkit-overflow-scrolling: touch;
            }

            .roses-container {
                width: 240px;
                height: 320px;
                margin: 0 auto;
            }

            .card {
                max-width: 95%;
                width: 100%;
                padding: 30px 20px;
                margin: 0 auto;
            }

            .card h2 {
                font-size: 2rem;
            }

            .card p {
                font-size: 0.95rem;
            }

            .card::before,
            .card::after {
                font-size: 1.2rem;
            }
        }

        @media (max-width: 480px) {
            .text-container h1 {
                font-size: 2rem;
                margin-bottom: 10px;
            }

            .text-container p {
                font-size: 0.95rem;
            }

            .button {
                padding: 12px 30px;
                font-size: 0.95rem;
                min-width: 180px;
            }

            .birthday-title h1 {
                font-size: 2.2rem;
            }

            .birthday-title p {
                font-size: 1.1rem;
            }

            .message {
                font-size: 1rem;
            }

            .button-next {
                padding: 10px 25px;
                font-size: 0.9rem;
                min-width: 160px;
            }

            .roses-container {
                width: 220px;
                height: 300px;
            }

            .card {
                padding: 25px 15px;
            }

            .card h2 {
                font-size: 1.8rem;
                margin: 15px 0;
            }

            .card p {
                font-size: 0.9rem;
                margin-top: 20px;
            }

            .line {
                width: 50px;
                margin: 15px auto;
            }
        }

        /* Touch-friendly improvements */
        @media (hover: none) and (pointer: coarse) {
            .button,
            .button-next {
                min-height: 48px;
                min-width: 48px;
            }

            .button:active,
            .button-next:active {
                transform: scale(0.95);
            }
        }
    </style>
</head>
<body>
    <!-- PAGE 1: Teaser -->
    <div id="page1">
        <div class="text-container">
            <h1>✨ Surprise ✨</h1>
            <p>Something special awaits you...</p>
        </div>
        <button class="button" onclick="goToPage2()">CLICK HERE</button>
    </div>

    <!-- PAGE 2: Happy Birthday with Fireworks -->
    <div id="page2">
        <canvas id="fireworksCanvas"></canvas>
        <div class="birthday-content">
            <div class="birthday-title">
                <h1>Happy Birthday</h1>
                <p>Fatooma 🎉</p>
            </div>
            <div class="bottom-section">
                <div class="message">I have something for you 💝</div>
                <button class="button-next" onclick="goToPage3()">REVEAL →</button>
            </div>
        </div>
    </div>

    <!-- PAGE 3: Roses & Card -->
    <div id="page3">
        <div class="roses-container">
            <svg style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" viewBox="0 0 400 500" preserveAspectRatio="xMidYMid slice">
                <!-- Roses will be generated by JavaScript -->
            </svg>
            <div class="bucket">
                <div class="bucket-handle"></div>
            </div>
        </div>
        <div class="card">
            <div class="line"></div>
            <h2>I Love You</h2>
            <div class="line"></div>
            <p>Happy Birthday to the most amazing person in my life 💕</p>
        </div>
    </div>

    <script>
        // PAGE NAVIGATION
        function goToPage2() {
            document.getElementById('page1').classList.add('hidden');
            document.getElementById('page2').classList.add('active');
            startFireworks();
        }

        function goToPage3() {
            document.getElementById('page2').classList.remove('active');
            document.getElementById('page3').classList.add('active');
            createRoses();
        }

        // FIREWORKS EFFECT
        function startFireworks() {
            const canvas = document.getElementById('fireworksCanvas');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            const ctx = canvas.getContext('2d');

            const particles = [];

            class Firework {
                constructor() {
                    this.x = Math.random() * canvas.width;
                    this.y = Math.random() * canvas.height * 0.6;
                    this.particles = [];
                    
                    const colors = ['#ff69b4', '#ffd700', '#87ceeb', '#ff1493', '#ffb6c1'];
                    const color = colors[Math.floor(Math.random() * colors.length)];
                    
                    for (let i = 0; i < 80; i++) {
                        const angle = (Math.PI * 2 * i) / 80;
                        const velocity = 5 + Math.random() * 8;
                        this.particles.push({
                            x: this.x,
                            y: this.y,
                            vx: Math.cos(angle) * velocity,
                            vy: Math.sin(angle) * velocity,
                            life: 1,
                            color: color,
                            size: Math.random() * 3 + 2
                        });
                    }
                }

                update() {
                    this.particles.forEach(p => {
                        p.x += p.vx;
                        p.y += p.vy;
                        p.vy += 0.3; // gravity
                        p.life -= 0.015;
                    });
                    this.particles = this.particles.filter(p => p.life > 0);
                }

                draw() {
                    this.particles.forEach(p => {
                        ctx.globalAlpha = p.life;
                        ctx.fillStyle = p.color;
                        ctx.beginPath();
                        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                        ctx.fill();
                    });
                }
            }

            let lastFirework = 0;

            function animate() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                ctx.globalAlpha = 1;

                if (Date.now() - lastFirework > 300) {
                    particles.push(new Firework());
                    lastFirework = Date.now();
                }

                particles.forEach(fw => {
                    fw.update();
                    fw.draw();
                });

                particles.forEach((fw, idx) => {
                    if (fw.particles.length === 0) {
                        particles.splice(idx, 1);
                    }
                });

                if (particles.length > 0 || Date.now() - lastFirework < 2000) {
                    requestAnimationFrame(animate);
                }
            }

            animate();
        }

        // CREATE ROSES
        function createRoses() {
            const svg = document.querySelector('#page3 svg');
            svg.innerHTML = ''; // Clear existing

            const rosePositions = [
                { x: 80, y: 50, rotation: -15 },
                { x: 140, y: 30, rotation: 0 },
                { x: 200, y: 20, rotation: 15 },
                { x: 260, y: 35, rotation: 25 },
                { x: 320, y: 60, rotation: 10 },
                { x: 110, y: 100, rotation: -20 },
                { x: 290, y: 110, rotation: 20 },
                { x: 200, y: 80, rotation: 5 },
            ];

            rosePositions.forEach((pos, idx) => {
                const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                g.setAttribute('transform', `translate(${pos.x}, ${pos.y}) rotate(${pos.rotation})`);
                g.setAttribute('opacity', '0');
                g.style.animation = `rosesFadeIn 1s ease-out ${0.1 * idx}s forwards`;

                // Stem
                const stem = document.createElementNS('http://www.w3.org/2000/svg', 'path');
                stem.setAttribute('d', `M 0 0 Q -5 40, -8 120`);
                stem.setAttribute('stroke', '#2d5016');
                stem.setAttribute('stroke-width', '3');
                stem.setAttribute('fill', 'none');
                stem.setAttribute('stroke-linecap', 'round');

                // Leaves
                const leaf1 = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
                leaf1.setAttribute('cx', '-15');
                leaf1.setAttribute('cy', '40');
                leaf1.setAttribute('rx', '12');
                leaf1.setAttribute('ry', '8');
                leaf1.setAttribute('fill', '#3a6b1f');
                leaf1.setAttribute('transform', 'rotate(-30)');

                const leaf2 = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
                leaf2.setAttribute('cx', '10');
                leaf2.setAttribute('cy', '60');
                leaf2.setAttribute('rx', '12');
                leaf2.setAttribute('ry', '8');
                leaf2.setAttribute('fill', '#3a6b1f');
                leaf2.setAttribute('transform', 'rotate(30)');

                // Rose bloom (layered circles to create rose effect)
                const petalLayers = [
                    { r: 18, opacity: '0.6', fill: '#8b0000' },
                    { r: 14, opacity: '0.8', fill: '#c41e3a' },
                    { r: 10, opacity: '1', fill: '#ff1493' }
                ];

                petalLayers.forEach(layer => {
                    const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                    circle.setAttribute('cx', '0');
                    circle.setAttribute('cy', '0');
                    circle.setAttribute('r', layer.r);
                    circle.setAttribute('fill', layer.fill);
                    circle.setAttribute('opacity', layer.opacity);
                    g.appendChild(circle);
                });

                g.appendChild(stem);
                g.appendChild(leaf1);
                g.appendChild(leaf2);

                svg.appendChild(g);
            });
        }

        // Adjust canvas on window resize
        window.addEventListener('resize', () => {
            const canvas = document.getElementById('fireworksCanvas');
            if (canvas && document.getElementById('page2').classList.contains('active')) {
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;
            }
        });
    </script>
</body>
</html>
