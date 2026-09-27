<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>¡Feliz Cumpleaños!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #0f172a, #1e1b4b, #311042);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow-x: hidden;
            position: relative;
        }

        /* Capa de confeti de fondo */
        .confetti-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            opacity: 0.8;
            animation: fall 4s linear infinite;
        }

        @keyframes fall {
            0% {
                transform: translateY(-10vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(105vh) rotate(720deg);
                opacity: 0;
            }
        }

        /* Tarjeta Principal */
        .card {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 24px;
            padding: 40px 30px;
            max-width: 600px;
            width: 100%;
            text-align: center;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
            z-index: 2;
            position: relative;
            animation: fadeIn 1.2s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .icon {
            font-size: 60px;
            margin-bottom: 10px;
            display: inline-block;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        h1 {
            font-size: 2.8rem;
            background: linear-gradient(45deg, #f43f5e, #fbbf24, #38bdf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: 800;
        }

        .divider {
            height: 2px;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
            margin: 20px auto;
            width: 80%;
        }

        /* Frase activa */
        .quote-box {
            min-height: 90px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 25px;
        }

        .quote {
            font-size: 1.25rem;
            color: #f1f5f9;
            line-height: 1.6;
            font-style: italic;
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        .quote.fade-out {
            opacity: 0;
            transform: translateY(-10px);
        }

        /* Botón interactivo */
        button {
            background: linear-gradient(45deg, #ec4899, #8b5cf6);
            color: #ffffff;
            border: none;
            padding: 14px 28px;
            font-size: 1rem;
            font-weight: 600;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(236, 72, 153, 0.4);
            transition: all 0.3s ease;
            outline: none;
        }

        button:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 6px 20px rgba(236, 72, 153, 0.6);
        }

        button:active {
            transform: translateY(1px);
        }
    </style>
</head>
<body>

    <div class="confetti-container" id="confetti"></div>

    <div class="card">
        <div class="icon">🎂</div>
        <h1>¡Feliz Cumpleaños!</h1>
        <div class="divider"></div>
        
        <div class="quote-box">
            <p class="quote" id="quote">¡Que este nuevo año de vida esté lleno de momentos inolvidables, risas y muchos éxitos!</p>
        </div>

        <button onclick="nuevaFrase()">Ver otra frase ✨</button>
    </div>

    <script>
        // Lista de frases de cumpleaños
        const frases = [
            "¡Que este nuevo año de vida esté lleno de momentos inolvidables, risas y muchos éxitos!",
            "Deseo que hoy y siempre la felicidad te acompañe y que todos tus sueños comiencen a hacerse realidad.",
            "Un año más viejo, un año más sabio y cien veces más increíble. ¡Que tengas un día genial!",
            "Que la vida te regale tanta felicidad como la que tú entregas a las personas que te rodean.",
            "Hoy celebramos tu existencia. Gracias por ser esa persona especial que llena de luz la vida de los demás.",
            "Que cada día de este nuevo año supere al anterior y encuentres razones para sonreír a diario.",
            "¡Salud, amor, éxito y mucha alegría en tu día! Te mereces todo lo mejor del mundo."
        ];

        let indiceActual = 0;

        function nuevaFrase() {
            const quoteEl = document.getElementById('quote');
            quoteEl.classList.add('fade-out');

            setTimeout(() => {
                let nuevoIndice;
                do {
                    nuevoIndice = Math.floor(Math.random() * frases.length);
                } while (nuevoIndice === indiceActual);

                indiceActual = nuevoIndice;
                quoteEl.textContent = frases[nuevoIndice];
                quoteEl.classList.remove('fade-out');
            }, 300);
        }

        // Generador de confeti automático
        function crearConfeti() {
            const container = document.getElementById('confetti');
            const colores = ['#f43f5e', '#fbbf24', '#38bdf8', '#a855f7', '#4ade80'];

            for (let i = 0; i < 40; i++) {
                const piece = document.createElement('div');
                piece.className = 'confetti';
                piece.style.left = Math.random() * 100 + 'vw';
                piece.style.animationDelay = Math.random() * 4 + 's';
                piece.style.backgroundColor = colores[Math.floor(Math.random() * colores.length)];
                
                // Formas variadas (cuadrados y círculos)
                if (Math.random() > 0.5) {
                    piece.style.borderRadius = '50%';
                }
                
                container.appendChild(piece);
            }
        }

        crearConfeti();
    </script>
</body>
</html>