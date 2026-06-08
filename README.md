<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PaceUp Run Club — Start Running in 30 Days</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --clay:#E8E0D4;--clay-dark:#C9BFB0;--ink:#1A1814;--ink-soft:#3D3A34;--ink-muted:#7A7570;
  --olive:#4A5240;--olive-light:#8A9278;--cream:#F7F3EE;--accent:#C74B2A;--accent-light:#F0E0D8;--white:#FEFCFA;
}
html{scroll-behavior:smooth}
body{font-family:'DM Sans',sans-serif;background:var(--cream);color:var(--ink);overflow-x:hidden}
 
/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;padding:1.25rem 2.5rem;display:flex;justify-content:space-between;align-items:center;background:rgba(247,243,238,0.94);backdrop-filter:blur(16px);border-bottom:1px solid var(--clay-dark)}
.nav-logo{font-family:'Instrument Serif',serif;font-size:1.5rem;color:var(--ink);letter-spacing:-0.02em}
.nav-logo span{color:var(--accent)}
.nav-links{display:flex;gap:2rem;align-items:center}
.nav-links a{font-size:0.875rem;color:var(--ink-muted);text-decoration:none;transition:color 0.2s}
.nav-links a:hover{color:var(--ink)}
.nav-cta{background:var(--ink);color:var(--cream);border:none;padding:0.6rem 1.4rem;border-radius:100px;font-family:'DM Sans',sans-serif;font-size:0.875rem;font-weight:500;cursor:pointer;letter-spacing:0.01em;transition:background 0.2s,transform 0.15s;text-decoration:none;display:inline-block}
.nav-cta:hover{background:var(--olive);transform:translateY(-1px)}
 
