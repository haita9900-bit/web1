<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>wed công nghệ 5.0</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="wed.css">
</head>
<body>
  <div>
    🚚<span>Shop đồ công nghệ 5.0</span>
    🎁<span>giao nhanh nội thành 2h</span>
    🛠️<span>hỗ trợ bảo hành 2 năm</span>
    💳<span>trả góp 0%</span>
  </div>
  <header class="nav">
<div class="container nav-inner">
  <a href="">
    <div class="logo">Trang Chủ</div>
    <span>shop công nghệ 5.0</span>
  </a>
  <nav aria-label="chính">
    <ul>
      <li><a href="">sản phẩm</a></li>
      <li><a href="">ưu điểm</a></li>
      <li><a href="">liên hệ</a></li>
      <li><a href="">giỏ hàng</a></li>
      <li><a href="">tài khoản</a></li>
      <li><a href="">đăng xuất</a></li>
    </ul>
  </nav>
  <div class="search" role="search">
    <input type="search" placeholder="shop công nghệ 5.0" aria-label="tìm kiếm sản phẩm">
<button class="btn btn-outline" aria-label="tìm">tìm kiếm</button>
<button class="btn btn-primary" aria-label="xem giỏ hàng">giỏ hàng</button>
  </div>
</div>
  </header>
  <section class="hero">
    <div class="container inner">
      <div>
        <span class="pill">🎁giảm tới tuần này - giảm tới 20% cho laptop intel-amd</span>
        <h1>máy tính và laptop chính hãng hiện năng mạnh và giá tốt</h1>
        <p>Chọn chiếc máy phù hợp, học tập, chơi game</p>
        <div>
          <a href="chitiet.html" class="btn btn-primary">Xem chi tiết</a>
          <a href="congnghe5.0.html" class="btn btn-outline">ví sao chọn shop công nghệ 5.0</a>
        </div>
      </div>
      <aside class="hero-card" aria-label="sản phẩm nổi bật">
        <img src="./1.jpg" alt="laptop hiệu năng cao">
        <div class="row">
          <div>
            <strong>lenovo legion 7</strong>
            <div class="specs">i9-14900HX/32GB/1TB PCIE/VGA 8GB RTX4070/16.0 3.2K 165HZ/WIN11</div>
          </div>
          <div class="price-tag">60.990.000đ</div>
        </div>
        <div class="row">
          <span class="badge">sản phẩm khác nổi bật</span>
          <a href="product.html" class="btn btn-primary">Mua Ngay</a>
        </div>
      </aside>
    </div>
  </section>
  <main>
    <!-- ưu điểm sản phẩm-->
     <div id="ưu điểm" class="usps" aria-label="lợi ích">
  <div class="usp"><strong>trả góp 0%</strong> <span>thủ tục nhanh trong 15 phút</span></div>
  <div class="usp"><strong>hỗ trợ bảo hành 2 năm</strong> <span>đổi mới trong 30 ngày</span></div>
  <div class="usp"><strong>giao hàng nhanh</strong> <span>nhận hàng trong 2h</span></div>
     </div>
     <!-- layout -->
      <div class="layout">
<!-- sidebar filter -->
 <aside class="sidebar" aria-label="bộ lọc"> 
  <div class="filter">
    <h3>bộ lọc</h3>
    <div class="group">
      <strong>Danh mục sản phẩm</strong>
    <label class="checkbox"><input type="checkbox" checked>laptop Gaming</label>
    <label class="checkbox"><input type="checkbox">điện thoại di động</label>
    <label class="checkbox"><input type="checkbox">phụ kiện</label>
    <label class="checkbox"><input type="checkbox">thiết bị thông minh</label>
    <label class="checkbox"><input type="checkbox">đồ chơi công nghệ</label>
  </div>
    <div class="group">
      <strong>Thương hiệu</strong>
    <label class="checkbox"><input type="checkbox" checked>Lenovo</label>
    <label class="checkbox"><input type="checkbox">Asus</label>
    <label class="checkbox"><input type="checkbox">Apple</label>
    <label class="checkbox"><input type="checkbox">MSI</label>
    <label class="checkbox"><input type="checkbox">Acer</label>
  </div>
  <div class="group">
    <strong>khoảng giá</strong>
    <input type="range" class="range" min="5" max="60" value="25" aria-label="giá tối đa (triệu)">
    <div style="display: flex; justify-content: space-between;font-size: 14px;color: #3c0f50"> 
      <span>5 triệu</span>
      <span>25 triệu</span>
      <span>60 triệu</span>
    </div>
    <div><a href="index.html">tìm kiếm</a></div>
    </div>
  </div>
