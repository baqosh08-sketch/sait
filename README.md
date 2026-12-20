# sait
sait dlya probnikov

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ÉLÉVÉ — Премиальный магазин</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600;700&family=DM+Sans:wght@400;500;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f5f3ee;
  color: #171714;
  font-family: 'DM Sans', sans-serif;
}

header {
  height: 75px;
  padding: 0 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f5f3ee;
  border-bottom: 1px solid #dedbd2;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 29px;
  letter-spacing: 4px;
}

.logo span {
  color: #b69a62;
}

nav {
  display: flex;
  gap: 30px;
}

nav a {
  text-decoration: none;
  color: #171714;
  font-size: 12px;
  text-transform: uppercase;
}

nav a:hover {
  color: #b69a62;
}

button {
  cursor: pointer;
  font-family: inherit;
}

.header-btn {
  background: none;
  border: none;
  font-size: 20px;
  margin-left: 15px;
}

.hero {
  min-height: 570px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  background: #e9e5dc;
}

.hero-text {
  padding: 100px 10%;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.subtitle {
  color: #b69a62;
  text-transform: uppercase;
  letter-spacing: 4px;
  font-size: 11px;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(45px, 6vw, 75px);
  line-height: 1.1;
  margin: 25px 0;
}

.hero p {
  color: #77766f;
  line-height: 1.8;
  font-size: 14px;
}

.main-btn {
  background: #171714;
  color: white;
  border: 1px solid #171714;
  padding: 16px 25px;
  margin-top: 25px;
  text-transform: uppercase;
  letter-spacing: 2px;
  width: fit-content;
  transition: .3s;
}

.main-btn:hover {
  background: #b69a62;
  border-color: #b69a62;
  transform: translateY(-3px);
}

.hero-image {
  background: url('https://images.unsplash.com/photo-1490312278390-ab64016e0aa9?auto=format&fit=crop&w=1200&q=85') center/cover;
}

section {
  padding: 80px 7%;
}

.section-title {
  font-family: 'Playfair Display', serif;
  font-size: 42px;
  margin-bottom: 35px;
}

.toolbar {
  display: flex;
  gap: 12px;
  margin-bottom: 30px;
}

.toolbar input,
.toolbar select {
  padding: 13px;
  border: 1px solid #dedbd2;
  background: transparent;
}

.toolbar input {
  flex: 1;
  min-width: 0;
}

.products {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
}

.product {
  animation: appear .6s ease;
}

.product img {
  width: 100%;
  height: 300px;
  object-fit: cover;
  transition: .5s;
}

.product:hover img {
  transform: scale(1.04);
}

.product-image {
  overflow: hidden;
  position: relative;
}

.product h3 {
  font-family: 'Playfair Display', serif;
  margin-top: 15px;
  font-size: 20px;
}

.product p {
  color: #77766f;
  font-size: 12px;
  margin-top: 8px;
}

.price {
  color: #171714 !important;
  font-weight: bold;
  font-size: 15px !important;
}

.add-btn {
  width: 100%;
  background: #171714;
  color: white;
  border: none;
  padding: 13px;
  margin-top: 12px;
  transition: .3s;
}

.add-btn:hover {
  background: #b69a62;
}

.story {
  background: #171714;
  color: white;
  text-align: center;
}

.story h2 {
  font-family: 'Playfair Display', serif;
  font-size: 45px;
  margin: 20px 0;
}

.story p {
  color: #aaa79e;
  max-width: 550px;
  margin: auto;
  line-height: 1.8;
}

footer {
  background: #11110f;
  color: white;
  padding: 50px 7%;
}

footer p {
  color: #aaa79e;
  font-size: 13px;
  line-height: 2;
  margin-top: 15px;
}

.overlay {
  position: fixed;
  inset: 0;
  background: #0008;
  z-index: 20;
  display: none;
  justify-content: flex-end;
}

.overlay.active {
  display: flex;
}

.drawer {
  width: min(420px, 100%);
  background: #f5f3ee;
  padding: 30px;
  overflow-y: auto;
}

.drawer h2 {
  font-family: 'Playfair Display', serif;
  margin-bottom: 25px;
}

.cart-item {
  display: flex;
  gap: 15px;
  align-items: center;
  border-bottom: 1px solid #dedbd2;
  padding: 15px 0;
}

.cart-item img {
  width: 75px;
  height: 80px;
  object-fit: cover;
}

.cart-item h4 {
  font-family: 'Playfair Display', serif;
}

.cart-total {
  margin: 25px 0;
  display: flex;
  justify-content: space-between;
}

.close-btn {
  float: right;
  border: none;
  background: none;
  font-size: 25px;
}

.modal {
  position: fixed;
  inset: 0;
  background: #0009;
  z-index: 30;
  display: none;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.modal.active {
  display: flex;
}

.modal-content {
  width: min(400px, 100%);
  background: #f5f3ee;
  padding: 30px;
}

.modal-content h2 {
  font-family: 'Playfair Display', serif;
  margin-bottom: 20px;
}

.modal-content input {
  width: 100%;
  padding: 13px;
  margin: 8px 0 15px;
  border: 1px solid #dedbd2;
  background: transparent;
}

.full-btn {
  width: 100%;
  background: #171714;
  color: white;
  padding: 15px;
  border: none;
  margin-top: 10px;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media(max-width: 850px) {
  nav {
    display: none;
  }

  .hero {
    grid-template-columns: 1fr;
  }

  .hero-image {
    height: 350px;
  }

  .products {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media(max-width: 500px) {
  header {
    padding: 0 15px;
  }

  .logo {
    font-size: 21px;
  }

  .hero-text {
    padding: 65px 25px;
  }

  .products {
    gap: 15px;
  }

  .product img {
    height: 190px;
  }

  .section-title {
    font-size: 34px;
  }

  .toolbar {
    flex-wrap: wrap;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">ÉLÉVÉ<span>.</span></div>

  <nav>
    <a href="#catalog">Коллекция</a>
    <a href="#story">О бренде</a>
    <a href="#contacts">Контакты</a>
  </nav>

  <div>
    <button class="header-btn" onclick="openAccount()">♙</button>
    <button class="header-btn" onclick="openCart()">♧ <span id="count">0</span></button>
  </div>
</header>

<div class="hero">
  <div class="hero-text">
    <span class="subtitle">Новая эстетика</span>
    <h1>Искусство<br>быть собой.</h1>
    <p>Продуманные детали. Благородные материалы. Вещи, которые говорят о вас без лишних слов.</p>
    <a href="#catalog">
      <button class="main-btn">Открыть коллекцию</button>
    </a>
  </div>

  <div class="hero-image"></div>
</div>

<section id="catalog">
  <h2 class="section-title">Выбор сезона</h2>

  <div class="toolbar">
    <input
      id="search"
      type="search"
      placeholder="Поиск товаров..."
      oninput="renderProducts()"
    >

    <select id="category" onchange="renderProducts()">
      <option value="all">Все категории</option>
      <option value="Дом">Для дома</option>
      <option value="Аксессуары">Аксессуары</option>
      <option value="Стиль">Стиль</option>
    </select>
  </div>

  <div class="products" id="products"></div>
</section>

<section class="story" id="story">
  <span class="subtitle">Меньше, но лучше</span>
  <h2>Красота — в продуманном.</h2>
  <p>
    ÉLÉVÉ — пространство вещей, созданных
    с вниманием к форме, фактуре и ощущениям.
    Мы выбираем предметы, которые остаются
    актуальными вне времени.
  </p>
</section>

<footer id="contacts">
  <div class="logo">ÉLÉVÉ<span>.</span></div>
  <p>
    Алматы, Казахстан<br>
    hello@eleve-store.kz<br>
    Ежедневно: 10:00–20:00
  </p>
  <p>© 2026 ÉLÉVÉ. Все права защищены.</p>
</footer>

<!-- КОРЗИНА -->

<div class="overlay" id="cart">
  <div class="drawer">
    <button class="close-btn" onclick="closeCart()">×</button>
    <h2>Ваша корзина</h2>

    <div id="cartItems"></div>

    <div class="cart-total">
      <strong>Итого:</strong>
      <strong id="total">0 ₸</strong>
    </div>

    <button class="full-btn" onclick="checkout()">
      Оформить заказ
    </button>
  </div>
</div>

<!-- АККАУНТ -->

<div class="modal" id="account">
  <div class="modal-content">
    <button class="close-btn" onclick="closeAccount()">×</button>

    <h2>Личный кабинет</h2>

    <input id="email" type="email" placeholder="Электронная почта">
    <input id="password" type="password" placeholder="Пароль">

    <button class="full-btn" onclick="login()">
      Войти
    </button>

    <button class="full-btn" onclick="register()">
      Регистрация
    </button>

    <p id="message"></p>
  </div>
</div>

<script>
const products = [
  {
    id: 1,
    name: "Ваза Forma",
    category: "Дом",
    price: 28500,
    image: "https://images.unsplash.com/photo-1578500494198-246f612d3b3d?w=600"
  },
  {
    id: 2,
    name: "Сумка Atelier",
    category: "Аксессуары",
    price: 64900,
    image: "https://images.unsplash.com/photo-1584917865442-de89df76afd3?w=600"
  },
  {
    id: 3,
    name: "Светильник Luna",
    category: "Дом",
    price: 42900,
    image: "https://images.unsplash.com/photo-1507473885765-e6ed057f782c?w=600"
  },
  {
    id: 4,
    name: "Часы Minimal",
    category: "Аксессуары",
    price: 78500,
    image: "https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=600"
  },
  {
    id: 5,
    name: "Кресло Noma",
    category: "Дом",
    price: 189000,
    image: "https://images.unsplash.com/photo-1567538096630-e0c55bd6374c?w=600"
  },
  {
    id: 6,
    name: "Очки Serein",
    category: "Стиль",
    price: 35900,
    image: "https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=600"
  },
  {
    id: 7,
    name: "Плед Cashmere",
    category: "Стиль",
    price: 55900,
    image: "https://images.unsplash.com/photo-1600369671236-e74521d4b6ad?w=600"
  },
  {
    id: 8,
    name: "Поднос Arco",
    category: "Дом",
    price: 19800,
    image: "https://images.unsplash.com/photo-1603006905003-be475563bc59?w=600"
  }
];

let cart = JSON.parse(localStorage.getItem("cart") || "{}");

function money(value) {
  return value.toLocaleString("ru-RU") + " ₸";
}

function renderProducts() {
  const search = document
    .getElementById("search").value.toLowerCase();

  const category =
    document.getElementById("category").value;

  const filtered = products.filter(product => {
    return (
      (category === "all" ||
       product.category === category) &&
      product.name.toLowerCase().includes(search)
    );
  });

  document.getElementById("products").innerHTML =
    filtered.map(product => `
      <div class="product">
        <div class="product-image">
          <img src="${product.image}" alt="${product.name}">
        </div>

        <h3>${product.name}</h3>
        <p>${product.category}</p>
        <p class="price">${money(product.price)}</p>

        <button class="add-btn"
          onclick="addToCart(${product.id})">
          Добавить в корзину
        </button>
      </div>
    `).join("");
}

function addToCart(id) {
  cart[id] = (cart[id] || 0) + 1;
  saveCart();
  updateCart();
}

function saveCart() {
  localStorage.setItem("cart", JSON.stringify(cart));
}

function updateCart() {
  const items = Object.entries(cart);

  document.getElementById("count").textContent =
    items.reduce((sum, item) => sum + item[1], 0);

  let total = 0;

  document.getElementById("cartItems").innerHTML =
    items.map(([id, quantity]) => {
      const product = products.find(p => p.id == id);
      total += product.price * quantity;

      return `
        <div class="cart-item">
          <img src="${product.image}" alt="">
          <div>
            <h4>${product.name}</h4>
            <p>${money(product.price)}</p>
            <p>Количество: ${quantity}</p>

            <button onclick="changeQty(${id}, -1)">−</button>
            <button onclick="changeQty(${id}, 1)">+</button>
          </div>
        </div>
      `;
    }).join("");

  document.getElementById("total").textContent =
    money(total);
}

function changeQty(id, change) {
  cart[id] += change;

  if (cart[id] <= 0) {
    delete cart[id];
  }

  saveCart();
  updateCart();
}

function openCart() {
  document.getElementById("cart").classList.add("active");
}

function closeCart() {
  document.getElementById("cart").classList.remove("active");
}

function openAccount() {
  document.getElementById("account").classList.add("active");
}

function closeAccount() {
  document.getElementById("account").classList.remove("active");
}

function register() {
  const email = document.getElementById("email").value;
  const password = document.getElementById("password").value;

  if (!email || password.length < 6) {
    alert("Введите email и пароль от 6 символов");
    return;
  }

  let users = JSON.parse(
    localStorage.getItem("users") || "{}"
  );

  if (users[email]) {
    alert("Пользователь уже зарегистрирован");
    return;
  }

  users[email] = password;

  localStorage.setItem("users", JSON.stringify(users));

  alert("Регистрация прошла успешно!");
}

function login() {
  const email = document.getElementById("email").value;
  const password = document.getElementById("password").value;

  let users = JSON.parse(
    localStorage.getItem("users") || "{}"
  );

  if (users[email] === password) {
    localStorage.setItem("currentUser", email);
    document.getElementById("message").textContent =
      "Вы успешно вошли!";
  } else {
    document.getElementById("message").textContent =
      "Неверный email или пароль";
  }
}

function checkout() {
  if (Object.keys(cart).length === 0) {
    alert("Корзина пуста!");
    return;
  }

  alert("Демо-заказ оформлен! Спасибо за покупку.");

  cart = {};
  saveCart();
  updateCart();
  closeCart();
}

renderProducts();
updateCart();
</script>

</body>
</html>
