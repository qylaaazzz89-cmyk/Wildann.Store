# Wildann.Store
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wildan Store 👕</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background-color: #e3f2fd;
      color: #0d47a1;
      margin: 0;
    }
    header {
      background-color: #2196f3;
      color: white;
      text-align: center;
      padding: 25px;
    }
    h1 {
      margin: 0;
    }
    .menu {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      max-width: 1000px;
      margin: 40px auto;
      padding: 0 20px;
    }
    .item {
      background: #ffffff;
      border-radius: 15px;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
      text-align: center;
      padding: 15px;
    }
    .item img {
      width: 200px;
      height: 200px;
      border-radius: 15px;
      object-fit: cover;
    }
    .price {
      color: #0d47a1;
      font-weight: bold;
    }
    a.button {
      background: #1976d2;
      color: white;
      padding: 10px 15px;
      border-radius: 8px;
      text-decoration: none;
      display: inline-block;
    }
    a.button:hover {
      background: #0d47a1;
    }
    footer {
      background: #2196f3;
      color: white;
      text-align: center;
      padding: 10px;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Wildan Store 👕</h1>
    <p>Baju keren & nyaman untuk semua!</p>
  </header>

  <div class="menu">
    <div class="item">
      <img src="https://images.unsplash.com/photo-1520975867597-0af37a22e31c?auto=format&fit=crop&w=600&q=80" alt="Kaos Polos">
      <h3>Kaos Polos</h3>
      <p class="price">Rp50.000</p>
      <a class="button" href="https://wa.me/6281234567890?text=Halo%20Wildan!%20Saya%20mau%20pesan%20kaos%20polos%20ya%20👕" target="_blank">Pesan Sekarang</a>
    </div>

    <div class="item">
      <img src="https://images.unsplash.com/photo-1581089781785-603411fa81e5?auto=format&fit=crop&w=600&q=80" alt="Kemeja Casual">
      <h3>Kemeja Casual</h3>
      <p class="price">Rp85.000</p>
      <a class="button" href="https://wa.me/6281234567890?text=Halo%20Wildan!%20Saya%20mau%20pesan%20kemeja%20casual%20ya%20👕" target="_blank">Pesan Sekarang</a>
    </div>

    <div class="item">
      <img src="https://images.unsplash.com/photo-1596755389378-c31d21fd1273?auto=format&fit=crop&w=600&q=80" alt="Hoodie Biru">
      <h3>Hoodie Biru</h3>
      <p class="price">Rp120.000</p>
      <a class="button" href="https://wa.me/6281234567890?text=Halo%20Wildan!%20Saya%20mau%20pesan%20hoodie%20biru%20ya%20👕" target="_blank">Pesan Sekarang</a>
    </div>
  </div>

  <footer>
    <p>© 2025 Wildan Store</p>
  </footer>
</body>
</html>
