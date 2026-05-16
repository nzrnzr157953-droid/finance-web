# finance-web
<!DOCTYPE html><html lang="zh">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>简单理财工具</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 0;
    }header {
  background: #1e88e5;
  color: white;
  padding: 20px;
  text-align: center;
  font-size: 22px;
  font-weight: bold;
}

.container {
  max-width: 900px;
  margin: 30px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.card {
  padding: 20px;
  border-radius: 10px;
  background: #fafafa;
  border: 1px solid #eee;
}

input {
  width: 100%;
  padding: 10px;
  margin-top: 8px;
  margin-bottom: 12px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  width: 100%;
  padding: 10px;
  background: #1e88e5;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background: #1565c0;
}

.result {
  margin-top: 10px;
  font-weight: bold;
  color: #2e7d32;
}

  </style>
</head>
<body><header>💰 简单理财计算器</header><div class="container">
  <div class="grid"><div class="card">
  <h3>复利计算</h3>
  <label>本金 (RM)</label>
  <input id="principal" type="number" placeholder="例如 1000" />

  <label>年利率 (%)</label>
  <input id="rate" type="number" placeholder="例如 5" />

  <label>年数</label>
  <input id="years" type="number" placeholder="例如 3" />

  <button onclick="calcCompound()">计算</button>
  <div class="result" id="compoundResult"></div>
</div>

<div class="card">
  <h3>简单利息</h3>
  <label>本金 (RM)</label>
  <input id="p2" type="number" />

  <label>年利率 (%)</label>
  <input id="r2" type="number" />

  <label>时间 (年)</label>
  <input id="t2" type="number" />

  <button onclick="calcSimple()">计算</button>
  <div class="result" id="simpleResult"></div>
</div>

  </div>
</div><script>
function calcCompound() {
  let p = parseFloat(document.getElementById('principal').value);
  let r = parseFloat(document.getElementById('rate').value) / 100;
  let t = parseFloat(document.getElementById('years').value);

  let amount = p * Math.pow((1 + r), t);
  document.getElementById('compoundResult').innerText = 
    "未来金额: RM " + amount.toFixed(2);
}

function calcSimple() {
  let p = parseFloat(document.getElementById('p2').value);
  let r = parseFloat(document.getElementById('r2').value) / 100;
  let t = parseFloat(document.getElementById('t2').value);

  let interest = p * r * t;
  let total = p + interest;

  document.getElementById('simpleResult').innerText = 
    "利息: RM " + interest.toFixed(2) + " | 总额: RM " + total.toFixed(2);
}
</script></body>
</html>