</aside>
<!-- sản phẩm -->
 <section aria-labelledby="sp-title">
  <div class="toolbar">
<h2 id="sp-title">Sản phẩm nổi bật</h2>
<div class="sort">
  <label for="sort-select">Sắp xếp theo:</label>
  <select name="sort" id="sort">
    <option value="">mới nhất</option>
    <option value="">giá tăng dần</option>
    <option value="">giá giảm dần</option>
    <option value="">bán chạy</option>
          </select>
       </div>
    </div>
    <div id="sản phẩm" class="grid">
    <!-- card 1 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./1.jpg" alt="lenovo legion 7">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">lenovo legion 7</div>
        <div class="specs">i9-14900HX/32GB/1TB PCIE/VGA 8GB RTX4070/16.0 3.2K 165HZ/WIN11</div>
        <div class="rating">⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">59.000.000đ</span>
          <span class="old">60.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
      <!-- card 2 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./2022_asus_tuf_gaming_f15_fx507_jaeger_gray_c8fc1c350e.webp" alt="asus tuf f15">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">Asus TUF F15</div>
        <div class="specs">i5 12500H/16GB/512GB/15.6"/Nvidia RTX3050 4GB/Win11</div>
        <div class="rating">⭐⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">18.490.000đ</span>
          <span class="old">20.490.000D</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
      <!-- card 3 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./text_ng_n_47__3_2_1.png" alt="">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">lenovo LOQ</div>
        <div class="specs">R5-7235HS/24GB/512GB PCIE/VGA 6GB RTX3050/15.6 FHD</div>
        <div class="rating">⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">19.000.000đ</span>
          <span class="old">22.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
      <!-- card 4 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./apple-iphone-17-pro-max-white-official-image_1.webp" alt="ip 17 prm">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">ip 17prm cam vũ trụ</div>
        <div class="specs">với hiệu năng vượt trội với con chip A19</div>
        <div class="rating">⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">34.000.000đ</span>
          <span class="old">64.000.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
      <!-- card 5 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./apple-ipad-pro-13-2025-512gb-wifi-space-schwarz-15576679.avif" alt="">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">ipad 13pro</div>
        <div class="specs">với con chip A4,màn hình Ultra Retina XDR</div>
        <div class="rating">⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">19.990.000đ</span>
          <span class="old">22.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
       <!-- card 6 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./webcam-logitech-brio-4k-stream-edition-2.webp" alt="">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">Webcam Logitech Brio 4K Stream Edition</div>
        <div class="specs">khung hình 4k</div>
        <div class="rating">⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">4.690.000đ</span>
          <span class="old">5.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
       <!-- card 7 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./vn_mac_1_2.webp" alt="">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">Apple MacBook Air M2 2024</div>
        <div class="specs">8CPU 8GPU 16GB 256GB</div>
        <div class="rating">⭐⭐⭐⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">19.000.000đ</span>
          <span class="old">19.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
       <!-- card 8 -->
      <article class="card">
        <div class="imgwrag">
         <img src="./1221_5.webp" alt="">
         <span class="chip" 
         style="background-color: brown; color: peachpuff; border-color: brown;"
         >hot</span>
        </div>
       <div class="content">
        <div class="title">Apple Watch Series 11 46mm (5G)</div>
        <div class="specs">
          Màn hình Retina Luôn Bật với OLED góc rộng và LTPO3
          Độ sáng đỉnh lên đến 2000 nit
        </div>
        <div class="rating">⭐⭐⭐⭐⭐</div>
        <div class="price">
          <span class="now">22.990.000đ</span>
          <span class="old">23.990.000đ</span>
        </div>
        <div class="actions">
          <a href="class="btn btn-primary">thêm giỏ hàng</a>
          <a href="class="btn btn-outline">chi tiết sản phẩm</a>
        </div>
       </div>
      </article>
    </div>
 </section>
</div>
  </main>
