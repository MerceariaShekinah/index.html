# index.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Mercearia PDV</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: white;
  margin: 0;
}

.container {
  display: flex;
  height: 100vh;
}

.left {
  width: 60%;
  padding: 20px;
}

.right {
  width: 40%;
  background: #1e293b;
  padding: 20px;
}

input, select, button {
  padding: 10px;
  margin: 5px 0;
  border-radius: 8px;
  border: none;
}

button {
  background: #22c55e;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #16a34a;
}

.produto {
  background: #1e293b;
  padding: 10px;
  margin: 5px 0;
  border-radius: 8px;
}

.total {
  font-size: 24px;
}

.caixa-box {
  background: #020617;
  padding: 15px;
  border-radius: 10px;
}
</style>
</head>

<body>

<div class="container">

<div class="left">
  <h1>🛒 Caixa</h1>

  <input id="nome" placeholder="Produto">
  <input id="preco" type="number" placeholder="Preço">

  <button onclick="addProduto()">Adicionar</button>

  <h2>Itens:</h2>
  <div id="lista"></div>
</div>

<div class="right">
  <div class="caixa-box">

    <h2>Total: R$ <span id="total">0.00</span></h2>

    <select id="pagamento">
      <option>Dinheiro</option>
      <option>Pix</option>
      <option>Débito</option>
      <option>Crédito</option>
      <option>Fiado</option>
    </select>

    <input id="pago" type="number" placeholder="Valor pago">

    <button onclick="calcularTroco()">Calcular Troco</button>

    <h3>Troco: R$ <span id="troco">0.00</span></h3>

    <button onclick="finalizar()">Finalizar Venda</button>

  </div>

  <h3>📊 Vendas do Dia:</h3>
  <div id="historico"></div>

</div>

</div>

<script>
let total = 0;

function addProduto() {
  let nome = document.getElementById("nome").value;
  let preco = Number(document.getElementById("preco").value);

  if (!nome || !preco) return;

  total += preco;

  let item = document.createElement("div");
  item.className = "produto";
  item.innerText = nome + " - R$ " + preco.toFixed(2);

  document.getElementById("lista").appendChild(item);
  document.getElementById("total").innerText = total.toFixed(2);

  document.getElementById("nome").value = "";
  document.getElementById("preco").value = "";
}

function calcularTroco() {
  let pago = Number(document.getElementById("pago").value);
  let troco = pago - total;

  document.getElementById("troco").innerText = troco.toFixed(2);
}

function finalizar() {
  let forma = document.getElementById("pagamento").value;

  let venda = document.createElement("div");
  venda.innerText = "R$ " + total.toFixed(2) + " - " + forma;

  document.getElementById("historico").appendChild(venda);

  total = 0;
  document.getElementById("total").innerText = "0.00";
  document.getElementById("lista").innerHTML = "";
  document.getElementById("troco").innerText = "0.00";
  document.getElementById("pago").value = "";
}
</script>

</body>
</html>
