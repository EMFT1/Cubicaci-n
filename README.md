<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Inventario Forestal - Eucalipto</title>
    <style>
        body { font-family: system-ui, -apple-system, sans-serif; margin: 0; background: #121814; color: #e8f5e9; }
        header { background: #1b5e20; padding: 12px; text-align: center; font-weight: bold; font-size: 1.1em; }
        .cam-container { position: relative; width: 100%; height: 42vh; background: #000; overflow: hidden; }
        video { width: 100%; height: 100%; object-fit: cover; }
        .guide-line { position: absolute; top: 0; bottom: 0; width: 3px; background: #ff3d00; box-shadow: 0 0 5px #000; }
        .center-mark { position: absolute; top: 50%; left: 0; right: 0; height: 1px; background: rgba(255,255,255,0.4); }
        .controls { padding: 15px; display: flex; flex-direction: column; gap: 12px; }
        .row { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
        input[type="range"] { width: 100%; accent-color: #4caf50; height: 25px; }
        input[type="number"] { width: 75px; padding: 8px; border-radius: 6px; border: none; font-size: 1em; text-align: center; }
        .result-box { background: #1e2b22; padding: 12px; border-radius: 8px; border-left: 4px solid #4caf50; text-align: center; }
        .big-num { font-size: 1.8em; font-weight: bold; color: #81c784; }
        button { background: #2e7d32; color: white; border: none; padding: 14px; border-radius: 8px; font-size: 1em; font-weight: bold; cursor: pointer; }
        button:active { background: #1b5e20; }
        .btn-sec { background: #37474f; font-size: 0.9em; padding: 10px; }
        .stats { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 5px; }
        .stat-card { background: #1a241d; padding: 10px; border-radius: 6px; text-align: center; }
    </style>
</head>
<body>

<header>🌲 Dasometría Eucalipto (Sin ARCore)</header>

<div class="cam-container">
    <video id="video" autoplay playsinline></video>
    <div class="center-mark"></div>
    <div id="lineL" class="guide-line" style="left: 35%;"></div>
    <div id="lineR" class="guide-line" style="left: 65%;"></div>
</div>

<div class="controls">
    <!-- Ajuste de líneas -->
    <div>
        <label style="font-size: 0.85em;">Ajustar bordes al tronco (DAP a 1,30m):</label>
        <input type="range" id="slider" min="2" max="48" value="15" step="0.5">
    </div>

    <!-- Parámetros de campo -->
    <div class="row">
        <div>
            <label style="font-size: 0.8em;">Dist. árbol (m):</label><br>
            <input type="number" id="dist" value="2.0" step="0.1" min="0.5">
        </div>
        <div>
            <label style="font-size: 0.8em;">Radio parcela (m):</label><br>
            <input type="number" id="radius" value="10" step="1" min="2">
        </div>
        <div>
            <label style="font-size: 0.8em;">Factor cámara:</label><br>
            <input type="number" id="fovFactor" value="1.15" step="0.05">
        </div>
    </div>

    <!-- Resultado en tiempo real -->
    <div class="result-box">
        <div>Diámetro estimado: <span id="diamOut" class="big-num">0.0</span> cm</div>
    </div>

    <button onclick="registrarArbol()">➕ Registrar Eucalipto en Parcela</button>

    <!-- Resumen por Hectárea -->
    <div class="stats">
        <div class="stat-card">
            <small>Árboles medidos</small><br>
            <strong id="countOut" style="font-size: 1.3em;">0</strong>
        </div>
        <div class="stat-card">
            <small>Densidad (Pies/ha)</small><br>
            <strong id="haOut" style="font-size: 1.3em; color: #ffb74d;">0</strong>
        </div>
        <div class="stat-card">
            <small>Diámetro Medio</small><br>
            <strong id="meanDiamOut">0.0 cm</strong>
        </div>
        <div class="stat-card">
            <small>Área Basimétrica (G)</small><br>
            <strong id="abOut">0.0 m²/ha</strong>
        </div>
    </div>

    <div class="row">
        <button class="btn-sec" style="width: 48%;" onclick="exportarCSV()">📥 Descargar Excel</button>
        <button class="btn-sec" style="width: 48%; background: #8e2424;" onclick="reiniciar()">🗑️ Nueva Parcela</button>
    </div>
</div>

<script>
    const video = document.getElementById('video');
    const slider = document.getElementById('slider');
    const lineL = document.getElementById('lineL');
    const lineR = document.getElementById('lineR');
    const distInput = document.getElementById('dist');
    const radiusInput = document.getElementById('radius');
    const fovInput = document.getElementById('fovFactor');
    
    let arboles = [];

    // Iniciar cámara trasera
    navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } })
        .then(stream => { video.srcObject = stream; })
        .catch(err => alert("Activa los permisos de cámara o abre el archivo mediante HTTPS/Localhost."));

    function calcularDiametro() {
        const pct = parseFloat(slider.value);
        lineL.style.left = (50 - pct) + '%';
        lineR.style.left = (50 + pct) + '%';

        const dist = parseFloat(distInput.value) || 2.0;
        const factor = parseFloat(fovInput.value) || 1.15;
        // Cálculo trigonométrico proporcional al ancho de sensor
        const anchoRelativo = (pct * 2) / 100;
        const diametroCm = (anchoRelativo * dist * factor) * 100;
        
        document.getElementById('diamOut').innerText = diametroCm.toFixed(1);
        return diametroCm;
    }

    slider.addEventListener('input', calcularDiametro);
    distInput.addEventListener('input', calcularDiametro);
    fovInput.addEventListener('input', calcularDiametro);
    radiusInput.addEventListener('input', actualizarEstadisticas);

    function registrarArbol() {
        const d = calcularDiametro();
        if (d > 0) {
            arboles.push(d);
            actualizarEstadisticas();
        }
    }

    function actualizarEstadisticas() {
        const n = arboles.length;
        const r = parseFloat(radiusInput.value) || 10;
        const areaParcelaM2 = Math.PI * r * r;
        const factorExpansion = 10000 / areaParcelaM2;

        const piesHa = Math.round(n * factorExpansion);
        const sumaDiam = arboles.reduce((a, b) => a + b, 0);
        const medio = n > 0 ? (sumaDiam / n) : 0;

        // Área basimétrica G = suma(pi * (d/200)^2) * factorExpansion
        const gParcela = arboles.reduce((acc, d) => acc + Math.PI * Math.pow(d / 200, 2), 0);
        const gHa = gParcela * factorExpansion;

        document.getElementById('countOut').innerText = n;
        document.getElementById('haOut').innerText = piesHa;
        document.getElementById('meanDiamOut').innerText = medio.toFixed(1) + ' cm';
        document.getElementById('abOut').innerText = gHa.toFixed(2) + ' m²/ha';
    }

    function exportarCSV() {
        if (arboles.length === 0) return alert("No hay árboles registrados.");
        let csv = "Arbol_Num,Diametro_cm\n";
        arboles.forEach((d, i) => { csv += `${i+1},${d.toFixed(1)}\n`; });
        const blob = new Blob([csv], { type: 'text/csv' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'inventario_eucalipto.csv';
        a.click();
    }

    function reiniciar() {
        if(confirm("¿Borrar los datos de esta parcela?")) {
            arboles = [];
            actualizarEstadisticas();
        }
    }

    calcularDiametro();
</script>
</body>
</html>
