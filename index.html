<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Entrenador Código Morse</title>
    <style>
        :root {
            --bg-color: #121212;
            --card-bg: #1e1e1e;
            --accent: #00ffcc;
            --text: #ffffff;
            --dim: #555555;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg-color);
            color: var(--text);
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            min-height: 100vh;
            padding: 20px;
            box-sizing: border-box;
        }

        header {
            text-align: center;
        }

        #display {
            font-size: 2.5rem;
            font-weight: bold;
            letter-spacing: 2px;
            min-height: 3rem;
            color: var(--accent);
            background: var(--card-bg);
            padding: 10px 20px;
            border-radius: 12px;
            width: 100%;
            max-width: 400px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
        }

        #current-path {
            font-size: 1.2rem;
            color: #aaa;
            margin-top: 10px;
            height: 1.5rem;
        }

        .tree-container {
            width: 100%;
            max-width: 400px;
            background: var(--card-bg);
            border-radius: 16px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            text-align: center;
        }

        .node {
            display: inline-block;
            padding: 8px 12px;
            margin: 4px;
            border: 2px solid var(--dim);
            border-radius: 8px;
            font-weight: bold;
            transition: all 0.2s ease;
        }

        .node.active {
            border-color: var(--accent);
            background-color: var(--accent);
            color: #000;
            box-shadow: 0 0 12px var(--accent);
        }

        .controls {
            display: flex;
            gap: 15px;
            width: 100%;
            max-width: 400px;
            margin-top: 20px;
        }

        button {
            flex: 1;
            padding: 20px;
            font-size: 1.5rem;
            font-weight: bold;
            border: none;
            border-radius: 12px;
            background: #2a2a2a;
            color: var(--text);
            cursor: pointer;
            touch-action: manipulation;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        button:active {
            background: var(--accent);
            color: #000;
            transform: scale(0.98);
        }

        .btn-reset {
            background: #331111;
            color: #ff5555;
            flex: 0.5;
        }
    </style>
</head>
<body>

    <header>
        <h2>Aprende Código Morse</h2>
        <div id="display">_</div>
        <div id="current-path">Código: </div>
    </header>

    <div class="tree-container">
        <p style="font-size: 0.85rem; color: #888;">Navega el árbol con los botones abajo</p>
        <div id="tree-view"></div>
    </div>

    <div class="controls">
        <button onclick="inputSignal('.')">• (Punto)</button>
        <button onclick="inputSignal('-')">— (Raya)</button>
        <button class="btn-reset" onclick="resetCurrent()">C</button>
    </div>

    <script>
        // Estructura del Árbol Morse (Izquierda = Raya, Derecha = Punto)
        const morseTree = {
            '': {
                '.': 'E', '-': 'T',
                '..': 'I', '.-': 'A', '-.': 'N', '--': 'M',
                '...': 'S', '..-': 'U', '.-.': 'R', '.--': 'W',
                '-..': 'D', '-.-': 'K', '--.': 'G', '---': 'O',
                '....': 'H', '...-': 'V', '..-.': 'F', '.-..': 'L',
                '.--.': 'P', '.---': 'J', '-...': 'B', '-..-': 'X',
                '-.-.': 'C', '-.--': 'Y', '--..': 'Z', '---.': 'Q'
            }
        };

        let currentCode = '';
        let decodedText = '';
        let timeoutId = null;

        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

        function playBeep(duration) {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.frequency.value = 600; // Tono en Hz
            osc.start();
            gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
            setTimeout(() => {
                osc.stop();
            }, duration);
        }

        function inputSignal(symbol) {
            playBeep(symbol === '.' ? 80 : 240);
            currentCode += symbol;
            updateUI();

            clearTimeout(timeoutId);
            // Si pasan 1.2 segundos sin pulsar nada, se confirma la letra
            timeoutId = setTimeout(confirmLetter, 1200);
        }

        function confirmLetter() {
            const letter = morseTree[''][currentCode];
            if (letter) {
                decodedText += letter;
                document.getElementById('display').innerText = decodedText;
            }
            currentCode = '';
            updateUI();
        }

        function resetCurrent() {
            currentCode = '';
            decodedText = '';
            document.getElementById('display').innerText = '_';
            updateUI();
        }

        function updateUI() {
            document.getElementById('current-path').innerText = 'Código: ' + currentCode;
        }
    </script>
</body>
</html>
