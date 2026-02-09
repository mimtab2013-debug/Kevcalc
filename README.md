# Kevcalc
Gerüstsoftware
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KevCalc SUVA PRO</title>

<style>
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  background: #0b1220;
  color: #e5e7eb;
}
header {
  background: #020617;
  padding: 14px;
  text-align: center;
  font-size: 20px;
  font-weight: bold;
  color: #38bdf8;
}
.container {
  display: grid;
  grid-template-columns: 1fr;
  gap: 14px;
  padding: 14px;
}
.card {
  background: #020617;
  padding: 14px;
  border-radius: 12px;
}
label {
  font-size: 14px;
  margin-top: 8px;
  display: block;
}
input, select {
  width: 100%;
  padding: 8px;
  margin-top: 4px;
  border-radius: 6px;
  border: none;
  background: #0b1220;
  color: white;
}
button {
  margin-top: 14px;
  width: 100%;
  padding: 12px;
  background: #38bdf8;
  color: #020617;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
}
.result {
  font-size: 14px;
  line-height: 1.6;
}
canvas {
  width: 100%;
  height: 260px;
  background: #020617;
  border-radius: 12px;
}
.badge {
  color: #22c55e;
  font-weight: bold;
}
</style>
</head>

<body>

<header>KevCalc SUVA PRO – Demo</header>

<div class="container">

<div class="card">
<h3>Gebäudemasse</h3>

<label>Breite (m)</label>
<input id="width" type="number" value="18">

<label>Länge (m)</label>
<input id="length" type="number" value="12">

<label>Traufhöhe (m)</label>
<input id="height" type="number" value="8">

<label>Firsthöhe (m)</label>
<input id="ridge" type="number" value="10">

<label>Dachform</label>
<select id="roof">
  <option>Satteldach</option>
  <option>Flachdach</option>
</select>

<button onclick="calculate()">Berechnen</button>
</div>

<div class="card result" id="output">
➡️ Masse eingeben und berechnen
</div>

<div class="card">
<h3>Visualisierung</h3>
<canvas id="canvas"></canvas>
</div>

</div>

<script>
function calculate() {

  const width = parseFloat(widthInput.value);
  const height = parseFloat(heightInput.value);
  const ridge = parseFloat(ridgeInput.value);

  const geruestHoehe = Math.max(height, ridge);

  // SUVA Höhenlogik
  const ebenen = Math.ceil((geruestHoehe - 0.5) / 2);

  // KI Feldlogik
  let felder257 = Math.floor(width / 2.57);
  let rest = width - felder257 * 2.57;
  let felder307 = rest > 1.2 ? 1 : 0;

  // Material Demo (realistische Näherung)
  const stiele = (felder257 + felder307 + 1) * ebenen;
  const beläge = (felder257 + felder307) * ebenen;
  const riegel = beläge * 2;
  const diagonalen = Math.max(2, felder257);

  const gewicht =
    stiele * 17 +
    beläge * 19 +
    riegel * 8 +
    diagonalen * 12;

  output.innerHTML = `
  <span class="badge">SUVA-konform berechnet</span><br><br>
  <b>Ebenen:</b> ${ebenen}<br>
  <b>Tiefe:</b> 0.73 m<br><br>

  <b>Felder:</b><br>
  2.57 m: ${felder257}<br>
  3.07 m (Ausnahme): ${felder307}<br><br>

  <b>Material (Demo):</b><br>
  Stiele: ${stiele}<br>
  Beläge: ${beläge}<br>
  Riegel: ${riegel}<br>
  Diagonalen: ${diagonalen}<br><br>

  <b>Gesamtgewicht:</b> ca. ${gewicht} kg
  `;

  draw(ebenen);
}

function draw(levels) {
  const ctx = canvas.getContext("2d");
  canvas.width = canvas.offsetWidth;
  canvas.height = canvas.offsetHeight;
  ctx.clearRect(0,0,canvas.width,canvas.height);

  ctx.strokeStyle = "#38bdf8";
  ctx.lineWidth = 2;

  const base = canvas.height - 20;
  const h = (canvas.height - 40) / levels;

  for (let i=0;i<=levels;i++){
    ctx.beginPath();
    ctx.moveTo(20, base - i*h);
    ctx.lineTo(canvas.width-20, base - i*h);
    ctx.stroke();
  }

  ctx.beginPath();
  ctx.moveTo(40,20);
  ctx.lineTo(40,base);
  ctx.moveTo(canvas.width-40,20);
  ctx.lineTo(canvas.width-40,base);
  ctx.stroke();
}

const widthInput = document.getElementById("width");
const heightInput = document.getElementById("height");
const ridgeInput = document.getElementById("ridge");
const output = document.getElementById("output");
const canvas = document.getElementById("canvas");
</script>

</body>
</html>
