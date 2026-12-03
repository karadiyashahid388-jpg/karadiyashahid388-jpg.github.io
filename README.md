<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hasni Cloth Store — Kurta Pajama Fabric</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;1,9..144,500&family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1C1B17;
    --paper:#F1E9D8;
    --paper-2:#E9DFC8;
    --indigo:#2C3E66;
    --indigo-deep:#1E2C49;
    --rust:#8B3A2B;
    --turmeric:#C68A2E;
    --thread:#FBF7EE;
    --line: rgba(28,27,23,0.14);
    --line-light: rgba(251,247,238,0.22);
    --maxw: 1180px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--paper);
    color:var(--ink);
    font-family:'IBM Plex Sans', sans-serif;
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,.display{
    font-family:'Fraunces', serif;
    font-weight:500;
    letter-spacing:-0.01em;
    line-height:1.08;
  }
  a{color:inherit; text-decoration:none;}
  img{max-width:100%; display:block;}
  .wrap{max-width:var(--maxw); margin:0 auto; padding:0 32px;}
  .woven{
    background-image:
      repeating-linear-gradient(45deg, rgba(28,27,23,0.035) 0 2px, transparent 2px 9px),
      repeating-linear-gradient(-45deg, rgba(28,27,23,0.035) 0 2px, transparent 2px 9px);
  }

  .pinked{
    height:11px;
    background:
      linear-gradient(135deg, transparent 50%, var(--paper) 50%) top left,
      linear-gradient(45deg, var(--paper) 50%, transparent 50%) top left;
    background-size:11px 11px;
    background-repeat:repeat-x;
  }
  .pinked.on-ink{
    background:
      linear-gradient(135deg, transparent 50%, var(--ink) 50%) top left,
      linear-gradient(45deg, var(--ink) 50%, transparent 50%) top left;
    background-size:11px 11px;
    background-repeat:repeat-x;
  }

  header{
    position:sticky; top:0; z-index:40;
    background:rgba(241,233,216,0.92);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
  }
  .nav{
    display:flex; align-items:center; justify-content:space-between;
    padding:18px 32px; max-width:var(--maxw); margin:0 auto;
  }
  .brand{
    display:flex; align-items:baseline; gap:9px;
    font-family:'Fraunces', serif; font-weight:600; font-size:40px;
  }
  .brand .mark{
    width:9px; height:9px; background:var(--rust); display:inline-block; border-radius:1px; transform:rotate(45deg);
  }
  .navlinks{display:flex; gap:34px; font-size:14.5px;}
  .navlinks a{opacity:0.82; transition:opacity .15s;}
  .navlinks a:hover{opacity:1;}
  .nav-cta{
    display:flex; align-items:center; gap:16px;
  }
  .btn{
    display:inline-flex; align-items:center; gap:8px;
    padding:11px 20px; font-size:14px; font-weight:500;
    border:1px solid var(--ink); border-radius:2px;
    white-space:nowrap;
    transition:transform .15s ease, background .15s ease, color .15s ease;
  }
  .btn:hover{transform:translateY(-1px);}
  .btn-solid{background:var(--ink); color:var(--thread);}
  .btn-solid:hover{background:var(--indigo);}
  .btn-line{border-color:var(--ink);}
  .btn-line:hover{background:var(--ink); color:var(--thread);}
  .menu-toggle{display:none; background:none; border:none; cursor:pointer;}
  .menu-toggle span{display:block; width:22px; height:2px; background:var(--ink); margin:5px 0;}

  .hero{
    padding:78px 0 60px;
    overflow:hidden;
  }
  .hero-grid{
    display:grid; grid-template-columns:1.15fr 0.85fr; gap:56px; align-items:center;
  }
  .kicker{
    font-size:13px; color:var(--rust); font-weight:500;
    display:flex; align-items:center; gap:9px; margin-bottom:22px;
  }
  .kicker::before{content:""; width:26px; height:1px; background:var(--rust);}
  .hero h1{
    font-size:clamp(38px, 5vw, 62px);
    max-width:11ch;
    margin-bottom:22px;
  }
  .hero p.sub{
    font-size:17.5px; max-width:46ch; color:rgba(28,27,23,0.78); margin-bottom:34px;
  }
  .hero-actions{display:flex; gap:14px; flex-wrap:wrap;}

  .swatch-tag{
    position:relative;
    background:var(--indigo);
    color:var(--thread);
    padding:34px 30px 28px;
    max-width:340px; margin-left:auto;
    opacity:0; transform:translateY(14px);
    animation:tagIn .7s cubic-bezier(.2,.8,.2,1) .25s forwards;
  }
  @keyframes tagIn{to{opacity:1; transform:translateY(0);}}
  .swatch-tag::before{
    content:"";
    position:absolute; top:-13px; left:50%; transform:translateX(-50%);
    width:2px; height:22px; background:rgba(251,247,238,0.5);
  }
  .swatch-hole{
    position:absolute; top:-19px; left:50%; transform:translateX(-50%);
    width:11px; height:11px; border-radius:50%;
    background:var(--paper); border:1.5px solid var(--indigo-deep);
  }
  .swatch-tag .label{font-size:11.5px; letter-spacing:0.04em; opacity:0.62; margin-bottom:3px;}
  .swatch-tag .value{font-family:'Fraunces', serif; font-size:19px; margin-bottom:16px;}
  .swatch-tag .rule{height:1px; background:var(--line-light); margin:16px 0;}
  .swatch-swatchgrid{
    display:grid; grid-template-columns:repeat(4,1fr); gap:6px; margin-top:6px;
  }
  .swatch-swatchgrid div{aspect-ratio:1; border-radius:1px;}
  .sw1{background:#DCCBA8;} .sw2{background:#8B3A2B;} .sw3{background:#C68A2E;} .sw4{background:#F1E9D8;}

  .strip{
    background:var(--ink); color:var(--thread);
    padding:16px 0; overflow:hidden;
  }
  .strip-track{
    display:flex; gap:52px; white-space:nowrap;
    animation:scroll 26s linear infinite;
    font-family:'Fraunces', serif; font-size:19px; font-style:italic; font-weight:400;
  }
  .strip-track span{opacity:0.85;}
  .strip-track span::after{content:"·"; margin-left:52px; opacity:0.4; font-style:normal;}
  @keyframes scroll{
    from{transform:translateX(0);} to{transform:translateX(-50%);}
  }
  @media (prefers-reduced-motion:reduce){
    .strip-track{animation:none;}
    .swatch-tag{animation:none; opacity:1; transform:none;}
  }

  section{padding:88px 0;}
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end;
    gap:24px; margin-bottom:44px; flex-wrap:wrap;
  }
  .section-head h2{font-size:clamp(28px,3.4vw,38px); max-width:14ch;}
  .section-head .desc{max-width:36ch; color:rgba(28,27,23,0.72); font-size:15.5px;}

  .fabric-grid{
    display:grid; grid-template-columns:repeat(3,1fr); gap:28px;
  }
  .fabric-card{
    background:var(--thread);
    border:1px solid var(--line);
  }
  .swatch-face{
    height:150px; position:relative;
  }
  .swatch-face .tex{position:absolute; inset:0;}
  .fc-body{padding:22px 22px 24px;}
  .fc-name{font-family:'Fraunces', serif; font-size:20px; margin-bottom:6px;}
  .fc-desc{font-size:14px; color:rgba(28,27,23,0.68); margin-bottom:16px;}
  .fc-specs{
    display:flex; justify-content:space-between; font-size:13px;
    border-top:1px solid var(--line); padding-top:13px; margin-bottom:16px;
    color:rgba(28,27,23,0.75);
  }
  .fc-specs b{color:var(--ink); font-weight:500;}
  .fc-link{
    font-size:13.5px; font-weight:500; display:inline-flex; align-items:center; gap:6px;
    border-bottom:1px solid var(--ink); padding-bottom:2px;
  }

  .t1 .tex{background:repeating-linear-gradient(90deg, #E7DCC0 0 3px, #DCCBA8 3px 6px)};
  .t2 .tex{background:repeating-linear-gradient(90deg, #C7B98E 0 2px, #B7A578 2px 5px);}
  .t3 .tex{background:repeating-linear-gradient(45deg, #EDE3CB 0 4px, #E1D4AE 4px 9px);}
  .t4 .tex{background:linear-gradient(120deg,#2C3E66,#3E5384);}
  .t5 .tex{background:repeating-linear-gradient(90deg, #8B3A2B 0 10px, #A5493A 10px 20px, #8B3A2B 20px 26px);}
  .t6 .tex{background:linear-gradient(135deg,#C68A2E,#D9A346);}

  .order-wrap{background:var(--ink); color:var(--thread);}
  .steps{
    display:grid; grid-template-columns:repeat(4,1fr); gap:0;
    border-top:1px solid var(--line-light);
  }
  .step{
    padding:30px 26px; border-right:1px solid var(--line-light);
  }
  .step:last-child{border-right:none;}
  .step .num{font-family:'Fraunces', serif; font-size:15px; color:var(--turmeric); margin-bottom:14px;}
  .step h3{font-size:17px; margin-bottom:9px; font-weight:500;}
  .step p{font-size:13.8px; color:rgba(251,247,238,0.72);}

  .about-grid{
    display:grid; grid-template-columns:0.9fr 1.1fr; gap:64px; align-items:center;
  }
  .about-visual{
    aspect-ratio:4/5;
    background:
      linear-gradient(180deg, var(--indigo) 0%, var(--indigo) 34%, var(--rust) 34%, var(--rust) 62%, var(--turmeric) 62%, var(--turmeric) 100%);
    position:relative;
  }
  .about-visual::after{
    content:"HASNI"; position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
    font-family:'Fraunces', serif; font-size:15vw; font-weight:600; color:rgba(251,247,238,0.09);
    letter-spacing:0.02em; pointer-events:none;
  }
  .about-copy .kicker{margin-bottom:18px;}
  .about-copy h2{font-size:clamp(26px,3vw,34px); margin-bottom:20px; max-width:15ch;}
  .about-copy p{font-size:15.5px; color:rgba(28,27,23,0.78); margin-bottom:16px; max-width:52ch;}
  .about-stats{display:flex; gap:40px; margin-top:30px;}
  .about-stats div b{display:block; font-family:'Fraunces', serif; font-size:26px; margin-bottom:3px;}
  .about-stats div span{font-size:13px; color:rgba(28,27,23,0.65);}

  .testi-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:26px;}
  .testi-card{
    background:var(--thread); border:1px solid var(--line); padding:28px 24px;
  }
  .testi-card p{font-family:'Fraunces', serif; font-style:italic; font-size:17px; margin-bottom:18px; line-height:1.4;}
  .testi-who{display:flex; align-items:center; gap:10px; font-size:13.5px;}
  .testi-who .dot{width:7px; height:7px; background:var(--rust); border-radius:50%;}
  .testi-who b{font-weight:500;}
  .testi-who span{color:rgba(28,27,23,0.6);}

  footer{background:var(--indigo-deep); color:var(--thread); padding:64px 0 28px;}
  .foot-grid{
    display:grid; grid-template-columns:1.4fr 1fr 1fr 1fr; gap:40px; margin-bottom:52px;
  }
  .foot-brand .brand{color:var(--thread); margin-bottom:14px;}
  .foot-brand .brand .mark{background:var(--turmeric);}
  .foot-brand p{font-size:14px; color:rgba(251,247,238,0.62); max-width:32ch;}
  .foot-col h4{font-size:15px; font-weight:500; margin-bottom:16px; color:rgba(251,247,238,0.9);}
  .foot-col a, .foot-col p{
    display:block; font-size:14px; color:rgba(251,247,238,0.68);
    margin-bottom:10px; transition:color .15s;
  }
  .foot-col a:hover{color:var(--turmeric);}
  .foot-bottom{
    border-top:1px solid var(--line-light); padding-top:24px;
    display:flex; justify-content:space-between; font-size:12.5px; color:rgba(251,247,238,0.5);
    flex-wrap:wrap; gap:10px;
  }

  .wa-float{
    position:fixed; bottom:24px; right:24px; z-index:50;
    width:54px; height:54px; border-radius:50%;
    background:#25D366; display:flex; align-items:center; justify-content:center;
    box-shadow:0 4px 14px rgba(0,0,0,0.25);
    transition:transform .15s;
  }
  .wa-float:hover{transform:scale(1.06);}

  @media (max-width:900px){
    .navlinks{display:none;}
    .menu-toggle{display:block;}
    .hero-grid{grid-template-columns:1fr;}
    .swatch-tag{margin:0 auto; max-width:100%;}
    .fabric-grid{grid-template-columns:1fr 1fr;}
    .steps{grid-template-columns:1fr 1fr;}
    .step{border-bottom:1px solid var(--line-light);}
    .about-grid{grid-template-columns:1fr; gap:36px;}
    .about-visual{aspect-ratio:16/9;}
    .testi-grid{grid-template-columns:1fr;}
    .foot-grid{grid-template-columns:1fr 1fr; gap:32px;}
  }
  @media (max-width:560px){
    .wrap{padding:0 20px;}
    .fabric-grid{grid-template-columns:1fr;}
    .steps{grid-template-columns:1fr;}
    .step{border-right:none;}
    .foot-grid{grid-template-columns:1fr;}
    .hero{padding:52px 0 40px;}
    section{padding:60px 0;}
  }

  :focus-visible{outline:2px solid var(--rust); outline-offset:2px;}
</style>
</head>
<body>

<header>
  <div class="nav">
    <a href="#top" class="brand"><span class="mark"></span>Hasni</a>
    <nav class="navlinks">
      <a href="#collection">Collection</a>
      <a href="#order">How to order</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
    <div class="nav-cta">
      <a class="btn btn-solid" href="https://wa.me/919999999999" target="_blank" rel="noopener">WhatsApp us</a>
      <button class="menu-toggle" id="menuToggle" aria-label="Open menu"><span></span><span></span><span></span></button>
    </div>
  </div>
</header>

<main id="top">

  <section class="hero">
    <div class="wrap hero-grid">
      <div>
        <div class="kicker">Wholesale &amp; retail fabric merchants</div>
        <h1>Fabric for the kurta pajama, sold by the meter.</h1>
        <p class="sub">Hasni Cloth Store stocks cotton, linen, khadi and silk-blend fabric made for kurta pajama. Tell us the length and color you need — we'll send real swatch photos before you order a single meter.</p>
        <div class="hero-actions">
          <a class="btn btn-solid" href="#collection">Browse fabric</a>
          <a class="btn btn-line" href="https://wa.me/919999999999" target="_blank" rel="noopener">Order on WhatsApp</a>
        </div>
      </div>
      <div class="swatch-tag">
        <div class="swatch-hole"></div>
        <div class="label">Fabric</div>
        <div class="value">Pure cotton, kurta weight</div>
        <div class="rule"></div>
        <div class="label">Width</div>
        <div class="value" style="font-size:15px;">44 in & 60in</div>
        <div class="rule"></div>
        <div class="label">Price</div>
        <div class="value" style="font-size:15px;">₹210 &ndash; ₹260 / meter</div>
        <div class="swatch-swatchgrid">
          <div class="sw1"></div><div class="sw2"></div><div class="sw3"></div><div class="sw4"></div>
        </div>
      </div>
    </div>
  </section>



  

  <div class="strip">
    <div class="strip-track" aria-hidden="true">
      <span>Cotton</span><span>Linen</span><span>Khadi</span><span>Silk blend</span><span>Printed</span><span>Chikankari</span>
      <span>Cotton</span><span>Linen</span><span>Khadi</span><span>Silk blend</span><span>Printed</span><span>Chikankari</span>
    </div>
  </div>

  <section id="collection">
    <div class="wrap">
      <div class="section-head">
        <h2>The collection</h2>
        <p class="desc">Six fabric types we keep in regular stock. Colors shown are indicative — ask on WhatsApp for the current roll and we'll send a photo.</p>
      </div>
      <div class="fabric-grid">

        <div class="fabric-card">
          <div class="swatch-face t1"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Pure cotton</div>
            <p class="fc-desc">Everyday kurta fabric. Breathable, holds color well, easiest to stitch and wash.</p>
            <div class="fc-specs"><span>Width <b>44 in</b></span><span>Price <b>₹180&ndash;260/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

        <div class="fabric-card">
          <div class="swatch-face t3"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Khadi cotton</div>
            <p class="fc-desc">Handspun, handwoven texture. Slightly heavier drape, cooler on the skin in summer.</p>
            <div class="fc-specs"><span>Width <b>42 in</b></span><span>Price <b>₹250&ndash;380/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

        <div class="fabric-card">
          <div class="swatch-face t2"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Linen blend</div>
            <p class="fc-desc">For festive and formal kurtas. Crisper fall, wrinkles are part of the character.</p>
            <div class="fc-specs"><span>Width <b>44 in</b></span><span>Price <b>₹320&ndash;450/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

        <div class="fabric-card">
          <div class="swatch-face t5"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Block printed cotton</div>
            <p class="fc-desc">Hand block and screen print patterns, made specifically for kurta lengths.</p>
            <div class="fc-specs"><span>Width <b>44 in</b></span><span>Price <b>₹220&ndash;300/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

        <div class="fabric-card">
          <div class="swatch-face t4"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Silk blend</div>
            <p class="fc-desc">For sherwani-style and wedding-season kurtas. Slight sheen, structured drape.</p>
            <div class="fc-specs"><span>Width <b>44 in</b></span><span>Price <b>₹420&ndash;600/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

        <div class="fabric-card">
          <div class="swatch-face t6"><div class="tex"></div></div>
          <div class="pinked"></div>
          <div class="fc-body">
            <div class="fc-name">Chikankari georgette</div>
            <p class="fc-desc">Hand-embroidered panels, made to order. Lightweight, worn for occasions.</p>
          \  <div class="fc-specs"><span>Width <b>44 in</b></span><span>Price <b>₹550&ndash;800/mtr</b></span></div>
            <a class="fc-link" href="https://wa.me/919999999999" target="_blank" rel="noopener">Ask on WhatsApp →</a>
          </div>
        </div>

      </div>
    </div>
  </section>
  
  <section id="order" class="order-wrap">
    <div class="wrap">
      <div class="section-head" style="border:none;">
        <h2 style="color:var(--thread);">How ordering works</h2>
        <p class="desc" style="color:rgba(251,247,238,0.65);">available storefront checkout — every order is confirmed by a person, over WhatsApp or phone.</p>
      </div>
    </div>
    <div class="wrap" style="padding:0;">
      <div class="steps">
        <div class="step">
          <div class="num">01</div>
          <h3>Tell us what you need</h3>
          <p>Fabric type, color and how many meters, over WhatsApp or a call.</p>
        </div>
        <div class="step">
          <div class="num">02</div>
          <h3>We send swatch photos</h3>
          <p>Real photos of the roll in daylight, with per-meter pricing, before you commit.</p>
        </div>
        <div class="step">
          <div class="num">03</div>
          <h3>Confirm the order</h3>
          <p>Final meterage, delivery address and payment method.</p>
        </div>
        <div class="step">
          <div class="num">04</div>
          <h3>We dispatch</h3>
          <p>Parcel goes out by courier the same or next day, tracking number shared right away.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="about" class="woven">
    <div class="wrap about-grid">
      <div class="about-visual"></div>
      <div class="about-copy">
        <div class="kicker">About the store</div>
        <h2>Fabric trading built on knowing the cloth, not just selling it.</h2>
        <p>Hasni Cloth Store deals exclusively in fabric for kurta pajama — nothing else. That focus means every roll we carry is chosen for how it behaves as a kurta: how it drapes, how it holds a fold, how it survives repeated washing.</p>
        <p>We supply individual tailors buying a few meters as much as wholesalers buying bulk lots, and treat both the same way — a real swatch photo before a rupee changes hands.</p>
        <div class="about-stats">
          <div><b>19</b><span>fabric types in stock</span></div>
          <div><b>8m</b><span>minimum order length</span></div>
          <div><b>24h</b><span>typical dispatch time</span></div>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div class="wrap">
      <div class="section-head">
        <h2>From tailors we supply</h2>
        <p class="desc">A few notes from regular buyers. Names shortened on request.</p>
      </div>
      <div class="testi-grid">
        <div class="testi-card">
          <p>"I order the same cotton every month and it's never once been a different shade from the photo they sent."</p>
          <div class="testi-who"><span class="dot"></span><b>Rafiq T.</b><span>&nbsp;— tailor, bulk buyer</span></div>
        </div>
        <div class="testi-card">
          <p>"Asked for a small two-meter cut for a single kurta and got the same attention as a wholesale order."</p>
          <div class="testi-who"><span class="dot"></span><b>Salman</b><span>&nbsp;— retail customer</span></div>
        </div>
        <div class="testi-card">
          <p>"Their khadi holds up to repeated washing better than anything else I've stocked."</p>
          <div class="testi-who"><span class="dot"></span><b>Imran karadiya</b><span>&nbsp;— customer</span></div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer id="contact">
  <div class="wrap">
    <div class="foot-grid">
      <div class="foot-brand">
        <a href="#top" class="brand"><span class="mark"></span>Hasni </a>
        <p>Kurta pajama fabric, sold by the meter. Wholesale and retail, dispatched across India.</p>
      </div>
      <div class="foot-col">
        <h4>Shop</h4>
        <a href="#collection">Collection</a>
        <a href="#order">How to order</a>
        <a href="#about">About</a>
      </div>
      <div class="foot-col">
        <h4>Contact</h4>
        <a href="https://wa.me/919999999999" target="_blank" rel="noopener">WhatsApp: +91 8291277890</a>
        <a href="tel:+918291277890">Call: +91 8291277890</a>
        <p>Tue&ndash;Sun, 10am&ndash;10pm</p>
      </div>
      <div class="foot-col">
        <h4>Visit</h4>
        <!-- <p>Shop address line one</p> -->
        <p>Baghe Noor Building Opp Noorani Hotel Pathanwadi Malad East Mumbai - 400097</p>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026 Hasni Cloth Store. All rights reserved.</span>
      <span>Replace placeholder phone, address and prices before publishing.</span>
    </div>
  </div>
</footer>

<a class="wa-float" href="https://wa.me/919999999999" target="_blank" rel="noopener" aria-label="Chat on WhatsApp">
  <svg width="26" height="26" viewBox="0 0 24 24" fill="none"><path d="M17.6 6.32A7.85 7.85 0 0 0 12.05 4c-4.35 0-7.87 3.5-7.87 7.85 0 1.38.36 2.72 1.05 3.9L4 20l4.36-1.15a7.9 7.9 0 0 0 3.7.94h.01c4.35 0 7.87-3.5 7.87-7.85 0-2.1-.82-4.07-2.34-5.62Z" stroke="#fff" stroke-width="1.4"/><path d="M9.5 8.6c.15-.34.3-.35.44-.35h.37c.12 0 .28-.05.44.33.16.4.55 1.36.6 1.46.05.1.08.22.02.35-.07.13-.1.2-.2.32-.1.12-.2.26-.29.35-.1.1-.2.2-.09.4.12.2.53.9 1.14 1.45.78.7 1.44.93 1.64 1.03.2.1.32.09.44-.05.13-.14.53-.6.67-.82.14