<footer id="lien he">
  <div class=""footer">
    <div>
          <h3>Shopcongnghe5 </h3>
          <p>số 44 Yết Kiêu, phường Cửa Nam, quận Hoàn Kiếm, TP Hà Nội</p>
          <p>hotline:0989999990 - Email: Shopcongnghe5.0@gmail.com</p>
          <div>&copy;2025 Shopcongnghe5.0; AlL right reserved  </div>
    </div>
    <div>
      <h4>Danh mục</h4>
      <p><a href="">laptop</a></p>
      <p><a href="">điện thoại</a></p>
      <p><a href="">phụ kiện</a></p>
      <p><a href="">đồ chơi công nghệ</a></p>
    </div>
    <div>
      <h4>Hỗ trợ</h4>
      <p><a href="">Chính sách bảo hành</a></p>
      <p><a href="">Giao hàng & Thanh toán</a></p>
      <p><a href="">trả góp</a></p>
      <p><a href="">liên hệ</a></p>
    </div>
  </div>
</footer>
</body>
</html>
:root{
    --bg:rgb(73, 73, 228);
    --card: #10162a;
    --muted: #7d8ab8;
    --text: #fff;
    --primary: orange;
    --success: #10b981;
    --radius: 16px;
    --shadow: 0 10px 30px rgba(0, 0, 0, .35);
}
*{
    box-sizing: border-box;
}
html, body{
    margin: 0;
}
body{
    font-family: Arial, Helvetica, sans-serif;
    background: radial-gradient(80% 120% at 20% 0%, #1e2c71 0%, var(--bg) 50% 100%), var(--bg);
    color: var(--text);
    line-height: 1.6;
  
}
.topbar{ 
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 16px;
    font-size: 14px;
    padding: 8px 12px;
    background: #0f1530;
    color: var(--muted);
    border-bottom: 1px solid rgba(0, 255, 128, 0.06);
}
.topbar strong
{
    color: var(--text);
}
head .nav{
    position: sticky;
    top: 0;
    z-index: 50;
    backdrop-filter: blur(10px);
    background: rgb(61,205,61);
    border-bottom: 1px solid rgba(255,255,255,.06);
}
.container{
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;

}
.nav-inner{
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 0;
}
.brand{
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
}
.logo{
    width: 40px;
    height: 40px;
    border-radius: 12px;
    background: radial-gradient(135deg, var(--primary),#7aa2ff);
    display: grid;
    place-items: center;
    color: white;
    font-weight: 800;
    box-shadow: var(--shadow);

}
.brand span{
    font-weight: 700;
    letter-spacing: .3px;
    color: var(--text);

}
nav ul{
    display: flex;
    gap: 18px;
    list-style: none;
    margin: 0;
    padding: 0;

}
nav a{
    text-decoration: none;
    color: var(--muted);
    font-weight: 500;
}
nav a:hover{
    color: var(--text);

}
.search{
    display: flex;
    gap: 10px;
    align-items: center;
}
.search input{
    background-color: blue;
    border: 1px solid gray;
    color: var(--text);
    pad: 10px 12px;
    outline: 240px;
}
.btn{
    appearance: none;
    border: 0;
    padding: 10px 14px;
    border-radius: 12px;
    cursor: pointer;
    font-weight: 600;
}
.btn-primary{
    background: linear-gradient(135deg, var(--primary), #3b82f6);
    color: white;

}
.btn-outline{
background: transparent;
color: var(--text);
border: 1px solid gray;
}
.hero{
    position: relative;
    overflow: hidden;

}
.hero .inner{
    display: grid;
    grid-template-columns: 1.1fr 0.9fr;
    gap: 20px;
    padding: 56px 0;

}
.hero h1{
    font-size: clamp(28px, 4vw,44px);
    line-height: 1.2;
    margin: 0 0 14px;

}
.hero p{
    color: var(--muted);
    margin: 0 0 22px;

}
.pill{
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 14px;
    padding: 6px 10px;
    border-radius: 999px;
    border: 1px solid gray;
    color: #fff;
    background: #0f1530;

}
.hero-cta{
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 8px;

}
.hero-card{
    background: linear-gradient(180deg,gray,rgb(40,35,35)30%),var(--card);
    border: 1px solid gray;
    box-shadow: var(--shadow);
    border-radius: var(--radius);
    padding: 18px;
    display: grid;
    gap: 12px;
    align-self: stretch;
}
.hero-card img{
    width: 100%;
    border-radius: 12px;
    aspect-ratio: 4/3;
    object-fit: cover;
}
#main{
    display: flex;
    max-width: 12000;
    margin: 20px auto;
    gap: 20px;
}
.usps{
     position: relative;
    overflow: hidden;
    border-radius: 12px;
    border: 1px solid gray;
}
.usp{
    display: flex;
    align-items: center;
    font-size: 15px;
    background: var(--primary) ;
}
.layout{
    color: aqua;
    align-items: center;
}
.sidebar{
    background-color: #10162a;
    align-self: center;
}
.filter{
font-size: 20px;
text-align-last: center;
gap: 30px;
border-radius: 12px;
border: 1px solid gray;
}
.toolbar{
    background-color: #3b82f6;
}
.sort{
    display: flex;
    gap: 10px;
    border: 10px;
}
.grid{
    display: block;
    padding: 10px;
    margin: 20px;
}
.grid .card{
    background: linear-gradient(180deg,gray,rgb(40,35,35)30%),var(--card);
    border: 1px solid gray;
    box-shadow: var(--shadow);
    border-radius: var(--radius);
    padding: 18px;
    display: grid;
    gap: 12px;
    align-self: stretch;
}
.grid .imgwrag{
width: 100%;
border-radius: 12px;
 object-fit: cover; 
}
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chi tiết sản phẩm</title>
  <link rel="stylesheet" href="product.css">
</head>
<body>
  <header><h2>Chi tiết sản phẩm</h2></header>

  <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./text_ng_n_-_2024-04-21t212713.543.png" alt="">
      </div>
      <div class="info">
        <h3 id="productName">Lenovo legion 7</h3>
        <div class="price" id="productPrice">60.990.000đ</div>
        <p>I9-14900HX/32GB/1TB PCIE/VGA 8GB RTX4070/16.0 3.2K 165HZ/WIN11</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
    <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./2022_asus_tuf_gaming_f15_fx507_jaeger_gray_c8fc1c350e.webp" alt="">
      </div>
      <div class="info">
        <h3 id="productName">ASUS TUF Gaming F15</h3>
        <div class="price" id="productPrice">18.490.000đ</div>
        <p>i5 12500H/16GB/512GB/15.6"/Nvidia RTX3050 4GB/Win11</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
 </div>
    <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./text_ng_n_47__3_2_1.png" alt="">
      </div>
      <div class="info">
        <h3 id="productName">laptop lenovo LOQ</h3>
        <div class="price" id="productPrice">18.490.000đ</div>
        <p>R5-7235HS/24GB/512GB PCIE/VGA 6GB RTX3050/15.6 FHD</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
   <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./iPhone-17-Pro-Dual-Tone-Rectangle-Feature-1.jpg" alt="iphone-17-pro-max">
      </div>
      <div class="info">
        <h3 id="productName">iphone-17-pro-max</h3>
        <div class="price" id="productPrice">37.990.000đ</div>
        <p>với nhiều tính năng mới</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
 <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./apple-ipad-pro-13-2025-512gb-wifi-space-schwarz-15576679.avif" alt="ipad-pro-13">
      </div>
      <div class="info">
        <h3 id="productName">ipad-pro-13</h3>
        <div class="price" id="productPrice">19.990.000đ</div>
        <p>với con chip sử lí mạng mẽ nhiều tính năng hấp dẫn</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
   <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./webcam-logitech-brio-4k-stream-edition-2.webp" alt="webcam 4k">
      </div>
      <div class="info">
        <h3 id="productName">webcam-logitech-brio-4k-stream-edition-2</h3>
        <div class="price" id="productPrice">4.690.000đ</div>
        <p>cho ra hình ảnh sắc nét</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
   <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./vn_mac_1_2.webp" alt="MacBook M2">
      </div>
      <div class="info">
        <h3 id="productName">MacBook m2</h3>
        <div class="price" id="productPrice">19.000.000đ</div>
        <p>8CPU 8GPU 16GB 256GB</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
   <div class="container">
    <div class="product-detail">
      <div class="images">
        <img src="./1221_5.webp" alt="ipad-pro-13">
      </div>
      <div class="info">
        <h3 id="productName">Apple Watch Series 11 46mm (5G)</h3>
        <div class="price" id="productPrice">22.990.000đ</div>
        <p>Màn hình Retina Luôn Bật với OLED góc rộng và LTPO3 Độ sáng đỉnh lên đến 2000 nit</p>
        <form action="checkout.html" target="_blank" method="get">
            <button type="submit" class="buy-btn">Thanh Toán ngay</button>
          </form>
      </div>
    </div>
  </div>
</body>
</html>
  body {
     margin:0;
     font-family:Arial,
      sans-serif;
       background:#f8f8f8; }
    header {
         padding:15px;
         background:#2c3e50;
          color:white;
           text-align:center; }
    .container { 
        max-width:1000px;
         margin:auto; 
         padding:20px; }
    .product-detail {
      display:flex;
       flex-wrap:wrap;
        gap:20px;
      background:white;
       padding:20px;
        border-radius:8px;
      box-shadow:0 2px 5px rgba(0,0,0,0.2);
    }
    .images { 
        flex:1;
         min-width:300px; }
    .images img {
         width:100%;
          border-radius:8px;
           margin-bottom:10px; }
    .info {
        flex:1;
        min-width:300px;
    }
    .price {
      font-size:20px;
       color:#e74c3c;
        margin:10px 0; 
      }
    .buy-btn {
      display:inline-block;
       padding:10px 15px;
        background:#1abc9c;
      color:white; text-decoration:none;
       border-radius:5px;
        font-size:16px;
    }
    .buy-btn:hover { 
      background:#16a085; 
    }
    <!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thanh toán</title>
  <style>
    body { margin:0; font-family:Arial, sans-serif; background:#f4f4f4; }
    header { padding:15px; background:#2c3e50; color:white; text-align:center; }
    .container {
      max-width:600px; margin:30px auto; background:white;
      padding:20px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.2);
    }
    label { display:block; margin:10px 0 5px; font-weight:bold; }
    input, select, textarea {
      width:100%; padding:10px; border:1px solid #ccc; border-radius:5px;
      margin-bottom:15px;
    }
    .btn {
      display:block; width:100%; padding:12px; text-align:center;
      background:#1abc9c; color:white; border:none; border-radius:5px;
      font-size:16px; cursor:pointer;
    }
    .btn:hover { background:#16a085; }
    .summary { background:#ecf0f1; padding:15px; border-radius:5px; margin-bottom:20px; }
  </style>
</head>
<body>
  <form onsubmit="return submitOrder()">
  <label>Họ và tên</label>
  <input type="text" id="name" required>

  <label>Số điện thoại</label>
  <input type="tel" id="phone" required>

  <label>Địa chỉ</label>
  <textarea id="address" rows="3" required></textarea>

  <label>Phương thức thanh toán</label>
  <select id="payment" onchange="toggleQR()" required>
    <option value="">-- Chọn --</option>
    <option value="cod">COD</option>
    <option value="bank">Chuyển khoản</option>
  </select>

  <!-- QR Code ẩn mặc định -->
  <div id="qrSection" style="display:none; text-align:center; margin:15px 0;">
    <p>Quét mã QR để chuyển khoản:</p>
    <img src="https://img.vietqr.io/image/970422-1234567890-compact.png" 
         alt="QR Thanh toán" 
         style="max-width:250px; border:1px solid #ccc; border-radius:8px;">
    <p><b>Ngân hàng:</b> MB Bank</p>
    <p><b>Số tài khoản:</b> 0986931896</p>
    <p><b>Tên:</b> NGUYEN HAi ANH</p>
  </div>

  <button type="submit" class="btn">Xác nhận đặt hàng</button>
</form>

<script>
  function toggleQR(){
    let payment = document.getElementById("payment").value;
    let qrSection = document.getElementById("qrSection");
    if(payment === "bank"){
      qrSection.style.display = "block";
    } else {
      qrSection.style.display = "none";
    }
  }

  function submitOrder(){
    alert("Đơn hàng của bạn đã được đặt thành công!");
    return false;
  }
</script>


  <script>
    const params = new URLSearchParams(window.location.search);
    document.getElementById("productName").textContent =
      "Sản phẩm: " + (params.get("name") || "");
    document.getElementById("productPrice").textContent =
      "Giá: " + (params.get("price") || "");

    function submitOrder(){
      alert("Đơn hàng của bạn đã được đặt thành công!");
      return false;
    }
  </script>
</body>
</html>
