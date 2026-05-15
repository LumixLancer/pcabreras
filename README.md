<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Método de Lagrange | Polinomio Interpolador + Calculadora Científica</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Courier New', monospace;
        }

        body {
            background: linear-gradient(145deg, #1a2a3a 0%, #0f1a24 100%);
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Contenedor principal */
        .lagrange-container {
            max-width: 1300px;
            width: 100%;
            background: rgba(255,255,240,0.95);
            border-radius: 2rem;
            box-shadow: 0 25px 45px rgba(0,0,0,0.3), inset 0 1px 2px rgba(255,255,255,0.6);
            overflow: hidden;
            backdrop-filter: blur(0px);
            transition: all 0.2s;
        }

        /* Header estilo ballena */
        .header-ballena {
            background: #0b2b3b;
            padding: 1rem 2rem;
            color: #ffe6c7;
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            border-bottom: 3px solid #f5bc70;
        }
        .header-ballena h1 {
            margin: 0;
            font-size: 1.7rem;
            letter-spacing: 1px;
            font-weight: 600;
        }
        .header-ballena h1 span {
            color: #ffd966;
            font-family: monospace;
            font-size: 1.9rem;
        }
        .sub {
            font-style: italic;
            font-size: 0.85rem;
            opacity: 0.8;
        }

        /* dos columnas: izquierda (entrada + resultado) y derecha (calculadora) */
        .two-columns {
            display: flex;
            flex-wrap: wrap;
        }
        .main-panel {
            flex: 2;
            min-width: 280px;
            padding: 1.8rem;
            background: #fef9ef;
        }
        .calc-panel {
            flex: 1.2;
            min-width: 280px;
            background: #eef2f5;
            border-left: 2px solid #cbd5e1;
            position: relative;
            transition: all 0.3s ease;
        }

        /* pestaña minimizable (esquina derecha superior dentro del panel calc) */
        .calc-wrapper {
            position: relative;
            height: 100%;
        }
        .calc-tab {
            position: absolute;
            top: -12px;
            right: 20px;
            background: #2c3e2f;
            color: white;
            padding: 5px 18px;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: bold;
            cursor: pointer;
            z-index: 20;
            box-shadow: 0 2px 6px rgba(0,0,0,0.2);
            transition: 0.1s linear;
            backdrop-filter: blur(4px);
            font-family: monospace;
        }
        .calc-tab:hover {
            background: #1e5f4b;
            transform: scale(1.02);
        }
        .calc-body {
            padding: 1.5rem 1rem 1rem 1rem;
            transition: all 0.25s ease;
            overflow-y: auto;
            max-height: 600px;
        }
        .calc-body.minimized {
            display: none;
        }

        /* estilo de la calculadora científica */
        .cientifica {
            background: #1e2a2e;
            border-radius: 24px;
            padding: 12px;
            color: #f0f3f5;
            box-shadow: inset 0 0 5px #00000033, 0 8px 20px rgba(0,0,0,0.2);
        }
        .cientifica .display-calc {
            background: #000000aa;
            padding: 12px;
            border-radius: 18px;
            text-align: right;
            font-size: 1.8rem;
            font-family: 'Courier New', monospace;
            letter-spacing: 2px;
            margin-bottom: 15px;
            word-break: break-all;
            min-height: 70px;
            background: #0f1720;
            color: #bbf0ff;
        }
        .calc-buttons {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 8px;
        }
        .calc-buttons button {
            background: #2d3b3f;
            border: none;
            padding: 12px 5px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 16px;
            color: white;
            cursor: pointer;
            transition: 0.05s linear;
            font-family: monospace;
        }
        .calc-buttons button:active {
            transform: scale(0.96);
            background: #1f5e4b;
        }
        .calc-buttons .op {
            background: #f39c12;
            color: #1e2a2e;
        }
        .calc-buttons .eq {
            background: #2ecc71;
            grid-column: span 2;
        }
        .calc-buttons .clear {
            background: #c44536;
        }

        /* formulario puntos */
        .puntos-input {
            background: #fff8ed;
            padding: 1rem;
            border-radius: 28px;
            margin-bottom: 1.8rem;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        }
        .flex-inputs {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: flex-end;
        }
        .field-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }
        .field-group label {
            font-weight: bold;
            font-size: 0.8rem;
            color: #2c5f6e;
        }
        input {
            padding: 8px 12px;
            border-radius: 30px;
            border: 1px solid #ccc;
            font-size: 0.9rem;
            width: 110px;
        }
        button {
            background: #22776b;
            color: white;
            border: none;
            padding: 8px 18px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.1s;
            font-size: 0.9rem;
        }
        button:hover {
            background: #0f5c51;
        }
        .btn-secondary {
            background: #4a6a7f;
        }
        .btn-danger {
            background: #b4422e;
        }
        .puntos-lista {
            margin-top: 20px;
            background: #f2ede3;
            border-radius: 20px;
            padding: 12px;
        }
        .badge-punto {
            background: #e0cfb1;
            display: inline-block;
            margin: 5px 8px 5px 0;
            padding: 4px 12px;
            border-radius: 40px;
            font-family: monospace;
            font-weight: bold;
        }
        .resultado-panel {
            background: #e2e8f0;
            border-radius: 24px;
            padding: 1rem;
            margin-top: 20px;
            font-family: monospace;
        }
        .polinomio {
            background: #1e2f3a;
            color: #eef4ff;
            padding: 12px;
            border-radius: 20px;
            overflow-x: auto;
            white-space: pre-wrap;
            word-break: break-word;
            font-size: 0.9rem;
        }
        .evaluador {
            display: flex;
            gap: 12px;
            align-items: center;
            flex-wrap: wrap;
            margin: 15px 0;
        }
        hr {
            margin: 1rem 0;
        }
        footer {
            background: #d9cdb0;
            text-align: center;
            font-size: 0.7rem;
            padding: 6px;
        }
        @media (max-width: 800px) {
            .two-columns {
                flex-direction: column;
            }
            .calc-panel {
                border-left: none;
                border-top: 2px solid #cbd5e1;
            }
            .calc-tab {
                top: -10px;
                right: 12px;
            }
        }
    </style>
</head>
<body>
<div class="lagrange-container">
    <div class="header-ballena">
        <h1>🐋 Señor Ballena <span>Dipsik</span> · Lagrange Interpolante</h1>
        <div class="sub">Polinomio P(x) a partir de puntos | Evaluación exacta</div>
    </div>
    <div class="two-columns">
        <!-- Panel principal: puntos y Lagrange -->
        <div class="main-panel">
            <div class="puntos-input">
                <h3>📌 Ingreso de puntos (xᵢ, yᵢ)</h3>
                <div class="flex-inputs">
                    <div class="field-group">
                        <label>Xᵢ</label>
                        <input type="number" id="xInput" step="any" placeholder="ej: 1">
                    </div>
                    <div class="field-group">
                        <label>Yᵢ</label>
                        <input type="number" id="yInput" step="any" placeholder="ej: 2">
                    </div>
                    <button id="agregarPuntoBtn">➕ Agregar punto</button>
                    <button id="resetPuntosBtn" class="btn-secondary">🗑️ Reiniciar puntos</button>
                </div>
                <div class="puntos-lista" id="listaPuntos">
                    <strong>Puntos actuales:</strong> <span id="puntosDisplay">Ninguno</span>
                </div>
                <div style="margin-top: 12px;">
                    <button id="calcularLagrangeBtn" style="background:#1f6392;">✨ Calcular Polinomio de Lagrange</button>
                </div>
            </div>

            <!-- Resultados: polinomio y evaluacion -->
            <div class="resultado-panel" id="resultadoPanel">
                <h3>🧮 Polinomio P(x) (formato simbólico)</h3>
                <div class="polinomio" id="polinomioTexto">P(x) = — aún no calculado —</div>
                <div class="evaluador">
                    <div class="field-group" style="flex:2">
                        <label>🔍 Evaluar en x = </label>
                        <input type="number" id="evalX" step="any" placeholder="Valor numérico" style="width: 140px;">
                    </div>
                    <button id="evaluarBtn" style="background:#2c6e4e;">📊 Evaluar P(x)</button>
                </div>
                <div id="resultadoEval" style="background:#ffffffaa; padding: 12px; border-radius: 20px; font-weight:bold;">
                    ⚡ Resultado evaluación: —
                </div>
                <hr>
                <div><strong>📐 Detalle Lagrange:</strong> <span id="lagrangeDetalle" style="font-size:0.85rem;">Los coeficientes se calculan con sumatoria de bases Lᵢ(x).</span></div>
            </div>
        </div>

        <!-- Panel derecho: Calculadora científica minimizable (pestaña flotante) -->
        <div class="calc-panel">
            <div class="calc-wrapper">
                <div class="calc-tab" id="minimizeCalcBtn">📐 CALCULADORA ▼</div>
                <div class="calc-body" id="calcBody">
                    <div class="cientifica">
                        <div class="display-calc" id="calcDisplay">0</div>
                        <div class="calc-buttons">
                            <button class="op">(</button> <button class="op">)</button> <button class="op">^</button> <button class="op">√</button> <button class="clear">C</button>
                            <button>7</button><button>8</button><button>9</button><button class="op">/</button><button class="op">sin</button>
                            <button>4</button><button>5</button><button>6</button><button class="op">*</button><button class="op">cos</button>
                            <button>1</button><button>2</button><button>3</button><button class="op">-</button><button class="op">tan</button>
                            <button>0</button><button>.</button><button class="op">π</button><button class="op">+</button><button class="op">ln</button>
                            <button class="eq">=</button><button class="op">e</button><button class="op">log</button><button class="op">asin</button><button class="op">acos</button>
                        </div>
                        <div style="font-size: 0.7rem; margin-top: 10px; text-align: center;">🔬 científica | soporta: + - * / ^ √ sin cos tan ln log π e</div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <footer>🐋 Método de Lagrange · Interpolación polinómica exacta · Evaluación en cualquier x real · ¡Ballena Dipsik aprueba!</footer>
</div>

<script>
    // ---------- ALMACENAMIENTO DE PUNTOS ----------
    let puntos = []; // array de objetos {x, y}

    // Elementos DOM
    const xInput = document.getElementById('xInput');
    const yInput = document.getElementById('yInput');
    const agregarBtn = document.getElementById('agregarPuntoBtn');
    const resetBtn = document.getElementById('resetPuntosBtn');
    const listaPuntosSpan = document.getElementById('puntosDisplay');
    const calcularBtn = document.getElementById('calcularLagrangeBtn');
    const polinomioDiv = document.getElementById('polinomioTexto');
    const evalXInput = document.getElementById('evalX');
    const evaluarBtn = document.getElementById('evaluarBtn');
    const resultadoEvalSpan = document.getElementById('resultadoEval');
    const lagrangeDetalleSpan = document.getElementById('lagrangeDetalle');

    // Variables para almacenar el polinomio en forma de función (evaluacion numerica) y su representación
    let cachedLagrangeFunction = null;       // función que recibe x y devuelve valor numérico
    let cachedPolynomialString = "P(x) = — no calculado —";

    // Actualizar la visualización de la lista de puntos
    function actualizarListaPuntos() {
        if (puntos.length === 0) {
            listaPuntosSpan.innerText = "Ninguno (agrega al menos 2 puntos para interpolar)";
            return;
        }
        let texto = "";
        puntos.forEach((p, idx) => {
            texto += `<span class="badge-punto">P${idx}: (${p.x}, ${p.y})</span> `;
        });
        listaPuntosSpan.innerHTML = texto;
    }

    // Agregar punto
    function agregarPunto() {
        let xVal = parseFloat(xInput.value);
        let yVal = parseFloat(yInput.value);
        if (isNaN(xVal) || isNaN(yVal)) {
            alert("Ingresa valores numéricos válidos para X y Y");
            return;
        }
        puntos.push({ x: xVal, y: yVal });
        actualizarListaPuntos();
        xInput.value = '';
        yInput.value = '';
        // Al cambiar puntos, el polinomio cacheado queda obsoleto
        cachedLagrangeFunction = null;
        polinomioDiv.innerText = "P(x) = — (nuevos puntos, recalcular) —";
        resultadoEvalSpan.innerHTML = "⚡ Resultado evaluación: —";
        lagrangeDetalleSpan.innerText = "Puntos actualizados. Presiona 'Calcular Polinomio'.";
    }

    function resetPuntos() {
        puntos = [];
        actualizarListaPuntos();
        cachedLagrangeFunction = null;
        polinomioDiv.innerText = "P(x) = — (sin puntos) —";
        resultadoEvalSpan.innerHTML = "⚡ Resultado evaluación: —";
        lagrangeDetalleSpan.innerText = "Lista vacía. Agrega puntos para interpolar.";
    }

    // ----- MÉTODO DE LAGRANGE (cálculo de función y representación polinómica elegante) -----
    function calcularLagrange() {
        if (puntos.length < 2) {
            alert("Se requieren al menos 2 puntos para interpolar (mínimo grado 1).");
            return;
        }
        const n = puntos.length;
        // Crear función evaluadora usando sumatoria de Lagrange
        function lagrangeEval(x) {
            let total = 0;
            for (let i = 0; i < n; i++) {
                let li = 1;
                for (let j = 0; j < n; j++) {
                    if (j !== i) {
                        li *= (x - puntos[j].x) / (puntos[i].x - puntos[j].x);
                    }
                }
                total += puntos[i].y * li;
            }
            return total;
        }
        cachedLagrangeFunction = lagrangeEval;

        // ---- Generar representación simbólica del polinomio (expandido simbólicamente de manera "amigable" ) 
        // Utilizamos enfoque de combinación lineal de bases L_i(x) escritas como producto. Mostramos versión simplificada.
        // Para una visualización legible construimos cadena que muestra P(x) = Σ y_i * L_i(x)
        let terms = [];
        for (let i = 0; i < n; i++) {
            let numeradorTerms = [];
            let denominadorVal = 1;
            for (let j = 0; j < n; j++) {
                if (j !== i) {
                    numeradorTerms.push(`(x - ${puntos[j].x})`);
                    denominadorVal *= (puntos[i].x - puntos[j].x);
                }
            }
            let fracStr = `(${numeradorTerms.join('·')}) / ${denominadorVal}`;
            let coef = puntos[i].y;
            let signo = (coef >= 0) ? '+' : '';
            let coefStr = (coef === 1 && i !== 0) ? '' : (coef === -1 ? '-' : `${coef}·`);
            if (coef === 0) continue;
            let term = `${coefStr}${fracStr}`;
            if (i === 0) terms.push(`${coef === 0 ? '' : (coef === -1 ? '-' + fracStr : (coef===1 ? fracStr : coef+'·'+fracStr))}`);
            else terms.push(`${coef >= 0 ? '+' : ''}${coef === 1 ? fracStr : (coef === -1 ? '-'+fracStr : coef+'·'+fracStr)}`);
        }
        let readable = `P(x) = ${terms.length ? terms.join(' ') : '0'}`;
        // también agregamos detalle de términos de Lagrange
        let detalle = `Usando ${n} puntos. Lᵢ(x) son productos de (x - xⱼ)/(xᵢ - xⱼ). Coeficientes exactos.`;
        lagrangeDetalleSpan.innerHTML = detalle;
        cachedPolynomialString = readable;
        polinomioDiv.innerText = readable;

        // Adicionalmente probamos evaluar algo de muestra si existe x
        if (evalXInput.value !== "") {
            const testX = parseFloat(evalXInput.value);
            if (!isNaN(testX)) {
                const val = cachedLagrangeFunction(testX);
                resultadoEvalSpan.innerHTML = `⚡ Resultado evaluación: P(${testX}) = ${val}`;
            } else {
                resultadoEvalSpan.innerHTML = `⚡ Ingresa un valor numérico para evaluar.`;
            }
        } else {
            resultadoEvalSpan.innerHTML = `✅ Polinomio listo. Ingresa x para evaluar.`;
        }
    }

    // Evaluar usando funcion cache si existe
    function evaluarEnX() {
        if (!cachedLagrangeFunction) {
            alert("Primero calcula el polinomio con 'Calcular Polinomio de Lagrange'");
            return;
        }
        let xVal = parseFloat(evalXInput.value);
        if (isNaN(xVal)) {
            resultadoEvalSpan.innerHTML = "⚠️ Ingresa un número válido en el campo evaluación.";
            return;
        }
        let resultado = cachedLagrangeFunction(xVal);
        resultadoEvalSpan.innerHTML = `🎯 P(${xVal}) = ${resultado}`;
    }

    // ---------- CALCULADORA CIENTÍFICA (minimizable y funcional)----------
    const calcDisplay = document.getElementById('calcDisplay');
    const minimizeBtn = document.getElementById('minimizeCalcBtn');
    const calcBodyDiv = document.getElementById('calcBody');
    let calcMinimized = false;

    minimizeBtn.addEventListener('click', () => {
        calcMinimized = !calcMinimized;
        if (calcMinimized) {
            calcBodyDiv.classList.add('minimized');
            minimizeBtn.innerHTML = "📐 CALCULADORA ▲";
        } else {
            calcBodyDiv.classList.remove('minimized');
            minimizeBtn.innerHTML = "📐 CALCULADORA ▼";
        }
    });

    // Funcionalidad de la calculadora
    let currentCalcExpression = "0";
    function updateDisplay() {
        calcDisplay.innerText = currentCalcExpression || "0";
    }
    function evaluateExpression(expr) {
        // Procesar funciones y constantes antes de evaluar
        let processed = expr;
        // reemplazar constantes y operadores especiales
        processed = processed.replace(/π/g, 'Math.PI');
        processed = processed.replace(/e(?!\w)/g, 'Math.E');
        // funciones trigonométricas y logaritmos: sin( cos( tan( asin acos ln log sqrt ^
        processed = processed.replace(/sin\(/g, 'Math.sin(');
        processed = processed.replace(/cos\(/g, 'Math.cos(');
        processed = processed.replace(/tan\(/g, 'Math.tan(');
        processed = processed.replace(/asin\(/g, 'Math.asin(');
        processed = processed.replace(/acos\(/g, 'Math.acos(');
        processed = processed.replace(/ln\(/g, 'Math.log(');
        processed = processed.replace(/log\(/g, 'Math.log10(');
        processed = processed.replace(/sqrt\(/g, 'Math.sqrt(');
        // Potencia: reemplazar ^ por **
        processed = processed.replace(/\^/g, '**');
        try {
            // Usar Function para evaluar de forma segura
            let result = Function('"use strict"; return (' + processed + ')')();
            if (isNaN(result) || !isFinite(result)) throw new Error('Resultado no válido');
            return result;
        } catch(e) {
            return 'Error';
        }
    }

    function handleCalcClick(value) {
        if (value === 'C') {
            currentCalcExpression = "0";
            updateDisplay();
            return;
        }
        if (value === '=') {
            let resultado = evaluateExpression(currentCalcExpression);
            if (resultado === 'Error') {
                currentCalcExpression = "Error";
            } else {
                currentCalcExpression = String(resultado);
            }
            updateDisplay();
            return;
        }
        // Manejo de funciones que agregan parentesis
        if (value === 'sin' || value === 'cos' || value === 'tan' || value === 'asin' || value === 'acos' || value === 'ln' || value === 'log' || value === 'sqrt') {
            let newVal = value + "(";
            if (currentCalcExpression === "0" || currentCalcExpression === "Error") currentCalcExpression = newVal;
            else currentCalcExpression += newVal;
            updateDisplay();
            return;
        }
        // Para número y operadores estándar
        const lastChar = currentCalcExpression.slice(-1);
        const operators = ['+', '-', '*', '/', '^', '('];
        if (currentCalcExpression === "0" && !isNaN(value) && value !== '.') {
            currentCalcExpression = value;
        } else if (currentCalcExpression === "Error") {
            if (!isNaN(value) || value === '.') currentCalcExpression = value;
            else currentCalcExpression = "0" + value;
        } else {
            currentCalcExpression += value;
        }
        updateDisplay();
    }

    // Asignar eventos a botones de calculadora
    const allCalcButtons = document.querySelectorAll('.calc-buttons button');
    allCalcButtons.forEach(btn => {
        btn.addEventListener('click', () => {
            let val = btn.innerText;
            if (val === '=') handleCalcClick('=');
            else if (val === 'C') handleCalcClick('C');
            else handleCalcClick(val);
        });
    });

    // Eventos principales
    agregarBtn.addEventListener('click', agregarPunto);
    resetBtn.addEventListener('click', resetPuntos);
    calcularBtn.addEventListener('click', calcularLagrange);
    evaluarBtn.addEventListener('click', evaluarEnX);
    // Al presionar Enter en campo evalX
    evalXInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') evaluarEnX();
    });
    // Inicializar con puntos de ejemplo clásicos (opcional)
    function initEjemplo() {
        puntos = [
            {x: 1, y: 2},
            {x: 2, y: 3},
            {x: 3, y: 5}
        ];
        actualizarListaPuntos();
        cachedLagrangeFunction = null;
        polinomioDiv.innerText = "P(x) = — Listo para calcular —";
    }
    initEjemplo();  // tres puntos amigables
    actualizarListaPuntos();
</script>
</body>
</html>
