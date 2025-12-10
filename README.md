# Dripvex
DRIPVEX – Premium streetwear &amp; digital fashion store
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DRIPVEX</title>
  <!-- Aggressive display font -->
  <link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@600;800;900&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#000;
      --card:#0f0f10;
      --muted:#bdbdbd;
      --accent:#ff2d55;
      --glow:0 8px 32px rgba(255,45,85,0.08);
    }
    *{box-sizing:border-box}
    body {
      margin: 0;
      background: radial-gradient(1200px 600px at 10% 10%, rgba(255,45,85,0.04), transparent),
                  linear-gradient(180deg,#000 0%, #050505 100%);
      color: #fff;
      font-family: 'Unbounded', Arial, sans-serif;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
    }
    header{
      position:fixed;left:0;right:0;top:0;z-index:80;
      display:flex;align-items:center;justify-content:space-between;
      padding:14px 22px;background:linear-gradient(180deg,rgba(0,0,0,0.6),rgba(0,0,0,0.25));backdrop-filter:blur(6px);
      border-bottom:1px solid rgba(255,255,255,0.03);
    }
    .logo{font-size:22px;letter-spacing:3px;font-weight:900;display:flex;align-items:center}
    .logo .mark{width:36px;height:36px;background:linear-gradient(135deg,var(--accent),#8b00ff);border-radius:8px;margin-right:10px;box-shadow:var(--glow)}
    nav{display:flex;gap:18px;align-items:center}
    nav a{color:var(--muted);text-decoration:none;font-weight:600;font-size:14px}
    nav a:hover{color:#fff;transform:translateY(-2px)}

    /* Mobile nav */
    .menu-toggle{display:none;background:none;border:0;color:var(--muted);font-size:20px}
    .hero{padding:140px 20px 80px 20px;text-align:center}
    .hero h1{font-size:64px;margin:0 0 6px 0;letter-spacing:2px;text-transform:uppercase;text-shadow:0 6px 30px rgba(255,45,85,0.08);}
    .hero p{font-size:18px;color:var(--muted);margin:0 0 18px}
    .cta{display:inline-block;padding:12px 22px;border-radius:12px;background:linear-gradient(90deg,var(--accent),#a64bff);color:#fff;font-weight:800;text-decoration:none;box-shadow:0 12px 40px rgba(166,75,255,0.08);transform:translateZ(0)}

    .container{max-width:1100px;margin:0 auto;padding:30px 20px}
    .section{padding:70px 0}
    h2.section-title{font-size:28px;margin:0 0 18px}

    /* Cards & grid */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:18px;border-radius:14px;border:1px solid rgba(255,255,255,0.03);box-shadow:var(--glow);overflow:hidden}
    .product-media{height:260px;background:#070708;border-radius:10px;margin-bottom:14px;display:flex;align-items:center;justify-content:center;position:relative}
    .product-media img{max-width:100%;max-height:100%;object-fit:contain;filter:drop-shadow(0 16px 40px rgba(0,0,0,0.6))}
    .tag{position:absolute;left:12px;top:12px;padding:6px 10px;border-radius:8px;background:rgba(0,0,0,0.5);font-size:12px}
    .price{font-weight:800;font-size:18px}
    .muted{color:var(--muted);font-size:13px}

    /* Glow and hover */
    .card:hover{transform:translateY(-8px);transition:transform .25s cubic-bezier(.2,.9,.3,1);box-shadow:0 30px 80px rgba(255,45,85,0.08)}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:800}
    .btn-primary{background:linear-gradient(90deg,var(--accent),#a64bff);color:#fff}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    /* About & contact */
    .about-grid{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center}
    .contact-card{background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);padding:20px;border-radius:12px}
    form input,form textarea{width:100%;padding:12px;border-radius:8px;background:#0a0a0b;border:1px solid rgba(255,255,255,0.03);color:#fff;margin-bottom:10px}

    /* Animations */
    @keyframes floatY{0%{transform:translateY(0)}50%{transform:translateY(-10px)}100%{transform:translateY(0)}}
    .float{animation:floatY 4s ease-in-out infinite}

    /* Modal */
    .modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.7);z-index:200;opacity:0;pointer-events:none;transition:opacity .18s}
    .modal.open{opacity:1;pointer-events:auto}
    .modal-panel{width:min(920px,96%);background:#060606;padding:22px;border-radius:14px;border:1px solid rgba(255,255,255,0.04)}

    /* Footer */
    footer{padding:36px 20px;text-align:center;border-top:1px solid rgba(255,255,255,0.02);color:var(--muted)}

    /* Responsive */
    @media (max-width:1000px){.grid{grid-template-columns:repeat(2,1fr)}.about-grid{grid-template-columns:1fr}}
    @media (max-width:700px){
      .hero h1{font-size:40px}
      header{padding:12px}
      nav{display:none}
      .menu-toggle{display:block}
      .grid{grid-template-columns:1fr}
      .logo{font-size:18px}
      .hero{padding:110px 18px 60px}
    }
  </style>
</head>
<body>
  <header>
    <div style="display:flex;align-items:center">
      <div class="logo"><div class="mark"></div>DRIPVEX</div>
    </div>
    <nav>
      <a href="#home">Ana Sayfa</a>
      <a href="#koleksiyon">Koleksiyon</a>
      <a href="#drop">Drop'lar</a>
      <a href="#about">Hakkında</a>
      <a href="#contact">İletişim</a>
    </nav>
    <button class="menu-toggle" aria-label="menüyü aç" onclick="toggleMobile()">☰</button>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container">
        <h1 class="float">DRIPVEX</h1>
        <p>Expose enerjisiyle, karanlık, agresif ve yüksek kaliteli streetwear drop'ları.</p>
        <a class="cta" href="#koleksiyon">Koleksiyona Göz At</a>
      </div>
    </section>

    <section class="section" id="koleksiyon">
      <div class="container">
        <h2 class="section-title">Koleksiyon</h2>
        <p class="muted">Hazır temalar — ürün kartları, filtrer ve detay modalı ile.</p>
        <div class="grid" style="margin-top:22px">

          <!-- Product 1 -->
          <article class="card">
            <div class="product-media">
              <div class="tag">Yeni</div>
              <img src="https://images.unsplash.com/photo-1585386959984-a4155225a9b3?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="product">
            </div>
            <h3 style="margin:6px 0">DRIPVEX - Black Flame Hoodie</h3>
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <div class="price">₺499</div>
                <div class="muted">Oversize | %100 cotton</div>
              </div>
              <div style="display:flex;gap:8px">
                <a class="btn btn-ghost" onclick="openModal('Black Flame Hoodie','₺499','Oversize, %100 cotton','https://images.unsplash.com/photo-1585386959984-a4155225a9b3?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder')">Detay</a>
                <a class="btn btn-primary">Satın Al</a>
              </div>
            </div>
          </article>

          <!-- Product 2 -->
          <article class="card">
            <div class="product-media">
              <div class="tag">Limitli</div>
              <img src="https://images.unsplash.com/photo-1520975681914-2c7b28a8b6b1?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="product">
            </div>
            <h3 style="margin:6px 0">DRIPVEX - Neon Skull Tee</h3>
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <div class="price">₺249</div>
                <div class="muted">Slim fit | En kaliteli baskı</div>
              </div>
              <div style="display:flex;gap:8px">
                <a class="btn btn-ghost" onclick="openModal('Neon Skull Tee','₺249','Slim fit, yüksek kaliteli baskı','https://images.unsplash.com/photo-1520975681914-2c7b28a8b6b1?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder')">Detay</a>
                <a class="btn btn-primary">Satın Al</a>
              </div>
            </div>
          </article>

          <!-- Product 3 -->
          <article class="card">
            <div class="product-media">
              <div class="tag">Özel</div>
              <img src="https://images.unsplash.com/photo-1531390071765-4c9b4b2f1d1e?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="product">
            </div>
            <h3 style="margin:6px 0">DRIPVEX - Tactical Jacket</h3>
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <div class="price">₺799</div>
                <div class="muted">Water resistant | Çok cepli</div>
              </div>
              <div style="display:flex;gap:8px">
                <a class="btn btn-ghost" onclick="openModal('Tactical Jacket','₺799','Water resistant, çok cepli','https://images.unsplash.com/photo-1531390071765-4c9b4b2f1d1e?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder')">Detay</a>
                <a class="btn btn-primary">Satın Al</a>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>

    <section class="section" id="drop">
      <div class="container">
        <h2 class="section-title">Yaklaşan Drop'lar</h2>
        <p class="muted">Drop timer, açıklamalar ve bekleme listesi eklendi.</p>
        <div style="margin-top:20px;display:flex;gap:18px;flex-wrap:wrap;align-items:center">
          <div class="card" style="flex:1;min-width:260px">
            <h3>DRIPVEX x EXPOSÉ</h3>
            <p class="muted">23 Aralık 2025 — Saat 22:00</p>
            <p>Bu drop limitli üretim, VIP bekleme listesine kaydol.</p>
            <div style="margin-top:12px;display:flex;gap:10px">
              <a class="btn btn-primary">Bekleme Listesine Kaydol</a>
              <a class="btn btn-ghost">Detaylar</a>
            </div>
          </div>
          <div class="card" style="width:300px;text-align:center">
            <h3 style="margin-top:0">Sayaç</h3>
            <div id="countdown" style="font-size:22px;font-weight:900;margin-top:8px">-- gün --:--:--</div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <h2 class="section-title">Hakkında</h2>
        <div class="about-grid" style="margin-top:18px">
          <div>
            <p class="muted">DRIPVEX, sokak ruhunu, karanlık estetiği ve sınırlı sayıda üretilen koleksiyonları birleştiren bir marka. Amacımız agresif, dikkat çekici ve kaliteli parçalar sunmak.</p>
            <p style="margin-top:10px">Kurucu bir ekipten oluşur; tasarım, üretim ve drop organizasyonu deneyimine sahibiz. Sitenin Expose tarzı atmosferini benimsedik: minimal ama vurucu.</p>
          </div>
          <div class="contact-card">
            <h3 style="margin-top:0">Marka Bilgileri</h3>
            <p class="muted">E-posta: info@dripvex.com</p>
            <p class="muted">Instagram: @dripvex</p>
            <p class="muted">Adres: Sivas, Türkiye</p>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="container">
        <h2 class="section-title">İletişim</h2>
        <div style="display:grid;grid-template-columns:1fr 380px;gap:22px;margin-top:18px">
          <div class="card">
            <form onsubmit="event.preventDefault();alert('Mesajınız alındı — demo form.');this.reset();">
              <input placeholder="İsim" required />
              <input type="email" placeholder="E-posta" required />
              <textarea rows="6" placeholder="Mesajınız" required></textarea>
              <button class="btn btn-primary" type="submit">Gönder</button>
            </form>
          </div>
          <div class="card contact-card">
            <h4 style="margin-top:0">İşbirlikleri & Basın</h4>
            <p class="muted">Press kit veya işbirliği talepleri için info@dripvex.com adresine mail atın.</p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Modal (product detay) -->
  <div id="modal" class="modal" role="dialog" aria-modal="true">
    <div class="modal-panel">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <h3 id="modal-title">Başlık</h3>
          <div id="modal-price" class="muted">Fiyat</div>
        </div>
        <button onclick="closeModal()" class="btn btn-ghost">Kapat</button>
      </div>
      <div style="display:flex;gap:18px;margin-top:18px;flex-wrap:wrap">
        <div style="flex:1;min-width:220px"><img id="modal-img" src="" alt="" style="width:100%;border-radius:8px"></div>
        <div style="flex:1;min-width:220px">
          <p id="modal-desc" class="muted">Ürün açıklaması buraya gelecek.</p>
          <div style="margin-top:18px"><a class="btn btn-primary">Satın Al</a></div>
        </div>
      </div>
    </div>
  </div>

  <footer>
    © DRIPVEX — Tüm hakları saklıdır.
  </footer>

  <script>
    // Mobile nav (simple)
    function toggleMobile(){
      const nav=document.querySelector('nav');
      if(getComputedStyle(nav).display==='none'){
        nav.style.display='flex';nav.style.flexDirection='column';nav.style.position='fixed';nav.style.top='64px';nav.style.right='18px';nav.style.background='#050505';nav.style.padding='12px';nav.style.borderRadius='10px';nav.style.zIndex=90
      } else {
        nav.style.display='none'
      }
    }

    // Modal
    function openModal(title,price,desc,img){
      document.getElementById('modal-title').textContent=title;
      document.getElementById('modal-price').textContent=price;
      document.getElementById('modal-desc').textContent=desc;
      document.getElementById('modal-img').src=img;
      document.getElementById('modal').classList.add('open');
    }
    function closeModal(){document.getElementById('modal').classList.remove('open')}
    document.getElementById('modal').addEventListener('click',function(e){if(e.target===this)closeModal()});

    // Countdown (example target date)
    const target=new Date('2025-12-23T22:00:00+03:00');
    function updateCountdown(){
      const now=new Date();
      let diff=Math.max(0,target-now);
      const days=Math.floor(diff/86400000);diff-=days*86400000;
      const hours=String(Math.floor(diff/3600000)).padStart(2,'0');diff-=hours*3600000;
      const mins=String(Math.floor(diff/60000)).padStart(2,'0');diff-=mins*60000;
      const secs=String(Math.floor(diff/1000)%60).padStart(2,'0');
      document.getElementById('countdown').textContent=days+ ' gün ' + hours+ ':'+mins+ ':'+secs;
    }
    updateCountdown();setInterval(updateCountdown,1000);

    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click',e=>{
        const href=a.getAttribute('href');
        if(href.length>1){
          e.preventDefault();document.querySelector(href).scrollIntoView({behavior:'smooth',block:'start'});
          if(window.innerWidth<700){document.querySelector('nav').style.display='none'}
        }
      })
    })
    // ADMIN SHOW SHORTCUT
    document.addEventListener('keydown',function(e){
      if(e.shiftKey && e.key==='A'){
        const panel=document.getElementById('admin-add');
        panel.style.display = panel.style.display==='none' ? 'block' : 'none';
        alert('Admin paneli açıldı/kapatıldı.');
      }
    });
  </script>
  <!-- ADMIN PRODUCT FORM -->
  <!-- ADMIN PANEL (HIDDEN BY DEFAULT) -->
  <section class="section" id="admin-add" style="display:none;border-top:1px solid rgba(255,255,255,0.05);margin-top:40px;padding-top:40px">
    <div class="container">
      <h2 class="section-title">Ürün Ekle (Admin)</h2>
      <div class="card" style="max-width:520px;margin-top:14px">
        <form id="addProductForm" onsubmit="event.preventDefault();addProduct();this.reset();">
          <input placeholder="Ürün Adı" id="pName" required />
          <input placeholder="Fiyat (₺999)" id="pPrice" required />
          <input placeholder="Resim URL" id="pImg" required />
          <input placeholder="Etiket (Yeni, Limitli, Özel...)" id="pTag" />
          <textarea rows="4" placeholder="Açıklama" id="pDesc" required></textarea>
          <button class="btn btn-primary" type="submit">Ekle</button>
        </form>
      </div>
    </div>
  </section>

  <script>
    function addProduct(){
      const n=document.getElementById('pName').value;
      const pr=document.getElementById('pPrice').value;
      const img=document.getElementById('pImg').value;
      const tag=document.getElementById('pTag').value;
      const desc=document.getElementById('pDesc').value;

      const grid=document.querySelector('#koleksiyon .grid');
      const card=document.createElement('article');
      card.className='card';
      card.innerHTML=`
        <div class="product-media">
          ${tag?`<div class="tag">${tag}</div>`:''}
          <img src="${img}" alt="product" />
        </div>
        <h3 style="margin:6px 0">${n}</h3>
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="price">${pr}</div>
            <div class="muted">Yeni eklenen ürün</div>
          </div>
          <div style="display:flex;gap:8px">
            <a class="btn btn-ghost" onclick="openModal('${n}','${pr}','${desc}','${img}')">Detay</a>
            <a class="btn btn-primary">Satın Al</a>
          </div>
        </div>`;

      grid.appendChild(card);
      alert('Ürün eklendi!');
    }
  </script>

</body>
</html>
