# npx-localtunnel---port-9090<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Corações Unidos - Rosa Neon</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #050005;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #fff;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }

        canvas {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        .controls {
            position: relative;
            z-index: 2;
            display: flex;
            gap: 20px;
            margin-top: auto;
            margin-bottom: 50px;
            background: rgba(255, 0, 127, 0.1);
            padding: 20px;
            border-radius: 15px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 0, 127, 0.3);
            box-shadow: 0 0 30px rgba(255, 0, 127, 0.2);
        }

        button {
            background: #ff007f;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.4);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        button:hover {
            background: #ff1493;
            transform: translateY(-3px);
            box-shadow: 0 0 25px rgba(255, 0, 127, 0.7);
        }

        button:active {
            transform: translateY(0);
        }

        .toast {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(255, 0, 127, 0.9);
            color: #fff;
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 14px;
            opacity: 0;
            transition: opacity 0.3s ease;
            z-index: 10;
            box-shadow: 0 0 20px rgba(255, 0, 127, 0.5);
        }

        .toast.show {
            opacity: 1;
        }

        h1 {
            position: absolute;
            top: 20px;
            z-index: 2;
            font-size: 3rem;
            text-shadow: 0 0 15px rgba(255, 0, 127, 0.8), 0 0 30px rgba(255, 0, 127, 0.4);
            margin: 0;
            background: linear-gradient(to right, #ff007f, #ff1493, #ff69b4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: pulseText 2s infinite ease-in-out;
            font-weight: 800;
            pointer-events: none;
        }

        @keyframes pulseText {
            0%, 100% { transform: scale(1); opacity: 0.8; }
            50% { transform: scale(1.05); opacity: 1; }
        }
    </style>
</head>
<body>
    <h1>Corações Unidos</h1>
    <canvas id="heartCanvas"></canvas>

    <div class="controls">
        <button id="downloadBtn">
            <svg width="20" height="20" fill="currentColor" viewBox="0 0 16 16">
                <path d="M.5 9.9a.5.5 0 0 1 .5.5v2.5a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1v-2.5a.5.5 0 0 1 1 0v2.5a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2v-2.5a.5.5 0 0 1 .5-.5z"/>
                <path d="M7.646 11.854a.5.5 0 0 0 .708 0l3-3a.5.5 0 0 0-.708-.708L8.5 10.293V1.5a.5.5 0 0 0-1 0v8.793L5.354 8.146a.5.5 0 1 0-.708.708l3 3z"/>
            </svg>
            Baixar Imagem
        </button>
        <button id="shareBtn">
            <svg width="20" height="20" fill="currentColor" viewBox="0 0 16 16">
                <path d="M13.5 1a1.5 1.5 0 1 0 0 3 1.5 1.5 0 0 0 0-3zM11 2.5a2.5 2.5 0 1 1 .603 1.628l-6.718 3.12a2.499 2.499 0 0 1 0 1.504l6.718 3.12a2.5 2.5 0 1 1-.488.876l-6.718-3.12a2.5 2.5 0 1 1 0-3.256l6.718-3.12A2.5 2.5 0 0 1 11 2.5zm-8.5 4a1.5 1.5 0 1 0 0 3 1.5 1.5 0 0 0 0-3zm11 5.5a1.5 1.5 0 1 0 0 3 1.5 1.5 0 0 0 0-3z"/>
            </svg>
            Enviar Link
        </button>
    </div>

    <div id="toast" class="toast">Link copiado!</div>

    <script>
        const canvas = document.getElementById('heartCanvas');
        const ctx = canvas.getContext('2d');
        const downloadBtn = document.getElementById('downloadBtn');
        const shareBtn = document.getElementById('shareBtn');
        const toast = document.getElementById('toast');

        let width, height;
        let particles = [];
        const particleCount = 1500;
        let heartPoints = [];
        let baseScale;
        let mouseX = 0;
        let mouseY = 0;
        let isMouseDown = false;
        let animationMode = 'heart'; // heart, circle, scatter
        let lastModeChange = 0;

        // Redimensionar canvas
        function resize() {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
            baseScale = Math.min(width, height) / 45;
            updateHeartPoints(1);
        }

        window.addEventListener('resize', resize);
        resize();

        // Eventos do Mouse
        canvas.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
        });

        canvas.addEventListener('mousedown', () => {
            isMouseDown = true;
            // Efeito de explosão ao clicar
            particles.forEach(p => {
                p.vx = (Math.random() - 0.5) * 20;
                p.vy = (Math.random() - 0.5) * 20;
            });
        });

        canvas.addEventListener('mouseup', () => {
            isMouseDown = false;
        });

        // Alternar modos automaticamente
        setInterval(() => {
            const modes = ['heart', 'circle', 'infinity'];
            const nextMode = modes[(modes.indexOf(animationMode) + 1) % modes.length];
            animationMode = nextMode;
        }, 8000); // Troca a cada 8 segundos

        // Gerar pontos de destino baseados no modo atual
        function updateHeartPoints(pulse) {
            heartPoints = [];
            const scale = baseScale * pulse;
            
            if (animationMode === 'heart') {
                for (let t = 0; t < Math.PI * 2; t += 0.01) {
                    const x = 16 * Math.pow(Math.sin(t), 3);
                    const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
                    heartPoints.push({
                        x: width / 2 + x * scale,
                        y: height / 2 + y * scale
                    });
                }
            } else if (animationMode === 'circle') {
                const radius = Math.min(width, height) * 0.35 * pulse;
                for (let t = 0; t < Math.PI * 2; t += 0.01) {
                    heartPoints.push({
                        x: width / 2 + Math.cos(t) * radius,
                        y: height / 2 + Math.sin(t) * radius
                    });
                }
            } else if (animationMode === 'infinity') {
                const a = Math.min(width, height) * 0.4 * pulse;
                for (let t = 0; t < Math.PI * 2; t += 0.01) {
                    const scale = 2 / (3 - Math.cos(2 * t));
                    const x = a * scale * Math.cos(t);
                    const y = a * scale * Math.sin(2 * t) / 2;
                    heartPoints.push({
                        x: width / 2 + x,
                        y: height / 2 + y
                    });
                }
            }
        }

        // Classe da partícula (pequeno coração neon)
        class Particle {
            constructor() {
                this.reset();
            }

            reset() {
                this.x = Math.random() * width;
                this.y = Math.random() * height;
                this.vx = 0;
                this.vy = 0;
                this.size = Math.random() * 2 + 1.5;
                this.friction = 0.95;
                this.ease = 0.05 + Math.random() * 0.05;
                
                this.targetIdx = Math.floor(Math.random() * 628);
                
                const colors = ['#ff007f', '#ff1493', '#ff69b4', '#ff00ff', '#00ffff'];
                this.color = colors[Math.floor(Math.random() * colors.length)];
                this.glow = Math.random() * 10 + 5;
            }

            update() {
                const target = heartPoints[this.targetIdx % heartPoints.length];
                if (!target) return;

                // Interação com o mouse
                const dxMouse = mouseX - this.x;
                const dyMouse = mouseY - this.y;
                const distMouse = Math.sqrt(dxMouse * dxMouse + dyMouse * dyMouse);
                
                if (isMouseDown) {
                    // Atração forte quando clicado
                    if (distMouse < 300) {
                        this.vx += dxMouse * 0.002;
                        this.vy += dyMouse * 0.002;
                    }
                } else {
                    // Repulsão suave ao passar o mouse
                    if (distMouse < 100) {
                        this.vx -= dxMouse * 0.005;
                        this.vy -= dyMouse * 0.005;
                    }
                }

                // Movimento em direção ao alvo
                const dx = target.x - this.x;
                const dy = target.y - this.y;
                
                this.vx += dx * this.ease * 0.05;
                this.vy += dy * this.ease * 0.05;

                // Aplicar física
                this.vx *= this.friction;
                this.vy *= this.friction;
                
                this.x += this.vx;
                this.y += this.vy;

                // Movimento aleatório extra (jitter)
                this.x += (Math.random() - 0.5) * 2;
                this.y += (Math.random() - 0.5) * 2;
            }

            draw() {
                ctx.fillStyle = this.color;
                ctx.shadowBlur = this.glow;
                ctx.shadowColor = this.color;
                
                const x = this.x;
                const y = this.y;
                const s = this.size;

                ctx.beginPath();
                ctx.moveTo(x, y + s * 0.3);
                ctx.bezierCurveTo(x, y, x - s, y, x - s, y + s * 0.5);
                ctx.bezierCurveTo(x - s, y + s * 1.1, x, y + s * 1.5, x, y + s * 1.8);
                ctx.bezierCurveTo(x, y + s * 1.5, x + s, y + s * 1.1, x + s, y + s * 0.5);
                ctx.bezierCurveTo(x + s, y, x, y, x, y + s * 0.3);
                ctx.fill();
            }
        }

        // Inicializar partículas
        for (let i = 0; i < particleCount; i++) {
            particles.push(new Particle());
        }

        // Loop de animação
        function animate() {
            ctx.shadowBlur = 0;
            ctx.fillStyle = 'rgba(5, 0, 5, 0.2)'; // Rastro um pouco mais curto
            ctx.fillRect(0, 0, width, height);
            
            const time = Date.now() * 0.003;
            const pulse = 1 + Math.sin(time) * 0.15; // Pulsação mais forte
            updateHeartPoints(pulse);

            particles.forEach(p => {
                p.update();
                p.draw();
            });

            requestAnimationFrame(animate);
        }

        animate();

        // Botão de download
        downloadBtn.addEventListener('click', () => {
            const tempCanvas = document.createElement('canvas');
            tempCanvas.width = width;
            tempCanvas.height = height;
            const tempCtx = tempCanvas.getContext('2d');
            
            tempCtx.fillStyle = '#050005';
            tempCtx.fillRect(0, 0, width, height);
            
            particles.forEach(p => {
                tempCtx.fillStyle = p.color;
                tempCtx.shadowBlur = p.glow;
                tempCtx.shadowColor = p.color;
                const x = p.x;
                const y = p.y;
                const s = p.size;
                tempCtx.beginPath();
                tempCtx.moveTo(x, y + s * 0.3);
                tempCtx.bezierCurveTo(x, y, x - s, y, x - s, y + s * 0.5);
                tempCtx.bezierCurveTo(x - s, y + s * 1.1, x, y + s * 1.5, x, y + s * 1.8);
                tempCtx.bezierCurveTo(x, y + s * 1.5, x + s, y + s * 1.1, x + s, y + s * 0.5);
                tempCtx.bezierCurveTo(x + s, y, x, y, x, y + s * 0.3);
                tempCtx.fill();
            });

            const link = document.createElement('a');
            link.download = 'coracao-neon.png';
            link.href = tempCanvas.toDataURL('image/png');
            link.click();
        });

        // Botão de compartilhar/enviar link
        shareBtn.addEventListener('click', () => {
            const url = window.location.href;
            navigator.clipboard.writeText(url).then(() => {
                toast.classList.add('show');
                setTimeout(() => {
                    toast.classList.remove('show');
                }, 3000);
            }).catch(err => {
                console.error('Erro ao copiar: ', err);
            });
        });
    </script>
</body>
</html>
