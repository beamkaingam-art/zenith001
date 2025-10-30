<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Zenith - ร้านแฟชั่นออนไลน์</title>
  <style>
    body {
      font-family: "Prompt", sans-serif;
      background-color: #fff;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: black;
      color: white;
      text-align: center;
      padding: 15px;
    }
    .search-container {
      text-align: center;
      padding: 10px;
    }
    .search-container input {
      padding: 8px;
      width: 80%;
      max-width: 300px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #f3f3f3;
      padding: 10px;
      gap: 15px;
      flex-wrap: wrap;
    }
    nav button {
      background: none;
      border: none;
      font-size: 16px;
      cursor: pointer;
      padding: 8px 15px;
      border-radius: 5px;
    }
    nav button:hover {
      background-color: black;
      color: white;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .product {
      border: 1px solid #ccc;
      padding: 10px;
      border-radius: 10px;
      text-align: center;
      background-color: #fafafa;
    }
    .product img {
      width: 100%;
      height: 250px;
      object-fit: cover;
      border-radius: 10px;
    }
    .cart, .login-section, .register-section {
      padding: 20px;
    }
    .checkout-section {
      margin-top: 30px;
      padding: 20px;
      border-top: 1px solid #ccc;
    }
    .checkout-section input, select, textarea {
      width: 100%;
      padding: 8px;
      margin-bottom: 10px;
    }
    .btn {
      background-color: black;
      color: white;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
    }
    .btn:hover {
      background-color: #444;
    }
    .bank-options {
      margin-top: 10px;
      display: none;
    }
    .bank-options img {
      width: 180px;
      height: 180px;
      object-fit: contain;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>👗 Zenith</h1>
    <p>แฟชั่นนำเทรนด์ ราคาน่ารัก</p>
  </header>

  <div class="search-container">
    <input type="text" id="searchInput" placeholder="ค้นหาสินค้า..." onkeyup="searchProducts()">
  </div>

  <nav>
    <button onclick="filterCategory('all')">หน้าหลัก</button>
    <button onclick="filterCategory('shirt')">เสื้อ</button>
    <button onclick="filterCategory('pants')">กางเกง</button>
    <button onclick="filterCategory('accessory')">เครื่องประดับ</button>
    <button onclick="filterCategory('bag')">กระเป๋า</button>
    <button onclick="filterCategory('shoes')">รองเท้า</button>
    <button onclick="showCart()">🛒 ตะกร้า</button>
    <button onclick="showLogin()">👤 ล็อกอิน</button>
    <button onclick="showRegister()">📝 สมัครสมาชิก</button>
  </nav>

  <section id="product-list" class="products"></section>

  <section id="cart-section" class="cart" style="display:none;">
    <h2>🛒 ตะกร้าสินค้า</h2>
    <ul id="cart-items"></ul>
    <p><strong>ยอดรวม: <span id="total">0</span> บาท</strong></p>

    <div class="checkout-section">
      <h3>📦 ที่อยู่จัดส่ง</h3>
      <textarea id="address" placeholder="กรอกที่อยู่สำหรับจัดส่ง"></textarea>

      <h3>💳 วิธีชำระเงิน</h3>
      <select id="payment" onchange="showBankOptions()">
        <option value="">-- เลือกวิธีชำระเงิน --</option>
        <option value="cod">เก็บเงินปลายทาง</option>
        <option value="qr">QR พร้อมเพย์</option>
        <option value="bank">Mobile Banking</option>
      </select>

      <div id="bank-options" class="bank-options">
        <div id="bank-detail"></div>
      </div>

      <button class="btn" onclick="checkout()">ยืนยันคำสั่งซื้อ</button>
      <button class="btn" style="background-color:gray;" onclick="hideCart()">กลับไปเลือกสินค้า</button>
    </div>
  </section>

  <section id="login-section" class="login-section" style="display:none;">
    <h2>👤 ล็อกอินเข้าสู่ระบบ</h2>
    <input type="text" id="username" placeholder="ชื่อผู้ใช้">
    <input type="password" id="password" placeholder="รหัสผ่าน">
    <button class="btn" onclick="login()">เข้าสู่ระบบ</button>
    <button class="btn" style="background-color:gray;" onclick="hideLogin()">กลับ</button>
  </section>

  <section id="register-section" class="register-section" style="display:none;">
    <h2>📝 สมัครสมาชิก</h2>
    <input type="text" id="reg-username" placeholder="ชื่อผู้ใช้">
    <input type="password" id="reg-password" placeholder="รหัสผ่าน">
    <button class="btn" onclick="register()">สมัครสมาชิก</button>
    <button class="btn" style="background-color:gray;" onclick="hideRegister()">กลับ</button>
  </section>

  <script>
    const products = [
      {id:1, name:'เสื้อครอปแขนกุด', price:299, category:'shirt', image:'https://i.ibb.co/Cp3sbQnp/image.jpg'},
      {id:2, name:'กางเกงขาสั้นผ้าลินิน', price:359, category:'pants', image:'https://i.ibb.co/NdNhZJ1C/image.jpg'},
      {id:3, name:'สร้อยคอทองเรียบหรู', price:259, category:'accessory', image:'https://i.ibb.co/7NXXVvr3/image.jpg'},
      {id:4, name:'กระเป๋าโทนมินิมอล', price:499, category:'bag', image:'https://i.ibb.co/Dg5yV851/image.jpg'},
      {id:5, name:'รองเท้าส้นสูงแฟชั่น', price:699, category:'shoes', image:'https://i.ibb.co/MyTcfRKp/image.jpg'}
    ];

    let cart = [];
    let users = [];
    let loggedInUser = null;

    function displayProducts(list) {
      const productList = document.getElementById('product-list');
      productList.innerHTML = '';
      list.forEach(p => {
        productList.innerHTML += `
          <div class="product">
            <img src="${p.image}" alt="${p.name}">
            <h3>${p.name}</h3>
            <p>${p.price} บาท</p>
            <button class="btn" onclick="addToCart(${p.id})">เพิ่มลงตะกร้า</button>
          </div>
        `;
      });
    }

    function filterCategory(cat) {
      if (cat === 'all') displayProducts(products);
      else displayProducts(products.filter(p => p.category === cat));
    }

    function addToCart(id) {
      if (!loggedInUser) {
        alert("กรุณาล็อกอินก่อนเพิ่มสินค้าในตะกร้า");
        showLogin();
        return;
      }
      const product = products.find(p => p.id === id);
      const found = cart.find(item => item.id === id);
      if (found) found.qty++;
      else cart.push({...product, qty:1});
      alert(`เพิ่ม ${product.name} ลงตะกร้าแล้ว!`);
    }

    function showCart() {
      document.getElementById("product-list").style.display = "none";
      document.getElementById("cart-section").style.display = "block";
      document.getElementById("login-section").style.display = "none";
      document.getElementById("register-section").style.display = "none";
      renderCart();
    }

    function hideCart() {
      document.getElementById("cart-section").style.display = "none";
      document.getElementById("product-list").style.display = "grid";
    }

    function renderCart() {
      const list = document.getElementById("cart-items");
      list.innerHTML = '';
      let total = 0;
      cart.forEach(item => {
        total += item.price * item.qty;
        list.innerHTML += `<li>${item.name} x ${item.qty} = ${item.price * item.qty} บาท</li>`;
      });
      document.getElementById("total").innerText = total;
    }

    function showLogin() {
      document.getElementById("login-section").style.display = "block";
      document.getElementById("register-section").style.display = "none";
      document.getElementById("cart-section").style.display = "none";
      document.getElementById("product-list").style.display = "none";
    }

    function hideLogin() {
      document.getElementById("login-section").style.display = "none";
      document.getElementById("product-list").style.display = "grid";
    }

    function showRegister() {
      document.getElementById("register-section").style.display = "block";
      document.getElementById("login-section").style.display = "none";
      document.getElementById("cart-section").style.display = "none";
      document.getElementById("product-list").style.display = "none";
    }

    function hideRegister() {
      document.getElementById("register-section").style.display = "none";
      document.getElementById("product-list").style.display = "grid";
    }

    function register() {
      const user = document.getElementById("reg-username").value;
      const pass = document.getElementById("reg-password").value;
      if (!user || !pass) return alert("กรุณากรอกข้อมูลให้ครบ");
      if (users.find(u => u.username === user)) return alert("มีชื่อผู้ใช้นี้อยู่แล้ว");
      users.push({username:user, password:pass});
      alert("สมัครสมาชิกสำเร็จ!");
      hideRegister();
    }

    function login() {
      const user = document.getElementById("username").value;
      const pass = document.getElementById("password").value;
      const found = users.find(u => u.username === user && u.password === pass);
      if (found) {
        loggedInUser = user;
        alert(`ยินดีต้อนรับ ${user}!`);
        hideLogin();
      } else alert("ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง");
    }

    function showBankOptions() {
      const payment = document.getElementById("payment").value;
      const options = document.getElementById("bank-options");
      const detail = document.getElementById("bank-detail");
      options.style.display = "block";

      if (payment === "qr") {
        detail.innerHTML = `
          <p>สแกน QR พร้อมเพย์ เพื่อชำระเงิน</p>
          <img src="https://i.ibb.co/kVqBXN2T/63c0803b141da9f46bdaba169b406f85-jpg-720x720q80.jpg" alt="QR PromptPay">
        `;
      } else if (payment === "bank") {
        detail.innerHTML = `
          <label>เลือกธนาคาร:</label>
          <select>
            <option>กรุงไทย</option>
            <option>กสิกรไทย</option>
            <option>ไทยพาณิชย์</option>
            <option>กรุงเทพ</option>
          </select>
        `;
      } else {
        options.style.display = "none";
      }
    }

    function checkout() {
      if (cart.length === 0) return alert("ตะกร้าสินค้าว่าง");
      alert("ทำการสั่งซื้อเรียบร้อย! ขอบคุณที่ใช้บริการ Zenith ❤️");
      cart = [];
      renderCart();
      hideCart();
    }

    function searchProducts() {
      const query = document.getElementById('searchInput').value.toLowerCase();
      const filteredProducts = products.filter(p => p.name.toLowerCase().includes(query));
      displayProducts(filteredProducts);
    }

    displayProducts(products);
  </script>
</body>
</html>
