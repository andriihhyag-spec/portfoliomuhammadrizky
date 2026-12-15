<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Eka Wahyu Maulidan | Portofolio</title>
<meta name="description" content="Website resmi Eka Wahyu Maulidan, Portofolio. Aku berfokus pada pengembangan teknologi yang tidak hanya fungsional, tetapi juga menghadirkan pengalaman digital yang menarik dan berdampak." />
<meta name="theme-color" content="#050510" />
<style>
:root{
  --col-bg:#050510;
  --col-blue:#2c67ed;
  --col-blue-light:#3c84f6;
  --col-white:#f0f0ff;
  --col-muted:#c0c0dc;
  --col-border:rgba(255,255,255,.08);
  --font-display:"Verdana", Geneva, Tahoma, sans-serif;
  --font-body:"Verdana", Geneva, Tahoma, sans-serif;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--col-bg);color:var(--col-white);font-family:var(--font-body);overflow-x:hidden;line-height:1.6}
::-webkit-scrollbar{display:none}
a{color:inherit;text-decoration:none}
img{max-width:100%;display:block}
.container{width:100%;max-width:1280px;margin:0 auto;padding:0 5%}
.section-label{font-family:var(--font-display);font-size:clamp(1.875rem,5vw,3.75rem);font-weight:700;letter-spacing:-.03em;line-height:1.1;color:var(--col-white);position:relative;display:inline-block;width:fit-content}
.section-label::after{content:"";position:absolute;left:0;bottom:-12px;width:64px;height:4px;border-radius:99px;background:linear-gradient(90deg,var(--col-blue),var(--col-blue-light));box-shadow:0 0 18px rgba(60,132,246,.7)}
.eyebrow{display:inline-flex;align-items:center;gap:.5rem;font-size:.78rem;letter-spacing:.22em;text-transform:uppercase;color:var(--col-blue-light);font-weight:700;margin-bottom:1rem}
.eyebrow::before{content:"";width:28px;height:2px;background:var(--col-blue-light);border-radius:99px}
/* NAV */
.nav-wrap{position:fixed;left:0;right:0;bottom:18px;z-index:9999;display:flex;justify-content:center;pointer-events:none;padding:0 12px}
.nav{pointer-events:auto;display:flex;align-items:center;gap:4px;background:rgba(10,10,26,.72);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border:1px solid rgba(255,255,255,.10);border-radius:999px;padding:6px;box-shadow:0 20px 50px rgba(0,0,0,.55),0 4px 18px rgba(0,0,0,.35)}
.nav a{position:relative;display:flex;align-items:center;gap:.45rem;padding:.65rem 1.05rem;border-radius:999px;font-size:.92rem;font-weight:600;color:#a8a8c8;transition:.25s;white-space:nowrap}
.nav a:hover{color:#fff;background:rgba(255,255,255,.06)}
.nav a.active{background:linear-gradient(135deg,var(--col-blue),var(--col-blue-light));color:#fff;box-shadow:0 8px 24px rgba(44,103,237,.45)}
.nav a.active::after{content:"";position:absolute;left:50%;bottom:-9px;transform:translateX(-50%);width:0;height:0;border-left:6px solid transparent;border-right:6px solid transparent;border-top:7px solid var(--col-blue-light);filter:drop-shadow(0 3px 6px rgba(60,132,246,.6))}
.nav a .dot{width:7px;height:7px;border-radius:99px;background:currentColor;opacity:.9}
/* HERO - layers pakai foto asli */
.hero{position:relative;min-height:100svh;display:flex;flex-direction:column;align-items:center;justify-content:center;overflow:hidden;padding:110px 5% 90px;text-align:center;background:#050510}
.layer{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;pointer-events:none}
.layer-sky{z-index:1}
.layer-mountain{z-index:2}
.layer-person{z-index:3;object-fit:contain;object-position:center bottom;inset:auto;left:50%;bottom:0;transform:translateX(-50%);width:min(520px,80vw);height:auto;max-height:72%}
.layer-forest{z-index:4;object-fit:cover;object-position:center bottom}
.hero-fade{position:absolute;left:0;right:0;bottom:0;height:200px;background:linear-gradient(to top,var(--col-bg),transparent);z-index:5;pointer-events:none}
.hero-content{position:relative;z-index:10;max-width:980px}
.hero-badge{display:inline-flex;align-items:center;gap:.5rem;background:rgba(5,5,16,.55);border:1px solid rgba(255,255,255,.18);backdrop-filter:blur(10px);padding:.5rem 1rem;border-radius:999px;font-size:.82rem;color:#e8e8ff;margin-bottom:1.4rem}
.hero-badge i{width:8px;height:8px;border-radius:50%;background:#22c55e;box-shadow:0 0 10px #22c55e;display:inline-block}
.hero h1{font-size:clamp(2.6rem,8vw,6.2rem);line-height:.95;letter-spacing:-.04em;font-weight:800;text-transform:uppercase;text-shadow:0 6px 40px rgba(0,0,0,.85),0 2px 12px rgba(0,0,0,.8)}
.hero h1 .line2{background:linear-gradient(90deg,#fff 10%,#8ab4ff 55%,var(--col-blue-light));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{margin:1.4rem auto 0;max-width:640px;color:#d8d8f0;font-size:clamp(.95rem,2vw,1.08rem);text-shadow:0 2px 10px rgba(0,0,0,.8)}
.hero-cta{display:flex;gap:.8rem;justify-content:center;flex-wrap:wrap;margin-top:2rem}
.btn{display:inline-flex;align-items:center;gap:.5rem;padding:.85rem 1.6rem;border-radius:999px;font-weight:700;font-size:.95rem;transition:.25s;border:1px solid transparent;cursor:pointer}
.btn-primary{background:linear-gradient(135deg,var(--col-blue),var(--col-blue-light));color:#fff;box-shadow:0 12px 30px rgba(44,103,237,.4)}
.btn-primary:hover{transform:translateY(-2px);box-shadow:0 16px 36px rgba(44,103,237,.55)}
.btn-ghost{background:rgba(5,5,16,.5);border-color:rgba(255,255,255,.22);color:#fff;backdrop-filter:blur(8px)}
.btn-ghost:hover{background:rgba(255,255,255,.14);transform:translateY(-2px)}
.scroll-hint{position:absolute;left:50%;bottom:110px;transform:translateX(-50%);z-index:10;display:flex;flex-direction:column;align-items:center;gap:.4rem;color:#c8c8e8;font-size:.72rem;letter-spacing:.2em;text-transform:uppercase;text-shadow:0 2px 8px rgba(0,0,0,.8)}
.scroll-hint span{width:22px;height:36px;border:1.5px solid rgba(255,255,255,.5);border-radius:99px;display:flex;justify-content:center;padding-top:6px}
.scroll-hint span::after{content:"";width:4px;height:8px;border-radius:99px;background:#fff;animation:scrollDot 1.6s infinite}
@keyframes scrollDot{0%{transform:translateY(0);opacity:1}70%{transform:translateY(12px);opacity:0}100%{opacity:0}}
/* SECTIONS */
section{position:relative;padding:110px 0}
.about-grid{display:grid;grid-template-columns:380px 1fr;gap:3.5rem;align-items:start;margin-top:3.5rem}
.profile-card{background:linear-gradient(180deg,rgba(255,255,255,.07),rgba(255,255,255,.02));border:1px solid var(--col-border);border-radius:28px;padding:1.2rem;position:sticky;top:24px;box-shadow:0 30px 60px rgba(0,0,0,.35)}
.profile-photo{aspect-ratio:4/4.6;border-radius:20px;overflow:hidden;background:#0d0d22;position:relative}
.profile-photo img{width:100%;height:100%;object-fit:cover}
.profile-photo::after{content:"FILKOM UB • 2025";position:absolute;bottom:14px;left:50%;transform:translateX(-50%);background:rgba(0,0,0,.55);backdrop-filter:blur(6px);padding:.35rem .8rem;border-radius:999px;font-size:.72rem;letter-spacing:.12em;color:#d8d8f0;white-space:nowrap}
.profile-meta{padding:1.1rem .4rem .4rem;text-align:center}
.profile-meta h3{font-size:1.25rem}
.profile-meta p{color:var(--col-muted);font-size:.9rem;margin-top:.3rem}
.chips{display:flex;gap:.5rem;justify-content:center;flex-wrap:wrap;margin-top:.9rem}
.chip{font-size:.75rem;padding:.35rem .7rem;border-radius:999px;background:rgba(60,132,246,.14);border:1px solid rgba(60,132,246,.3);color:#bcd4ff}
.about-text h3{font-size:clamp(1.6rem,3vw,2.2rem);line-height:1.2;margin-bottom:1rem}
.about-text h3 span{color:var(--col-blue-light)}
.about-text>p{color:var(--col-muted);max-width:640px}
.timeline-title{margin:2.4rem 0 1.2rem;font-size:1.15rem;display:flex;align-items:center;gap:.6rem}
.timeline-title::after{content:"";flex:1;height:1px;background:linear-gradient(90deg,rgba(255,255,255,.18),transparent)}
.timeline{display:flex;flex-direction:column;gap:1rem}
.tl-item{display:grid;grid-template-columns:64px 1fr;gap:1rem;background:rgba(255,255,255,.04);border:1px solid var(--col-border);border-radius:18px;padding:1rem 1.2rem;transition:.25s;align-items:center}
.tl-item:hover{border-color:rgba(60,132,246,.45);background:rgba(60,132,246,.07);transform:translateX(4px)}
.tl-thumb{width:64px;height:64px;border-radius:14px;overflow:hidden;background:#fff;display:flex;align-items:center;justify-content:center;flex-shrink:0;border:1px solid rgba(255,255,255,.15)}
.tl-thumb img{width:100%;height:100%;object-fit:cover}
.tl-thumb.contain img{object-fit:contain;padding:4px}
.tl-num{width:64px;height:64px;border-radius:14px;background:linear-gradient(135deg,var(--col-blue),var(--col-blue-light));display:flex;align-items:center;justify-content:center;font-weight:800;font-size:1.1rem;box-shadow:0 10px 24px rgba(44,103,237,.35)}
.tl-item h4{font-size:1rem}
.tl-item .date{font-size:.8rem;color:var(--col-blue-light);font-weight:700;letter-spacing:.04em}
.tl-item .role{font-size:.9rem;color:#e6e6ff;margin-top:.15rem}
.tl-item .sub{font-size:.82rem;color:var(--col-muted)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:2.2rem}
.stat{background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.02));border:1px solid var(--col-border);border-radius:20px;padding:1.4rem;text-align:center}
.stat b{font-size:2.2rem;line-height:1;background:linear-gradient(90deg,#fff,var(--col-blue-light));-webkit-background-clip:text;background-clip:text;color:transparent}
.stat span{display:block;margin-top:.4rem;color:var(--col-muted);font-size:.88rem}
/* PORTFOLIO */
.porto-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.4rem;margin-top:3.2rem}
.card{background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.02));border:1px solid var(--col-border);border-radius:24px;overflow:hidden;transition:.3s;display:flex;flex-direction:column}
.card:hover{transform:translateY(-6px);border-color:rgba(60,132,246,.5);box-shadow:0 24px 50px rgba(0,0,0,.45)}
.card-img{height:220px;position:relative;overflow:hidden;background:#0d0d22}
.card-img img{width:100%;height:100%;object-fit:cover;transition:.4s}
.card:hover .card-img img{transform:scale(1.06)}
.card-img .tag{position:absolute;top:14px;left:14px;background:rgba(0,0,0,.6);backdrop-filter:blur(6px);padding:.3rem .7rem;border-radius:999px;font-size:.72rem;letter-spacing:.08em;z-index:2}
.card-body{padding:1.4rem;display:flex;flex-direction:column;gap:.7rem;flex:1}
.card-body h3{font-size:1.15rem}
.card-body p{color:var(--col-muted);font-size:.9rem;flex:1;display:-webkit-box;-webkit-line-clamp:5;-webkit-box-orient:vertical;overflow:hidden}
.card-body .btn{align-self:flex-start;padding:.6rem 1.2rem;font-size:.85rem}
/* GALLERY */
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:3rem}
.g-item{aspect-ratio:4/3;border-radius:18px;overflow:hidden;position:relative;border:1px solid var(--col-border);background:#0d0d22}
.g-item img{width:100%;height:100%;object-fit:cover;transition:.4s}
.g-item:hover img{transform:scale(1.07)}
.g-item span{position:absolute;left:12px;bottom:12px;z-index:2;background:rgba(0,0,0,.55);padding:.3rem .7rem;border-radius:999px;font-size:.78rem}
/* CONTACT */
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin-top:3rem;align-items:start}
.socials{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:1.4rem}
.soc{display:flex;align-items:center;gap:.9rem;background:rgba(255,255,255,.05);border:1px solid var(--col-border);border-radius:18px;padding:1rem;transition:.25s}
.soc:hover{border-color:rgba(60,132,246,.5);background:rgba(60,132,246,.08);transform:translateY(-2px)}
.soc .ic{width:48px;height:48px;border-radius:14px;overflow:hidden;display:flex;align-items:center;justify-content:center;flex-shrink:0;background:#fff}
.soc .ic img{width:100%;height:100%;object-fit:contain;padding:6px}
.soc small{display:block;color:var(--col-muted);font-size:.78rem}
.soc b{font-size:.95rem}
.event-photo{margin-top:1.4rem;border-radius:22px;overflow:hidden;border:1px solid var(--col-border);background:#0d0d22;position:relative}
.event-photo img{width:100%;height:280px;object-fit:cover}
.event-photo::after{content:"📸  Event Activity";position:absolute;bottom:14px;left:14px;background:rgba(0,0,0,.65);padding:.4rem .8rem;border-radius:999px;font-size:.8rem}
.comment-box{background:rgba(255,255,255,.04);border:1px solid var(--col-border);border-radius:24px;padding:1.6rem}
.comment-box h3{font-size:1.2rem;margin-bottom:1rem}
.field{margin-bottom:1rem}
.field label{display:block;font-size:.82rem;color:var(--col-muted);margin-bottom:.4rem}
.field input,.field textarea{width:100%;background:rgba(0,0,0,.35);border:1px solid rgba(255,255,255,.12);border-radius:14px;padding:.85rem 1rem;color:#fff;font-family:inherit;font-size:.95rem;outline:none;transition:.2s}
.field input:focus,.field textarea:focus{border-color:var(--col-blue-light);box-shadow:0 0 0 4px rgba(60,132,246,.18)}
.comments{margin-top:1.6rem;display:flex;flex-direction:column;gap:1rem;max-height:420px;overflow-y:auto;padding-right:.3rem}
.comment{display:flex;gap:.9rem;background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.07);border-radius:16px;padding:.9rem 1rem}
.comment .av{width:40px;height:40px;border-radius:50%;background:linear-gradient(135deg,var(--col-blue),#7aa8ff);display:flex;align-items:center;justify-content:center;font-weight:800;flex-shrink:0}
.comment h5{font-size:.92rem}
.comment time{font-size:.75rem;color:var(--col-muted)}
.comment p{font-size:.9rem;color:#d8d8f0;margin-top:.2rem}
footer{padding:3rem 0 110px;text-align:center;color:var(--col-muted);font-size:.88rem;border-top:1px solid rgba(255,255,255,.06)}
.reveal{opacity:0;transform:translateY(28px);transition:opacity .7s ease,transform .7s ease}
.reveal.in{opacity:1;transform:none}
@media(max-width:1024px){
  .about-grid{grid-template-columns:1fr}
  .profile-card{position:static;max-width:420px}
  .porto-grid{grid-template-columns:repeat(2,1fr)}
  .gallery{grid-template-columns:repeat(2,1fr)}
  .contact-grid{grid-template-columns:1fr}
}
@media(max-width:640px){
  section{padding:80px 0}
  .porto-grid,.gallery,.socials{grid-template-columns:1fr}
  .stats{grid-template-columns:1fr 1fr 1fr;gap:.6rem}
  .stat b{font-size:1.6rem}
  .nav a{padding:.6rem .75rem;font-size:.82rem}
  .nav a .lbl{display:none}
  .nav a.active .lbl{display:inline}
  .layer-person{width:92vw}
}
</style>
</head>
<body>

<div class="nav-wrap">
  <nav class="nav" id="nav">
    <a href="#Home" data-sec="Home" class="active"><span class="dot"></span><span class="lbl">Home</span></a>
    <a href="#About" data-sec="About"><span class="dot"></span><span class="lbl">About</span></a>
    <a href="#Portofolio" data-sec="Portofolio"><span class="dot"></span><span class="lbl">Portfolio</span></a>
    <a href="#Contact" data-sec="Contact"><span class="dot"></span><span class="lbl">Contact</span></a>
  </nav>
</div>

<header class="hero" id="Home">
  <img class="layer layer-sky" src="assets/img10.svg" alt="Sky and Moon" data-depth="6">
  <img class="layer layer-mountain" src="assets/img20.svg" alt="Mountain Peak" data-depth="10">
  <img class="layer layer-person" src="assets/img30.svg" alt="Eka Wahyu standing on ground ridge" data-depth="14">
  <img class="layer layer-forest" src="assets/hutan.svg" alt="Forest Canopy Frame" data-depth="20">
  <div class="hero-fade"></div>

  <div class="hero-content">
    <div class="hero-badge"><i></i> Halo, selamat datang di portofolio saya</div>
    <h1>Welcome<br><span class="line2">To MyPortofolio</span></h1>
    <p>Eka Wahyu Maulidan — Mahasiswa FILKOM Universitas Brawijaya yang berfokus pada pengembangan teknologi yang fungsional, menarik, dan berdampak.</p>
    <div class="hero-cta">
      <a class="btn btn-primary" href="#About">Tentang Saya →</a>
      <a class="btn btn-ghost" href="#Portofolio">Lihat Portofolio</a>
    </div>
  </div>
  <div class="scroll-hint"><span></span>Scroll</div>
</header>

<section id="About">
  <div class="container">
    <span class="eyebrow reveal">About Me</span><br>
    <h2 class="section-label reveal">Tentang Saya</h2>

    <div class="about-grid">
      <aside class="profile-card reveal">
        <div class="profile-photo"><img src="assets/Photo.webp" alt="Profile"></div>
        <div class="profile-meta">
          <h3>Eka Wahyu Maulidan</h3>
          <p>Information Technology Education<br>FILKOM UB • Undergraduate</p>
          <div class="chips"><span class="chip">UI/UX</span><span class="chip">Web Dev</span><span class="chip">Java</span><span class="chip">Community</span></div>
        </div>
      </aside>

      <div class="about-text reveal">
        <h3>Hi, I'm <span>Eka Wahyu Maulidan</span></h3>
        <p>Sebagai mahasiswa Fakultas Ilmu Komputer Universitas Brawijaya, Aku berfokus pada pengembangan teknologi yang tidak hanya fungsional, tetapi juga menghadirkan pengalaman digital yang menarik dan berdampak.</p>

        <h4 class="timeline-title">🎓 Education</h4>
        <div class="timeline">
          <div class="tl-item"><div class="tl-thumb contain"><img src="assets/ub.png" alt="Universitas Brawijaya"></div><div><h4>Universitas Brawijaya <span class="date">• 2025 – Present</span></h4><div class="role">Information Technology Education</div><div class="sub">Faculty of Computer Science (FILKOM UB) • Undergraduate</div></div></div>
          <div class="tl-item"><div class="tl-thumb contain"><img src="assets/smkn.png" alt="SMKN WINONGAN"></div><div><h4>SMKN WINONGAN <span class="date">• 2021 – 2024</span></h4><div class="role">Teknik Komputer dan Jaringan</div><div class="sub">Vocational High School • TKJ</div></div></div>
        </div>

        <h4 class="timeline-title">💼 Experience</h4>
        <div class="timeline">
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-gsa.jpg" alt="Google Indonesia"></div><div><h4>Google Indonesia <span class="date">• 2026</span></h4><div class="role">Google Student Ambassador</div><div class="sub">Universitas Brawijaya • Ambassador</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-gdgoc.png" alt="Google Developer Groups (GDGs) on Campus Brawijaya University"></div><div><h4>Google Developer Groups (GDGs) on Campus Brawijaya University <span class="date">• 2025–2026</span></h4><div class="role">Member</div><div class="sub">Universitas Brawijaya • Community</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-hology.png" alt="Hology 9.0"></div><div><h4>Hology 9.0 <span class="date">• 2026</span></h4><div class="role">Staff Technology | UI/UX Designer</div><div class="sub">FILKOM UB • Committee</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-filkom.jpg" alt="Faculty of Computer Science (FILKOM) UB"></div><div><h4>Faculty of Computer Science (FILKOM) UB <span class="date">• 2026</span></h4><div class="role">Teaching Assistant : Basic Programming of Java</div><div class="sub">FILKOM UB • Academic</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-sinau.jpg" alt="SINAU BARENG DSI"></div><div><h4>SINAU BARENG DSI <span class="date">• 2026</span></h4><div class="role">Pemateri Pemrograman Dasar Java</div><div class="sub">FILKOM UB • Speaker</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-raion.png" alt="Raion Internship"></div><div><h4>Raion Internship <span class="date">• 2026</span></h4><div class="role">UI/UX Designer</div><div class="sub">Malang • Internship</div></div></div>
          <div class="tl-item"><div class="tl-thumb"><img src="assets/uploads/exp-cubie.png" alt="PT Cubiespot Pilar Data Nusantara"></div><div><h4>PT Cubiespot Pilar Data Nusantara <span class="date">• 2023</span></h4><div class="role">Network Management</div><div class="sub">Pasuruan • Internship</div></div></div>
        </div>

        <div class="stats">
          <div class="stat"><b data-count="6">0</b><span>Projects</span></div>
          <div class="stat"><b data-count="6">0</b><span>Certificates</span></div>
          <div class="stat"><b data-count="5">0</b><span>Awards</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="Portofolio" style="background:linear-gradient(180deg,transparent,rgba(44,103,237,.05),transparent)">
  <div class="container">
    <span class="eyebrow reveal">Portfolio</span><br>
    <h2 class="section-label reveal">Portofolio</h2>
    <p class="reveal" style="color:var(--col-muted);margin-top:1.6rem;max-width:640px">Kumpulan proyek pilihan — dari festival teknologi nasional hingga platform digital berdampak.</p>

    <div class="porto-grid">
      <article class="card reveal"><div class="card-img"><span class="tag">HOLOGY 9.0</span><img src="assets/uploads/proj-hology.jpg" alt="Hology 9.0"></div><div class="card-body"><h3>Hology 9.0</h3><p>HOLOGY 9.0 (House of Technology 9.0) adalah festival dan kompetisi teknologi informasi (IT) tingkat nasional untuk mahasiswa yang diselenggarakan oleh Fakultas Ilmu Komputer Universitas Brawijaya (FILKOM UB). HOLOGY 9.0 menghadirkan 8 cabang kompetisi utama: HoloHack, HoloCode, HoloGame, HoloBiz, HoloPaper, HoloDev, HoloX, HoloMine. Total Hadiah: Rp26.000.000++ beserta piala, sertifikat, dan pengakuan nasional.</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
      <article class="card reveal"><div class="card-img"><span class="tag">RUJUKCEPAT</span><img src="assets/uploads/proj-rujukcepat.png" alt="RujukCepat Website"></div><div class="card-body"><h3>RujukCepat Website</h3><p>RujukCepat merupakan sebuah ekosistem digital terintegrasi yang menghubungkan masyarakat, rumah sakit, dan apotek dalam satu sistem terpadu untuk mempercepat akses informasi dan proses rujukan medis.</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
      <article class="card reveal"><div class="card-img"><span class="tag">RISETIN</span><img src="assets/uploads/proj-risetin.png" alt="RisetIn"></div><div class="card-body"><h3>RisetIn</h3><p>RisetIn adalah platform digital berbasis AI yang mempercepat proses hilirisasi penelitian dengan menghubungkan mahasiswa, industri, dan pemerintah melalui Research Marketplace, AI Matchmaking, dan ruang kolaborasi dalam satu ekosistem.</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
      <article class="card reveal"><div class="card-img"><span class="tag">LUMA APPS</span><img src="assets/uploads/proj-luma.png" alt="Luma APPS"></div><div class="card-body"><h3>Luma APPS</h3><p>Aplikasi personal assistant yang membantu mahasiswa mengelola kehidupan kampus secara menyeluruh melalui integrasi pengelolaan keuangan, akademik, aktivitas organisasi, dan kesehatan mental dalam satu platform.</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
      <article class="card reveal"><div class="card-img"><span class="tag">OCEANCART</span><img src="assets/uploads/proj-oceancart.png" alt="OceanCart"></div><div class="card-body"><h3>OceanCart</h3><p>OceanCart adalah marketplace Hasil Laut Berbasis Mobile yang Menghubungkan Nelayan dan Pembeli secara Langsung dengan Edukasi Konsumsi Laut Berkelanjutan</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
      <article class="card reveal"><div class="card-img"><span class="tag">MEETRA</span><img src="assets/uploads/proj-meetra.png" alt="MEETRA"></div><div class="card-body"><h3>MEETRA</h3><p>Aplikasi LMS (Learning Management System) Berbasis Voice Recognition yang Menghadirkan Pembelajaran Inklusif, Interaktif, dan Terintegrasi</p><a class="btn btn-primary" href="#Contact">Details →</a></div></article>
    </div>

    <div class="gallery">
      <div class="g-item reveal"><img src="assets/uploads/gal-9.jpeg" alt="Gallery photo"><span>Gallery 9</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-8.jpeg" alt="Gallery photo"><span>Gallery 8</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-7.jpeg" alt="Gallery photo"><span>Gallery 7</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-6.jpeg" alt="Gallery photo"><span>Gallery 6</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-5.jpeg" alt="Gallery photo"><span>Gallery 5</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-4.jpeg" alt="Gallery photo"><span>Gallery 4</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-3.jpeg" alt="Gallery photo"><span>Gallery 3</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-2.jpeg" alt="Gallery photo"><span>Gallery 2</span></div>
      <div class="g-item reveal"><img src="assets/uploads/gal-1.jpeg" alt="Gallery photo"><span>Gallery 1</span></div>
    </div>
  </div>
</section>

<section id="Contact">
  <div class="container">
    <span class="eyebrow reveal">Hubungi Saya</span><br>
    <h2 class="section-label reveal">Hubungi</h2>
    <p class="reveal" style="color:var(--col-muted);margin-top:1.6rem">Ada yang mau didiskusikan? Langsung kirim pesan aja ya..!</p>

    <div class="contact-grid">
      <div class="reveal">
        <h3 style="font-size:1.2rem">Find Me</h3>
        <div class="socials">
          <a class="soc" href="https://www.linkedin.com/in/eka-wahyu-maulidan-484021315?utm_source=share_via&utm_content=profile" target="_blank" rel="noopener"><span class="ic"><img src="assets/linkedin-logo-linkedin-icon-transparent-free-png.webp" alt="LinkedIn"></span><span><small>Let's Connect</small><b>on LinkedIn</b></span></a>
          <a class="soc" href="https://www.instagram.com/eka.wahyu.m" target="_blank" rel="noopener"><span class="ic"><img src="assets/Instagram_icon.webp" alt="Instagram"></span><span><small>Instagram</small><b>@eka.wahyu.m</b></span></a>
          <a class="soc" href="https://github.com/ekawahyu-project" target="_blank" rel="noopener"><span class="ic"><img src="assets/github.png" alt="GitHub"></span><span><small>GitHub</small><b>@ekawahyu-project</b></span></a>
          <a class="soc" href="https://www.tiktok.com/@ekawahyumaulidan?_r=1&_t=ZS-9ALUMn0h3f6" target="_blank" rel="noopener"><span class="ic"><img src="assets/tiktok.svg" alt="TikTok"></span><span><small>TikTok</small><b>@ekawahyumaulidan</b></span></a>
        </div>
        <div class="event-photo"><img src="assets/fotoEvent.jpeg" alt="Event Activity"></div>
      </div>

      <div class="comment-box reveal">
        <h3>Tulis Komentar</h3>
        <form id="cform">
          <div class="field"><label for="name">Nama</label><input id="name" required placeholder="Tulis namamu..." maxlength="40"></div>
          <div class="field"><label for="msg">Komentar</label><textarea id="msg" rows="3" required placeholder="Tulis komentar..." maxlength="300"></textarea></div>
          <button class="btn btn-primary" type="submit" style="width:100%;justify-content:center">Kirim Komentar ✈️</button>
        </form>
        <h3 style="margin-top:1.8rem">Komentar (<span id="ccount">179</span>)</h3>
        <div class="comments" id="comments"></div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="container">© 2026 Eka Wahyu Maulidan • Dibuat dengan ❤️ di Malang, Indonesia • <a href="#Home" style="color:var(--col-blue-light)">Kembali ke atas ↑</a></div>
</footer>

<script>
(function(){
  const layers=document.querySelectorAll('[data-depth]');
  const hero=document.querySelector('.hero');
  function move(x,y){
    layers.forEach(el=>{
      const d=parseFloat(el.dataset.depth);
      if(el.classList.contains('layer-person')){
        el.style.transform=`translateX(-50%) translate(${(x*d).toFixed(1)}px,${(y*d).toFixed(1)}px)`;
      }else{
        el.style.transform=`translate(${(x*d).toFixed(1)}px,${(y*d).toFixed(1)}px) scale(1.06)`;
      }
    });
  }
  hero.addEventListener('mousemove',e=>{
    const r=hero.getBoundingClientRect();
    move(((e.clientX-r.left)/r.width-.5),((e.clientY-r.top)/r.height-.5));
  });
  window.addEventListener('scroll',()=>{
    const y=Math.min(window.scrollY/600,1);
    document.querySelector('.hero-content').style.opacity=String(1-y*.7);
    document.querySelector('.hero-content').style.transform=`translateY(${y*40}px)`;
  },{passive:true});
})();
(function(){
  const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.12});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));
})();
(function(){
  const links=[...document.querySelectorAll('.nav a')];
  const secs=links.map(a=>document.getElementById(a.dataset.sec)).filter(Boolean);
  function onScroll(){
    let cur=secs[0]?.id||'Home';
    secs.forEach(s=>{ if(s.getBoundingClientRect().top<=window.innerHeight*.45) cur=s.id; });
    links.forEach(a=>a.classList.toggle('active',a.dataset.sec===cur));
  }
  window.addEventListener('scroll',onScroll,{passive:true});onScroll();
  links.forEach(a=>a.addEventListener('click',e=>{
    e.preventDefault();
    const t=document.getElementById(a.dataset.sec);
    if(t) t.scrollIntoView({behavior:'smooth'});
  }));
})();
(function(){
  const io=new IntersectionObserver(es=>es.forEach(e=>{
    if(!e.isIntersecting)return;io.unobserve(e.target);
    const target=+e.target.dataset.count;let n=0;
    const t=setInterval(()=>{n++;e.target.textContent=n;if(n>=target)clearInterval(t)},140);
  }),{threshold:.5});
  document.querySelectorAll('[data-count]').forEach(el=>io.observe(el));
})();
(function(){
  const seed=[
    {n:'zul',t:'3h ago',m:'Mantep bangg'},
    {n:'anonim',t:'2d ago',m:'kerenn bggggt suka'},
    {n:'hafiz',t:'2d ago',m:'mantap!'},
    {n:'yasril',t:'2d ago',m:'GG... gaming kamu bang, ajarin dong sepuh'},
    {n:'Zain',t:'2d ago',m:'GG'},
    {n:'Deya',t:'2d ago',m:'deym brow'},
    {n:'bahar',t:'3d ago',m:'gacor'},
    {n:'dzaki',t:'Dec 5, 2026',m:'izin jadiin referensi bang'},
    {n:'hai',t:'Dec 1, 2026',m:'keren banget bg, izin ya bang untuk jadiin referensi portoku'},
    {n:'Secret',t:'Nov 22, 2026',m:'Gokil bg web lu, ajarin dong gmn cara nya?'},
    {n:'chnaka',t:'Nov 22, 2026',m:'KERENN BGT BANG!!!'},
    {n:'Jul',t:'Nov 19, 2026',m:'Btw bisa ajarin mas? Asli keren, ini krna CSS? Nya'},
    {n:'aly',t:'Nov 17, 2026',m:'kerenbgt kak sumpaaaahh!!!!!'},
    {n:'Huzaifa',t:'Nov 16, 2026',m:'keren banget bang'},
    {n:'ba',t:'Nov 15, 2026',m:'ijin niru desaind website nya bang cuman beberapa saja'},
    {n:'Walid',t:'Nov 10, 2026',m:'Gokil, Keren banget sumpah. webnya mudah di pahamin, enak di liat.'},
    {n:'cikk',t:'Nov 7, 2026',m:'SUKA BANGET SAMA ANIMASI NYA'},
    {n:'Anonymus',t:'Nov 7, 2026',m:'bagus banget bang portfolionya, boleh minta source codenya gak'},
    {n:'Mike',t:'Oct 12, 2026',m:'Cool design, but performance a bit bad'},
    {n:'critz',t:'Sep 16, 2026',m:'sheesh, this portfolio is on FIREEEE!!'},
    {n:'dylan',t:'Sep 15, 2026',m:'GILAK KEREN BAT BANG🔥🔥'},
    {n:'Dexy',t:'Sep 2, 2026',m:'GOKIL BANGET BANG🔥🔥🔥'},
    {n:'tiktok',t:'Aug 24, 2026',m:'Untuk detail projek di detailkan lagi, kalau bisa gambarnya bukan cuma 1, jadi bisa lihat detail isinya dan kasih source kaya github nya.'},
    {n:'rullznpc',t:'Aug 18, 2026',m:'keren'}
  ];
  let extra=[];
  try{extra=JSON.parse(localStorage.getItem('ew-comments')||'[]')}catch(e){}
  const all=[...extra,...seed];
  const box=document.getElementById('comments');
  const countEl=document.getElementById('ccount');
  function escapeHtml(s){return s.replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]))}
  function render(){
    box.innerHTML=all.map(c=>`<div class="comment"><div class="av">${escapeHtml(c.n.trim().charAt(0).toUpperCase()||'?')}</div><div><h5>${escapeHtml(c.n)}</h5><time>${escapeHtml(c.t)}</time><p>${escapeHtml(c.m)}</p></div></div>`).join('');
    countEl.textContent=String(179+extra.length);
  }
  render();
  document.getElementById('cform').addEventListener('submit',e=>{
    e.preventDefault();
    const n=document.getElementById('name').value.trim();
    const m=document.getElementById('msg').value.trim();
    if(!n||!m)return;
    const c={n,t:'Baru saja',m};
    extra.unshift(c);all.unshift(c);
    try{localStorage.setItem('ew-comments',JSON.stringify(extra))}catch(err){}
    render();e.target.reset();
    box.scrollTop=0;
  });
})();
</script>
</body>
</html>
