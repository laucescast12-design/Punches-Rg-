# Punches-Rg-
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Punches</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #018081;
    color: white;
}

header {
    text-align: center;
    padding: 20px;
}

header h1 {
    font-family: "Comic Sans MS", cursive;
    font-size: 40px;
}

.logo {
    width: 120px;
}

.container {
    padding: 20px;
}

.section {
    margin-bottom: 30px;
}

.section h2 {
    display: flex;
    align-items: center;
    gap: 10px;
}

.section img {
    width: 50px;
}

.item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 10px 0;
}

input[type="number"] {
    width: 60px;
    border-radius: 20px;
    border: none;
    padding: 5px;
    text-align: center;
}

button {
    padding: 10px 20px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    margin: 10px;
}

.total {
    font-size: 22px;
    font-weight: bold;
}

.form-group {
    margin: 10px 0;
}

.hidden {
    display: none;
}
</style>
</head>

<body>

<header>
    <img src="logo.png" class="logo">
    <h1>Bienvenido a Punches</h1>
</header>

<div class="container">

<!-- EMPANADAS -->
<div class="section">
<h2><img src="empanada.png"> Empanadas</h2>

<div class="item">Carne común $2500 <input type="number" min="0" value="0" data-price="2500"></div>
<div class="item">Carne dulce $2500 <input type="number" min="0" value="0" data-price="2500"></div>
<div class="item">Capresse $2000 <input type="number" min="0" value="0" data-price="2000"></div>
<div class="item">Jamón y queso $2000 <input type="number" min="0" value="0" data-price="2000"></div>
<div class="item">Pollo $2200 <input type="number" min="0" value="0" data-price="2200"></div>

</div>

<!-- ESPECIALES -->
<div class="section">
<h2><img src="empanada.png"> Especiales</h2>

<div class="item">Cheeseburger $2500 <input type="number" min="0" value="0" data-price="2500"></div>
<div class="item">American Chicken $2500 <input type="number" min="0" value="0" data-price="2500"></div>
<div class="item">Fungi Chicken $2500 <input type="number" min="0" value="0" data-price="2500"></div>
<div class="item">La Pelona $3000 <input type="number" min="0" value="0" data-price="3000"></div>
<div class="item">Anti chape $2000 <input type="number" min="0" value="0" data-price="2000"></div>

</div>

<!-- PHILLY -->
<div class="section">
<h2><img src="philly.png"> Philly's</h2>

<div class="item">Chicken Philly $6500 <input type="number" min="0" value="0" data-price="6500"></div>
<div class="item">Philly Carne $7500 <input type="number" min="0" value="0" data-price="7500"></div>

</div>

<!-- SALSAS -->
<div class="section">
<h2><img src="salsa.png"> Salsas</h2>

<div class="item">Alioli $1000 <input type="number" min="0" value="0" data-price="1000"></div>
<div class="item">Criolla $1000 <input type="number" min="0" value="0" data-price="1000"></div>
<div class="item">Cheddar $1000 <input type="number" min="0" value="0" data-price="1000"></div>
<div class="item">Barbacoa $1000 <input type="number" min="0" value="0" data-price="1000"></div>
<div class="item">Chimichurri $1000 <input type="number" min="0" value="0" data-price="1000"></div>

</div>

<div class="total">Total: $<span id="total">0</span></div>

<hr>

<!-- FORM -->
<div class="section">
<h2>Datos del cliente</h2>

<div class="form-group">
Nombre y apellido: <input type="text" id="nombre">
</div>

<div class="form-group">
<select id="envio">
<option value="retiro">Retiro</option>
<option value="envio">Envío</option>
</select>
</div>

<div class="form-group hidden" id="direccionBox">
Dirección: <input type="text" id="direccion">
</div>

<div class="form-group">
<select id="pago">
<option value="efectivo">Efectivo</option>
<option value="transferencia">Transferencia</option>
</select>
</div>

</div>

<button onclick="limpiar()">Limpiar</button>
<button onclick="window.history.back()">Volver</button>
<button onclick="enviar()">Finalizar compra</button>

</div>

<script>
const inputs = document.querySelectorAll("input[type='number']");
const totalEl = document.getElementById("total");

function calcular() {
    let total = 0;
    inputs.forEach(i => {
        total += i.value * i.dataset.price;
    });
    totalEl.textContent = total;
}

inputs.forEach(i => i.addEventListener("input", calcular));

document.getElementById("envio").addEventListener("change", e => {
    document.getElementById("direccionBox").classList.toggle("hidden", e.target.value !== "envio");
});

function limpiar() {
    inputs.forEach(i => i.value = 0);
    document.getElementById("nombre").value = "";
    document.getElementById("direccion").value = "";
    calcular();
}

function enviar() {
    let mensaje = "Hola punches, este es el detalle de mi pedido:%0A";

    inputs.forEach(i => {
        if(i.value > 0){
            let nombre = i.parentElement.textContent.trim();
            mensaje += `${nombre} x${i.value}%0A`;
        }
    });

    let nombre = document.getElementById("nombre").value;
    let envio = document.getElementById("envio").value;
    let direccion = document.getElementById("direccion").value;
    let pago = document.getElementById("pago").value;
    let total = totalEl.textContent;

    mensaje += `%0ACliente: ${nombre}%0A`;
    mensaje += `Tipo: ${envio}%0A`;
    if(envio === "envio"){
        mensaje += `Dirección: ${direccion}%0A`;
    }
    mensaje += `Pago: ${pago}%0A`;
    mensaje += `Total: $${total}`;

    window.open(`https://wa.me/5492964613916?text=${mensaje}`);
}
</script>

</body>
</html>
