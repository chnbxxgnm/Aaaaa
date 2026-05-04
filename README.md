<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ร้านป้าแมว - ร้านก๋วยเตี๋ยว</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #000;
  color: #fff;
}
header {
  text-align: center;
  padding: 25px;
  background: linear-gradient(180deg, #000, #111);
}
h1 {
  color: gold;
  margin: 0;
}
.container {
  padding: 15px;
}
.card {
  background: #111;
  margin: 12px 0;
  padding: 12px;
  border-radius: 12px;
}
img {
  width: 100%;
  border-radius: 10px;
}
button {
  width: 100%;
  padding: 14px;
  margin-top: 10px;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
}
.call { background: #28a745; color: #fff; }
.line { background: #00c300; color: #fff; }
.order { background: #ff5722; color: #fff; }
.map { background: #007bff; color: #fff; }
footer {
  text-align: center;
  padding: 15px;
  font-size: 14px;
  color: #aaa;
}
</style>

</head>
<body>

<header>
  <h1>ร้านป้าแมว 🐱</h1>
  <p>ก๋วยเตี๋ยว555 อร่อย สะอาด ราคาประหยัด</p>
  <p>เปิดทุกวัน 15:00 - 20:00</p>
</header>

<div class="container">

<div class="card">
  <img src="https://via.placeholder.com/400x250" alt="ร้านป้าแมว">
</div>

<h2>🍳 เมนูอาหาร</h2>
<div id="menu"></div>

<script>
const sheetID = "ใส่IDตรงนี้";
const url = `https://opensheet.elk.sh/${sheetID}/Sheet1`;

fetch(url)
.then(res => res.json())
.then(data => {
  let html = "";

  data.forEach(item => {
    html += `
      <div class="card">
        <img src="${item["รูป"]}" style="width:100%;border-radius:10px;">
        <h3>${item["ชื่อเมนู"]}</h3>
        <p>${item["ราคา"]} บาท</p>
      </div>
    `;
  });

  document.getElementById("menu").innerHTML = html;
});
</script>

<h2>🛒 รายการสั่งอาหาร</h2>
<div id="cart"></div>

<script>
let cart = [];

function addToCart(name, price) {
  cart.push({name, price});
  renderCart();
}

function renderCart() {
  let html = "";
  let total = 0;

  cart.forEach(item => {
    total += Number(item.price);
    html += `<div class="card">${item.name} - ${item.price} บาท</div>`;
  });

  html += `<h3>รวม: ${total} บาท</h3>`;
  document.getElementById("cart").innerHTML = html;
}

function sendOrder() {
  let text = "ออเดอร์:\n";
  let total = 0;

  cart.forEach(item => {
    text += `- ${item.name} ${item.price} บาท\n`;
    total += Number(item.price);
  });

  text += `รวม ${total} บาท`;

  window.open("https://line.me/R/msg/text/?" + encodeURIComponent(text));
}
</script>

<h2>⭐ รีวิวลูกค้า</h2>
<div class="card">"อร่อย ให้เยอะ คุ้มมาก!"</div>
<div class="card">"สั่งประจำ แม่ค้าพูดดี"</div>

<h2>📍 ติดต่อร้าน</h2>
<div class="card">
  📞 โทร: 0899999999 <br>
  💬 LINE: https://line.me/ti/p/yourid
</div>

<button class="call" onclick="window.location.href='tel:0899999999'">📞 โทรสั่งอาหาร</button>

<button class="line" onclick="window.location.href='https://line.me/ti/p/yourid'">💬 แชท LINE</button>

<button class="order" onclick="window.location.href='https://www.grab.com/th/food/'">🛵 สั่งผ่าน Grab</button>

<button class="map" onclick="window.location.href='https://maps.google.com/?q=กรุงเทพ'">📍 เปิดแผนที่ร้าน</button>

</div>

<footer>
© 2026 ร้านยายแมว | เว็บไซต์โดยคุณ
</footer>

</body>
</html>