/* HERO */
.hero{min-height:100vh;display:grid;grid-template-columns:1fr 1fr;padding-top:72px}
.hero-left{padding:5rem 3rem 4rem 5rem;display:flex;flex-direction:column;justify-content:center}
.hero-tag{display:inline-flex;align-items:center;gap:0.5rem;background:var(--accent-light);color:var(--accent);font-size:0.78rem;font-weight:600;letter-spacing:0.08em;text-transform:uppercase;padding:0.4rem 1rem;border-radius:100px;margin-bottom:1.75rem;width:fit-content}
.hero-tag::before{content:'';width:6px;height:6px;background:var(--accent);border-radius:50%}
h1{font-family:'Instrument Serif',serif;font-size:clamp(2.6rem,4.5vw,4rem);line-height:1.08;letter-spacing:-0.03em;color:var(--ink);margin-bottom:1.5rem}
h1 em{font-style:italic;color:var(--accent)}
.hero-sub{font-size:1.05rem;line-height:1.75;color:var(--ink-soft);max-width:420px;margin-bottom:2.5rem;font-weight:300}
.hero-cta-group{display:flex;align-items:center;gap:1.5rem;flex-wrap:wrap;margin-bottom:2.5rem}
.btn-primary{background:var(--accent);color:white;border:none;padding:1rem 2rem;border-radius:100px;font-family:'DM Sans',sans-serif;font-size:1rem;font-weight:500;cursor:pointer;transition:all 0.2s;text-decoration:none;display:inline-block;letter-spacing:0.01em}
.btn-primary:hover{background:#A33D22;transform:translateY(-2px);box-shadow:0 8px 28px rgba(199,75,42,0.35)}
.btn-ghost{color:var(--ink-soft);font-size:0.9rem;font-weight:400;text-decoration:underline;text-underline-offset:3px;cursor:pointer;background:none;border:none;font-family:'DM Sans',sans-serif}
.hero-social-proof{display:flex;align-items:center;gap:1rem}
.avatar-stack{display:flex}
.avatar{width:36px;height:36px;border-radius:50%;border:2px solid var(--cream);margin-left:-10px;font-size:0.72rem;font-weight:600;display:flex;align-items:center;justify-content:center;color:white}
.avatar:first-child{margin-left:0}
.av1{background:#4A5240}.av2{background:#8A6A4A}.av3{background:#4A6A7A}.av4{background:#7A4A6A}
.social-text{font-size:0.85rem;color:var(--ink-muted);line-height:1.4}
.social-text strong{color:var(--ink);font-weight:600}
 
/* HERO RIGHT */
.hero-right{position:relative;overflow:hidden;display:flex;align-items:stretch;min-height:calc(100vh - 72px)}
.hero-bg-svg{position:absolute;inset:0;width:100%;height:100%;z-index:0}
.hero-overlay-card{position:relative;z-index:2;display:flex;align-items:center;justify-content:center;width:100%;padding:3rem}
 
/* TRACKER CARD */
.hero-card{background:rgba(254,252,250,0.96);backdrop-filter:blur(12px);border-radius:24px;padding:2rem;width:100%;max-width:320px;box-shadow:0 32px 80px rgba(0,0,0,0.25)}
.progress-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:1.5rem}
.week-label{font-size:0.72rem;font-weight:600;color:var(--ink-muted);text-transform:uppercase;letter-spacing:0.08em}
.streak-badge{background:var(--accent-light);color:var(--accent);font-size:0.72rem;font-weight:600;padding:0.25rem 0.75rem;border-radius:100px}
.run-stat{margin-bottom:1.25rem}
.stat-label{font-size:0.78rem;color:var(--ink-muted);margin-bottom:0.3rem}
.stat-value{font-family:'Instrument Serif',serif;font-size:2.4rem;line-height:1;color:var(--ink)}
.stat-value span{font-size:1rem;color:var(--ink-muted);font-family:'DM Sans',sans-serif}
.progress-bar-wrap{background:var(--clay);border-radius:100px;height:8px;margin-bottom:1.5rem;overflow:hidden}
.progress-bar-fill{height:100%;background:var(--accent);border-radius:100px;width:68%;animation:fillBar 1.5s ease-out 0.5s both}
@keyframes fillBar{from{width:0}to{width:68%}}
.run-days{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin-bottom:1.25rem}
.day-dot{height:8px;border-radius:100px;background:var(--clay)}
.day-dot.done{background:var(--olive)}
.day-dot.today{background:var(--accent)}
.card-message{background:var(--cream);border-radius:12px;padding:0.75rem 1rem;font-size:0.82rem;color:var(--ink-soft);border-left:3px solid var(--olive);line-height:1.5}
 
/* STATS STRIP */
.stats-strip{background:var(--ink);padding:2.5rem 5rem;display:grid;grid-template-columns:repeat(4,1fr);gap:2rem;text-align:center}
.stat-item{}
.stat-num{font-family:'Instrument Serif',serif;font-size:2.8rem;color:var(--cream);letter-spacing:-0.02em;line-height:1;font-style:italic}
.stat-num span{color:#E8A090}
.stat-desc{font-size:0.82rem;color:rgba(247,243,238,0.5);margin-top:0.4rem;font-weight:300;letter-spacing:0.02em}
 
/* SECTION COMMON */
section{padding:6rem 5rem}
.section-tag{font-size:0.74rem;font-weight:600;letter-spacing:0.1em;text-transform:uppercase;color:var(--olive-light);margin-bottom:1rem}
h2{font-family:'Instrument Serif',serif;font-size:clamp(2rem,3.2vw,2.9rem);line-height:1.15;letter-spacing:-0.02em;color:var(--ink);margin-bottom:1.25rem}
h2 em{font-style:italic;color:var(--accent)}
.section-sub{font-size:1.05rem;color:var(--ink-soft);font-weight:300;line-height:1.75;max-width:520px;margin-bottom:3rem}
 
/* PROBLEM SECTION */
.problem-section{background:var(--ink);color:var(--cream);padding:6rem 5rem}
.problem-section .section-tag{color:var(--olive-light)}
.problem-section h2{color:var(--cream)}
.problem-section h2 em{color:#E8A090}
.problem-section .section-sub{color:rgba(247,243,238,0.6)}
.doubts-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1.5rem;margin-top:2rem}
.doubt-card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:16px;padding:1.75rem;position:relative}
.doubt-card::before{content:'"';font-family:'Instrument Serif',serif;font-size:4rem;color:rgba(255,255,255,0.08);position:absolute;top:0.5rem;left:1rem;line-height:1}
.doubt-text{font-size:0.975rem;color:rgba(247,243,238,0.75);line-height:1.6;font-style:italic;margin-bottom:0.75rem}
.doubt-answer{font-size:0.85rem;color:#8A9278;font-weight:500}
 
/* HOW IT WORKS — with SVG scenes */
.how-section{background:var(--cream);padding:6rem 5rem}
.steps-visual-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:2rem;margin-top:3rem}
.step-card{background:var(--white);border:1px solid var(--clay-dark);border-radius:24px;overflow:hidden;transition:transform 0.2s,box-shadow 0.2s}
.step-card:hover{transform:translateY(-4px);box-shadow:0 16px 48px rgba(0,0,0,0.08)}
.step-scene{width:100%;height:180px;display:block}
.step-body{padding:1.75rem}
.step-num{font-family:'Instrument Serif',serif;font-size:2.8rem;color:var(--clay);line-height:1;font-style:italic;margin-bottom:0.75rem}
.step-title{font-size:1rem;font-weight:600;color:var(--ink);margin-bottom:0.5rem;letter-spacing:-0.01em}
.step-desc{font-size:0.875rem;color:var(--ink-muted);line-height:1.65;font-weight:300}
 
/* WHAT YOU GET */
.what-section{background:var(--clay);padding:6rem 5rem}
.features-list{display:grid;grid-template-columns:1fr 1fr;gap:1.25rem;margin-top:2.5rem}
.feature-item{display:flex;gap:1rem;align-items:flex-start;padding:1.5rem;background:var(--cream);border-radius:16px;border:1px solid var(--clay-dark);transition:box-shadow 0.2s}
.feature-item:hover{box-shadow:0 8px 24px rgba(0,0,0,0.06)}
.feature-icon-wrap{width:44px;height:44px;border-radius:12px;background:var(--olive);display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:1.15rem}
.feature-title{font-size:0.95rem;font-weight:600;color:var(--ink);margin-bottom:0.25rem}
.feature-desc{font-size:0.84rem;color:var(--ink-muted);line-height:1.55;font-weight:300}
 
/* COMMUNITY BANNER */
.community-banner{position:relative;height:420px;overflow:hidden;display:flex;align-items:center;justify-content:center}
.community-svg{position:absolute;inset:0;width:100%;height:100%}
.community-overlay{position:relative;z-index:2;text-align:center;padding:2rem}
.community-overlay h2{color:var(--cream);font-size:clamp(2rem,3.5vw,3rem);max-width:600px;margin:0 auto 1rem}
.community-overlay h2 em{color:#C8D4AA}
.community-overlay p{color:rgba(247,243,238,0.7);font-size:1rem;font-weight:300;max-width:420px;margin:0 auto}
 
/* TESTIMONIALS */
.testi-section{background:var(--white);padding:6rem 5rem}
.testimonials-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;margin-top:3rem}
.testimonial{background:var(--cream);border:1px solid var(--clay-dark);border-radius:20px;padding:2rem;transition:transform 0.2s}
.testimonial:hover{transform:translateY(-3px)}
.testi-text{font-family:'Instrument Serif',serif;font-style:italic;font-size:1.05rem;line-height:1.7;color:var(--ink-soft);margin-bottom:1.25rem}
.testi-author{display:flex;align-items:center;gap:0.75rem}
.testi-avatar{width:40px;height:40px;border-radius:50%;font-size:0.78rem;font-weight:600;display:flex;align-items:center;justify-content:center;color:white}
.testi-name{font-size:0.875rem;font-weight:600;color:var(--ink)}
.testi-detail{font-size:0.78rem;color:var(--ink-muted)}
.stars{color:var(--accent);font-size:0.875rem;margin-bottom:1rem;letter-spacing:2px}
 
/* PHOTO MOSAIC */
.mosaic-section{padding:5rem 5rem;background:var(--ink)}
.mosaic-section .section-tag{color:var(--olive-light)}
.mosaic-section h2{color:var(--cream)}
.mosaic-section h2 em{color:#E8A090}
.mosaic-grid{display:grid;grid-template-columns:2fr 1fr 1fr;grid-template-rows:220px 220px;gap:1rem;margin-top:2.5rem}
.mosaic-cell{border-radius:16px;overflow:hidden}
.mosaic-cell:first-child{grid-row:1/3}
.mosaic-cell svg{width:100%;height:100%;display:block}
 
/* FAQ */
.faq-section{background:var(--clay);padding:5rem 5rem}
.faq-list{max-width:700px;margin-top:2.5rem}
.faq-item{border-bottom:1px solid var(--clay-dark);padding:1.5rem 0}
.faq-q{font-size:1rem;font-weight:500;color:var(--ink);margin-bottom:0.75rem;display:flex;align-items:flex-start;gap:0.75rem}
.faq-q::before{content:'Q.';color:var(--accent);font-weight:700;flex-shrink:0}
.faq-a{font-size:0.925rem;color:var(--ink-muted);line-height:1.75;padding-left:2rem;font-weight:300}
 
/* CTA SECTION */
.cta-section{position:relative;overflow:hidden;padding:8rem 5rem;text-align:center}
.cta-bg-svg{position:absolute;inset:0;width:100%;height:100%;z-index:0}
.cta-content{position:relative;z-index:2}
.cta-section h2{color:var(--cream);font-size:clamp(2.2rem,4vw,3.5rem);max-width:640px;margin:0 auto 1.5rem}
.cta-section h2 em{color:#C8D4AA}
.cta-section .section-sub{color:rgba(247,243,238,0.65);max-width:460px;margin:0 auto 3rem}
.cta-group{display:flex;flex-direction:column;align-items:center;gap:1rem}
.btn-big{background:var(--accent);color:white;border:none;padding:1.15rem 2.75rem;border-radius:100px;font-family:'DM Sans',sans-serif;font-size:1.1rem;font-weight:500;cursor:pointer;transition:all 0.2s;letter-spacing:0.01em;text-decoration:none;display:inline-block}
.btn-big:hover{background:#A33D22;transform:translateY(-2px);box-shadow:0 12px 40px rgba(199,75,42,0.55)}
.cta-note{font-size:0.85rem;color:rgba(247,243,238,0.45)}
 
/* FOOTER */
footer{background:#0D0B08;padding:2.5rem 5rem;display:flex;justify-content:space-between;align-items:center}
.footer-logo{font-family:'Instrument Serif',serif;font-size:1.3rem;color:var(--cream)}
.footer-logo span{color:#E8A090}
footer p{font-size:0.8rem;color:rgba(247,243,238,0.35)}
 
/* ANIMATIONS */
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.hero-left>*{animation:fadeUp 0.7s ease-out both}
.hero-left>*:nth-child(1){animation-delay:0.1s}
.hero-left>*:nth-child(2){animation-delay:0.2s}
.hero-left>*:nth-child(3){animation-delay:0.35s}
.hero-left>*:nth-child(4){animation-delay:0.45s}
.hero-left>*:nth-child(5){animation-delay:0.55s}
 
@media(max-width:900px){
  .hero{grid-template-columns:1fr}
  .hero-right{min-height:420px}
  .hero-left,.problem-section,.how-section,.what-section,.testi-section,.mosaic-section,.faq-section,.cta-section{padding:4rem 1.75rem}
  section{padding:4rem 1.75rem}
  .stats-strip{grid-template-columns:1fr 1fr;padding:2rem 1.75rem}
  footer{flex-direction:column;gap:1rem;text-align:center;padding:2rem}
  nav{padding:1rem 1.5rem}
  nav .nav-links{display:none}
  .features-list,.steps-visual-grid{grid-template-columns:1fr}
  .mosaic-grid{grid-template-columns:1fr 1fr;grid-template-rows:auto}
  .mosaic-cell:first-child{grid-row:auto}
  .community-banner{height:320px}
}
</style>
</head>
<body>
 
<!-- NAV -->
<nav>
  <div class="nav-logo">Pace<span>Up</span></div>
  <div class="nav-links">
    <a href="#how">How it works</a>
    <a href="#stories">Stories</a>
    <a href="#faq">FAQ</a>
  </div>
  <a href="#signup" class="nav-cta">Join Free →</a>
</nav>
 
<!-- ═══════════════════════════ HERO ═══════════════════════════ -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-tag">30-Day Running Program</div>
    <h1>You don't need<br>to be a runner<br>to <em>start running.</em></h1>
    <p class="hero-sub">PaceUp takes complete beginners from their first hesitant jog to a confident 5K — with daily plans, a coach in your pocket, and a community that actually shows up.</p>
    <div class="hero-cta-group">
      <a href="#signup" class="btn-primary">Start Your 30 Days →</a>
      <button class="btn-ghost">See how it works</button>
    </div>
    <div class="hero-social-proof">
      <div class="avatar-stack">
        <div class="avatar av1">RK</div>
        <div class="avatar av2">MS</div>
        <div class="avatar av3">TP</div>
        <div class="avatar av4">AN</div>
      </div>
      <div class="social-text"><strong>1,200+ people</strong> started this month.<br>Most had never run before.</div>
    </div>
  </div>
 
  <div class="hero-right">
    <!-- SUNRISE RUNNER SVG -->
    <svg class="hero-bg-svg" viewBox="0 0 700 900" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
      <defs>
        <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#0C1824"/>
          <stop offset="40%" stop-color="#2D1F3D"/>
          <stop offset="72%" stop-color="#BF5E2A"/>
          <stop offset="100%" stop-color="#E48C52"/>
        </linearGradient>
        <radialGradient id="glow" cx="50%" cy="73%" r="40%">
          <stop offset="0%" stop-color="#FFCC55" stop-opacity="0.9"/>
          <stop offset="35%" stop-color="#E07020" stop-opacity="0.45"/>
          <stop offset="100%" stop-color="#BF5E2A" stop-opacity="0"/>
        </radialGradient>
        <linearGradient id="ground" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#1C1510"/>
          <stop offset="100%" stop-color="#0A0806"/>
        </linearGradient>
        <filter id="sf"><feGaussianBlur stdDeviation="3"/></filter>
        <filter id="sf2"><feGaussianBlur stdDeviation="6"/></filter>
      </defs>
      <rect width="700" height="900" fill="url(#sky)"/>
      <ellipse cx="350" cy="658" rx="260" ry="200" fill="url(#glow)"/>
      <!-- Sun -->
      <circle cx="350" cy="658" r="52" fill="#FFD060" opacity="0.95"/>
      <circle cx="350" cy="658" r="40" fill="#FFE899"/>
      <!-- Horizon glow line -->
      <rect x="0" y="650" width="700" height="6" fill="#E07020" opacity="0.7"/>
      <!-- Stars -->
      <g fill="white">
        <circle cx="70" cy="55" r="1.3" opacity="0.8"/><circle cx="155" cy="28" r="1" opacity="0.7"/>
        <circle cx="230" cy="75" r="1.5" opacity="0.75"/><circle cx="310" cy="18" r="0.9" opacity="0.6"/>
        <circle cx="415" cy="48" r="1.2" opacity="0.8"/><circle cx="510" cy="32" r="1.4" opacity="0.7"/>
        <circle cx="605" cy="65" r="1" opacity="0.75"/><circle cx="665" cy="105" r="1.1" opacity="0.65"/>
        <circle cx="48" cy="128" r="0.9" opacity="0.6"/><circle cx="575" cy="145" r="1.3" opacity="0.7"/>
        <circle cx="128" cy="195" r="0.8" opacity="0.55"/><circle cx="455" cy="115" r="1" opacity="0.65"/>
        <circle cx="690" cy="180" r="1.1" opacity="0.6"/><circle cx="22" cy="210" r="0.8" opacity="0.5"/>
      </g>
      <!-- Moon crescent -->
      <circle cx="120" cy="85" r="18" fill="#E8D8B0" opacity="0.7"/>
      <circle cx="128" cy="81" r="15" fill="#2D1F3D" opacity="0.95"/>
      <!-- City skyline left -->
      <g fill="#0C0A07" opacity="0.92">
        <rect x="10" y="585" width="22" height="70"/><rect x="38" y="562" width="16" height="93"/>
        <rect x="60" y="575" width="24" height="80"/><rect x="90" y="548" width="18" height="107"/>
        <rect x="114" y="565" width="20" height="90"/><rect x="140" y="555" width="14" height="100"/>
        <rect x="160" y="570" width="26" height="85"/>
        <!-- windows -->
        <g fill="#FFCC55" opacity="0.5">
          <rect x="14" y="595" width="4" height="4"/><rect x="20" y="595" width="4" height="4"/>
          <rect x="42" y="572" width="3" height="3"/><rect x="47" y="572" width="3" height="3"/>
          <rect x="95" y="558" width="4" height="4"/><rect x="102" y="558" width="4" height="4"/>
          <rect x="95" y="568" width="4" height="4"/><rect x="145" y="562" width="3" height="3"/>
        </g>
      </g>
      <!-- City skyline right -->
      <g fill="#0C0A07" opacity="0.92">
        <rect x="540" y="570" width="22" height="85"/><rect x="568" y="548" width="16" height="107"/>
        <rect x="590" y="560" width="24" height="95"/><rect x="620" y="542" width="18" height="113"/>
        <rect x="644" y="558" width="20" height="97"/><rect x="670" y="568" width="26" height="87"/>
        <g fill="#FFCC55" opacity="0.5">
          <rect x="544" y="580" width="4" height="4"/><rect x="550" y="580" width="4" height="4"/>
          <rect x="572" y="558" width="3" height="3"/><rect x="624" y="552" width="4" height="4"/>
          <rect x="631" y="552" width="4" height="4"/><rect x="648" y="565" width="3" height="3"/>
        </g>
      </g>
      <!-- Ground -->
      <rect x="0" y="655" width="700" height="245" fill="url(#ground)"/>
      <rect x="0" y="655" width="700" height="10" fill="#1C1510"/>
      <!-- Road surface -->
      <rect x="80" y="665" width="540" height="130" rx="4" fill="#161210"/>
      <!-- Road dashes -->
      <g fill="#3A3028" opacity="0.5">
        <rect x="130" y="726" width="70" height="7" rx="3.5"/>
        <rect x="260" y="726" width="70" height="7" rx="3.5"/>
        <rect x="390" y="726" width="70" height="7" rx="3.5"/>
        <rect x="520" y="726" width="70" height="7" rx="3.5"/>
      </g>
      <!-- Road edge lines -->
      <rect x="82" y="667" width="536" height="2" fill="#3A3028" opacity="0.6"/>
      <rect x="82" y="793" width="536" height="2" fill="#3A3028" opacity="0.6"/>
      <!-- Trees left -->
      <g fill="#080B06">
        <ellipse cx="52" cy="618" rx="42" ry="60"/><rect x="47" y="645" width="10" height="18"/>
        <ellipse cx="108" cy="606" rx="32" ry="50"/><rect x="104" y="638" width="8" height="22"/>
      </g>
      <!-- Trees right -->
      <g fill="#080B06">
        <ellipse cx="640" cy="612" rx="42" ry="58"/><rect x="635" y="640" width="10" height="18"/>
        <ellipse cx="688" cy="622" rx="30" ry="46"/><rect x="684" y="648" width="8" height="14"/>
      </g>
      <!-- RUNNER — dynamic mid-stride pose -->
      <g transform="translate(300,495)">
        <!-- Shadow -->
        <ellipse cx="68" cy="172" rx="58" ry="10" fill="#000" opacity="0.25" filter="url(#sf)"/>
        <!-- Body group -->
        <g fill="#080604">
          <!-- Head with cap brim -->
          <circle cx="68" cy="0" r="18"/>
          <!-- cap brim -->
          <rect x="52" y="-14" width="32" height="7" rx="3"/>
          <rect x="50" y="-9" width="10" height="5" rx="2"/>
          <!-- Torso leaning forward -->
          <path d="M58 16 Q60 60 55 88 L80 88 Q80 60 78 16 Z"/>
          <!-- Right arm punching forward -->
          <path d="M74 24 Q96 38 108 52" stroke="#080604" stroke-width="11" stroke-linecap="round" fill="none"/>
          <!-- Left arm swinging back -->
          <path d="M60 22 Q34 42 20 64" stroke="#080604" stroke-width="11" stroke-linecap="round" fill="none"/>
          <!-- Right leg kick back (airborne) -->
          <path d="M55 85 Q40 116 28 138 Q24 146 34 148 Q44 150 50 142 Q62 122 72 96" stroke="#080604" stroke-width="13" stroke-linecap="round" fill="none"/>
          <!-- Left leg driving forward and up -->
          <path d="M72 85 Q84 102 90 120 Q80 126 76 140 Q86 148 96 144 Q102 128 98 110 Q92 92 82 82" stroke="#080604" stroke-width="13" stroke-linecap="round" fill="none"/>
          <!-- Running shoe detail right -->
          <ellipse cx="35" cy="148" rx="14" ry="6" transform="rotate(-12,35,148)"/>
          <!-- Running shoe detail left -->
          <ellipse cx="88" cy="142" rx="14" ry="6" transform="rotate(8,88,142)"/>
        </g>
        <!-- Shirt highlight (lighter) -->
        <path d="M60 20 Q62 40 60 60 L68 60 Q70 40 70 20 Z" fill="#1A1510" opacity="0.4"/>
      </g>
      <!-- Motion lines -->
      <g stroke="#E07020" stroke-width="1.5" opacity="0.35" stroke-linecap="round">
        <line x1="240" y1="580" x2="200" y2="580"/>
        <line x1="235" y1="596" x2="185" y2="596"/>
        <line x1="242" y1="612" x2="205" y2="612"/>
      </g>
      <!-- Atmospheric haze -->
      <rect x="0" y="628" width="700" height="30" fill="#E07020" opacity="0.1"/>
      <!-- Vignette -->
      <rect width="700" height="900" fill="rgba(8,6,4,0.32)"/>
    </svg>
 
    <div class="hero-overlay-card">
      <div class="hero-card">
        <div class="progress-header">
          <span class="week-label">Week 2 of 4</span>
          <span class="streak-badge">🔥 9-day streak</span>
        </div>
        <div class="run-stat">
          <div class="stat-label">Today's run</div>
          <div class="stat-value">3.2 <span>km</span></div>
        </div>
        <div class="progress-bar-wrap"><div class="progress-bar-fill"></div></div>
        <div class="stat-label" style="margin-bottom:0.5rem">This week</div>
        <div class="run-days">
          <div class="day-dot done"></div><div class="day-dot done"></div>
          <div class="day-dot done"></div><div class="day-dot today"></div>
          <div class="day-dot"></div><div class="day-dot"></div><div class="day-dot"></div>
        </div>
        <div class="card-message">"You're running further than 80% of people who started with you. Keep going."</div>
      </div>
    </div>
  </div>
</section>
 
<!-- ═══════════════════════════ STATS STRIP ═══════════════════════════ -->
<div class="stats-strip">
  <div class="stat-item">
    <div class="stat-num">1,<span>200</span>+</div>
    <div class="stat-desc">Runners started this month</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">78<span>%</span></div>
    <div class="stat-desc">Complete all 30 days</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">12<span>min</span></div>
    <div class="stat-desc">Day 1 run duration</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">5<span>K</span></div>
    <div class="stat-desc">Your Day 30 finish line</div>
  </div>
</div>
 
<!-- ═══════════════════════════ PROBLEM ═══════════════════════════ -->
<div class="problem-section">
  <div class="section-tag">The honest truth</div>
  <h2>Most people quit on<br><em>Day 3.</em> We designed for that.</h2>
  <p class="section-sub">We know what goes through your head before every run. We built PaceUp specifically around those moments.</p>
  <div class="doubts-grid">
    <div class="doubt-card">
      <p class="doubt-text">I've tried before and always give up after a week.</p>
      <p class="doubt-answer">→ Our plan accounts for this. Shorter runs, structured rest, and daily nudges make quitting harder than continuing.</p>
    </div>
    <div class="doubt-card">
      <p class="doubt-text">I'm too slow. I'll look ridiculous out there.</p>
      <p class="doubt-answer">→ Everyone in PaceUp started the same way. The group doesn't care about your pace — only your consistency.</p>
    </div>
    <div class="doubt-card">
      <p class="doubt-text">I don't have time. My mornings are already packed.</p>
      <p class="doubt-answer">→ Day 1 is 12 minutes. That's it. Runs grow as you do — never faster than you're ready for.</p>
    </div>
    <div class="doubt-card">
      <p class="doubt-text">What if I get injured? I have bad knees.</p>
      <p class="doubt-answer">→ Every plan includes warm-up, cooldown, and rest days — plus access to our injury prevention Q&As.</p>
    </div>
  </div>
</div>
 
<!-- ═══════════════════════════ HOW IT WORKS ═══════════════════════════ -->
<div class="how-section" id="how">
  <div class="section-tag">How it works</div>
  <h2>Simple by design.<br>Effective by <em>experience.</em></h2>
  <p class="section-sub">No jargon. No complicated schedules. Just a clear path from Day 1 to Day 30.</p>
  <div class="steps-visual-grid">
 
    <!-- STEP 1 — Sign up scene -->
    <div class="step-card">
      <svg class="step-scene" viewBox="0 0 400 180" xmlns="http://www.w3.org/2000/svg">
        <rect width="400" height="180" fill="#F0EBE3"/>
        <!-- Phone mockup -->
        <rect x="148" y="18" width="104" height="148" rx="14" fill="#1A1814"/>
        <rect x="152" y="26" width="96" height="132" rx="10" fill="#F7F3EE"/>
        <!-- Notch -->
        <rect x="182" y="26" width="36" height="8" rx="4" fill="#1A1814"/>
        <!-- Screen content -->
        <text x="200" y="62" text-anchor="middle" font-family="serif" font-size="11" fill="#1A1814" font-style="italic">PaceUp</text>
        <rect x="164" y="70" width="72" height="6" rx="3" fill="#C9BFB0"/>
        <rect x="170" y="82" width="60" height="6" rx="3" fill="#C9BFB0"/>
        <!-- Questions -->
        <rect x="162" y="96" width="76" height="18" rx="4" fill="#E8E0D4"/>
        <text x="200" y="109" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#7A7570">Fitness level?</text>
        <rect x="162" y="120" width="76" height="18" rx="4" fill="#C74B2A"/>
        <text x="200" y="133" text-anchor="middle" font-family="sans-serif" font-size="8" fill="white" font-weight="600">Get My Plan →</text>
        <!-- Decorative dots -->
        <circle cx="60" cy="60" r="28" fill="#E8A090" opacity="0.4"/>
        <circle cx="340" cy="120" r="22" fill="#8A9278" opacity="0.3"/>
        <circle cx="310" cy="45" r="14" fill="#C74B2A" opacity="0.2"/>
      </svg>
      <div class="step-body">
        <div class="step-num">01</div>
        <div class="step-title">Sign up & get your plan</div>
        <p class="step-desc">Answer 4 quick questions. We match you with a personalised 30-day schedule that starts at your actual fitness level.</p>
      </div>
    </div>
 
    <!-- STEP 2 — Group chat scene -->
    <div class="step-card">
      <svg class="step-scene" viewBox="0 0 400 180" xmlns="http://www.w3.org/2000/svg">
        <rect width="400" height="180" fill="#EDF0E8"/>
        <!-- Chat bubbles -->
        <rect x="40" y="25" width="180" height="36" rx="10" fill="#4A5240"/>
        <polygon points="50,61 40,72 62,61" fill="#4A5240"/>
        <text x="130" y="48" text-anchor="middle" font-family="sans-serif" font-size="9" fill="white">Just finished Day 8! 🎉</text>
        <rect x="180" y="72" width="180" height="36" rx="10" fill="#C74B2A"/>
        <polygon points="350,108 360,118 338,108" fill="#C74B2A"/>
        <text x="270" y="95" text-anchor="middle" font-family="sans-serif" font-size="9" fill="white">Same!! Group run Sunday?</text>
        <rect x="40" y="118" width="160" height="36" rx="10" fill="#4A5240"/>
        <polygon points="50,154 40,165 62,154" fill="#4A5240"/>
        <text x="120" y="141" text-anchor="middle" font-family="sans-serif" font-size="9" fill="white">YES! 6am at the park 🏃</text>
        <!-- Avatars -->
        <circle cx="22" cy="43" r="13" fill="#8A6A4A"/>
        <text x="22" y="47" text-anchor="middle" font-family="sans-serif" font-size="8" fill="white" font-weight="600">MS</text>
        <circle cx="378" cy="90" r="13" fill="#4A6A7A"/>
        <text x="378" y="94" text-anchor="middle" font-family="sans-serif" font-size="8" fill="white" font-weight="600">TP</text>
        <circle cx="22" cy="136" r="13" fill="#7A4A6A"/>
        <text x="22" y="140" text-anchor="middle" font-family="sans-serif" font-size="8" fill="white" font-weight="600">AN</text>
      </svg>
      <div class="step-body">
        <div class="step-num">02</div>
        <div class="step-title">Run with your group</div>
        <p class="step-desc">You're placed in a small batch of 15–20 runners at similar levels. Everyone starts together, checks in daily, and celebrates milestones.</p>
      </div>
    </div>
 
    <!-- STEP 3 — Progress tracking scene -->
    <div class="step-card">
      <svg class="step-scene" viewBox="0 0 400 180" xmlns="http://www.w3.org/2000/svg">
        <rect width="400" height="180" fill="#F7F3EE"/>
        <!-- Chart area -->
        <rect x="40" y="20" width="320" height="110" rx="10" fill="#FEFCFA" stroke="#E8E0D4" stroke-width="1"/>
        <!-- Y axis labels -->
        <text x="58" y="38" font-family="sans-serif" font-size="8" fill="#C9BFB0">5km</text>
        <text x="58" y="68" font-family="sans-serif" font-size="8" fill="#C9BFB0">3km</text>
        <text x="58" y="98" font-family="sans-serif" font-size="8" fill="#C9BFB0">1km</text>
        <!-- Grid lines -->
        <line x1="80" y1="30" x2="355" y2="30" stroke="#E8E0D4" stroke-width="0.5"/>
        <line x1="80" y1="60" x2="355" y2="60" stroke="#E8E0D4" stroke-width="0.5"/>
        <line x1="80" y1="90" x2="355" y2="90" stroke="#E8E0D4" stroke-width="0.5"/>
        <!-- Progress line -->
        <polyline points="85,108 120,100 155,94 190,85 225,78 260,68 295,58 330,46 355,38"
          stroke="#C74B2A" stroke-width="2.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
        <!-- Area fill -->
        <polygon points="85,108 120,100 155,94 190,85 225,78 260,68 295,58 330,46 355,38 355,120 85,120"
          fill="#C74B2A" opacity="0.1"/>
        <!-- Data points -->
        <circle cx="85" cy="108" r="4" fill="#C74B2A"/><circle cx="155" cy="94" r="4" fill="#C74B2A"/>
        <circle cx="225" cy="78" r="4" fill="#C74B2A"/><circle cx="295" cy="58" r="4" fill="#C74B2A"/>
        <circle cx="355" cy="38" r="5" fill="#C74B2A" stroke="white" stroke-width="2"/>
        <!-- Week labels -->
        <text x="85" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#C9BFB0">W1</text>
        <text x="155" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#C9BFB0">W2</text>
        <text x="225" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#C9BFB0">W3</text>
        <text x="295" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#C9BFB0">W4</text>
        <text x="355" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#C74B2A" font-weight="600">5K!</text>
        <!-- Badge -->
        <rect x="290" y="155" width="72" height="18" rx="9" fill="#4A5240"/>
        <text x="326" y="167" text-anchor="middle" font-family="sans-serif" font-size="8" fill="white" font-weight="600">+0.4km this week</text>
      </svg>
      <div class="step-body">
        <div class="step-num">03</div>
        <div class="step-title">Track and adjust</div>
        <p class="step-desc">Log your run in 10 seconds. Your coach reviews progress weekly and tweaks your plan if needed. No one falls behind alone.</p>
      </div>
    </div>
 
    <!-- STEP 4 — Finish line scene -->
    <div class="step-card">
      <svg class="step-scene" viewBox="0 0 400 180" xmlns="http://www.w3.org/2000/svg">
        <rect width="400" height="180" fill="#1A1814"/>
        <!-- Park path -->
        <ellipse cx="200" cy="160" rx="180" ry="40" fill="#2A2218"/>
        <!-- Finish banner poles -->
        <rect x="120" y="30" width="6" height="110" fill="#8A9278"/>
        <rect x="274" y="30" width="6" height="110" fill="#8A9278"/>
        <!-- Banner -->
        <rect x="120" y="30" width="160" height="32" fill="#C74B2A"/>
        <text x="200" y="51" text-anchor="middle" font-family="serif" font-size="13" fill="white" font-weight="600" font-style="italic">FINISH</text>
        <!-- Checkered flag pattern -->
        <g opacity="0.3">
          <rect x="120" y="30" width="16" height="8" fill="white"/><rect x="136" y="38" width="16" height="8" fill="white"/>
          <rect x="152" y="30" width="16" height="8" fill="white"/><rect x="168" y="38" width="16" height="8" fill="white"/>
          <rect x="184" y="30" width="16" height="8" fill="white"/><rect x="200" y="38" width="16" height="8" fill="white"/>
          <rect x="216" y="30" width="16" height="8" fill="white"/><rect x="232" y="38" width="16" height="8" fill="white"/>
          <rect x="248" y="30" width="16" height="8" fill="white"/><rect x="264" y="38" width="16" height="8" fill="white"/>
        </g>
        <!-- Tape ribbon -->
        <line x1="120" y1="95" x2="280" y2="95" stroke="#FFCC55" stroke-width="3" opacity="0.8"/>
        <!-- Running figure breaking tape -->
        <g fill="#E8D0A8" transform="translate(172,52)">
          <circle cx="28" cy="4" r="9"/>
          <path d="M22 12 Q24 32 20 48 L34 48 Q34 32 34 12 Z"/>
          <path d="M23 18 Q10 28 4 40" stroke="#E8D0A8" stroke-width="6" stroke-linecap="round" fill="none"/>
          <path d="M33 16 Q44 24 50 34" stroke="#E8D0A8" stroke-width="6" stroke-linecap="round" fill="none"/>
          <path d="M22 46 Q14 62 8 74" stroke="#E8D0A8" stroke-width="7" stroke-linecap="round" fill="none"/>
          <path d="M34 46 Q40 58 44 70 Q36 76 38 84 Q46 86 52 80 Q54 68 48 56 Q44 46 38 44" stroke="#E8D0A8" stroke-width="7" stroke-linecap="round" fill="none"/>
        </g>
        <!-- Confetti particles -->
        <g opacity="0.85">
          <rect x="85" y="50" width="6" height="6" rx="1" fill="#FFCC55" transform="rotate(30,88,53)"/>
          <rect x="105" y="35" width="5" height="5" rx="1" fill="#8A9278" transform="rotate(-20,107,37)"/>
          <rect x="295" y="45" width="6" height="6" rx="1" fill="#E8A090" transform="rotate(45,298,48)"/>
          <rect x="315" y="60" width="5" height="5" rx="1" fill="#FFCC55" transform="rotate(-35,317,62)"/>
          <circle cx="92" cy="72" r="3" fill="#C74B2A"/>
          <circle cx="308" cy="78" r="3" fill="#8A9278"/>
          <rect x="72" y="88" width="5" height="5" rx="1" fill="#FFCC55" transform="rotate(15,74,90)"/>
          <rect x="320" y="90" width="5" height="5" rx="1" fill="#E8A090" transform="rotate(-40,322,92)"/>
        </g>
        <!-- Day 30 badge -->
        <circle cx="330" cy="148" r="22" fill="#C74B2A"/>
        <text x="330" y="144" text-anchor="middle" font-family="serif" font-size="9" fill="white" font-style="italic">Day</text>
        <text x="330" y="158" text-anchor="middle" font-family="sans-serif" font-size="13" fill="white" font-weight="600">30</text>
      </svg>
      <div class="step-body">
        <div class="step-num">04</div>
        <div class="step-title">Cross the finish line</div>
        <p class="step-desc">Day 30 is your 5K. Run it wherever you are — in your neighbourhood, a park, or with your group. You'll have earned it.</p>
      </div>
    </div>
 
  </div>
</div>
 
<!-- ═══════════════════════════ WHAT YOU GET ═══════════════════════════ -->
<div class="what-section">
  <div class="section-tag">What's included</div>
  <h2>Everything you need.<br><em>Nothing you don't.</em></h2>
  <p class="section-sub">One clear program. No upsells, no hidden extras.</p>
  <div class="features-list">
    <div class="feature-item">
      <div class="feature-icon-wrap">📋</div>
      <div><div class="feature-title">Personalised 30-day plan</div><p class="feature-desc">A schedule built around your current fitness, available time, and goals. Adjusts as you progress.</p></div>
    </div>
    <div class="feature-item">
      <div class="feature-icon-wrap">👥</div>
      <div><div class="feature-title">Your accountability group</div><p class="feature-desc">15–20 people at your level. A private space to share, struggle, and celebrate without judgment.</p></div>
    </div>
    <div class="feature-item">
      <div class="feature-icon-wrap">🎙️</div>
      <div><div class="feature-title">Daily audio coaching</div><p class="feature-desc">A short coach voice note before each run. Keeps you going on the days you'd rather stay home.</p></div>
    </div>
    <div class="feature-item">
      <div class="feature-icon-wrap">📊</div>
      <div><div class="feature-title">Weekly progress check-ins</div><p class="feature-desc">A real coach reviews your week and gives you a personalised nudge — not a generic email.</p></div>
    </div>
    <div class="feature-item">
      <div class="feature-icon-wrap">🎯</div>
      <div><div class="feature-title">Injury prevention guides</div><p class="feature-desc">Warm-up routines, form tips, and rest-day practices built in from day one — not an afterthought.</p></div>
    </div>
    <div class="feature-item">
      <div class="feature-icon-wrap">🏅</div>
      <div><div class="feature-title">Day 30 5K finish</div><p class="feature-desc">Your program ends with a real goal. Run your first 5K — solo or with your group — and get your badge.</p></div>
    </div>
  </div>
</div>
 
<!-- ═══════════════════════════ COMMUNITY BANNER ═══════════════════════════ -->
<div class="community-banner">
  <svg class="community-svg" viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
    <defs>
      <linearGradient id="commGrad" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#2A3020"/>
        <stop offset="50%" stop-color="#3A4232"/>
        <stop offset="100%" stop-color="#2A3020"/>
      </linearGradient>
      <radialGradient id="commGlow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#C74B2A" stop-opacity="0.2"/>
        <stop offset="100%" stop-color="#2A3020" stop-opacity="0"/>
      </radialGradient>
    </defs>
    <rect width="1200" height="420" fill="url(#commGrad)"/>
    <ellipse cx="600" cy="210" rx="400" ry="240" fill="url(#commGlow)"/>
    <!-- Multiple runners in a group -->
    <!-- Runner 1 -->
    <g transform="translate(230,130)" fill="#4A5240" opacity="0.85">
      <circle cx="20" cy="0" r="13"/><path d="M14 10 Q15 35 12 55 L26 55 Q26 35 26 10 Z"/>
      <path d="M15 18 Q4 30 0 44" stroke="#4A5240" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M25 16 Q34 26 38 38" stroke="#4A5240" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M14 53 Q8 70 4 84" stroke="#4A5240" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M26 53 Q30 66 32 78 Q26 82 28 90 Q34 92 38 87 Q40 75 36 63 Q32 53 28 50" stroke="#4A5240" stroke-width="9" stroke-linecap="round" fill="none"/>
    </g>
    <!-- Runner 2 (taller) -->
    <g transform="translate(300,115)" fill="#5A6450" opacity="0.9">
      <circle cx="22" cy="0" r="15"/><path d="M16 12 Q17 40 14 62 L30 62 Q30 40 28 12 Z"/>
      <path d="M17 20 Q4 35 -2 52" stroke="#5A6450" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M27 18 Q38 30 44 44" stroke="#5A6450" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M16 60 Q8 80 2 98" stroke="#5A6450" stroke-width="10" stroke-linecap="round" fill="none"/>
      <path d="M28 60 Q34 76 36 90 Q28 95 30 105 Q38 108 44 101 Q46 86 40 70 Q36 58 30 56" stroke="#5A6450" stroke-width="10" stroke-linecap="round" fill="none"/>
    </g>
    <!-- Runner 3 (shorter, leading) -->
    <g transform="translate(370,125)" fill="#6A7460" opacity="0.95">
      <circle cx="18" cy="0" r="12"/><path d="M12 9 Q14 32 10 50 L24 50 Q24 32 24 9 Z"/>
      <path d="M13 16 Q2 26 -3 38" stroke="#6A7460" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M23 14 Q32 22 36 34" stroke="#6A7460" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M12 48 Q5 64 0 78" stroke="#6A7460" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M24 48 Q28 62 30 74 Q24 78 26 86 Q32 88 37 83 Q39 70 34 57 Q30 48 25 45" stroke="#6A7460" stroke-width="9" stroke-linecap="round" fill="none"/>
    </g>
    <!-- Runner 4 -->
    <g transform="translate(440,132)" fill="#4A5240" opacity="0.8">
      <circle cx="20" cy="0" r="13"/><path d="M14 10 Q15 35 12 55 L26 55 Q26 35 26 10 Z"/>
      <path d="M15 18 Q4 30 0 44" stroke="#4A5240" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M25 16 Q34 26 38 38" stroke="#4A5240" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M14 53 Q8 70 4 84" stroke="#4A5240" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M26 53 Q30 66 32 78 Q26 82 28 90 Q34 92 38 87 Q40 75 36 63 Q32 53 28 50" stroke="#4A5240" stroke-width="9" stroke-linecap="round" fill="none"/>
    </g>
    <!-- Runner 5 far right -->
    <g transform="translate(510,120)" fill="#5A6450" opacity="0.85">
      <circle cx="22" cy="0" r="14"/><path d="M16 11 Q17 38 14 59 L30 59 Q30 38 28 11 Z"/>
      <path d="M17 19 Q5 32 0 48" stroke="#5A6450" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M27 17 Q38 28 42 42" stroke="#5A6450" stroke-width="8" stroke-linecap="round" fill="none"/>
      <path d="M16 57 Q9 76 3 92" stroke="#5A6450" stroke-width="9" stroke-linecap="round" fill="none"/>
      <path d="M28 57 Q33 72 35 85 Q28 90 30 99 Q37 102 43 96 Q45 82 39 67 Q35 56 29 53" stroke="#5A6450" stroke-width="9" stroke-linecap="round" fill="none"/>
    </g>
    <!-- Ground -->
    <rect x="0" y="285" width="1200" height="135" fill="#1C2014"/>
    <!-- Park trees -->
    <g fill="#1C2414">
      <ellipse cx="100" cy="270" rx="55" ry="75"/><rect x="94" y="300" width="12" height="25"/>
      <ellipse cx="1100" cy="265" rx="55" ry="75"/><rect x="1094" y="295" width="12" height="25"/>
      <ellipse cx="160" cy="282" rx="38" ry="55"/><rect x="156" y="308" width="8" height="18"/>
      <ellipse cx="1040" cy="278" rx="38" ry="55"/><rect x="1036" y="302" width="8" height="18"/>
    </g>
    <!-- Path -->
    <ellipse cx="600" cy="310" rx="320" ry="30" fill="#242C1C" opacity="0.6"/>
    <!-- Vignette sides -->
    <rect width="200" height="420" fill="url(#commGrad)" opacity="0.7"/>
    <rect x="1000" width="200" height="420" fill="url(#commGrad)" opacity="0.7"/>
    <!-- Overall overlay -->
    <rect width="1200" height="420" fill="rgba(30,36,20,0.45)"/>
  </svg>
  <div class="community-overlay">
    <div class="section-tag" style="color:#8A9278;justify-content:center;display:flex">Your people are already here</div>
    <h2>Running is better<br>when you do it <em>together.</em></h2>
    <p>Every PaceUp cohort runs as a group. Real check-ins. Real people. Real accountability.</p>
  </div>
</div>
 
<!-- ═══════════════════════════ PHOTO MOSAIC ═══════════════════════════ -->
<div class="mosaic-section" id="stories">
  <div class="section-tag">From the community</div>
  <h2>Real runs. Real <em>moments.</em></h2>
  <div class="mosaic-grid">
 
    <!-- Large cell — early morning park run -->
    <div class="mosaic-cell" style="grid-row:1/3">
      <svg viewBox="0 0 380 460" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:100%">
        <defs>
          <linearGradient id="pk1" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#1A2E1A"/>
            <stop offset="60%" stop-color="#2A4A2A"/>
            <stop offset="100%" stop-color="#1A2014"/>
          </linearGradient>
        </defs>
        <rect width="380" height="460" fill="url(#pk1)"/>
        <!-- Sky through trees -->
        <rect width="380" height="200" fill="#E8C870" opacity="0.15"/>
        <rect width="380" height="140" fill="#C87030" opacity="0.1"/>
        <!-- Dense tree canopy -->
        <g fill="#0C1A0C">
          <ellipse cx="40" cy="80" rx="55" ry="90"/>
          <ellipse cx="100" cy="60" rx="60" ry="80"/>
          <ellipse cx="170" cy="50" rx="55" ry="85"/>
          <ellipse cx="240" cy="65" rx="60" ry="80"/>
          <ellipse cx="320" cy="75" rx="55" ry="90"/>
          <ellipse cx="380" cy="85" rx="45" ry="75"/>
        </g>
        <!-- Tree trunks -->
        <g fill="#1A2A14">
          <rect x="28" y="145" width="24" height="200"/><rect x="85" y="128" width="22" height="220"/>
          <rect x="155" y="120" width="22" height="225"/><rect x="222" y="135" width="20" height="210"/>
          <rect x="295" y="140" width="24" height="205"/>
        </g>
        <!-- Dappled light -->
        <g fill="#FFEE88" opacity="0.12">
          <ellipse cx="120" cy="200" rx="30" ry="60" transform="rotate(-15,120,200)"/>
          <ellipse cx="220" cy="180" rx="25" ry="50" transform="rotate(10,220,180)"/>
          <ellipse cx="320" cy="220" rx="20" ry="40" transform="rotate(-5,320,220)"/>
        </g>
        <!-- Path -->
        <path d="M100 460 Q150 360 190 300 Q220 250 200 200" stroke="#3A4A30" stroke-width="60" fill="none" opacity="0.7"/>
        <path d="M100 460 Q150 360 190 300 Q220 250 200 200" stroke="#4A5A3A" stroke-width="40" fill="none" opacity="0.5"/>
        <!-- Runner on path -->
        <g fill="#E8D8B0" transform="translate(175,280)">
          <circle cx="12" cy="-8" r="10"/>
          <path d="M8 2 Q9 22 6 36 L18 36 Q18 22 16 2 Z"/>
          <path d="M9 10 Q2 20 -4 30" stroke="#E8D8B0" stroke-width="7" stroke-linecap="round" fill="none"/>
          <path d="M15 8 Q22 16 26 26" stroke="#E8D8B0" stroke-width="7" stroke-linecap="round" fill="none"/>
          <path d="M8 34 Q2 48 -2 60" stroke="#E8D8B0" stroke-width="8" stroke-linecap="round" fill="none"/>
          <path d="M16 34 Q20 46 22 56 Q16 60 18 68 Q24 70 28 65 Q30 54 25 42 Q21 34 17 32" stroke="#E8D8B0" stroke-width="8" stroke-linecap="round" fill="none"/>
        </g>
        <!-- Ground mist -->
        <rect x="0" y="380" width="380" height="80" fill="#1A2A14" opacity="0.6"/>
        <!-- Caption -->
        <rect x="0" y="390" width="380" height="70" fill="rgba(0,0,0,0.5)"/>
        <text x="20" y="418" font-family="serif" font-size="13" fill="white" font-style="italic">"5:58am. Day 14.</text>
        <text x="20" y="436" font-family="sans-serif" font-size="10" fill="rgba(255,255,255,0.7)">Never thought I'd say I love mornings."</text>
        <text x="20" y="452" font-family="sans-serif" font-size="9" fill="#8A9278">— Aditya N., Mumbai</text>
      </svg>
    </div>
 
    <!-- Cell 2 — finish badge -->
    <div class="mosaic-cell">
      <svg viewBox="0 0 280 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:100%">
        <rect width="280" height="220" fill="#2A1810"/>
        <!-- Medal -->
        <circle cx="140" cy="95" r="65" fill="#8A6A20" opacity="0.3"/>
        <circle cx="140" cy="95" r="55" fill="#C8901C" opacity="0.5"/>
        <circle cx="140" cy="95" r="48" fill="#E8A820"/>
        <circle cx="140" cy="95" r="42" fill="#FFD050"/>
        <!-- Medal detail -->
        <text x="140" y="85" text-anchor="middle" font-family="serif" font-size="11" fill="#8A5A10" font-style="italic">Day</text>
        <text x="140" y="110" text-anchor="middle" font-family="sans-serif" font-size="26" fill="#8A5A10" font-weight="700">30</text>
        <!-- Ribbon -->
        <rect x="118" y="30" width="44" height="50" rx="4" fill="#C74B2A"/>
        <polygon points="118,80 140,68 162,80 140,95" fill="#A33D22"/>
        <line x1="118" y1="42" x2="162" y2="42" stroke="#A33D22" stroke-width="1"/>
        <line x1="118" y1="54" x2="162" y2="54" stroke="#A33D22" stroke-width="1"/>
        <line x1="118" y1="66" x2="162" y2="66" stroke="#A33D22" stroke-width="1"/>
        <!-- Text -->
        <rect x="0" y="162" width="280" height="58" fill="rgba(0,0,0,0.6)"/>
        <text x="140" y="184" text-anchor="middle" font-family="serif" font-size="12" fill="white" font-style="italic">"Finished my first 5K."</text>
        <text x="140" y="202" text-anchor="middle" font-family="sans-serif" font-size="9" fill="rgba(255,255,255,0.6)">Tanvi P. · Day 30 badge unlocked</text>
      </svg>
    </div>
 
    <!-- Cell 3 — group high five -->
    <div class="mosaic-cell">
      <svg viewBox="0 0 280 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:100%">
        <rect width="280" height="220" fill="#1A1814"/>
        <!-- Warm tone background -->
        <rect width="280" height="220" fill="#E87020" opacity="0.15"/>
        <!-- Three people celebrating -->
        <g transform="translate(50,50)">
          <circle cx="20" cy="0" r="16" fill="#8A6A4A"/>
          <path d="M12 14 Q14 44 10 64 L28 64 Q28 44 28 14 Z" fill="#8A6A4A"/>
          <!-- Arms raised -->
          <path d="M13 20 Q-4 8 -10 -8" stroke="#8A6A4A" stroke-width="10" stroke-linecap="round" fill="none"/>
          <path d="M27 18 Q42 6 48 -10" stroke="#8A6A4A" stroke-width="10" stroke-linecap="round" fill="none"/>
          <path d="M12 62 Q4 82 0 100" stroke="#8A6A4A" stroke-width="11" stroke-linecap="round" fill="none"/>
          <path d="M28 62 Q36 82 40 100" stroke="#8A6A4A" stroke-width="11" stroke-linecap="round" fill="none"/>
        </g>
        <g transform="translate(118,42)">
          <circle cx="22" cy="0" r="18" fill="#4A6A7A"/>
          <path d="M14 16 Q16 48 12 70 L32 70 Q32 48 30 16 Z" fill="#4A6A7A"/>
          <path d="M15 22 Q-2 10 -8 -6" stroke="#4A6A7A" stroke-width="11" stroke-linecap="round" fill="none"/>
          <path d="M29 20 Q46 8 52 -8" stroke="#4A6A7A" stroke-width="11" stroke-linecap="round" fill="none"/>
          <path d="M14 68 Q6 90 2 110" stroke="#4A6A7A" stroke-width="12" stroke-linecap="round" fill="none"/>
          <path d="M30 68 Q38 90 42 110" stroke="#4A6A7A" stroke-width="12" stroke-linecap="round" fill="none"/>
        </g>
        <g transform="translate(188,50)">
          <circle cx="18" cy="0" r="14" fill="#7A4A6A"/>
          <path d="M12 12 Q14 38 10 56 L26 56 Q26 38 24 12 Z" fill="#7A4A6A"/>
          <path d="M13 18 Q2 8 -4 -6" stroke="#7A4A6A" stroke-width="9" stroke-linecap="round" fill="none"/>
          <path d="M23 16 Q36 6 40 -8" stroke="#7A4A6A" stroke-width="9" stroke-linecap="round" fill="none"/>
          <path d="M12 54 Q5 72 1 88" stroke="#7A4A6A" stroke-width="10" stroke-linecap="round" fill="none"/>
          <path d="M24 54 Q30 72 34 88" stroke="#7A4A6A" stroke-width="10" stroke-linecap="round" fill="none"/>
        </g>
        <!-- Confetti -->
        <g opacity="0.9">
          <rect x="40" y="20" width="8" height="8" rx="1" fill="#FFCC55" transform="rotate(30,44,24)"/>
          <rect x="220" y="25" width="7" height="7" rx="1" fill="#E8A090" transform="rotate(-20,223,28)"/>
          <rect x="130" y="10" width="6" height="6" rx="1" fill="#8A9278" transform="rotate(45,133,13)"/>
          <circle cx="55" cy="45" r="4" fill="#C74B2A"/>
          <circle cx="235" cy="50" r="4" fill="#8A9278"/>
          <rect x="90" y="15" width="7" height="7" rx="1" fill="#FFCC55" transform="rotate(15,93,18)"/>
        </g>
        <rect x="0" y="165" width="280" height="55" fill="rgba(0,0,0,0.6)"/>
        <text x="140" y="185" text-anchor="middle" font-family="serif" font-size="11" fill="white" font-style="italic">"We all cried at the finish."</text>
        <text x="140" y="204" text-anchor="middle" font-family="sans-serif" font-size="9" fill="rgba(255,255,255,0.6)">Bangalore cohort · Week 4</text>
      </svg>
    </div>
 
    <!-- Cell 4 — morning stats phone -->
    <div class="mosaic-cell">
      <svg viewBox="0 0 280 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:100%">
        <rect width="280" height="220" fill="#0C1824"/>
        <!-- Stars -->
        <circle cx="30" cy="25" r="1" fill="white" opacity="0.6"/>
        <circle cx="80" cy="15" r="1.2" fill="white" opacity="0.7"/>
        <circle cx="200" cy="20" r="1" fill="white" opacity="0.5"/>
        <circle cx="250" cy="35" r="1.3" fill="white" opacity="0.65"/>
        <circle cx="140" cy="10" r="0.9" fill="white" opacity="0.6"/>
        <!-- Moon -->
        <circle cx="230" cy="50" r="20" fill="#E8D8A0" opacity="0.8"/>
        <circle cx="238" cy="46" r="17" fill="#0C1824"/>
        <!-- Phone on road -->
        <rect x="95" y="80" width="90" height="118" rx="10" fill="#1A1814"/>
        <rect x="99" y="88" width="82" height="102" rx="7" fill="#0C1210"/>
        <!-- Notch -->
        <rect x="124" y="88" width="32" height="6" rx="3" fill="#1A1814"/>
        <!-- PaceUp logo on screen -->
        <text x="140" y="108" text-anchor="middle" font-family="serif" font-size="10" fill="#E8A090" font-style="italic">PaceUp</text>
        <!-- Stats on screen -->
        <text x="140" y="126" text-anchor="middle" font-family="sans-serif" font-size="22" fill="white" font-weight="600">3.8</text>
        <text x="140" y="138" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#8A9278">km today</text>
        <!-- Mini bar chart -->
        <g transform="translate(104,148)">
          <rect x="0" y="20" width="10" height="15" rx="2" fill="#4A5240"/>
          <rect x="14" y="12" width="10" height="23" rx="2" fill="#4A5240"/>
          <rect x="28" y="6" width="10" height="29" rx="2" fill="#4A5240"/>
          <rect x="42" y="0" width="10" height="35" rx="2" fill="#C74B2A"/>
          <rect x="56" y="8" width="10" height="27" rx="2" fill="#4A5240"/>
        </g>
        <!-- Glow on ground from screen -->
        <ellipse cx="140" cy="200" rx="50" ry="12" fill="#C74B2A" opacity="0.15"/>
        <!-- Ground -->
        <rect x="0" y="190" width="280" height="30" fill="#0A0806"/>
        <rect x="0" y="165" width="280" height="28" fill="rgba(10,8,6,0.6)"/>
        <text x="140" y="184" text-anchor="middle" font-family="sans-serif" font-size="9" fill="rgba(255,255,255,0.5)">6:02am · Day 22 logged</text>
      </svg>
    </div>
 
  </div>
</div>
 
<!-- ═══════════════════════════ TESTIMONIALS ═══════════════════════════ -->
<div class="testi-section">
  <div class="section-tag">What they're saying</div>
  <h2>They said they'd <em>never</em> be<br>a runner. Then Day 30 happened.</h2>
  <div class="testimonials-grid">
    <div class="testimonial">
      <div class="stars">★★★★★</div>
      <p class="testi-text">"I downloaded it on a whim after years of telling myself I was 'not a running person.' By Day 12 I was looking forward to my morning runs. I don't know who I am anymore."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:#4A5240">RK</div>
        <div><div class="testi-name">Riya K.</div><div class="testi-detail">Delhi · Completed Day 30</div></div>
      </div>
    </div>
    <div class="testimonial">
      <div class="stars">★★★★★</div>
      <p class="testi-text">"The group accountability is what got me. I didn't want to be the only one who logged a zero. Ran my first 5K on Day 30. Cried at the end. No regrets."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:#8A6A4A">MS</div>
        <div><div class="testi-name">Manav S.</div><div class="testi-detail">Pune · 5K in 34 mins</div></div>
      </div>
    </div>
    <div class="testimonial">
      <div class="stars">★★★★★</div>
      <p class="testi-text">"I have bad knees and was terrified of getting hurt. The warm-up guides and rest days are genuinely thoughtful. Made it to Day 30 with zero injuries."</p>
      <div class="testi-author">
        <div class="testi-avatar" style="background:#4A6A7A">TP</div>
        <div><div class="testi-name">Tanvi P.</div><div class="testi-detail">Bangalore · Started from scratch</div></div>
      </div>
    </div>
  </div>
</div>
 
<!-- ═══════════════════════════ FAQ ═══════════════════════════ -->
<div class="faq-section" id="faq">
  <div class="section-tag">Quick answers</div>
  <h2>Before you ask,<br>here's what you <em>need to know.</em></h2>
  <div class="faq-list">
    <div class="faq-item">
      <div class="faq-q">Is this really free to join?</div>
      <p class="faq-a">The first 30-day program is completely free. No credit card needed. After Day 30, there's an optional paid plan if you want to continue — but you'll know exactly what you're getting before you decide.</p>
    </div>
    <div class="faq-item">
      <div class="faq-q">I've never run before. Is this actually for me?</div>
      <p class="faq-a">Specifically yes. Day 1 starts at 12 minutes of walk/run intervals. The program is designed so that someone with zero running background can follow along without feeling overwhelmed or out of place.</p>
    </div>
    <div class="faq-item">
      <div class="faq-q">How much time does it take daily?</div>
      <p class="faq-a">Runs start at 12–15 minutes and build up to 35–40 minutes by Week 4. Three to four days a week — never every single day.</p>
    </div>
    <div class="faq-item">
      <div class="faq-q">What if I miss a day?</div>
      <p class="faq-a">Life happens. If you miss a session, you pick up where you left off. The group and your coach will check in, but there's no penalty, no shame, no starting over.</p>
    </div>
    <div class="faq-item">
      <div class="faq-q">Do I need any equipment?</div>
      <p class="faq-a">A decent pair of running shoes and your phone. That's it. No gym, no tracker, no gear required.</p>
    </div>
  </div>
</div>
 
<!-- ═══════════════════════════ FINAL CTA ═══════════════════════════ -->
<div class="cta-section" id="signup">
  <!-- Night sky with stars CTA bg -->
  <svg class="cta-bg-svg" viewBox="0 0 1200 600" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
    <defs>
      <radialGradient id="ctaGrad" cx="50%" cy="50%" r="70%">
        <stop offset="0%" stop-color="#3A4A30"/>
        <stop offset="100%" stop-color="#1C2418"/>
      </radialGradient>
      <radialGradient id="ctaGlow2" cx="50%" cy="60%" r="45%">
        <stop offset="0%" stop-color="#C74B2A" stop-opacity="0.35"/>
        <stop offset="100%" stop-color="#1C2418" stop-opacity="0"/>
      </radialGradient>
    </defs>
    <rect width="1200" height="600" fill="url(#ctaGrad)"/>
    <ellipse cx="600" cy="360" rx="500" ry="300" fill="url(#ctaGlow2)"/>
    <!-- Stars -->
    <g fill="white" opacity="0.6">
      <circle cx="80" cy="60" r="1.4"/><circle cx="200" cy="35" r="1.1"/><circle cx="350" cy="80" r="1.6"/>
      <circle cx="480" cy="25" r="1"/><circle cx="620" cy="50" r="1.3"/><circle cx="750" cy="30" r="1.5"/>
      <circle cx="880" cy="70" r="1.1"/><circle cx="1020" cy="45" r="1.4"/><circle cx="1140" cy="80" r="1.2"/>
      <circle cx="140" cy="120" r="1"/><circle cx="310" cy="150" r="1.3"/><circle cx="550" cy="110" r="0.9"/>
      <circle cx="700" cy="140" r="1.2"/><circle cx="900" cy="130" r="1"/><circle cx="1060" cy="155" r="1.3"/>
      <circle cx="40" cy="180" r="0.9"/><circle cx="420" cy="200" r="1.1"/><circle cx="820" cy="190" r="0.8"/>
    </g>
    <!-- Horizon glow -->
    <rect x="0" y="480" width="1200" height="120" fill="#1C2418"/>
    <rect x="0" y="460" width="1200" height="30" fill="#C74B2A" opacity="0.15"/>
    <!-- Distant city -->
    <g fill="#141C10" opacity="0.8">
      <rect x="50" y="430" width="30" height="55"/><rect x="90" y="405" width="22" height="80"/>
      <rect x="120" y="418" width="28" height="67"/><rect x="156" y="395" width="20" height="90"/>
      <rect x="900" y="420" width="30" height="65"/><rect x="938" y="400" width="22" height="85"/>
      <rect x="968" y="412" width="28" height="73"/><rect x="1004" y="390" width="20" height="95"/>
      <rect x="1032" y="408" width="26" height="77"/>
    </g>
    <!-- Big "30" watermark -->
    <text x="600" y="360" text-anchor="middle" font-family="serif" font-size="320" fill="rgba(255,255,255,0.03)" font-style="italic" dominant-baseline="middle">30</text>
  </svg>
 
  <div class="cta-content">
    <div class="section-tag" style="color:#8A9278;display:flex;justify-content:center;margin-bottom:1.25rem">Your first run is 12 minutes</div>
    <h2>Day 1 is the only<br>one that's <em>hard.</em></h2>
    <p class="section-sub">Join 1,200+ people who started exactly where you are. You don't need to be ready. You just need to begin.</p>
    <div class="cta-group">
      <a href="#" class="btn-big">Start Your 30 Days — Free →</a>
      <p class="cta-note">No credit card. No experience needed. Just show up.</p>
    </div>
  </div>
</div>
 
<!-- FOOTER -->
<footer>
  <div class="footer-logo">Pace<span>Up</span></div>
  <p>© 2025 PaceUp Run Club · Made for first-timers everywhere.</p>
</footer>
 
</body>
</html>
 
