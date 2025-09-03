[index.html.html](https://github.com/user-attachments/files/22106984/index.html.html)
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Undangan Pernikahan • Asep & Nurhayati</title>

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#060607;
      --panel:rgba(255,255,255,0.03);
      --gold:#d4af37;
      --gold-soft:#f1e3b1;
      --muted:#bfb6a2;
      --glass: rgba(255,255,255,0.02);
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Montserrat,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;background:var(--bg);color:#fff;-webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;}
    a{color:inherit;text-decoration:none}

    /* GOLD GLITTER (animated subtle) */
    .glitter {
      position:fixed; inset:0; z-index:0; pointer-events:none;
      background-image:
        radial-gradient(circle at 10% 20%, rgba(212,175,55,0.18) 0 1px, transparent 2px),
        radial-gradient(circle at 30% 35%, rgba(212,175,55,0.12) 0 1px, transparent 2px),
        radial-gradient(circle at 60% 10%, rgba(255,241,190,0.10) 0 1px, transparent 2px),
        radial-gradient(circle at 80% 70%, rgba(212,175,55,0.12) 0 1px, transparent 2px);
      background-size: 700px 700px, 1000px 1000px, 800px 800px, 1200px 1200px;
      mix-blend-mode: screen;
      filter: blur(.6px) saturate(1.1);
      animation: glitterMove 18s linear infinite;
      opacity:0.92;
    }
    @keyframes glitterMove {
      from { transform: translate3d(0,0,0) rotate(0deg); }
      to   { transform: translate3d(-90px,-40px,0) rotate(18deg); }
    }

    /* container */
    .wrap{ position:relative; z-index:2; max-width:1100px; margin:0 auto; padding:28px 18px 80px; }

    /* Card style */
    .card {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:16px; padding:18px; border:1px solid rgba(212,175,55,0.08); box-shadow:0 12px 40px rgba(0,0,0,0.6);
    }

    /* Cover */
    header.cover { min-height:92vh; display:grid; place-items:center; padding:48px 10px; text-align:center; }
    .cover-box { max-width:920px; padding:42px 36px; border-radius:18px; position:relative; overflow:hidden; }
    .label { font-size:12px; letter-spacing:0.22em; text-transform:uppercase; color:var(--gold-soft); }
    .title {
      font-family: "Playfair Display", serif;
      font-size: clamp(42px, 8vw, 88px);
      color: var(--gold);
      line-height:0.92;
      margin: 10px 0 6px;
      opacity:0; transform:translateY(12px);
      animation: fadeInUp .9s ease .15s forwards;
      -webkit-background-clip:text;
    }
    .sub { color:var(--muted); margin-bottom:6px; font-weight:600; opacity:0; transform:translateY(12px); animation: fadeInUp .9s ease .35s forwards; }
    .date { color:var(--gold-soft); letter-spacing:.04em; margin-top:8px; opacity:0; transform:translateY(12px); animation: fadeInUp .9s ease .55s forwards; }

    @keyframes fadeInUp { to { opacity:1; transform:translateY(0); } }

    /* gold foil shimmer text (subtle) */
    .gold-foil {
      background: linear-gradient(90deg, rgba(212,175,55,1), rgba(255,241,190,0.95), rgba(212,175,55,1));
      -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
      background-size:200% 100%; animation: foilShift 4s linear infinite;
    }
    @keyframes foilShift { 0%{background-position:0 0} 50%{background-position:100% 0} 100%{background-position:0 0} }

    /* section base */
    section { margin-top:42px; opacity:0; transform:translateY(18px); transition: all .9s cubic-bezier(.2,.9,.2,1); }
    section.visible { opacity:1; transform:translateY(0); }

    h2.section-title { font-family:"Playfair Display",serif; font-size:28px; color:var(--gold); text-align:center; margin:0 0 10px; }
    p.lead { color:var(--muted); text-align:center; margin:0 auto 18px; max-width:820px; }

    /* Quran verse styling */
    .quran.card { text-align:center; padding:28px; }
    .quran .arab { font-family: 'Scheherazade New', 'Noto Naskh Arabic', serif; font-size:28px; direction:rtl; color:#fff; margin-bottom:12px; }
    .quran .trans { color:var(--gold-soft); max-width:920px; margin:0 auto; font-style:italic; }

    /* Countdown */
    .countdown { display:flex; gap:14px; justify-content:center; align-items:center; flex-wrap:wrap; margin-top:10px; }
    .cd-box { min-width:84px; padding:12px; border-radius:12px; text-align:center; border:1px solid rgba(212,175,55,0.12); background:linear-gradient(180deg, rgba(212,175,55,0.04), rgba(0,0,0,0.12)); }
    .cd-num { font-family:"Playfair Display", serif; font-size:28px; color:var(--gold); }
    .cd-label { font-size:11px; color:var(--muted); letter-spacing:.12em; text-transform:uppercase; margin-top:4px; }

    /* Gallery */
    .gallery { position:relative; overflow:hidden; border-radius:14px; padding:14px; }
    .slides { display:flex; gap:12px; transition: transform .8s cubic-bezier(.2,.9,.3,1); will-change: transform; padding-bottom:8px; }
    .slide { min-width:280px; height:360px; border-radius:12px; overflow:hidden; flex-shrink:0; background-size:cover; background-position:center; border:1px solid rgba(255,255,255,0.02); box-shadow:0 10px 30px rgba(0,0,0,0.6); transform: translateY(6px); opacity:0; animation: slideIn .9s ease forwards; }
    @keyframes slideIn { to { transform:translateY(0); opacity:1; } }
    .gallery-controls { display:flex; gap:10px; justify-content:center; margin-top:12px; }

    .btn {
      display:inline-flex; align-items:center; gap:8px; padding:10px 14px; border-radius:12px; border:1px solid rgba(212,175,55,0.18);
      background:linear-gradient(180deg, rgba(212,175,55,0.06), rgba(212,175,55,0.02)); color:var(--gold-soft); cursor:pointer; font-weight:600;
    }
    .btn.ghost { background:transparent; border:1px solid rgba(255,255,255,0.04); color:var(--muted); }

    /* Map */
    .map-wrap { border-radius:12px; overflow:hidden; border:1px solid rgba(212,175,55,0.08); }

    /* Footer */
    footer { text-align:center; color:var(--muted); padding:28px 18px 60px; font-size:14px; }

    /* responsive */
    @media(max-width:760px){
      .slide{ min-width:220px; height:260px; }
      .cd-box{ min-width:70px }
      .cover-box{ padding:28px 18px }
      .title { font-size:44px }
    }
  </style>
</head>
<body>

  <!-- Glitter background layer -->
  <div class="glitter" aria-hidden="true"></div>

  <div class="wrap">

    <!-- COVER -->
    <header class="cover" role="banner" aria-label="Cover undangan">
      <div class="cover-box card" role="article">
        <div class="label gold-foil">The Wedding of</div>
        <div class="title">Asep &amp; Nurhayati</div>
        <div class="sub">Keluarga Besar Asep &amp; Nurhayati mengundang Bapak/Ibu/Saudara/i</div>
        <div class="date">Senin, 8 September 2025 • Pukul 11.00 WIB – selesai</div>

        <!-- Countdown (inside cover) -->
        <div style="margin-top:18px;">
          <div id="coverCountdown" class="countdown" aria-live="polite" aria-label="Hitung mundur"></div>
        </div>
      </div>
    </header>

    <!-- QS AR-RUM -->
    <section id="quran" aria-labelledby="quran-title">
      <h2 id="quran-title" class="section-title">QS. Ar-Rum: 21</h2>
      <p class="lead">Ayat tentang kasih sayang dan ketenangan hati yang indah untuk memulai rumah tangga.</p>
      <div class="quran card" role="note">
        <div class="arab" lang="ar">
          وَمِنْ ءَايَـتِهِۦٓ أَنْ خَلَقَ لَكُم مِّنْ أَنفُسِكُمْ أَزْوَٰجًا لِّتَسْكُنُوٓا۟ إِلَيْهَا وَجَعَلَ بَيۡنَكُم مَّوَدَّةًۢ وَرَحْمَةًۭ ۚ إِنَّ فِى ذَٰلِكَ لَآيَـتٍۢ لِّقَوْمٍۢ يَتَفَكَّرُونَ
        </div>
        <div class="trans">“Dan di antara tanda-tanda (kebesaran)-Nya ialah Dia menciptakan untukmu pasangan-pasangan dari jenismu sendiri, supaya kamu merasa tenang kepadanya, dan dijadikan-Nya di antara kamu rasa kasih dan sayang...” (QS. Ar-Rum:21)</div>
      </div>
    </section>

    <!-- Details & Location -->
    <section id="details" aria-labelledby="details-title">
      <h2 id="details-title" class="section-title">Detail Acara</h2>
      <p class="lead">Mohon doa restu dan kehadiran Bapak/Ibu/Saudara/i pada acara kami.</p>

      <div style="display:grid; gap:16px; grid-template-columns: 1fr; margin-top:12px;">
        <div class="card">
          <strong style="color:var(--gold); display:block; margin-bottom:6px; font-family:'Playfair Display',serif;">Waktu & Tanggal</strong>
          <div style="color:var(--muted); font-weight:600;">Senin, 8 September 2025 — Pukul 11.00 WIB &ndash; selesai</div>
        </div>

        <div class="card">
          <strong style="color:var(--gold); display:block; margin-bottom:6px; font-family:'Playfair Display',serif;">Lokasi</strong>
          <div id="alamat" style="color:var(--muted);">Cihamerang RT 001 / RW 013, Desa Batukarut, Kecamatan Arjasari, Kabupaten Bandung</div>
        </div>
      </div>

      <div style="margin-top:14px;" class="map-wrap card">
        <iframe loading="lazy" width="100%" height="380" style="border:0"
          src="https://www.google.com/maps?q=Cihamerang%20RT%20001%20%2F%20RW%20013%2C%20Desa%20Batukarut%2C%20Arjasari%2C%20Bandung&output=embed"
          allowfullscreen referrerpolicy="no-referrer-when-downgrade"></iframe>
      </div>
    </section>

    <!-- Gallery -->
    <section id="gallery" aria-labelledby="gallery-title">
      <h2 id="gallery-title" class="section-title">Galeri Prewedding</h2>
      <p class="lead">Beberapa momen manis kami — geser untuk melihat lebih banyak.</p>

      <div class="gallery card" role="region" aria-roledescription="carousel" aria-label="Galeri foto">
        <div class="slides" id="slides">
          <!-- Use your uploaded images (place these files next to this HTML) -->
          <div class="slide" style="background-image:url('WhatsApp Image 2025-09-02 at 14.19.19_9b88e948.jpg');"></div>
          <div class="slide" style="background-image:url('WhatsApp Image 2025-09-02 at 14.19.19_133511a4.jpg');"></div>
          <div class="slide" style="background-image:url('Screenshot 2025-09-02 161348.png');"></div>
        </div>

        <div class="gallery-controls">
          <button id="prev" class="btn ghost" aria-label="Sebelumnya">◀</button>
          <button id="next" class="btn ghost" aria-label="Berikutnya">▶</button>
        </div>
      </div>
    </section>

    <!-- Closing -->
    <section id="closing" aria-labelledby="closing-title">
      <h2 id="closing-title" class="section-title">Penutup</h2>
      <p class="lead">Terima kasih atas doa, restu, dan kehadiran Bapak/Ibu/Saudara/i.</p>

      <div class="card" style="text-align:center;">
        <div style="color:var(--gold); font-weight:700; margin-bottom:6px;">Doa restu dan harapan agar rahmat Allah menyertai.</div>
        <div style="color:var(--muted);">Keluarga Besar Asep &amp; Nurhayati</div>
      </div>
    </section>

  </div>

  <footer>
    <small>© 2025 Asep &amp; Nurhayati • Undangan Digital • Luxury Elegant</small>
  </footer>

  <script>
    // ---- Reveal sections on scroll ----
    const sections = document.querySelectorAll('section');
    const io = new IntersectionObserver((entries) => {
      for (const ent of entries) {
        if (ent.isIntersecting) ent.target.classList.add('visible');
      }
    }, { threshold: 0.12 });
    sections.forEach(s => io.observe(s));

    // ---- Countdown (cover + main) ----
    const eventTime = new Date('2025-09-08T11:00:00+07:00').getTime();
    const coverCd = document.getElementById('coverCountdown');

    function pad(n){ return String(n).padStart(2,'0'); }
    function renderCountdown(el){
      const now = Date.now();
      let diff = Math.max(0, eventTime - now);
      const days = Math.floor(diff / (1000*60*60*24)); diff -= days*24*60*60*1000;
      const hours = Math.floor(diff / (1000*60*60)); diff -= hours*60*60*1000;
      const mins = Math.floor(diff / (1000*60)); diff -= mins*60*1000;
      const secs = Math.floor(diff / 1000);
      el.innerHTML = `
        <div class="cd-box"><div class="cd-num">${days}</div><div class="cd-label">Hari</div></div>
        <div class="cd-box"><div class="cd-num">${pad(hours)}</div><div class="cd-label">Jam</div></div>
        <div class="cd-box"><div class="cd-num">${pad(mins)}</div><div class="cd-label">Menit</div></div>
        <div class="cd-box"><div class="cd-num">${pad(secs)}</div><div class="cd-label">Detik</div></div>
      `;
    }
    renderCountdown(coverCd);
    setInterval(()=> renderCountdown(coverCd), 1000);

    // ---- Gallery slider (auto + controls) ----
    const slides = document.getElementById('slides');
    const slideEls = slides.children;
    let idx = 0;
    function updateSlides() {
      const slideW = slideEls[0].getBoundingClientRect().width + 12; // include gap
      slides.style.transform = `translateX(${ - (slideW * idx) }px)`;
    }
    // Prev / Next
    document.getElementById('prev').addEventListener('click', () => { idx = (idx - 1 + slideEls.length) % slideEls.length; updateSlides(); });
    document.getElementById('next').addEventListener('click', () => { idx = (idx + 1) % slideEls.length; updateSlides(); });

    // Auto-play
    let auto = setInterval(()=> { idx = (idx + 1) % slideEls.length; updateSlides(); }, 4200);

    // Pause auto on hover (for desktop)
    const galleryCard = document.querySelector('.gallery');
    galleryCard.addEventListener('mouseenter', ()=> clearInterval(auto));
    galleryCard.addEventListener('mouseleave', ()=> { auto = setInterval(()=> { idx = (idx + 1) % slideEls.length; updateSlides(); }, 4200); });

    // Ensure layout after images loaded (small delay)
    window.addEventListener('load', ()=> { setTimeout(updateSlides, 300); });

    // ---- Personalization via ?to= parameter (optional) ----
    (function personalize(){
      try {
        const params = new URLSearchParams(location.search);
        const to = params.get('to');
        if (to) {
          const sub = document.querySelector('.sub');
          if (sub) sub.textContent = `Kepada Yth: ${decodeURIComponent(to)}`;
        }
      } catch(e){}
    })();

  </script>
</body>
</html>
