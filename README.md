<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Generador de Horario 2026-B - Arquitectura</title>
    <!-- Librería html2canvas para la descarga en imagen -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        :root {
            --bg-color: #0d1117;
            --panel-bg: #161b22;
            --text-color: #c9d1d9;
            --accent-color: #1f6feb;
            --accent-hover: #388bfd;
            --border-color: #30363d;
            --header-bg: #21262d;
            --time-bg: #161b22;
            --time-color: #8b949e;
            --comisiones-bg: #111;
            --comisiones-color: #666;
            --empty-cell: transparent;
        }

        [data-theme="light"] {
            --bg-color: #000000;
            --panel-bg: #121212;
            --text-color: #ffffff;
            --accent-color: #2f81f7;
            --accent-hover: #58a6ff;
            --border-color: #333333;
            --header-bg: #1c1c1c;
            --time-bg: #1c1c1c;
            --time-color: #8b949e;
            --comisiones-bg: #1a1a1a;
            --comisiones-color: #888888;
            --empty-cell: #121212;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            transition: background 0.3s, color 0.3s;
        }

        .container {
            width: 100%;
            max-width: 1100px;
            position: relative;
        }

        .theme-switch-wrapper {
            position: absolute;
            top: 0;
            right: 0;
            display: flex;
            align-items: center;
            gap: 8px;
            background: var(--panel-bg);
            border: 1px solid var(--border-color);
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 11px;
            font-weight: bold;
        }

        .switch {
            position: relative;
            display: inline-block;
            width: 36px;
            height: 20px;
        }

        .switch input { 
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0; left: 0; right: 0; bottom: 0;
            background-color: #ccc;
            transition: .4s;
            border-radius: 20px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 14px;
            width: 14px;
            left: 3px;
            bottom: 3px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background-color: var(--accent-color);
        }

        input:checked + .slider:before {
            transform: translateX(16px);
        }

        h2 {
            text-align: center;
            color: var(--text-color);
            margin-top: 40px;
            margin-bottom: 20px;
        }

        #view-selection {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .course-card {
            background-color: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px;
        }

        .course-card h3 {
            font-size: 13px;
            margin-top: 0;
            margin-bottom: 10px;
            color: var(--accent-color);
        }

        .options-group {
            display: flex;
            gap: 15px;
        }

        .options-group label {
            font-size: 14px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .btn {
            background-color: var(--accent-color);
            color: white;
            border: none;
            padding: 14px 20px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            width: 100%;
            transition: background 0.2s;
        }

        .btn:hover {
            background-color: var(--accent-hover);
        }

        .btn-download {
            background-color: #238636;
        }
        .btn-download:hover {
            background-color: #2ea043;
        }

        #view-schedule {
            display: none;
            width: 100%;
        }

        .table-responsive {
            width: 100%;
            overflow-x: auto;
        }

        table.schedule-table {
            width: 100%;
            border-collapse: collapse;
            background-color: var(--panel-bg);
            font-size: 11px;
            text-align: center;
        }

        table.schedule-table th, table.schedule-table td {
            border: 1px solid var(--border-color);
            padding: 4px;
            height: 28px;
            width: 16%;
            background-color: var(--empty-cell);
        }

        table.schedule-table th {
            background-color: var(--header-bg);
            color: var(--accent-color);
            font-size: 12px;
        }

        .time-col {
            background-color: var(--time-bg) !important;
            color: var(--time-color);
            font-weight: bold;
            width: 100px !important;
            font-size: 10px;
        }

        .slot-content {
            border-radius: 4px;
            padding: 4px;
            color: white;
            font-weight: bold;
            font-size: 10px;
            height: 100%;
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-transform: uppercase;
        }

        .bg-taller { background-color: #1f6feb; }
        .bg-realidad { background-color: #6e40c9; }
        .bg-teoria { background-color: #9e6a03; }
        .bg-representacion { background-color: #116329; }
        .bg-linguistica { background-color: #8957e5; }
        .bg-geometria { background-color: #1b7c83; }

        .actions-bar {
            margin-top: 20px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
    </style>
</head>
<body data-theme="dark">

    <div class="container">
        <!-- Interruptor de Tema -->
        <div class="theme-switch-wrapper">
            <span>MODO NEGRO</span>
            <label class="switch">
                <input type="checkbox" id="themeToggle" onchange="toggleTheme()">
                <span class="slider"></span>
            </label>
        </div>

        <!-- SECCIÓN 1: SELECCIÓN -->
        <div id="view-selection">
            <h2 style="grid-column: 1 / -1;">Configura tu Horario 2026-B (Plan 2025)</h2>
            
            <div class="course-card">
                <h3>Taller de Diseño Arquitectónico 2</h3>
                <div class="options-group">
                    <label><input type="radio" name="taller" value="A" checked> A</label>
                    <label><input type="radio" name="taller" value="B"> B</label>
                    <label><input type="radio" name="taller" value="C"> C</label>
                    <label><input type="radio" name="taller" value="D"> D</label>
                </div>
            </div>

            <div class="course-card">
                <h3>Realidad Nacional</h3>
                <div class="options-group">
                    <label><input type="radio" name="realidad" value="A" checked> A</label>
                    <label><input type="radio" name="realidad" value="B"> B</label>
                    <label><input type="radio" name="realidad" value="C"> C</label>
                    <label><input type="radio" name="realidad" value="D"> D</label>
                </div>
            </div>

            <div class="course-card">
                <h3>Teoría e Historia de la Arquitectura 1</h3>
                <div class="options-group">
                    <label><input type="radio" name="teoria" value="A" checked> A</label>
                    <label><input type="radio" name="teoria" value="B"> B</label>
                    <label><input type="radio" name="teoria" value="C"> C</label>
                    <label><input type="radio" name="teoria" value="D"> D</label>
                </div>
            </div>

            <div class="course-card">
                <h3>Representación Arquitectónica 2</h3>
                <div class="options-group">
                    <label><input type="radio" name="representacion" value="A" checked> A</label>
                    <label><input type="radio" name="representacion" value="B"> B</label>
                    <label><input type="radio" name="representacion" value="C"> C</label>
                    <label><input type="radio" name="representacion" value="D"> D</label>
                </div>
            </div>

            <div class="course-card">
                <h3>Lingüística, Comprensión y Redacción Académica</h3>
                <div class="options-group">
                    <label><input type="radio" name="linguistica" value="A" checked> A</label>
                    <label><input type="radio" name="linguistica" value="B"> B</label>
                    <label><input type="radio" name="linguistica" value="C"> C</label>
                    <label><input type="radio" name="linguistica" value="D"> D</label>
                </div>
            </div>

            <div class="course-card">
                <h3>Geometría Descriptiva</h3>
                <div class="options-group">
                    <label><input type="radio" name="geometria" value="A" checked> A</label>
                    <label><input type="radio" name="geometria" value="B"> B</label>
                    <label><input type="radio" name="geometria" value="C"> C</label>
                    <label><input type="radio" name="geometria" value="D"> D</label>
                </div>
            </div>

            <div style="grid-column: 1 / -1;">
                <button class="btn" onclick="generarHorario()">Generar Mi Horario 2026-B</button>
            </div>
        </div>

        <!-- SECCIÓN 2: HORARIO -->
        <div id="view-schedule">
            <!-- Contenedor que se convertirá en imagen -->
            <div id="capturable-area" style="padding: 10px; background-color: var(--bg-color);">
                <h2>Mi Horario 2026-B</h2>
                <div class="table-responsive">
                    <table class="schedule-table">
                        <thead>
                            <tr>
                                <th class="time-col">HORA</th>
                                <th>LUNES</th>
                                <th>MARTES</th>
                                <th>MIÉRCOLES</th>
                                <th>JUEVES</th>
                                <th>VIERNES</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr><td class="time-col">07:00 - 07:50</td><td></td><td></td><td id="m1"></td><td></td><td id="v1"></td></tr>
                            <tr><td class="time-col">07:50 - 08:40</td><td></td><td id="t2"></td><td id="m2"></td><td></td><td id="v2"></td></tr>
                            <tr><td class="time-col">08:50 - 09:40</td><td id="l3" rowspan="5"></td><td id="t3" rowspan="5"></td><td id="m3" rowspan="4"></td><td id="j3" rowspan="5"></td><td id="v3" rowspan="5"></td></tr>
                            <tr><td class="time-col">09:40 - 10:30</td></tr>
                            <tr><td class="time-col">10:30 - 11:30</td></tr>
                            <tr><td class="time-col">11:30 - 12:20</td></tr>
                            <tr><td class="time-col">12:20 - 13:10</td><td id="m4"></td></tr>
                            <tr><td class="time-col">13:10 - 14:00</td><td colspan="5" style="background: var(--comisiones-bg); color: var(--comisiones-color); font-weight: bold;">COMISIONES / DAA / CF</td></tr>
                            <tr><td class="time-col">14:00 - 14:50</td><td></td><td id="t5" rowspan="2"></td><td id="m5" rowspan="2"></td><td></td><td id="v5" rowspan="2"></td></tr>
                            <tr><td class="time-col">14:50 - 15:40</td><td></td><td></td></tr>
                            <tr><td class="time-col">15:50 - 16:40</td><td id="l6" rowspan="4"></td><td id="t6" rowspan="5"></td><td id="m6" rowspan="4"></td><td id="j6" rowspan="4"></td><td id="v6" rowspan="5"></td></tr>
                            <tr><td class="time-col">16:40 - 17:30</td></tr>
                            <tr><td class="time-col">17:40 - 18:30</td></tr>
                            <tr><td class="time-col">18:30 - 19:20</td></tr>
                            <tr><td class="time-col">19:20 - 20:10</td><td></td><td></td><td></td><td></td></tr>
                            <tr><td class="time-col">20:10 - 21:00</td><td></td><td></td><td></td><td></td></tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <div class="actions-bar">
                <button class="btn btn-download" onclick="descargarHorario()">📥 Descargar Horario (PNG)</button>
                <button class="btn" style="background-color: var(--border-color); color: var(--text-color);" onclick="volverAtras()">← Atrás / Editar</button>
            </div>
        </div>
    </div>

    <script>
        function toggleTheme() {
            const body = document.body;
            if (body.getAttribute('data-theme') === 'dark') {
                body.setAttribute('data-theme', 'light');
            } else {
                body.setAttribute('data-theme', 'dark');
            }
        }

        function generarHorario() {
            const taller = document.querySelector('input[name="taller"]:checked').value;
            const realidad = document.querySelector('input[name="realidad"]:checked').value;
            const teoria = document.querySelector('input[name="teoria"]:checked').value;
            const representacion = document.querySelector('input[name="representacion"]:checked').value;
            const linguistica = document.querySelector('input[name="linguistica"]:checked').value;
            const geometria = document.querySelector('input[name="geometria"]:checked').value;

            if (taller === 'A' || taller === 'C') {
                document.getElementById('l3').innerHTML = `<div class="slot-content bg-taller">TALLER DE DISEÑO ARQUITECTÓNICO 2<br>GRUPO ${taller}</div>`;
                document.getElementById('j3').innerHTML = `<div class="slot-content bg-taller">TALLER DE DISEÑO ARQUITECTÓNICO 2<br>GRUPO ${taller}</div>`;
                document.getElementById('l6').innerHTML = ``;
                document.getElementById('j6').innerHTML = ``;
            } else {
                document.getElementById('l3').innerHTML = ``;
                document.getElementById('j3').innerHTML = ``;
                document.getElementById('l6').innerHTML = `<div class="slot-content bg-taller">TALLER DE DISEÑO ARQUITECTÓNICO 2<br>GRUPO ${taller}</div>`;
                document.getElementById('j6').innerHTML = `<div class="slot-content bg-taller">TALLER DE DISEÑO ARQUITECTÓNICO 2<br>GRUPO ${taller}</div>`;
            }

            if (realidad === 'A' || realidad === 'C') {
                document.getElementById('t2').innerHTML = `<div class="slot-content bg-realidad">REALIDAD NACIONAL<br>GRUPO ${realidad}</div>`;
                document.getElementById('t5').innerHTML = ``;
            } else {
                document.getElementById('t2').innerHTML = ``;
                document.getElementById('t5').innerHTML = `<div class="slot-content bg-realidad">REALIDAD NACIONAL<br>GRUPO ${realidad}</div>`;
            }

            if (teoria === 'A' || teoria === 'C') {
                document.getElementById('t3').innerHTML = `<div class="slot-content bg-teoria">TEORÍA E HISTORIA DE LA ARQ. 1<br>GRUPO ${teoria}</div>`;
                document.getElementById('t6').innerHTML = ``;
            } else {
                document.getElementById('t3').innerHTML = ``;
                document.getElementById('t6').innerHTML = `<div class="slot-content bg-teoria">TEORÍA E HISTORIA DE LA ARQ. 1<br>GRUPO ${teoria}</div>`;
            }

            if (linguistica === 'A' || linguistica === 'C') {
                document.getElementById('m1').innerHTML = `<div class="slot-content bg-linguistica">LINGÜÍSTICA<br>GRUPO ${linguistica}</div>`;
                document.getElementById('m5').innerHTML = ``;
            } else {
                document.getElementById('m1').innerHTML = ``;
                document.getElementById('m5').innerHTML = `<div class="slot-content bg-linguistica">LINGÜÍSTICA<br>GRUPO ${linguistica}</div>`;
            }

            if (representacion === 'A' || representacion === 'C') {
                document.getElementById('m3').innerHTML = `<div class="slot-content bg-representacion">REPRESENTACIÓN ARQ. 2<br>GRUPO ${representacion}</div>`;
            } else {
                document.getElementById('m3').innerHTML = `<div class="slot-content bg-representacion">REPRESENTACIÓN ARQ. 2<br>GRUPO ${representacion}</div>`;
            }

            if (linguistica === 'A' || linguistica === 'C') {
                document.getElementById('v1').innerHTML = `<div class="slot-content bg-linguistica">LINGÜÍSTICA<br>GRUPO ${linguistica}</div>`;
            } else {
                document.getElementById('v1').innerHTML = ``;
            }

            if (geometria === 'A' || geometria === 'C') {
                document.getElementById('v3').innerHTML = `<div class="slot-content bg-geometria">GEOMETRÍA DESCRIPTIVA<br>GRUPO ${geometria}</div>`;
                document.getElementById('v6').innerHTML = ``;
            } else {
                document.getElementById('v3').innerHTML = ``;
                document.getElementById('v6').innerHTML = `<div class="slot-content bg-geometria">GEOMETRÍA DESCRIPTIVA<br>GRUPO ${geometria}</div>`;
            }

            document.getElementById('view-selection').style.display = 'none';
            document.getElementById('view-schedule').style.display = 'block';
        }

        function volverAtras() {
            document.getElementById('view-selection').style.display = 'grid';
            document.getElementById('view-schedule').style.display = 'none';
        }

        function descargarHorario() {
            const element = document.getElementById('capturable-area');
            html2canvas(element, { scale: 2, backgroundColor: null }).then(canvas => {
                const link = document.createElement('a');
                link.download = 'Mi_Horario_2026B.png';
                link.href = canvas.toDataURL('image/png');
                link.click();
            });
        }
    </script>
</body>
</html>
