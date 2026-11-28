<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>مطعم النخيل — مشاوي وأكل بيتي على أصوله</title>
<meta name="description" content="مطعم النخيل: مشاوي على الفحم وأكل بيتي مصري، توصيل لكل المناطق. اطلب على واتساب." />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root{
    --gold:#d9a441;
    --gold-soft:#f0c878;
    --ink:#12100e;
    --ink-2:#1c1916;
    --card:#221e19;
    --cream:#f6efe4;
    --muted:#b6ab9b;
    --green:#25d366;
    --radius:18px;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    font-family:'Cairo',system-ui,sans-serif;
    background:var(--ink);
    color:var(--cream);
    line-height:1.8;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;text-decoration:none}
  img{max-width:100%;display:block}
  .wrap{width:min(1160px,92%);margin-inline:auto}

  /* ===== header ===== */
  header{
    position:sticky;top:0;z-index:50;
    backdrop-filter:blur(14px);
    background:rgba(18,16,14,.82);
    border-bottom:1px solid rgba(217,164,65,.18);
  }
  .nav{display:flex;align-items:center;justify-content:space-between;gap:18px;padding:14px 0}
  .brand{display:flex;align-items:center;gap:10px;font-weight:900;font-size:20px;letter-spacing:.2px}
  .brand .mark{
    width:38px;height:38px;border-radius:12px;display:grid;place-items:center;
    background:linear-gradient(145deg,var(--gold),#8a5f16);color:#1b1408;font-size:20px;
    box-shadow:0 8px 24px rgba(217,164,65,.28);
  }
  .brand small{display:block;font-size:11px;font-weight:400;color:var(--muted);line-height:1}
  nav ul{display:flex;gap:26px;list-style:none;font-size:15px;font-weight:600}
  nav a{color:#e9e0d1;opacity:.85;transition:.2s}
  nav a:hover{opacity:1;color:var(--gold-soft)}
  .nav-cta{display:flex;align-items:center;gap:10px}
  .btn{
    display:inline-flex;align-items:center;gap:8px;
    padding:12px 22px;border-radius:999px;font-weight:700;font-size:15px;
    border:1px solid transparent;cursor:pointer;transition:transform .18s,box-shadow .18s,background .18s;
  }
  .btn:active{transform:translateY(1px)}
  .btn-gold{background:linear-gradient(135deg,var(--gold-soft),var(--gold));color:#221806;box-shadow:0 10px 26px rgba(217,164,65,.25)}
  .btn-gold:hover{box-shadow:0 14px 32px rgba(217,164,65,.38)}
  .btn-ghost{border-color:rgba(217,164,65,.5);color:var(--gold-soft)}
  .btn-ghost:hover{background:rgba(217,164,65,.1)}
  .btn-wa{background:var(--green);color:#062a12}
  .btn-wa:hover{box-shadow:0 12px 28px rgba(37,211,102,.32)}
  .burger{display:none;background:none;border:0;color:var(--cream);font-size:26px;cursor:pointer}

  /* ===== hero ===== */
  .hero{position:relative;overflow:hidden;padding:88px 0 96px}
  .hero::before{
    content:"";position:absolute;inset:0;
    background:
      radial-gradient(900px 420px at 85% -10%,rgba(217,164,65,.22),transparent 60%),
      radial-gradient(700px 380px at 10% 110%,rgba(217,164,65,.10),transparent 60%);
  }
  .hero-grid{position:relative;display:grid;grid-template-columns:1.05fr .95fr;gap:52px;align-items:center}
  .eyebrow{
    display:inline-flex;align-items:center;gap:8px;
    font-size:13px;font-weight:700;color:var(--gold-soft);
    background:rgba(217,164,65,.12);border:1px solid rgba(217,164,65,.3);
    padding:7px 14px;border-radius:999px;margin-bottom:20px;
  }
  h1{font-size:clamp(34px,5vw,58px);line-height:1.25;font-weight:900;letter-spacing:-.5px}
  h1 span{color:var(--gold);display:inline-block}
  .lead{color:var(--muted);font-size:17px;margin:18px 0 30px;max-width:46ch}
  .hero-actions{display:flex;flex-wrap:wrap;gap:12px}
  .hero-stats{display:flex;gap:34px;margin-top:38px;flex-wrap:wrap}
  .stat b{display:block;font-size:26px;color:var(--gold-soft);font-weight:900;line-height:1.2}
  .stat span{font-size:13px;color:var(--muted)}

  /* plate */
  .plate{
    position:relative;aspect-ratio:1/1;border-radius:50%;
    background:
      radial-gradient(circle at 50% 45%,#2b2419 0 42%,#191510 43% 62%,#241d14 63% 100%);
    border:1px solid rgba(217,164,65,.25);
    display:grid;place-items:center;
    box-shadow:inset 0 0 90px rgba(0,0,0,.75),0 30px 70px rgba(0,0,0,.5);
  }
  .plate::after{
    content:"";position:absolute;inset:7%;border-radius:50%;
    border:1px dashed rgba(217,164,65,.28);
  }
  .plate .food{font-size:clamp(90px,13vw,150px);filter:drop-shadow(0 18px 26px rgba(0,0,0,.6))}
  .badge{
    position:absolute;bottom:6%;inset-inline-start:-4%;
    background:var(--card);border:1px solid rgba(217,164,65,.35);
    border-radius:16px;padding:12px 16px;display:flex;gap:10px;align-items:center;
    box-shadow:0 18px 40px rgba(0,0,0,.55);
  }
  .badge b{color:var(--gold-soft);font-size:15px}
  .badge small{display:block;color:var(--muted);font-size:11px;line-height:1.4}

  /* ===== sections ===== */
  section{padding:84px 0}
  .sec-head{text-align:center;margin-bottom:46px}
  .sec-head h2{font-size:clamp(26px,3.6vw,40px);font-weight:900}
  .sec-head p{color:var(--muted);margin-top:10px}
  .line{width:64px;height:3px;background:linear-gradient(90deg,transparent,var(--gold),transparent);margin:16px auto 0;border-radius:2px}

  .about{background:linear-gradient(180deg,transparent,rgba(217,164,65,.045),transparent)}
  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:44px;align-items:center}
  .about p{color:#d8cfc0;margin-bottom:14px}
  .features{list-style:none;display:grid;gap:12px;margin-top:20px}
  .features li{display:flex;gap:12px;align-items:flex-start;font-size:15px}
  .features .tick{
    flex:0 0 26px;height:26px;border-radius:50%;display:grid;place-items:center;
    background:rgba(37,211,102,.14);color:#5ef08f;font-size:14px;border:1px solid rgba(37,211,102,.3);
  }
  .photo-stack{display:grid;grid-template-columns:1fr 1fr;grid-template-rows:170px 170px;gap:14px}
  .tile{
    border-radius:var(--radius);display:grid;place-items:center;font-size:44px;
    background:linear-gradient(145deg,#2a231a,#191511);
    border:1px solid rgba(217,164,65,.18);position:relative;overflow:hidden;
  }
  .tile::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(220px 140px at 20% 0%,rgba(217,164,65,.16),transparent 65%);
  }
  .tile.tall{grid-row:span 2}

  /* menu */
  .menu-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
  .dish{
    background:var(--card);border:1px solid rgba(217,164,65,.14);border-radius:var(--radius);
    padding:22px;transition:transform .2s,border-color .2s,box-shadow .2s;
  }
  .dish:hover{transform:translateY(-4px);border-color:rgba(217,164,65,.4);box-shadow:0 18px 40px rgba(0,0,0,.45)}
  .dish .ico{font-size:30px;margin-bottom:10px}
  .dish h3{font-size:18px;font-weight:700}
  .dish p{color:var(--muted);font-size:14px;margin:6px 0 14px;min-height:44px}
  .dish .row{display:flex;align-items:center;justify-content:space-between;border-top:1px dashed rgba(217,164,65,.2);padding-top:12px}
  .price{color:var(--gold-soft);font-weight:900;font-size:17px}
  .price small{font-weight:400;font-size:12px;color:var(--muted)}
  .tag{font-size:11px;padding:4px 10px;border-radius:999px;background:rgba(217,164,65,.12);color:var(--gold-soft);border:1px solid rgba(217,164,65,.28)}

  /* hours + contact */
  .split{display:grid;grid-template-columns:1fr 1fr;gap:26px}
  .panel{background:var(--card);border:1px solid rgba(217,164,65,.16);border-radius:var(--radius);padding:28px}
  .panel h3{font-size:20px;margin-bottom:16px;display:flex;align-items:center;gap:10px}
  .hours{list-style:none}
  .hours li{display:flex;justify-content:space-between;padding:11px 0;border-bottom:1px dashed rgba(255,255,255,.07);font-size:15px}
  .hours li:last-child{border:0}
  .hours b{color:var(--gold-soft)}
  .contact-item{display:flex;gap:14px;align-items:flex-start;padding:12px 0;border-bottom:1px dashed rgba(255,255,255,.07)}
  .contact-item:last-child{border:0}
  .contact-item .ic{
    width:38px;height:38px;border-radius:12px;display:grid;place-items:center;
    background:rgba(217,164,65,.12);border:1px solid rgba(217,164,65,.25);flex:0 0 38px;
  }
  .contact-item small{display:block;color:var(--muted);font-size:12px}
  .contact-item b{font-size:15px}

  /* cta band */
  .band{
    background:linear-gradient(120deg,#2a2114,#171310 60%);
    border-top:1px solid rgba(217,164,65,.2);border-bottom:1px solid rgba(217,164,65,.2);
    text-align:center;padding:64px 0;
  }
  .band h2{font-size:clamp(24px,3.4vw,36px);font-weight:900;margin-bottom:10px}
  .band p{color:var(--muted);margin-bottom:24px}

  footer{padding:40px 0;color:var(--muted);font-size:13px}
  .foot{display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;align-items:center}
  .demo-note{
    margin-top:14px;font-size:12px;color:#8d8577;border-top:1px dashed rgba(255,255,255,.08);padding-top:14px;
  }

  /* floating whatsapp */
  .fab{
    position:fixed;inset-inline-start:20px;bottom:20px;z-index:60;
    width:58px;height:58px;border-radius:50%;display:grid;place-items:center;
    background:var(--green);color:#062a12;font-size:28px;
    box-shadow:0 14px 34px rgba(37,211,102,.4);transition:transform .2s;
  }
  .fab:hover{transform:scale(1.06)}

  .reveal{opacity:0;transform:translateY(22px);transition:opacity .6s ease,transform .6s ease}
  .reveal.in{opacity:1;transform:none}

  @media (max-width:900px){
    .hero-grid,.about-grid,.split{grid-template-columns:1fr}
    .menu-grid{grid-template-columns:1fr 1fr}
    .plate{max-width:360px;margin-inline:auto}
    nav ul{display:none}
    .burger{display:block}
    nav.open ul{
      display:flex;flex-direction:column;position:absolute;top:70px;inset-inline:0;
      background:var(--ink-2);padding:18px 6%;gap:16px;border-bottom:1px solid rgba(217,164,65,.2);
    }
    .nav-cta .btn-ghost{display:none}
  }
  @media (max-width:560px){
    .menu-grid{grid-template-columns:1fr}
    .photo-stack{grid-template-rows:130px 130px}
    section{padding:60px 0}
    .hero{padding:56px 0 64px}
  }
</style>
</head>
<body>

<header>
  <div class="wrap nav">
    <a class="brand" href="#top">
      <span class="mark">🌴</span>
      <span>مطعم النخيل<small>مشاوي على الفحم • أكل بيتي</small></span>
    </a>
    <nav id="nav">
      <ul>
        <li><a href="#about">عن المطعم</a></li>
        <li><a href="#menu">المنيو</a></li>
        <li><a href="#hours">المواعيد</a></li>
        <li><a href="#contact">تواصل معنا</a></li>
      </ul>
    </nav>
    <div class="nav-cta">
      <a class="btn btn-ghost" href="tel:+201000000000">📞 اتصل بينا</a>
      <a class="btn btn-wa" href="https://wa.me/201000000000?text=%D8%A7%D9%84%D8%B3%D9%84%D8%A7%D9%85%20%D8%B9%D9%84%D9%8A%D9%83%D9%85%D8%8C%20%D8%B9%D8%A7%D9%8A%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8" target="_blank" rel="noopener">اطلب على واتساب</a>
      <button class="burger" id="burger" aria-label="القائمة">☰</button>
    </div>
  </div>
</header>

<main id="top">

  <!-- HERO -->
  <section class="hero">
    <div class="wrap hero-grid">
      <div>
        <span class="eyebrow">🔥 مشاوي طازة كل يوم من ١٢ الظهر</span>
        <h1>أكل بيتي على أصوله،<br><span>ومشاوي على الفحم</span></h1>
        <p class="lead">من مطبخنا على بابك في أقل من ٤٥ دقيقة. كباب وكفتة وفراخ مشوية، ومعاهم طواجن وأرز معمر على الطريقة المصرية الأصلية.</p>
        <div class="hero-actions">
          <a class="btn btn-gold" href="https://wa.me/201000000000?text=%D8%B9%D8%A7%D9%8A%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D9%85%D9%86%20%D9%85%D8%B7%D8%B9%D9%85%20%D8%A7%D9%84%D9%86%D8%AE%D9%8A%D9%84" target="_blank" rel="noopener">اطلب دلوقتي</a>
          <a class="btn btn-ghost" href="#menu">شوف المنيو</a>
        </div>
        <div class="hero-stats">
          <div class="stat"><b>+٤٥ دقيقة</b><span>أقصى وقت توصيل</span></div>
          <div class="stat"><b>٤.٨ / ٥</b><span>تقييم العملاء</span></div>
          <div class="stat"><b>١٢ سنة</b><span>في المطبخ</span></div>
        </div>
      </div>
      <div class="plate">
        <div class="food">🍖</div>
        <div class="badge">
          <span style="font-size:24px">🚚</span>
          <div><b>توصيل مجاني</b><small>للطلبات فوق ١٥٠ جنيه<br>داخل الحي</small></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ABOUT -->
  <section class="about" id="about">
    <div class="wrap about-grid">
      <div class="reveal">
        <span class="eyebrow">من زمان</span>
        <h2 style="font-size:clamp(26px,3.6vw,38px);font-weight:900;line-height:1.3">مطبخ بيعمل الأكل<br>زي ما بيتعمل في البيت</h2>
        <p style="margin-top:16px">بدأنا سنة ٢٠١٢ بمشواية صغيرة، وكبرنا مع أهل الحي. اللحمة بتتقطع طازة كل يوم، والفحم هو اللي بيدّي الطعم اللي مش هتلاقيه في أي مكان تاني.</p>
        <ul class="features">
          <li><span class="tick">✓</span><div><b>لحوم طازة يوميًا</b><br><span style="color:var(--muted);font-size:14px">مفيش تجميد ومفيش كرتونة قديمة</span></div></li>
          <li><span class="tick">✓</span><div><b>مشوي على الفحم</b><br><span style="color:var(--muted);font-size:14px">مش فرن ولا شواية كهربا</span></div></li>
          <li><span class="tick">✓</span><div><b>توصيل سريع ومتتبَّع</b><br><span style="color:var(--muted);font-size:14px">تعرف أوردرك فين في أي لحظة</span></div></li>
        </ul>
      </div>
      <div class="photo-stack reveal">
        <div class="tile tall">🔥</div>
        <div class="tile">🥘</div>
        <div class="tile">🍚</div>
      </div>
    </div>
  </section>

  <!-- MENU -->
  <section id="menu">
    <div class="wrap">
      <div class="sec-head">
        <h2>أشهر أطباقنا</h2>
        <p>أسعار كل الأطباق شاملة الضريبة</p>
        <div class="line"></div>
      </div>
      <div class="menu-grid">
        <article class="dish reveal">
          <div class="ico">🍢</div>
          <h3>كباب مشوي</h3>
          <p>لحمة بلدي مفرومة على الفحم، مع عيش بلدي وسلطة خضرا.</p>
          <div class="row"><span class="price">١٨٠ <small>جنيه</small></span><span class="tag">الأكثر طلبًا</span></div>
        </article>
        <article class="dish reveal">
          <div class="ico">🍗</div>
          <h3>فرخة مشوية كاملة</h3>
          <p>متتبّلة بتوابلنا الخاصة، مشوية لحد ما القشرة تبقى مقرمشة.</p>
          <div class="row"><span class="price">٢٢٠ <small>جنيه</small></span><span class="tag">عائلية</span></div>
        </article>
        <article class="dish reveal">
          <div class="ico">🥘</div>
          <h3>طاجن بطاطس باللحمة</h3>
          <p>في الفرن على نار هادية، طعم البيت بالظبط.</p>
          <div class="row"><span class="price">١٤٠ <small>جنيه</small></span><span class="tag">جديد</span></div>
        </article>
        <article class="dish reveal">
          <div class="ico">🍚</div>
          <h3>أرز معمر باللحمة</h3>
          <p>أرز باللبن في طاجن، مع قطع لحمة صغيرة.</p>
          <div class="row"><span class="price">٩٥ <small>جنيه</small></span><span class="tag">نباتي متاح</span></div>
        </article>
        <article class="dish reveal">
          <div class="ico">🐟</div>
          <h3>سمك بلطي مشوي</h3>
          <p>طازة من السوق الصبح، متتبّل بليمون وكمون.</p>
          <div class="row"><span class="price">١٦٥ <small>جنيه</small></span><span class="tag">يوم الجمعة</span></div>
        </article>
        <article class="dish reveal">
          <div class="ico">🥗</div>
          <h3>مشكل مقبلات</h3>
          <p>طحينة، بابا غنوج، سلطة بلدي، ومخلل.</p>
          <div class="row"><span class="price">٦٠ <small>جنيه</small></span><span class="tag">مع أي طبق</span></div>
        </article>
      </div>
    </div>
  </section>

  <!-- HOURS + CONTACT -->
  <section id="hours">
    <div class="wrap split">
      <div class="panel reveal">
        <h3>🕒 مواعيد العمل</h3>
        <ul class="hours">
          <li><span>السبت — الخميس</span><b>١٢ الظهر — ٢ بعد منتصف الليل</b></li>
          <li><span>الجمعة</span><b>٢ العصر — ٢ بعد منتصف الليل</b></li>
          <li><span>رمضان</span><b>٤ العصر — ٣ الفجر</b></li>
          <li><span>العزائم والطلبات الكبيرة</span><b>بميعاد مسبق</b></li>
        </ul>
      </div>
      <div class="panel reveal" id="contact">
        <h3>📍 مكانا وتواصلنا</h3>
Sample Arabic restaurant landing page (demo).
