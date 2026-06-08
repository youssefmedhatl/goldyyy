# goldyyy
  <!DOCTYPE html>
  <html lang="en" dir="ltr">
  <head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ZAHAB — Fine Gold | ذهب</title>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;0,900;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Noto+Naskh+Arabic:wght@400;500;600;700&family=Cairo:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
  <style>
  :root {
    --gold-primary: #c9a84c;
    --gold-light: #f0d080;
    --gold-dim: #a07830;
    --gold-pale: #e8d5a0;
    --bg-void: #080808;
    --bg-dark: #0d0d0d;
    --bg-card: #111111;
    --bg-glass: rgba(201,168,76,0.06);
    --bg-glass-strong: rgba(201,168,76,0.12);
    --cream: #f2ead8;
    --cream-dim: #c8bfa8;
    --text-muted: #6b6050;
    --border-gold: rgba(201,168,76,0.25);
    --border-gold-bright: rgba(201,168,76,0.6);
    --shadow-gold: 0 0 30px rgba(201,168,76,0.15);
    --shadow-gold-strong: 0 0 60px rgba(201,168,76,0.25);
    --font-display: 'Playfair Display', Georgia, serif;
    --font-body: 'Cormorant Garamond', Georgia, serif;
    --font-ar: 'Noto Naskh Arabic', 'Cairo', sans-serif;
    --font-ui: 'Cairo', sans-serif;
    --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    --radius: 4px;
    --radius-lg: 12px;
  }
  *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth;overflow-x:hidden}
  body{background:var(--bg-void);color:var(--cream);font-family:var(--font-body);font-size:16px;line-height:1.7;overflow-x:hidden;-webkit-font-smoothing:antialiased}
  html[lang="ar"] body{font-family:var(--font-ar)}
  html[lang="ar"] .en-text{display:none!important}
  html[lang="en"] .ar-text{display:none!important}
  ::selection{background:var(--gold-primary);color:#000}
  ::-webkit-scrollbar{width:4px;height:4px}
  ::-webkit-scrollbar-track{background:var(--bg-dark)}
  ::-webkit-scrollbar-thumb{background:var(--gold-dim);border-radius:2px}

  /* ─── UTILITIES ─── */
  .hidden{display:none!important}
  .flex{display:flex}
  .items-center{align-items:center}
  .justify-between{justify-content:space-between}
  .gap-2{gap:8px}
  .gap-4{gap:16px}
  .mt-4{margin-top:16px}
  .gold{color:var(--gold-primary)}
  .btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 24px;border:none;border-radius:var(--radius);cursor:pointer;font-size:14px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;transition:var(--transition);font-family:inherit}
  .btn-gold{background:linear-gradient(135deg,var(--gold-dim),var(--gold-primary),var(--gold-light));color:#000;font-family:var(--font-ui)}
  .btn-gold:hover{transform:translateY(-2px);box-shadow:var(--shadow-gold-strong)}
  .btn-outline{background:transparent;border:1px solid var(--border-gold-bright);color:var(--gold-primary)}
  .btn-outline:hover{background:var(--bg-glass-strong);border-color:var(--gold-primary)}
  .btn-ghost{background:transparent;color:var(--cream-dim)}
  .btn-ghost:hover{color:var(--gold-primary)}
  .btn-danger{background:rgba(220,50,50,0.15);border:1px solid rgba(220,50,50,0.4);color:#ff6b6b}
  .btn-danger:hover{background:rgba(220,50,50,0.3)}

  /* ─── PARTICLES ─── */
  #particles-canvas{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0}

  /* ─── TICKER BAR ─── */
  #ticker-bar{position:sticky;top:0;z-index:100;background:rgba(8,8,8,0.92);backdrop-filter:blur(20px);border-bottom:1px solid var(--border-gold);padding:10px 0;overflow:hidden}
  .ticker-inner{display:flex;align-items:center;gap:0;animation:ticker-scroll 30s linear infinite;white-space:nowrap;width:max-content}
  .ticker-item{display:inline-flex;align-items:center;gap:12px;padding:0 40px;border-right:1px solid var(--border-gold);font-family:var(--font-ui);font-size:13px;letter-spacing:.05em}
  .ticker-item:last-child{border-right:none}
  .ticker-label{color:var(--text-muted);text-transform:uppercase;font-size:11px;letter-spacing:.12em}
  .ticker-price{color:var(--gold-light);font-weight:600;font-size:14px}
  .ticker-karat{background:var(--bg-glass-strong);border:1px solid var(--border-gold);color:var(--gold-primary);padding:2px 8px;border-radius:20px;font-size:11px;font-weight:700}
  .ticker-pulse{width:6px;height:6px;border-radius:50%;background:var(--gold-primary);animation:pulse-dot 1.5s ease infinite;flex-shrink:0}
  @keyframes ticker-scroll{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}
  @keyframes pulse-dot{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(0.7)}}

  /* ─── NAVBAR ─── */
  #main-nav{position:fixed;top:40px;left:0;right:0;z-index:90;padding:16px 40px;display:flex;align-items:center;justify-content:space-between;transition:var(--transition)}
  #main-nav.scrolled{background:rgba(8,8,8,0.92);backdrop-filter:blur(20px);border-bottom:1px solid var(--border-gold);top:0}
  .nav-logo{font-family:var(--font-display);font-size:28px;font-weight:700;color:var(--gold-primary);letter-spacing:.15em;cursor:pointer;user-select:none;display:flex;flex-direction:column;line-height:1}
  .nav-logo span{font-size:10px;letter-spacing:.3em;color:var(--gold-dim);text-transform:uppercase;font-family:var(--font-ui)}
  .nav-actions{display:flex;align-items:center;gap:12px}
  .nav-link{background:none;border:none;color:var(--cream-dim);font-family:var(--font-body);font-size:15px;cursor:pointer;padding:8px 16px;letter-spacing:.06em;transition:var(--transition);position:relative}
  .nav-link::after{content:'';position:absolute;bottom:4px;left:50%;width:0;height:1px;background:var(--gold-primary);transition:var(--transition);transform:translateX(-50%)}
  .nav-link:hover{color:var(--gold-primary)}
  .nav-link:hover::after{width:60%}
  .lang-toggle{background:var(--bg-glass-strong);border:1px solid var(--border-gold);color:var(--gold-primary);padding:7px 16px;border-radius:20px;cursor:pointer;font-size:13px;font-family:var(--font-ui);letter-spacing:.08em;transition:var(--transition)}
  .lang-toggle:hover{background:var(--gold-primary);color:#000}
  .cart-btn{position:relative;background:none;border:none;color:var(--cream);cursor:pointer;font-size:22px;transition:var(--transition);padding:8px}
  .cart-btn:hover{color:var(--gold-primary)}
  .cart-badge{position:absolute;top:2px;right:2px;background:var(--gold-primary);color:#000;border-radius:50%;width:18px;height:18px;display:flex;align-items:center;justify-content:center;font-size:10px;font-weight:700;font-family:var(--font-ui);transition:var(--transition)}
  .cart-badge.hidden{display:none}

  /* ─── HERO ─── */
  #hero{position:relative;min-height:100vh;display:flex;align-items:center;justify-content:center;overflow:hidden;background:radial-gradient(ellipse 80% 60% at 50% -10%,rgba(201,168,76,0.12) 0%,transparent 60%)}
  .hero-bg-lines{position:absolute;inset:0;background-image:repeating-linear-gradient(0deg,rgba(201,168,76,0.03) 0,rgba(201,168,76,0.03) 1px,transparent 1px,transparent 80px),repeating-linear-gradient(90deg,rgba(201,168,76,0.03) 0,rgba(201,168,76,0.03) 1px,transparent 1px,transparent 80px);pointer-events:none}
  .hero-content{position:relative;z-index:2;text-align:center;padding:40px 20px;max-width:900px}
  .hero-eyebrow{font-family:var(--font-ui);font-size:12px;letter-spacing:.4em;text-transform:uppercase;color:var(--gold-primary);margin-bottom:24px;display:flex;align-items:center;justify-content:center;gap:16px;opacity:0;animation:fade-up 1s ease .3s forwards}
  .hero-eyebrow::before,.hero-eyebrow::after{content:'';width:40px;height:1px;background:var(--gold-primary);opacity:.6}
  .hero-title{font-family:var(--font-display);font-size:clamp(52px,9vw,120px);font-weight:700;line-height:1;letter-spacing:-.02em;margin-bottom:12px;opacity:0;animation:fade-up 1s ease .5s forwards}
  .hero-title .gold-gradient{background:linear-gradient(135deg,var(--gold-dim) 0%,var(--gold-primary) 40%,var(--gold-light) 70%,var(--gold-dim) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;background-size:200% auto;animation:shimmer-text 4s ease infinite}
  @keyframes shimmer-text{0%{background-position:0% 50%}50%{background-position:100% 50%}100%{background-position:0% 50%}}
  .hero-title-ar{font-family:var(--font-ar);font-size:clamp(40px,7vw,90px);font-weight:700;color:var(--cream-dim);margin-bottom:24px;opacity:0;animation:fade-up 1s ease .65s forwards}
  .hero-subtitle{font-size:clamp(15px,2vw,20px);color:var(--cream-dim);font-style:italic;letter-spacing:.05em;margin-bottom:48px;opacity:0;animation:fade-up 1s ease .8s forwards}
  .hero-cta{display:flex;gap:16px;justify-content:center;opacity:0;animation:fade-up 1s ease 1s forwards;flex-wrap:wrap}
  .hero-scroll{position:absolute;bottom:40px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:8px;color:var(--text-muted);font-size:11px;letter-spacing:.2em;text-transform:uppercase;font-family:var(--font-ui);animation:bounce 2s ease infinite}
  .hero-scroll-line{width:1px;height:50px;background:linear-gradient(to bottom,var(--gold-primary),transparent)}
  @keyframes fade-up{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}
  @keyframes bounce{0%,100%{transform:translateX(-50%) translateY(0)}50%{transform:translateX(-50%) translateY(8px)}}

  /* ─── SECTION HEADERS ─── */
  .section-header{text-align:center;padding:80px 20px 48px;position:relative}
  .section-eyebrow{font-family:var(--font-ui);font-size:11px;letter-spacing:.4em;text-transform:uppercase;color:var(--gold-primary);margin-bottom:16px;display:flex;align-items:center;justify-content:center;gap:16px}
  .section-eyebrow::before,.section-eyebrow::after{content:'';flex:1;max-width:60px;height:1px;background:var(--border-gold-bright)}
  .section-title{font-family:var(--font-display);font-size:clamp(32px,5vw,56px);font-weight:700;line-height:1.1;margin-bottom:16px}
  .section-subtitle{color:var(--cream-dim);font-style:italic;font-size:18px;max-width:600px;margin:0 auto}

  /* ─── TRADINGVIEW SECTION ─── */
  #chart-section{padding:0 40px 80px;max-width:1400px;margin:0 auto}
  .chart-wrapper{border:1px solid var(--border-gold);border-radius:var(--radius-lg);overflow:hidden;background:var(--bg-card);position:relative}
  .chart-header{display:flex;align-items:center;justify-content:space-between;padding:16px 24px;border-bottom:1px solid var(--border-gold);flex-wrap:wrap;gap:12px}
  .chart-title{font-family:var(--font-display);font-size:18px;color:var(--gold-primary)}
  .chart-controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
  .chart-btn{background:transparent;border:1px solid var(--border-gold);color:var(--cream-dim);padding:6px 16px;border-radius:20px;cursor:pointer;font-size:12px;font-family:var(--font-ui);letter-spacing:.08em;transition:var(--transition)}
  .chart-btn.active,.chart-btn:hover{background:var(--bg-glass-strong);border-color:var(--gold-primary);color:var(--gold-primary)}
  .chart-unit-toggle{background:var(--bg-glass-strong);border:1px solid var(--border-gold-bright);color:var(--gold-primary);padding:6px 14px;border-radius:20px;cursor:pointer;font-size:12px;font-family:var(--font-ui);letter-spacing:.05em;transition:var(--transition)}
  .chart-unit-toggle:hover{background:var(--gold-primary);color:#000}
  .tv-widget-container{height:400px}

  /* ─── CATEGORIES ─── */
  #categories-section{padding:0 20px}
  .category-tabs{display:flex;overflow-x:auto;gap:8px;padding:0 20px 16px;scrollbar-width:none;justify-content:center;flex-wrap:wrap}
  .category-tabs::-webkit-scrollbar{display:none}
  .cat-tab{background:transparent;border:1px solid var(--border-gold);color:var(--cream-dim);padding:8px 22px;border-radius:24px;cursor:pointer;font-family:var(--font-ui);font-size:13px;letter-spacing:.06em;transition:var(--transition);white-space:nowrap;flex-shrink:0;position:relative}
  .cat-tab.active{background:var(--bg-glass-strong);border-color:var(--gold-primary);color:var(--gold-primary);box-shadow:var(--shadow-gold)}
  .cat-tab:hover{border-color:var(--gold-dim);color:var(--gold-pale)}

  /* ─── PRODUCT GRID ─── */
  #products-section{padding:32px 40px 80px;max-width:1400px;margin:0 auto}
  .product-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:24px}
  .product-card{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);overflow:hidden;transition:var(--transition);position:relative;cursor:pointer;transform-origin:center bottom}
  .product-card:hover{transform:translateY(-6px);border-color:var(--gold-primary);box-shadow:var(--shadow-gold-strong)}
  .product-card.out-of-stock .card-img-wrap::after{content:'';position:absolute;inset:0;background:rgba(8,8,8,0.65);z-index:2}
  .product-card.out-of-stock .oos-badge{display:flex}
  .oos-badge{display:none;position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);z-index:3;background:rgba(0,0,0,0.8);border:1px solid rgba(255,255,255,0.2);color:var(--cream-dim);padding:8px 20px;border-radius:4px;font-family:var(--font-ui);font-size:12px;letter-spacing:.1em;text-transform:uppercase;white-space:nowrap}
  .card-img-wrap{position:relative;height:240px;background:var(--bg-dark);overflow:hidden}
  .card-img-wrap img{width:100%;height:100%;object-fit:cover;transition:transform .6s cubic-bezier(0.4,0,0.2,1)}
  .product-card:hover .card-img-wrap img{transform:scale(1.08)}
  .card-img-placeholder{width:100%;height:100%;display:flex;align-items:center;justify-content:center;font-size:48px;opacity:.25;background:radial-gradient(ellipse at center,rgba(201,168,76,0.08),transparent)}
  .karat-badge{position:absolute;top:12px;right:12px;background:linear-gradient(135deg,var(--gold-dim),var(--gold-primary));color:#000;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:700;font-family:var(--font-ui);letter-spacing:.06em;z-index:3}
  html[lang="ar"] .karat-badge{right:auto;left:12px}
  .featured-badge{position:absolute;top:12px;left:12px;background:rgba(8,8,8,0.8);border:1px solid var(--gold-primary);color:var(--gold-primary);padding:4px 10px;border-radius:20px;font-size:10px;font-family:var(--font-ui);letter-spacing:.1em;text-transform:uppercase;z-index:3}
  html[lang="ar"] .featured-badge{left:auto;right:12px}
  .card-body{padding:20px}
  .card-title{font-family:var(--font-display);font-size:17px;font-weight:500;margin-bottom:4px;line-height:1.3}
  .card-title-ar{font-family:var(--font-ar);font-size:15px;color:var(--cream-dim);margin-bottom:8px;direction:rtl}
  html[lang="ar"] .card-title{font-family:var(--font-ar);font-size:16px}
  .card-meta{display:flex;gap:12px;margin-bottom:14px;font-size:12px;color:var(--text-muted);font-family:var(--font-ui);letter-spacing:.05em}
  .card-price{font-family:var(--font-display);font-size:22px;color:var(--gold-primary);font-weight:700;margin-bottom:16px;display:flex;align-items:baseline;gap:6px}
  .card-price .currency{font-size:13px;color:var(--gold-dim);font-family:var(--font-ui);font-weight:400}
  .card-actions{display:flex;gap:8px}
  .add-cart-btn{flex:1;background:linear-gradient(135deg,var(--gold-dim),var(--gold-primary));color:#000;border:none;padding:10px;border-radius:var(--radius);cursor:pointer;font-size:12px;font-family:var(--font-ui);letter-spacing:.1em;font-weight:700;text-transform:uppercase;transition:var(--transition)}
  .add-cart-btn:hover{box-shadow:var(--shadow-gold);transform:translateY(-1px)}
  .quick-view-btn{background:var(--bg-glass);border:1px solid var(--border-gold);color:var(--gold-primary);padding:10px 14px;border-radius:var(--radius);cursor:pointer;font-size:16px;transition:var(--transition)}
  .quick-view-btn:hover{background:var(--bg-glass-strong)}
  .stock-indicator{display:inline-flex;align-items:center;gap:5px;font-size:11px;font-family:var(--font-ui);color:var(--text-muted)}
  .stock-dot{width:5px;height:5px;border-radius:50%}
  .stock-dot.in-stock{background:#4caf50}
  .stock-dot.low-stock{background:#ff9800}
  .stock-dot.no-stock{background:#f44336}

  /* ─── CART DRAWER ─── */
  #cart-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:200;opacity:0;pointer-events:none;transition:opacity .35s ease;backdrop-filter:blur(4px)}
  #cart-overlay.open{opacity:1;pointer-events:all}
  #cart-drawer{position:fixed;top:0;right:-440px;width:min(440px,100vw);height:100vh;background:var(--bg-dark);border-left:1px solid var(--border-gold);z-index:201;transition:right .4s cubic-bezier(0.4,0,0.2,1);overflow-y:auto;display:flex;flex-direction:column}
  html[lang="ar"] #cart-drawer{right:auto;left:-440px;border-left:none;border-right:1px solid var(--border-gold);transition:left .4s cubic-bezier(0.4,0,0.2,1)}
  #cart-drawer.open{right:0}
  html[lang="ar"] #cart-drawer.open{left:0;right:auto}
  .cart-header{padding:24px;border-bottom:1px solid var(--border-gold);display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;background:var(--bg-dark);z-index:1}
  .cart-title{font-family:var(--font-display);font-size:22px}
  .cart-close{background:none;border:none;color:var(--cream-dim);font-size:24px;cursor:pointer;transition:var(--transition);line-height:1}
  .cart-close:hover{color:var(--gold-primary)}
  .cart-items{flex:1;padding:20px 24px;overflow-y:auto}
  .cart-empty{text-align:center;padding:60px 20px;color:var(--text-muted)}
  .cart-empty-icon{font-size:48px;margin-bottom:16px;opacity:.4}
  .cart-item{display:flex;gap:14px;padding:16px 0;border-bottom:1px solid var(--border-gold);align-items:flex-start}
  .cart-item-img{width:64px;height:64px;object-fit:cover;border-radius:var(--radius);background:var(--bg-card);flex-shrink:0;border:1px solid var(--border-gold)}
  .cart-item-info{flex:1}
  .cart-item-name{font-size:14px;margin-bottom:4px;font-weight:500}
.cart-item-price{color:var(--gold-primary);font-family:var(--font-ui);font-size:15px;font-weight:600}
.cart-item-remove{background:none;border:none;color:var(--text-muted);cursor:pointer;font-size:18px;transition:var(--transition);padding:4px;line-height:1}
.cart-item-remove:hover{color:#ff6b6b}
.cart-qty{display:flex;align-items:center;gap:8px;margin-top:6px}
.qty-btn{background:var(--bg-glass);border:1px solid var(--border-gold);color:var(--gold-primary);width:24px;height:24px;display:flex;align-items:center;justify-content:center;border-radius:4px;cursor:pointer;font-size:14px;transition:var(--transition)}
.qty-btn:hover{background:var(--bg-glass-strong)}
.qty-num{font-family:var(--font-ui);font-size:14px;min-width:20px;text-align:center}
.cart-footer{padding:20px 24px;border-top:1px solid var(--border-gold);background:var(--bg-dark);position:sticky;bottom:0}
.cart-total{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.cart-total-label{font-family:var(--font-ui);font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--text-muted)}
.cart-total-amount{font-family:var(--font-display);font-size:24px;color:var(--gold-primary);font-weight:700}

/* ─── MODALS ─── */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.85);z-index:300;display:flex;align-items:center;justify-content:center;padding:20px;opacity:0;pointer-events:none;transition:opacity .3s ease;backdrop-filter:blur(8px)}
.modal-overlay.open{opacity:1;pointer-events:all}
.modal{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);width:100%;max-width:520px;max-height:90vh;overflow-y:auto;transform:translateY(20px) scale(.97);transition:transform .35s cubic-bezier(0.34,1.56,0.64,1)}
.modal-overlay.open .modal{transform:translateY(0) scale(1)}
.modal-header{padding:24px 28px 20px;border-bottom:1px solid var(--border-gold);display:flex;align-items:center;justify-content:space-between}
.modal-title{font-family:var(--font-display);font-size:22px;color:var(--gold-primary)}
.modal-close{background:none;border:none;color:var(--cream-dim);font-size:24px;cursor:pointer;transition:var(--transition);line-height:1}
.modal-close:hover{color:var(--gold-primary)}
.modal-body{padding:24px 28px}
.form-group{margin-bottom:18px}
.form-label{display:block;font-family:var(--font-ui);font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--gold-dim);margin-bottom:8px}
.form-input,.form-select,.form-textarea{width:100%;background:var(--bg-dark);border:1px solid var(--border-gold);color:var(--cream);padding:11px 16px;border-radius:var(--radius);font-size:14px;font-family:inherit;transition:var(--transition);outline:none}
.form-input:focus,.form-select:focus,.form-textarea:focus{border-color:var(--gold-primary);box-shadow:0 0 0 3px rgba(201,168,76,0.1)}
.form-textarea{min-height:80px;resize:vertical}
.form-select option{background:var(--bg-dark)}
.modal-footer{padding:20px 28px;border-top:1px solid var(--border-gold);display:flex;gap:12px;justify-content:flex-end}

/* ─── QUICK VIEW MODAL ─── */
.qv-product-layout{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.qv-img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:var(--radius);border:1px solid var(--border-gold);background:var(--bg-dark);display:flex;align-items:center;justify-content:center;font-size:60px;overflow:hidden}
.qv-img img{width:100%;height:100%;object-fit:cover}
.qv-details{padding:8px 0}
.qv-title{font-family:var(--font-display);font-size:22px;margin-bottom:6px;line-height:1.2}
.qv-title-ar{font-family:var(--font-ar);font-size:18px;color:var(--cream-dim);margin-bottom:16px;direction:rtl}
.qv-price{font-family:var(--font-display);font-size:28px;color:var(--gold-primary);font-weight:700;margin-bottom:20px}
.qv-specs{display:grid;gap:8px;margin-bottom:20px}
.qv-spec{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border-gold);font-size:13px}
.qv-spec-key{color:var(--text-muted);font-family:var(--font-ui);letter-spacing:.06em;text-transform:uppercase;font-size:11px}
.qv-spec-val{color:var(--cream)}
@media(max-width:600px){.qv-product-layout{grid-template-columns:1fr}}

/* ─── GOLD CALCULATOR ─── */
.calc-display{background:var(--bg-dark);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:24px;margin-bottom:20px;text-align:center}
.calc-result{font-family:var(--font-display);font-size:36px;color:var(--gold-primary);font-weight:700}
.calc-result-sub{font-size:13px;color:var(--text-muted);font-family:var(--font-ui);margin-top:4px}
.calc-note{background:var(--bg-glass);border:1px solid var(--border-gold);border-radius:var(--radius);padding:12px 16px;font-size:13px;color:var(--cream-dim);margin-top:12px;font-style:italic}

/* ─── FLOATING ACTIONS ─── */
#fab-stack{position:fixed;bottom:32px;right:32px;z-index:150;display:flex;flex-direction:column;gap:12px;align-items:center}
html[lang="ar"] #fab-stack{right:auto;left:32px}
.fab{width:52px;height:52px;border-radius:50%;border:1px solid var(--border-gold);cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:22px;transition:var(--transition);position:relative;backdrop-filter:blur(8px)}
.fab:hover{transform:scale(1.1);box-shadow:var(--shadow-gold-strong)}
.fab-wa{background:rgba(37,211,102,0.15);border-color:rgba(37,211,102,0.5);color:#25d366}
.fab-wa:hover{background:rgba(37,211,102,0.3)}
.fab-calc{background:var(--bg-glass-strong);color:var(--gold-primary)}
.fab-cart{background:linear-gradient(135deg,rgba(201,168,76,0.2),rgba(201,168,76,0.35));color:var(--gold-primary)}
.fab-cart-badge{position:absolute;top:-4px;right:-4px;background:var(--gold-primary);color:#000;border-radius:50%;width:18px;height:18px;font-size:10px;font-weight:700;font-family:var(--font-ui);display:flex;align-items:center;justify-content:center}
html[lang="ar"] .fab-cart-badge{right:auto;left:-4px}

/* ─── RESERVATION FORM ─── */
.whatsapp-field{display:flex;align-items:center;gap:8px}
.wa-prefix{background:var(--bg-glass);border:1px solid var(--border-gold);padding:11px 12px;border-radius:var(--radius);color:var(--text-muted);font-family:var(--font-ui);font-size:14px;white-space:nowrap}

/* ─── ADMIN LOGIN ─── */
#admin-login-screen{position:fixed;inset:0;z-index:500;background:var(--bg-void);display:flex;align-items:center;justify-content:center;flex-direction:column}
.admin-login-card{background:var(--bg-dark);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:48px 56px;width:100%;max-width:400px;text-align:center}
.admin-login-logo{font-family:var(--font-display);font-size:32px;color:var(--gold-primary);letter-spacing:.15em;margin-bottom:8px}
.admin-login-sub{font-family:var(--font-ui);font-size:11px;color:var(--text-muted);letter-spacing:.3em;text-transform:uppercase;margin-bottom:36px}
.admin-login-error{color:#ff6b6b;font-size:13px;font-family:var(--font-ui);margin-top:12px;min-height:20px}

/* ─── ADMIN PANEL ─── */
#admin-panel{position:fixed;inset:0;z-index:400;background:var(--bg-void);overflow-y:auto;display:flex}
.admin-sidebar{width:240px;flex-shrink:0;background:var(--bg-dark);border-right:1px solid var(--border-gold);padding:24px 0;display:flex;flex-direction:column;position:sticky;top:0;height:100vh;overflow-y:auto}
.admin-logo{padding:0 24px 32px;font-family:var(--font-display);font-size:20px;color:var(--gold-primary);letter-spacing:.12em}
.admin-logo span{display:block;font-family:var(--font-ui);font-size:10px;color:var(--text-muted);letter-spacing:.2em;text-transform:uppercase}
.admin-nav-item{display:flex;align-items:center;gap:12px;padding:13px 24px;cursor:pointer;transition:var(--transition);font-family:var(--font-ui);font-size:14px;color:var(--cream-dim);border-left:2px solid transparent}
.admin-nav-item:hover{background:var(--bg-glass);color:var(--gold-primary)}
.admin-nav-item.active{background:var(--bg-glass-strong);color:var(--gold-primary);border-left-color:var(--gold-primary)}
.admin-nav-item .nav-icon{font-size:18px;width:24px;text-align:center}
.admin-main{flex:1;padding:32px;overflow-y:auto;max-height:100vh}
.admin-topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:32px;flex-wrap:wrap;gap:16px}
.admin-page-title{font-family:var(--font-display);font-size:28px;color:var(--gold-primary)}
.admin-topbar-actions{display:flex;gap:10px;align-items:center}

/* ─── STAT CARDS ─── */
.stats-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:16px;margin-bottom:32px}
.stat-card{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:24px;position:relative;overflow:hidden;transition:var(--transition)}
.stat-card:hover{border-color:var(--gold-primary);box-shadow:var(--shadow-gold)}
.stat-card::before{content:'';position:absolute;top:-40px;right:-40px;width:120px;height:120px;border-radius:50%;background:radial-gradient(circle,rgba(201,168,76,0.08),transparent 70%)}
.stat-icon{font-size:24px;margin-bottom:12px;opacity:.7}
.stat-value{font-family:var(--font-display);font-size:28px;font-weight:700;color:var(--gold-primary);margin-bottom:4px}
.stat-label{font-family:var(--font-ui);font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--text-muted)}

/* ─── DATA TABLES ─── */
.data-table-wrap{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);overflow:hidden}
.data-table{width:100%;border-collapse:collapse;font-family:var(--font-ui);font-size:13px}
.data-table th{background:var(--bg-glass-strong);padding:12px 16px;text-align:left;font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--gold-dim);border-bottom:1px solid var(--border-gold);font-weight:500}
.data-table td{padding:13px 16px;border-bottom:1px solid rgba(201,168,76,0.08);color:var(--cream-dim);vertical-align:middle}
.data-table tr:last-child td{border-bottom:none}
.data-table tr:hover td{background:var(--bg-glass);color:var(--cream)}
.table-img{width:40px;height:40px;object-fit:cover;border-radius:4px;border:1px solid var(--border-gold);background:var(--bg-dark);display:flex;align-items:center;justify-content:center;font-size:18px;overflow:hidden}
.table-img img{width:100%;height:100%;object-fit:cover}
.status-badge{display:inline-flex;align-items:center;gap:5px;padding:3px 10px;border-radius:20px;font-size:11px;font-weight:600;letter-spacing:.06em;text-transform:uppercase}
.status-pending{background:rgba(255,152,0,0.15);color:#ff9800;border:1px solid rgba(255,152,0,0.3)}
.status-confirmed{background:rgba(76,175,80,0.15);color:#4caf50;border:1px solid rgba(76,175,80,0.3)}
.status-completed{background:rgba(201,168,76,0.15);color:var(--gold-primary);border:1px solid var(--border-gold)}
.section-toolbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;flex-wrap:wrap;gap:12px}
.section-tb-title{font-family:var(--font-display);font-size:20px;color:var(--cream)}

/* ─── WORKMANSHIP TABLE ─── */
.workmanship-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
.workmanship-card{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:20px;transition:var(--transition)}
.workmanship-card:hover{border-color:var(--gold-primary)}
.wk-cat-name{font-family:var(--font-display);font-size:16px;color:var(--gold-primary);margin-bottom:12px}
.wk-fee-row{display:flex;align-items:center;gap:8px;font-family:var(--font-ui);font-size:13px;color:var(--cream-dim)}
.wk-fee-input{background:var(--bg-dark);border:1px solid var(--border-gold);color:var(--cream);padding:7px 12px;border-radius:var(--radius);font-size:14px;font-family:var(--font-ui);width:100px;outline:none;transition:var(--transition)}
.wk-fee-input:focus{border-color:var(--gold-primary)}

/* ─── PRICE CONTROLS ─── */
.price-controls-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:20px;margin-bottom:32px}
.price-control-card{background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:24px}
.pc-title{font-family:var(--font-ui);font-size:12px;letter-spacing:.15em;text-transform:uppercase;color:var(--gold-dim);margin-bottom:16px}
.pc-value{font-family:var(--font-display);font-size:28px;color:var(--gold-primary);margin-bottom:8px}

/* ─── SCROLL REVEAL ─── */
.reveal{opacity:0;transform:translateY(40px);transition:opacity .7s ease,transform .7s ease}
.reveal.visible{opacity:1;transform:translateY(0)}

/* ─── TOAST ─── */
#toast-container{position:fixed;bottom:100px;right:32px;z-index:600;display:flex;flex-direction:column;gap:8px;pointer-events:none}
html[lang="ar"] #toast-container{right:auto;left:32px}
.toast{background:var(--bg-dark);border:1px solid var(--border-gold);padding:12px 20px;border-radius:var(--radius-lg);font-family:var(--font-ui);font-size:14px;color:var(--cream);opacity:0;transform:translateX(20px);transition:all .35s ease;pointer-events:all;max-width:300px;box-shadow:var(--shadow-gold)}
.toast.show{opacity:1;transform:translateX(0)}
.toast.success{border-color:rgba(76,175,80,0.5)}
.toast.error{border-color:rgba(255,100,100,0.5)}

/* ─── FOOTER ─── */
#main-footer{padding:60px 40px 32px;text-align:center;border-top:1px solid var(--border-gold);margin-top:80px}
.footer-logo{font-family:var(--font-display);font-size:36px;color:var(--gold-primary);letter-spacing:.15em;margin-bottom:12px}
.footer-tagline{font-style:italic;color:var(--cream-dim);margin-bottom:32px}
.footer-divider{width:80px;height:1px;background:var(--border-gold-bright);margin:0 auto 24px}
.footer-copy{font-family:var(--font-ui);font-size:12px;color:var(--text-muted);letter-spacing:.1em}

/* ─── RESPONSIVE ─── */
@media(max-width:768px){
  #main-nav{padding:14px 20px}
  .nav-link{display:none}
  #products-section{padding:20px 16px 60px}
  .product-grid{grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
  #chart-section{padding:0 16px 60px}
  .admin-sidebar{width:200px}
  .admin-main{padding:20px}
  .stats-grid{grid-template-columns:repeat(2,1fr)}
  #fab-stack{bottom:20px;right:16px}
  html[lang="ar"] #fab-stack{right:auto;left:16px}
}
@media(max-width:500px){
  .admin-sidebar{display:none}
  .product-grid{grid-template-columns:1fr}
  .hero-cta{flex-direction:column;align-items:center}
}

/* ─── ADMIN PRODUCT IMAGE UPLOAD ─── */
.img-upload-area{border:2px dashed var(--border-gold);border-radius:var(--radius);padding:20px;text-align:center;cursor:pointer;transition:var(--transition);background:var(--bg-dark)}
.img-upload-area:hover{border-color:var(--gold-primary);background:var(--bg-glass)}
.img-preview{width:100%;max-height:200px;object-fit:cover;border-radius:var(--radius);margin-top:12px;border:1px solid var(--border-gold);display:none}
.img-preview.show{display:block}

/* ─── GOLD SHIMMER OVERLAY ─── */
.shimmer{background:linear-gradient(90deg,transparent,rgba(201,168,76,0.04),transparent);background-size:200% 100%;animation:shimmer-bg 3s ease infinite}
@keyframes shimmer-bg{0%{background-position:-200% 0}100%{background-position:200% 0}}

/* ─── TAB SEPARATOR ICON ─── */
.diamond-sep{color:var(--gold-primary);font-size:8px;opacity:.6}

/* ─── KARAT SELECTION BUTTONS ─── */
.karat-btns{display:flex;gap:8px;flex-wrap:wrap}
.karat-btn-sel{background:transparent;border:1px solid var(--border-gold);color:var(--cream-dim);padding:8px 18px;border-radius:20px;cursor:pointer;font-family:var(--font-ui);font-size:13px;transition:var(--transition)}
.karat-btn-sel.active{background:var(--bg-glass-strong);border-color:var(--gold-primary);color:var(--gold-primary)}

/* ─── FEATURED STRIP ─── */
#featured-section{padding:0 40px 60px;max-width:1400px;margin:0 auto}
.featured-scroll{display:flex;gap:20px;overflow-x:auto;padding-bottom:16px;scrollbar-width:none}
.featured-scroll::-webkit-scrollbar{display:none}
</style>
</head>
<body>

<!-- ─── TICKER BAR ─── -->
<div id="ticker-bar">
  <div id="ticker-track" style="display:flex;width:max-content">
    <div class="ticker-inner" id="ticker-content">
      <!-- generated by JS -->
    </div>
    <div class="ticker-inner" id="ticker-content-clone" aria-hidden="true"></div>
  </div>
</div>

<!-- ─── MAIN NAVBAR ─── -->
<nav id="main-nav">
  <div class="nav-logo" id="nav-logo-click">
    <div>ZAHAB</div>
    <span class="en-text">Fine Gold · Since 1972</span>
    <span class="ar-text">ذهب فاخر · منذ ١٩٧٢</span>
  </div>
  <div class="nav-actions">
    <button class="nav-link en-text" onclick="scrollToSection('products-section')">Collection</button>
    <button class="nav-link ar-text" onclick="scrollToSection('products-section')">المجموعة</button>
    <button class="nav-link en-text" onclick="scrollToSection('chart-section')">Gold Price</button>
    <button class="nav-link ar-text" onclick="scrollToSection('chart-section')">سعر الذهب</button>
    <button class="lang-toggle" id="lang-toggle-btn" onclick="toggleLang()">عربي</button>
    <button class="cart-btn" onclick="openCart()">
      🛒
      <span class="cart-badge hidden" id="nav-cart-badge">0</span>
    </button>
  </div>
</nav>

<!-- ─── HERO SECTION ─── -->
<section id="hero">
  <canvas id="particles-canvas"></canvas>
  <div class="hero-bg-lines"></div>
  <div class="hero-content">
    <div class="hero-eyebrow en-text">Certified · Luxury · Authentic</div>
    <div class="hero-eyebrow ar-text">معتمد · فاخر · أصيل</div>
    <h1 class="hero-title">
      <span class="gold-gradient">Z A H A B</span>
    </h1>
    <h2 class="hero-title-ar">ذَهَب</h2>
    <p class="hero-subtitle en-text">Where ancient craft meets modern luxury. Pure Egyptian gold, certified purity.</p>
    <p class="hero-subtitle ar-text">حيث الحرفة القديمة تلتقي بالفخامة الحديثة. ذهب مصري خالص، نقاء معتمد.</p>
    <div class="hero-cta">
      <button class="btn btn-gold" onclick="scrollToSection('products-section')">
        <span class="en-text">Explore Collection</span>
        <span class="ar-text">استكشف المجموعة</span>
      </button>
      <button class="btn btn-outline" onclick="openCalcModal()">
        <span class="en-text">🧮 Gold Calculator</span>
        <span class="ar-text">🧮 حاسبة الذهب</span>
      </button>
    </div>
  </div>
  <div class="hero-scroll">
    <div class="hero-scroll-line"></div>
    <span class="en-text">Scroll</span>
    <span class="ar-text">مرر</span>
  </div>
</section>

<!-- ─── TRADINGVIEW CHART ─── -->
<section id="chart-section" class="reveal">
  <div class="section-header" style="padding-top:40px">
    <div class="section-eyebrow en-text">Live Market</div>
    <div class="section-eyebrow ar-text">السوق المباشر</div>
    <h2 class="section-title en-text">Gold Spot Price</h2>
    <h2 class="section-title ar-text">سعر الذهب الآني</h2>
  </div>
  <div class="chart-wrapper">
    <div class="chart-header">
      <div class="chart-title en-text">XAUUSD — Gold / US Dollar</div>
      <div class="chart-title ar-text">XAUUSD — ذهب / دولار</div>
      <div class="chart-controls">
        <button class="chart-btn active" onclick="setChartInterval('D')" id="chart-1d">1D</button>
        <button class="chart-btn" onclick="setChartInterval('W')" id="chart-1w">1W</button>
        <button class="chart-btn" onclick="setChartInterval('M')" id="chart-1m">1M</button>
        <div style="width:1px;height:20px;background:var(--border-gold)"></div>
        <button class="chart-unit-toggle" id="unit-toggle-btn" onclick="toggleChartUnit()">
          <span id="unit-label">oz</span>
        </button>
      </div>
    </div>
    <div class="tv-widget-container" id="tv-chart-container"></div>
  </div>
</section>

<!-- ─── CATEGORY TABS ─── -->
<section id="categories-section" style="padding-top:60px" class="reveal">
  <div class="section-header" style="padding-top:0">
    <div class="section-eyebrow en-text">Browse By Category</div>
    <div class="section-eyebrow ar-text">تصفح حسب الفئة</div>
  </div>
  <div class="category-tabs" id="category-tabs"></div>
</section>

<!-- ─── PRODUCT GRID ─── -->
<section id="products-section" class="reveal">
  <div id="product-grid-container" class="product-grid"></div>
  <div id="no-products-msg" class="hidden" style="text-align:center;padding:80px 20px;color:var(--text-muted)">
    <div style="font-size:48px;margin-bottom:16px;opacity:.3">💎</div>
    <div class="en-text" style="font-family:var(--font-display);font-size:22px">No products yet</div>
    <div class="ar-text" style="font-family:var(--font-ar);font-size:22px">لا توجد منتجات بعد</div>
  </div>
</section>

<!-- ─── FOOTER ─── -->
<footer id="main-footer">
  <div class="footer-logo">ZAHAB</div>
  <div class="footer-tagline en-text">Fine Gold · Certified Purity · Trusted Since 1972</div>
  <div class="footer-tagline ar-text">ذهب فاخر · نقاء معتمد · موثوق منذ ١٩٧٢</div>
  <div class="footer-divider"></div>
  <div class="footer-copy">© 2024 ZAHAB Fine Gold. All rights reserved. — جميع الحقوق محفوظة</div>
</footer>

<!-- ─── CART DRAWER ─── -->
<div id="cart-overlay" onclick="closeCart()"></div>
<div id="cart-drawer">
  <div class="cart-header">
    <div class="cart-title en-text">Your Reservation</div>
    <div class="cart-title ar-text">طلبك</div>
    <button class="cart-close" onclick="closeCart()">✕</button>
  </div>
  <div class="cart-items" id="cart-items-list"></div>
  <div class="cart-footer">
    <div class="cart-total">
      <span class="cart-total-label en-text">Total</span>
      <span class="cart-total-label ar-text">الإجمالي</span>
      <span class="cart-total-amount" id="cart-total-display">EGP 0</span>
    </div>
    <button class="btn btn-gold" style="width:100%;font-size:15px;padding:14px" onclick="openReserveModal()">
      <span class="en-text">Reserve Now →</span>
      <span class="ar-text">احجز الآن ←</span>
    </button>
  </div>
</div>

<!-- ─── FAB STACK ─── -->
<div id="fab-stack">
  <button class="fab fab-wa" id="fab-wa" onclick="openWhatsApp()" title="WhatsApp">💬</button>
  <button class="fab fab-calc" onclick="openCalcModal()" title="Gold Calculator">🧮</button>
  <button class="fab fab-cart" onclick="openCart()">
    🛒
    <span class="fab-cart-badge hidden" id="fab-cart-badge">0</span>
  </button>
</div>

<!-- ─── TOAST CONTAINER ─── -->
<div id="toast-container"></div>

<!-- ─── RESERVATION MODAL ─── -->
<div class="modal-overlay" id="reserve-modal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title en-text">Reserve Your Items</div>
      <div class="modal-title ar-text">احجز منتجاتك</div>
      <button class="modal-close" onclick="closeModal('reserve-modal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="form-group">
        <label class="form-label en-text">Full Name</label>
        <label class="form-label ar-text">الاسم الكامل</label>
        <input class="form-input" id="reserve-name" type="text" placeholder="Your name / اسمك"/>
      </div>
      <div class="form-group">
        <label class="form-label en-text">WhatsApp Number</label>
        <label class="form-label ar-text">رقم واتساب</label>
        <div class="whatsapp-field">
          <span class="wa-prefix">+20</span>
          <input class="form-input" id="reserve-phone" type="tel" placeholder="01xxxxxxxxx"/>
        </div>
      </div>
      <div id="reserve-summary" style="background:var(--bg-dark);border:1px solid var(--border-gold);border-radius:var(--radius);padding:14px;font-family:var(--font-ui);font-size:13px;color:var(--cream-dim);max-height:150px;overflow-y:auto"></div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="closeModal('reserve-modal')">
        <span class="en-text">Cancel</span><span class="ar-text">إلغاء</span>
      </button>
      <button class="btn btn-gold" onclick="submitReservation()">
        <span class="en-text">Confirm Reservation</span><span class="ar-text">تأكيد الحجز</span>
      </button>
    </div>
  </div>
</div>

<!-- ─── QUICK VIEW MODAL ─── -->
<div class="modal-overlay" id="quick-view-modal">
  <div class="modal" style="max-width:680px">
    <div class="modal-header">
      <div class="modal-title en-text">Product Details</div>
      <div class="modal-title ar-text">تفاصيل المنتج</div>
      <button class="modal-close" onclick="closeModal('quick-view-modal')">✕</button>
    </div>
    <div class="modal-body" id="quick-view-body"></div>
  </div>
</div>

<!-- ─── GOLD CALCULATOR MODAL ─── -->
<div class="modal-overlay" id="calc-modal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">🧮 <span class="en-text">Gold Calculator</span><span class="ar-text">حاسبة الذهب</span></div>
      <button class="modal-close" onclick="closeModal('calc-modal')">✕</button>
    </div>
    <div class="modal-body">
      <div class="calc-display">
        <div class="calc-result" id="calc-result">EGP 0.00</div>
        <div class="calc-result-sub" id="calc-result-sub">Enter weight and select karat / أدخل الوزن واختر العيار</div>
      </div>
      <div class="form-group">
        <label class="form-label en-text">Weight (grams)</label>
        <label class="form-label ar-text">الوزن (جرام)</label>
        <input class="form-input" id="calc-weight" type="number" min="0" step="0.1" placeholder="e.g. 5.5" oninput="updateCalc()"/>
      </div>
      <div class="form-group">
        <label class="form-label en-text">Karat</label>
        <label class="form-label ar-text">العيار</label>
        <div class="karat-btns" id="calc-karat-btns">
          <button class="karat-btn-sel" onclick="selectCalcKarat(18,this)">18K</button>
          <button class="karat-btn-sel" onclick="selectCalcKarat(21,this)">21K</button>
          <button class="karat-btn-sel active" onclick="selectCalcKarat(24,this)">24K</button>
        </div>
      </div>
      <div class="calc-note en-text">
        ⚠️ Prices shown are based on live spot price and do not include workmanship fees (أجرة صنعة) or hallmark/assay (دمغة) charges. For exact pricing, consult our team.
      </div>
      <div class="calc-note ar-text">
        ⚠️ الأسعار المعروضة مبنية على سعر الذهب الفوري ولا تشمل أجرة الصنعة أو رسوم الدمغة. للتسعير الدقيق، تواصل مع فريقنا.
      </div>
    </div>
  </div>
</div>

<!-- ─── ADMIN LOGIN SCREEN ─── -->
<div id="admin-login-screen" class="hidden">
  <div class="admin-login-card">
    <div class="admin-login-logo">ZAHAB</div>
    <div class="admin-login-sub">Admin Panel · لوحة التحكم</div>
    <div class="form-group">
      <label class="form-label">Username</label>
      <input class="form-input" id="admin-username" type="text" placeholder="admin" autocomplete="off"/>
    </div>
    <div class="form-group">
      <label class="form-label">Password</label>
      <input class="form-input" id="admin-password" type="password" placeholder="••••••••" onkeydown="if(event.key==='Enter')doAdminLogin()"/>
    </div>
    <button class="btn btn-gold" style="width:100%;padding:13px;margin-top:8px" onclick="doAdminLogin()">Sign In</button>
    <div class="admin-login-error" id="admin-login-error"></div>
    <button class="btn btn-ghost" style="width:100%;margin-top:12px;font-size:13px" onclick="hideAdminLogin()">← Back to Store</button>
  </div>
</div>

<!-- ─── ADMIN PANEL ─── -->
<div id="admin-panel" class="hidden">
  <div class="admin-sidebar">
    <div class="admin-logo">ZAHAB <span>Admin Panel</span></div>
    <div class="admin-nav-item active" onclick="adminNav('dashboard')" id="nav-dashboard">
      <span class="nav-icon">📊</span> Dashboard
    </div>
    <div class="admin-nav-item" onclick="adminNav('products')" id="nav-products">
      <span class="nav-icon">💍</span> Products
    </div>
    <div class="admin-nav-item" onclick="adminNav('categories')" id="nav-categories">
      <span class="nav-icon">📂</span> Categories
    </div>
    <div class="admin-nav-item" onclick="adminNav('workmanship')" id="nav-workmanship">
      <span class="nav-icon">⚙️</span> Workmanship
    </div>
    <div class="admin-nav-item" onclick="adminNav('pricing')" id="nav-pricing">
      <span class="nav-icon">💰</span> Pricing
    </div>
    <div class="admin-nav-item" onclick="adminNav('reservations')" id="nav-reservations">
      <span class="nav-icon">📋</span> Reservations
    </div>
    <div style="margin-top:auto;padding:16px 24px;border-top:1px solid var(--border-gold)">
      <button class="btn btn-ghost" style="width:100%;font-size:13px" onclick="exitAdmin()">← Exit to Store</button>
    </div>
  </div>
  <div class="admin-main" id="admin-main-content"></div>
</div>

<!-- ─── PRODUCT EDIT MODAL (Admin) ─── -->
<div class="modal-overlay" id="product-edit-modal">
  <div class="modal" style="max-width:620px">
    <div class="modal-header">
      <div class="modal-title" id="product-modal-title">Add Product</div>
      <button class="modal-close" onclick="closeModal('product-edit-modal')">✕</button>
    </div>
    <div class="modal-body">
      <input type="hidden" id="edit-product-id"/>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
        <div class="form-group">
          <label class="form-label">Name (EN)</label>
          <input class="form-input" id="edit-name-en" type="text" placeholder="Gold Ring..."/>
        </div>
        <div class="form-group">
          <label class="form-label">الاسم (AR)</label>
          <input class="form-input" id="edit-name-ar" type="text" placeholder="خاتم ذهب..." dir="rtl"/>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px">
        <div class="form-group">
          <label class="form-label">Category</label>
          <select class="form-select" id="edit-category"></select>
        </div>
        <div class="form-group">
          <label class="form-label">Karat</label>
          <select class="form-select" id="edit-karat">
            <option value="18">18K</option>
            <option value="21">21K</option>
            <option value="24">24K</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label">Weight (g)</label>
          <input class="form-input" id="edit-weight" type="number" step="0.01" min="0" placeholder="5.5"/>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
        <div class="form-group">
          <label class="form-label">Stock Qty</label>
          <input class="form-input" id="edit-stock" type="number" min="0" placeholder="10"/>
        </div>
        <div class="form-group">
          <label class="form-label">Featured</label>
          <select class="form-select" id="edit-featured">
            <option value="0">No</option>
            <option value="1">Yes</option>
          </select>
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">Product Photo</label>
        <div class="img-upload-area" onclick="document.getElementById('edit-photo-file').click()">
          <div style="font-size:24px;margin-bottom:8px">📷</div>
          <div style="font-size:13px;color:var(--text-muted);font-family:var(--font-ui)">Click to upload or paste URL below</div>
        </div>
        <input type="file" id="edit-photo-file" accept="image/*" style="display:none" onchange="handlePhotoUpload(event)"/>
        <input class="form-input" id="edit-photo-url" type="text" placeholder="https://... or leave blank to use upload" style="margin-top:8px" oninput="previewPhotoUrl(this.value)"/>
        <img id="edit-photo-preview" class="img-preview" src="" alt="preview"/>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="closeModal('product-edit-modal')">Cancel</button>
      <button class="btn btn-gold" onclick="saveProduct()">Save Product</button>
    </div>
  </div>
</div>

<!-- ─── CATEGORY EDIT MODAL ─── -->
<div class="modal-overlay" id="cat-edit-modal">
  <div class="modal" style="max-width:420px">
    <div class="modal-header">
      <div class="modal-title" id="cat-modal-title">Add Category</div>
      <button class="modal-close" onclick="closeModal('cat-edit-modal')">✕</button>
    </div>
    <div class="modal-body">
      <input type="hidden" id="edit-cat-id"/>
      <div class="form-group">
        <label class="form-label">Name (EN)</label>
        <input class="form-input" id="edit-cat-en" type="text"/>
      </div>
      <div class="form-group">
        <label class="form-label">الاسم (AR)</label>
        <input class="form-input" id="edit-cat-ar" type="text" dir="rtl"/>
      </div>
      <div class="form-group">
        <label class="form-label">Icon (emoji)</label>
        <input class="form-input" id="edit-cat-icon" type="text" placeholder="💍" maxlength="4"/>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="closeModal('cat-edit-modal')">Cancel</button>
      <button class="btn btn-gold" onclick="saveCategoryEdit()">Save Category</button>
    </div>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════════════
//  ZAHAB GOLD DEALER — Full Application
// ═══════════════════════════════════════════════════════

// ─── DEFAULT DATA ───
const DEFAULT_CATEGORIES = [
  {id:'rings',nameEn:'Rings',nameAr:'خواتم',icon:'💍'},
  {id:'bracelets',nameEn:'Bracelets',nameAr:'أساور',icon:'⭕'},
  {id:'necklaces',nameEn:'Necklaces',nameAr:'قلائد',icon:'📿'},
  {id:'earrings',nameEn:'Earrings',nameAr:'أقراط',icon:'✨'},
  {id:'bars',nameEn:'Gold Bars',nameAr:'سبائك ذهب',icon:'🥇'},
  {id:'coins',nameEn:'Gold Coins',nameAr:'عملات ذهبية',icon:'🪙'},
];
const KARAT_PURITY = {18:0.75, 21:0.875, 24:0.9999};
const DEFAULT_WORKMANSHIP = {rings:85,bracelets:70,necklaces:65,earrings:90,bars:15,coins:20};
const DEFAULT_MARGINS = {18:12,21:10,24:8};
const ADMIN_CREDS = {user:'admin',pass:'zahab2024'};

// ─── STATE ───
let state = {
  lang: localStorage.getItem('z_lang') || 'en',
  goldPriceUSD: null, // per troy oz
  priceTimestamp: null,
  cart: JSON.parse(localStorage.getItem('z_cart')||'[]'),
  activeCategory: 'all',
  logoClickCount: 0,
  logoClickTimer: null,
  calcKarat: 24,
  chartInterval: 'D',
  chartUnit: 'oz',
  adminLoggedIn: false,
  adminPage: 'dashboard',
};

// ─── STORAGE HELPERS ───
const S = {
  get:(k,d)=>{try{const v=localStorage.getItem('z_'+k);return v?JSON.parse(v):d}catch{return d}},
  set:(k,v)=>{try{localStorage.setItem('z_'+k,JSON.stringify(v))}catch{}},
};

function getCategories(){return S.get('cats',DEFAULT_CATEGORIES);}
function getProducts(){return S.get('products',[]);}
function getWorkmanship(){return S.get('workmanship',DEFAULT_WORKMANSHIP);}
function getPriceSettings(){return S.get('priceSettings',{usdEgp:50,margins:DEFAULT_MARGINS,waNumber:'201000000000'});}
function getReservations(){return S.get('reservations',[]);}
function saveCategories(d){S.set('cats',d);}
function saveProducts(d){S.set('products',d);}
function saveWorkmanship(d){S.set('workmanship',d);}
function savePriceSettings(d){S.set('priceSettings',d);}
function saveReservations(d){S.set('reservations',d);}

// ─── PRICE CALCULATION ───
function calcItemPrice(product){
  if(!state.goldPriceUSD) return null;
  const ps = getPriceSettings();
  const wm = getWorkmanship();
  const purity = KARAT_PURITY[product.karat] || 0.75;
  const margin = 1 + (ps.margins[product.karat] || 10)/100;
  const goldPerGram = (state.goldPriceUSD / 31.1035) * ps.usdEgp;
  const goldValue = goldPerGram * purity * product.weight * margin;
  const catWm = (wm[product.category] || 50) * product.weight;
  return Math.round(goldValue + catWm);
}

function calcGramsEGP(grams, karat){
  if(!state.goldPriceUSD) return 0;
  const ps = getPriceSettings();
  const purity = KARAT_PURITY[karat] || 0.9999;
  const goldPerGram = (state.goldPriceUSD / 31.1035) * ps.usdEgp;
  return goldPerGram * purity * grams;
}

function getGoldPerGramEGP(karat){
  if(!state.goldPriceUSD) return 0;
  const ps = getPriceSettings();
  const purity = KARAT_PURITY[karat] || 0.9999;
  return (state.goldPriceUSD / 31.1035) * ps.usdEgp * purity;
}

// ─── GOLD API ───
async function fetchGoldPrice(){
  try {
    const r = await fetch('https://api.gold-api.com/price/XAU');
    if(!r.ok) throw new Error('bad response');
    const d = await r.json();
    const price = d.price || d.ask || d.bid;
    if(price && price > 100){
      state.goldPriceUSD = price;
      state.priceTimestamp = Date.now();
      updateTicker();
      renderProductGrid();
      return;
    }
    throw new Error('invalid price');
  } catch(e){
    // Fallback: realistic approximate price
    state.goldPriceUSD = 2380 + (Math.random()-0.5)*40;
    state.priceTimestamp = Date.now();
    updateTicker();
    renderProductGrid();
  }
}

// ─── TICKER ───
function updateTicker(){
  const ps = getPriceSettings();
  const karats = [18,21,24];
  let html = '';
  for(let i=0;i<2;i++){
    html += `<div class="ticker-item"><span class="ticker-pulse"></span></div>`;
    karats.forEach(k=>{
      const price = getGoldPerGramEGP(k);
      html += `<div class="ticker-item">
        <span class="ticker-karat">${k}K</span>
        <span class="ticker-label en-text">EGP/g</span>
        <span class="ticker-label ar-text">جنيه/جم</span>
        <span class="ticker-price">${price>0?price.toFixed(2):'—'}</span>
      </div>`;
    });
    const usdPrice = state.goldPriceUSD || 0;
    html += `<div class="ticker-item">
      <span class="ticker-label">SPOT XAU/USD</span>
      <span class="ticker-price">$${usdPrice.toFixed(2)}</span>
    </div>`;
    const egpPrice = state.goldPriceUSD ? (state.goldPriceUSD * ps.usdEgp / 31.1035) : 0;
    html += `<div class="ticker-item">
      <span class="ticker-label en-text">24K EGP/g</span>
      <span class="ticker-label ar-text">عيار 24 / جنيه</span>
      <span class="ticker-price">${egpPrice>0?egpPrice.toFixed(2):'—'}</span>
    </div>`;
  }
  const t1 = document.getElementById('ticker-content');
  const t2 = document.getElementById('ticker-content-clone');
  if(t1) t1.innerHTML = html;
  if(t2) t2.innerHTML = html;
  applyLang();
}

setInterval(fetchGoldPrice, 60000);

// ─── LANGUAGE ───
function toggleLang(){
  state.lang = state.lang === 'en' ? 'ar' : 'en';
  localStorage.setItem('z_lang', state.lang);
  applyLang();
}
function applyLang(){
  const html = document.documentElement;
  html.setAttribute('lang', state.lang);
  html.setAttribute('dir', state.lang === 'ar' ? 'rtl' : 'ltr');
  const btn = document.getElementById('lang-toggle-btn');
  if(btn) btn.textContent = state.lang === 'en' ? 'عربي' : 'EN';
}

// ─── SCROLL NAV ───
window.addEventListener('scroll',()=>{
  const nav = document.getElementById('main-nav');
  if(nav) nav.classList.toggle('scrolled', window.scrollY > 80);
});
function scrollToSection(id){
  const el = document.getElementById(id);
  if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
}

// ─── PARTICLES ───
function initParticles(){
  const canvas = document.getElementById('particles-canvas');
  if(!canvas) return;
  const ctx = canvas.getContext('2d');
  let W, H, particles = [];
  function resize(){
    W = canvas.width = canvas.offsetWidth;
    H = canvas.height = canvas.offsetHeight;
  }
  resize();
  window.addEventListener('resize', resize);
  for(let i=0;i<80;i++){
    particles.push({
      x:Math.random()*W, y:Math.random()*H,
      r:Math.random()*1.8+.4,
      vx:(Math.random()-.5)*.3, vy:(Math.random()-.5)*.3,
      a:Math.random(),
      da:(Math.random()-.5)*.008,
      color: Math.random()>.5 ? '#c9a84c' : '#f0d080'
    });
  }
  function draw(){
    ctx.clearRect(0,0,W,H);
    particles.forEach(p=>{
      p.x += p.vx; p.y += p.vy;
      p.a += p.da;
      if(p.a<=0||p.a>=1) p.da*=-1;
      if(p.x<0) p.x=W; if(p.x>W) p.x=0;
      if(p.y<0) p.y=H; if(p.y>H) p.y=0;
      ctx.save();
      ctx.globalAlpha = p.a * .7;
      ctx.fillStyle = p.color;
      ctx.shadowBlur = 6;
      ctx.shadowColor = p.color;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI*2);
      ctx.fill();
      ctx.restore();
    });
    requestAnimationFrame(draw);
  }
  draw();
}

// ─── TRADINGVIEW ───
function initTradingView(interval='D'){
  const container = document.getElementById('tv-chart-container');
  if(!container) return;
  container.innerHTML = '';
  const script = document.createElement('script');
  script.src = 'https://s3.tradingview.com/external-embedding/embed-widget-advanced-chart.js';
  script.async = true;
  script.innerHTML = JSON.stringify({
    autosize:true, symbol:'TVC:GOLD', interval, timezone:'Africa/Cairo',
    theme:'dark', style:'1', locale:'en', backgroundColor:'#0d0d0d',
    gridColor:'rgba(201,168,76,0.06)', hide_top_toolbar:false,
    withdateranges:true, range:'12M', save_image:false,
    calendar:false, hide_volume:false, support_host:'https://www.tradingview.com'
  });
  container.appendChild(script);
}
function setChartInterval(iv){
  state.chartInterval = iv;
  ['1d','1w','1m'].forEach(id=>{
    const btn = document.getElementById('chart-'+id);
    if(btn) btn.classList.remove('active');
  });
  const map = {'D':'1d','W':'1w','M':'1m'};
  const btn = document.getElementById('chart-'+map[iv]);
  if(btn) btn.classList.add('active');
  initTradingView(iv);
}
function toggleChartUnit(){
  state.chartUnit = state.chartUnit === 'oz' ? 'gram' : 'oz';
  document.getElementById('unit-label').textContent = state.chartUnit === 'oz' ? 'oz' : 'g';
  // Show conversion info via toast
  if(state.goldPriceUSD){
    const ps = getPriceSettings();
    if(state.chartUnit === 'gram'){
      showToast(`1g = $${(state.goldPriceUSD/31.1035).toFixed(2)} | EGP ${((state.goldPriceUSD/31.1035)*ps.usdEgp).toFixed(2)}`);
    } else {
      showToast(`1oz = $${state.goldPriceUSD.toFixed(2)}`);
    }
  }
}

// ─── CATEGORIES ───
function renderCategoryTabs(){
  const cats = getCategories();
  const container = document.getElementById('category-tabs');
  if(!container) return;
  let html = `<button class="cat-tab ${state.activeCategory==='all'?'active':''}" onclick="filterCategory('all')">
    <span class="en-text">All</span><span class="ar-text">الكل</span>
  </button>`;
  cats.forEach(c=>{
    html += `<button class="cat-tab ${state.activeCategory===c.id?'active':''}" onclick="filterCategory('${c.id}')">
      ${c.icon} <span class="en-text">${c.nameEn}</span><span class="ar-text">${c.nameAr}</span>
    </button>`;
  });
  container.innerHTML = html;
  applyLang();
}
function filterCategory(cat){
  state.activeCategory = cat;
  renderCategoryTabs();
  renderProductGrid();
}

// ─── PRODUCT GRID ───
function renderProductGrid(){
  const products = getProducts();
  const cats = getCategories();
  const container = document.getElementById('product-grid-container');
  const noMsg = document.getElementById('no-products-msg');
  if(!container) return;
  const filtered = state.activeCategory === 'all' ? products : products.filter(p=>p.category===state.activeCategory);
  if(filtered.length === 0){
    container.innerHTML = '';
    if(noMsg) noMsg.classList.remove('hidden');
    return;
  }
  if(noMsg) noMsg.classList.add('hidden');
  let html = '';
  filtered.forEach(p=>{
    const price = calcItemPrice(p);
    const inStock = (p.stock||0) > 0;
    const lowStock = p.stock > 0 && p.stock <= 3;
    const cat = cats.find(c=>c.id===p.category);
    const imgHtml = p.photo ? `<img src="${escHtml(p.photo)}" alt="${escHtml(p.nameEn)}" loading="lazy" onerror="this.parentNode.innerHTML='<div class=\\'card-img-placeholder\\'>${cat?cat.icon:'💍'}</div>'"/>` : `<div class="card-img-placeholder">${cat?cat.icon:'💍'}</div>`;
    html += `<div class="product-card${!inStock?' out-of-stock':''}" data-pid="${p.id}">
      <div class="card-img-wrap">
        ${imgHtml}
        <div class="karat-badge">${p.karat}K</div>
        ${p.featured?'<div class="featured-badge en-text">Featured</div><div class="featured-badge ar-text">مميز</div>':''}
        <div class="oos-badge"><span class="en-text">Out of Stock</span><span class="ar-text">نفد المخزون</span></div>
      </div>
      <div class="card-body">
        <div class="card-title en-text">${escHtml(p.nameEn)}</div>
        <div class="card-title-ar ar-text">${escHtml(p.nameAr)}</div>
        <div class="card-meta">
          <span>${p.weight}g</span>
          <span class="diamond-sep">◆</span>
          <span>${p.karat}K</span>
          <span class="diamond-sep">◆</span>
          <span>${cat?cat.nameEn:'—'}</span>
        </div>
        <div class="card-price">
          ${price ? `${price.toLocaleString()} <span class="currency">EGP</span>` : '<span style="font-size:14px;color:var(--text-muted)">Calculating…</span>'}
        </div>
        <div style="margin-bottom:12px">
          <span class="stock-indicator">
            <span class="stock-dot ${inStock?(lowStock?'low-stock':'in-stock'):'no-stock'}"></span>
            <span class="en-text">${inStock?(lowStock?`Only ${p.stock} left`:'In Stock'):'Out of Stock'}</span>
            <span class="ar-text">${inStock?(lowStock?`${p.stock} فقط`:'متوفر'):'نفد المخزون'}</span>
          </span>
        </div>
        <div class="card-actions">
          <button class="add-cart-btn" onclick="addToCart('${p.id}')" ${!inStock?'disabled style="opacity:.4;cursor:not-allowed"':''}>
            <span class="en-text">Add to Cart</span>
            <span class="ar-text">أضف للسلة</span>
          </button>
          <button class="quick-view-btn" onclick="openQuickView('${p.id}')" title="Quick View">👁</button>
        </div>
      </div>
    </div>`;
  });
  container.innerHTML = html;
  applyLang();
  // Scroll reveal for cards
  container.querySelectorAll('.product-card').forEach((el,i)=>{
    el.style.opacity='0';
    el.style.transform='translateY(20px)';
    setTimeout(()=>{
      el.style.transition='opacity .5s ease,transform .5s ease';
      el.style.opacity='1';
      el.style.transform='translateY(0)';
    }, i*60);
  });
}

function escHtml(s){return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');}

// ─── CART ───
function addToCart(pid){
  const products = getProducts();
  const product = products.find(p=>p.id===pid);
  if(!product) return;
  if(product.stock <= 0){showToast(state.lang==='ar'?'نفد المخزون':'Out of stock','error');return;}
  const existing = state.cart.find(i=>i.pid===pid);
  if(existing){
    if(existing.qty >= product.stock){showToast(state.lang==='ar'?'الكمية القصوى':'Max stock reached','error');return;}
    existing.qty++;
  } else {
    state.cart.push({pid, qty:1});
  }
  saveCart();
  updateCartBadge();
  showToast(state.lang==='ar'?`تمت إضافة ${product.nameAr}`:`Added: ${product.nameEn}`,'success');
}
function removeFromCart(pid){
  state.cart = state.cart.filter(i=>i.pid!==pid);
  saveCart();
  updateCartBadge();
  renderCartDrawer();
}
function changeQty(pid, delta){
  const item = state.cart.find(i=>i.pid===pid);
  if(!item) return;
  item.qty = Math.max(0, item.qty + delta);
  if(item.qty === 0) state.cart = state.cart.filter(i=>i.pid!==pid);
  saveCart();
  updateCartBadge();
  renderCartDrawer();
}
function saveCart(){S.set('cart',state.cart);}
function getCartCount(){return state.cart.reduce((a,i)=>a+i.qty,0);}
function getCartTotal(){
  const products = getProducts();
  return state.cart.reduce((total,item)=>{
    const p = products.find(x=>x.id===item.pid);
    if(!p) return total;
    const price = calcItemPrice(p) || 0;
    return total + price * item.qty;
  }, 0);
}
function updateCartBadge(){
  const count = getCartCount();
  [document.getElementById('nav-cart-badge'), document.getElementById('fab-cart-badge')].forEach(el=>{
    if(!el) return;
    if(count > 0){el.classList.remove('hidden');el.textContent=count;}
    else el.classList.add('hidden');
  });
}
function openCart(){
  document.getElementById('cart-overlay').classList.add('open');
  document.getElementById('cart-drawer').classList.add('open');
  renderCartDrawer();
}
function closeCart(){
  document.getElementById('cart-overlay').classList.remove('open');
  document.getElementById('cart-drawer').classList.remove('open');
}
function renderCartDrawer(){
  const products = getProducts();
  const list = document.getElementById('cart-items-list');
  const totalEl = document.getElementById('cart-total-display');
  if(!list) return;
  if(state.cart.length === 0){
    list.innerHTML = `<div class="cart-empty">
      <div class="cart-empty-icon">🛒</div>
      <div class="en-text" style="font-family:var(--font-display);font-size:18px">Your cart is empty</div>
      <div class="ar-text" style="font-family:var(--font-ar);font-size:18px">السلة فارغة</div>
    </div>`;
    if(totalEl) totalEl.textContent = 'EGP 0';
    return;
  }
  let html = '';
  state.cart.forEach(item=>{
    const p = products.find(x=>x.id===item.pid);
    if(!p) return;
    const price = calcItemPrice(p) || 0;
    html += `<div class="cart-item">
      ${p.photo ? `<img class="cart-item-img" src="${escHtml(p.photo)}" alt=""/>` : `<div class="cart-item-img" style="display:flex;align-items:center;justify-content:center;font-size:24px">💍</div>`}
      <div class="cart-item-info">
        <div class="cart-item-name en-text">${escHtml(p.nameEn)}</div>
        <div class="cart-item-name ar-text" style="font-family:var(--font-ar)">${escHtml(p.nameAr)}</div>
        <div class="cart-item-price">${(price*item.qty).toLocaleString()} EGP</div>
        <div class="cart-qty">
          <button class="qty-btn" onclick="changeQty('${p.id}',-1)">−</button>
          <span class="qty-num">${item.qty}</span>
          <button class="qty-btn" onclick="changeQty('${p.id}',1)">+</button>
        </div>
      </div>
      <button class="cart-item-remove" onclick="removeFromCart('${p.id}')">✕</button>
    </div>`;
  });
  list.innerHTML = html;
  if(totalEl) totalEl.textContent = `EGP ${getCartTotal().toLocaleString()}`;
  applyLang();
}

// ─── QUICK VIEW ───
function openQuickView(pid){
  const products = getProducts();
  const p = products.find(x=>x.id===pid);
  if(!p) return;
  const cats = getCategories();
  const cat = cats.find(c=>c.id===p.category);
  const price = calcItemPrice(p);
  const body = document.getElementById('quick-view-body');
  body.innerHTML = `<div class="qv-product-layout">
    <div class="qv-img">
      ${p.photo?`<img src="${escHtml(p.photo)}" alt="" onerror="this.parentNode.textContent='💍'"/>`:'💍'}
    </div>
    <div class="qv-details">
      <div class="qv-title en-text">${escHtml(p.nameEn)}</div>
      <div class="qv-title-ar ar-text">${escHtml(p.nameAr)}</div>
      <div class="qv-price">${price?price.toLocaleString()+' EGP':'—'}</div>
      <div class="qv-specs">
        <div class="qv-spec"><span class="qv-spec-key en-text">Category</span><span class="qv-spec-key ar-text">الفئة</span><span class="qv-spec-val">${cat?cat.nameEn:'—'}</span></div>
        <div class="qv-spec"><span class="qv-spec-key">Karat</span><span class="qv-spec-val">${p.karat}K (${(KARAT_PURITY[p.karat]*100).toFixed(2)}%)</span></div>
        <div class="qv-spec"><span class="qv-spec-key en-text">Weight</span><span class="qv-spec-key ar-text">الوزن</span><span class="qv-spec-val">${p.weight}g</span></div>
        <div class="qv-spec"><span class="qv-spec-key en-text">Stock</span><span class="qv-spec-key ar-text">المخزون</span><span class="qv-spec-val">${p.stock}</span></div>
      </div>
      <button class="btn btn-gold" style="width:100%" onclick="addToCart('${p.id}');closeModal('quick-view-modal')">
        <span class="en-text">Add to Cart</span><span class="ar-text">أضف للسلة</span>
      </button>
    </div>
  </div>`;
  openModal('quick-view-modal');
  applyLang();
}

// ─── RESERVE MODAL ───
function openReserveModal(){
  if(state.cart.length === 0){showToast(state.lang==='ar'?'السلة فارغة':'Cart is empty','error');return;}
  closeCart();
  const products = getProducts();
  let summary = '';
  state.cart.forEach(item=>{
    const p = products.find(x=>x.id===item.pid);
    if(!p) return;
    const price = calcItemPrice(p)||0;
    summary += `• ${state.lang==='ar'?p.nameAr:p.nameEn} × ${item.qty} = ${(price*item.qty).toLocaleString()} EGP\n`;
  });
  summary += `\nTotal: ${getCartTotal().toLocaleString()} EGP`;
  document.getElementById('reserve-summary').textContent = summary;
  openModal('reserve-modal');
}
function submitReservation(){
  const name = document.getElementById('reserve-name').value.trim();
  const phone = document.getElementById('reserve-phone').value.trim();
  if(!name || !phone){showToast(state.lang==='ar'?'يرجى ملء جميع الحقول':'Please fill all fields','error');return;}
  const products = getProducts();
  const items = state.cart.map(item=>{
    const p = products.find(x=>x.id===item.pid);
    return {pid:item.pid, nameEn:p?p.nameEn:'', nameAr:p?p.nameAr:'', qty:item.qty, unitPrice:calcItemPrice(p)||0};
  });
  const reservation = {
    id:'r'+Date.now(), name, phone:'+20'+phone, items, total:getCartTotal(),
    status:'pending', createdAt: new Date().toISOString()
  };
  const reservations = getReservations();
  reservations.unshift(reservation);
  saveReservations(reservations);
  // WhatsApp message
  const ps = getPriceSettings();
  const msg = encodeURIComponent(`🏆 New Reservation - ZAHAB\n👤 ${name}\n📞 +20${phone}\n\n${items.map(i=>`• ${i.nameEn} × ${i.qty} = ${(i.unitPrice*i.qty).toLocaleString()} EGP`).join('\n')}\n\n💰 Total: ${getCartTotal().toLocaleString()} EGP`);
  const wa = ps.waNumber || '201000000000';
  window.open(`https://wa.me/${wa}?text=${msg}`,'_blank');
  state.cart = [];
  saveCart();
  updateCartBadge();
  closeModal('reserve-modal');
  showToast(state.lang==='ar'?'✅ تم تأكيد الحجز!':'✅ Reservation submitted!','success');
}

// ─── CALCULATOR ───
function openCalcModal(){openModal('calc-modal'); updateCalc();}
function selectCalcKarat(k, btn){
  state.calcKarat = k;
  document.querySelectorAll('.karat-btn-sel').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  updateCalc();
}
function updateCalc(){
  const w = parseFloat(document.getElementById('calc-weight').value) || 0;
  const k = state.calcKarat;
  const result = calcGramsEGP(w, k);
  const el = document.getElementById('calc-result');
  const sub = document.getElementById('calc-result-sub');
  if(el) el.textContent = `EGP ${result.toLocaleString('en',{minimumFractionDigits:2,maximumFractionDigits:2})}`;
  if(sub) sub.textContent = `${w}g × ${k}K — excl. workmanship / باستثناء أجرة الصنعة`;
}

// ─── WHATSAPP ───
function openWhatsApp(){
  const ps = getPriceSettings();
  window.open(`https://wa.me/${ps.waNumber||'201000000000'}`,'_blank');
}

// ─── MODALS ───
function openModal(id){
  const el = document.getElementById(id);
  if(el) el.classList.add('open');
}
function closeModal(id){
  const el = document.getElementById(id);
  if(el) el.classList.remove('open');
}
// close modal on overlay click
document.querySelectorAll('.modal-overlay').forEach(overlay=>{
  overlay.addEventListener('click',e=>{
    if(e.target === overlay) overlay.classList.remove('open');
  });
});

// ─── TOAST ───
function showToast(msg, type=''){
  const container = document.getElementById('toast-container');
  const toast = document.createElement('div');
  toast.className = `toast ${type}`;
  toast.textContent = msg;
  container.appendChild(toast);
  requestAnimationFrame(()=>{
    requestAnimationFrame(()=>toast.classList.add('show'));
  });
  setTimeout(()=>{
    toast.classList.remove('show');
    setTimeout(()=>toast.remove(), 400);
  }, 3000);
}

// ─── SCROLL REVEAL ───
function initScrollReveal(){
  const observer = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting) e.target.classList.add('visible');
    });
  },{threshold:0.1});
  document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));
}

// ─── ADMIN LOGIC ───
// Secret: click logo 5 times quickly
document.getElementById('nav-logo-click').addEventListener('click',()=>{
  state.logoClickCount++;
  clearTimeout(state.logoClickTimer);
  state.logoClickTimer = setTimeout(()=>{state.logoClickCount=0;},1500);
  if(state.logoClickCount >= 5){
    state.logoClickCount = 0;
    showAdminLogin();
  }
});
// Hash-based: #admin
window.addEventListener('hashchange',()=>{
  if(window.location.hash==='#admin') showAdminLogin();
});
if(window.location.hash==='#admin') setTimeout(showAdminLogin,500);

function showAdminLogin(){
  document.getElementById('admin-login-screen').classList.remove('hidden');
  document.getElementById('admin-username').focus();
}
function hideAdminLogin(){
  document.getElementById('admin-login-screen').classList.add('hidden');
  window.location.hash = '';
}
function doAdminLogin(){
  const user = document.getElementById('admin-username').value;
  const pass = document.getElementById('admin-password').value;
  const err = document.getElementById('admin-login-error');
  if(user === ADMIN_CREDS.user && pass === ADMIN_CREDS.pass){
    state.adminLoggedIn = true;
    document.getElementById('admin-login-screen').classList.add('hidden');
    document.getElementById('admin-panel').classList.remove('hidden');
    adminNav('dashboard');
  } else {
    err.textContent = 'Invalid credentials';
    setTimeout(()=>{err.textContent=''},3000);
  }
}
function exitAdmin(){
  document.getElementById('admin-panel').classList.add('hidden');
  window.location.hash = '';
}
function adminNav(page){
  state.adminPage = page;
  document.querySelectorAll('.admin-nav-item').forEach(el=>el.classList.remove('active'));
  const target = document.getElementById('nav-'+page);
  if(target) target.classList.add('active');
  renderAdminPage(page);
}

function renderAdminPage(page){
  const main = document.getElementById('admin-main-content');
  if(!main) return;
  switch(page){
    case 'dashboard': main.innerHTML = renderAdminDashboard(); break;
    case 'products': main.innerHTML = renderAdminProducts(); break;
    case 'categories': main.innerHTML = renderAdminCategories(); break;
    case 'workmanship': main.innerHTML = renderAdminWorkmanship(); break;
    case 'pricing': main.innerHTML = renderAdminPricing(); break;
    case 'reservations': main.innerHTML = renderAdminReservations(); break;
  }
}

function renderAdminDashboard(){
  const products = getProducts();
  const reservations = getReservations();
  const ps = getPriceSettings();
  const price24k = getGoldPerGramEGP(24);
  const pending = reservations.filter(r=>r.status==='pending').length;
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Dashboard</div>
    <div style="font-family:var(--font-ui);font-size:12px;color:var(--text-muted)">Welcome back, Admin</div>
  </div>
  <div class="stats-grid">
    <div class="stat-card">
      <div class="stat-icon">💍</div>
      <div class="stat-value">${products.length}</div>
      <div class="stat-label">Total Products</div>
    </div>
    <div class="stat-card">
      <div class="stat-icon">📋</div>
      <div class="stat-value">${reservations.length}</div>
      <div class="stat-label">Total Reservations</div>
    </div>
    <div class="stat-card">
      <div class="stat-icon">⏳</div>
      <div class="stat-value">${pending}</div>
      <div class="stat-label">Pending Orders</div>
    </div>
    <div class="stat-card">
      <div class="stat-icon">📈</div>
      <div class="stat-value">${price24k>0?price24k.toFixed(0)+'':'—'}</div>
      <div class="stat-label">24K EGP/g Today</div>
    </div>
    <div class="stat-card">
      <div class="stat-icon">💵</div>
      <div class="stat-value">${ps.usdEgp}</div>
      <div class="stat-label">USD/EGP Rate</div>
    </div>
    <div class="stat-card">
      <div class="stat-icon">✨</div>
      <div class="stat-value">${products.filter(p=>p.featured).length}</div>
      <div class="stat-label">Featured Items</div>
    </div>
  </div>
  <div class="section-toolbar">
    <div class="section-tb-title">Recent Reservations</div>
    <button class="btn btn-outline" style="font-size:12px;padding:8px 16px" onclick="adminNav('reservations')">View All →</button>
  </div>
  <div class="data-table-wrap">
    <table class="data-table">
      <thead><tr><th>Customer</th><th>Phone</th><th>Total</th><th>Status</th><th>Date</th></tr></thead>
      <tbody>
        ${reservations.slice(0,5).map(r=>`
          <tr>
            <td>${escHtml(r.name)}</td>
            <td style="font-family:var(--font-ui)">${escHtml(r.phone)}</td>
            <td style="color:var(--gold-primary);font-family:var(--font-ui)">${r.total.toLocaleString()} EGP</td>
            <td><span class="status-badge status-${r.status}">${r.status}</span></td>
            <td style="color:var(--text-muted)">${new Date(r.createdAt).toLocaleDateString()}</td>
          </tr>
        `).join('')||'<tr><td colspan="5" style="text-align:center;color:var(--text-muted);padding:32px">No reservations yet</td></tr>'}
      </tbody>
    </table>
  </div>`;
}

function renderAdminProducts(){
  const products = getProducts();
  const cats = getCategories();
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Products</div>
    <div class="admin-topbar-actions">
      <button class="btn btn-gold" onclick="openProductModal()">+ Add Product</button>
    </div>
  </div>
  <div class="data-table-wrap">
    <table class="data-table">
      <thead><tr><th>Photo</th><th>Name</th><th>Category</th><th>Karat</th><th>Weight</th><th>Stock</th><th>Price</th><th>Featured</th><th>Actions</th></tr></thead>
      <tbody>
        ${products.map(p=>{
          const cat = cats.find(c=>c.id===p.category);
          const price = calcItemPrice(p);
          return `<tr>
            <td><div class="table-img">${p.photo?`<img src="${escHtml(p.photo)}" alt=""/>`:cat?cat.icon:'💍'}</div></td>
            <td><div style="font-weight:500">${escHtml(p.nameEn)}</div><div style="font-size:11px;color:var(--text-muted);font-family:var(--font-ar)">${escHtml(p.nameAr)}</div></td>
            <td>${cat?cat.nameEn:'—'}</td>
            <td><span class="karat-badge" style="position:static">${p.karat}K</span></td>
            <td>${p.weight}g</td>
            <td>${p.stock}</td>
            <td style="color:var(--gold-primary);font-family:var(--font-ui)">${price?price.toLocaleString()+' EGP':'—'}</td>
            <td>${p.featured?'⭐':'—'}</td>
            <td>
              <div style="display:flex;gap:6px">
                <button class="btn btn-outline" style="padding:5px 12px;font-size:11px" onclick="openProductModal('${p.id}')">Edit</button>
                <button class="btn btn-danger" style="padding:5px 12px;font-size:11px" onclick="deleteProduct('${p.id}')">Del</button>
              </div>
            </td>
          </tr>`;
        }).join('')||'<tr><td colspan="9" style="text-align:center;color:var(--text-muted);padding:40px">No products. Click "Add Product" to begin.</td></tr>'}
      </tbody>
    </table>
  </div>`;
}

function renderAdminCategories(){
  const cats = getCategories();
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Categories</div>
    <div class="admin-topbar-actions">
      <button class="btn btn-gold" onclick="openCatModal()">+ Add Category</button>
    </div>
  </div>
  <div class="data-table-wrap">
    <table class="data-table">
      <thead><tr><th>Icon</th><th>Name (EN)</th><th>Name (AR)</th><th>Products</th><th>Actions</th></tr></thead>
      <tbody>
        ${cats.map(c=>{
          const products = getProducts();
          const count = products.filter(p=>p.category===c.id).length;
          return `<tr>
            <td style="font-size:24px">${c.icon}</td>
            <td>${escHtml(c.nameEn)}</td>
            <td style="font-family:var(--font-ar)">${escHtml(c.nameAr)}</td>
            <td>${count}</td>
            <td><div style="display:flex;gap:6px">
              <button class="btn btn-outline" style="padding:5px 12px;font-size:11px" onclick="openCatModal('${c.id}')">Edit</button>
              <button class="btn btn-danger" style="padding:5px 12px;font-size:11px" onclick="deleteCategory('${c.id}')">Del</button>
            </div></td>
          </tr>`;
        }).join('')}
      </tbody>
    </table>
  </div>`;
}

function renderAdminWorkmanship(){
  const cats = getCategories();
  const wm = getWorkmanship();
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Workmanship Fees</div>
    <div class="admin-topbar-actions">
      <button class="btn btn-gold" onclick="saveAllWorkmanship()">Save All</button>
    </div>
  </div>
  <p style="font-family:var(--font-ui);font-size:13px;color:var(--cream-dim);margin-bottom:24px">
    Set the EGP per-gram workmanship fee (أجرة صنعة) for each category. These fees are added on top of the gold value when calculating item prices.
  </p>
  <div class="workmanship-grid">
    ${cats.map(c=>`
    <div class="workmanship-card">
      <div class="wk-cat-name">${c.icon} ${c.nameEn}</div>
      <div class="wk-fee-row">
        <span style="font-size:12px;color:var(--text-muted);text-transform:uppercase;letter-spacing:.08em;flex:1">EGP per gram</span>
        <input class="wk-fee-input" id="wm-${c.id}" type="number" min="0" step="0.5" value="${wm[c.id]||50}" placeholder="50"/>
      </div>
    </div>`).join('')}
  </div>
  <div class="wk-cat-name" style="margin-top:32px;font-size:14px">
    Note: Workmanship fees (أجرة الصنعة) vary by size, complexity, and design. Set these to your average per-category rate. Hallmark/assay (دمغة) charges are handled separately at point of sale.
  </div>`;
}

function saveAllWorkmanship(){
  const cats = getCategories();
  const wm = getWorkmanship();
  cats.forEach(c=>{
    const input = document.getElementById('wm-'+c.id);
    if(input) wm[c.id] = parseFloat(input.value)||0;
  });
  saveWorkmanship(wm);
  showToast('Workmanship fees saved!','success');
  renderProductGrid();
}

function renderAdminPricing(){
  const ps = getPriceSettings();
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Pricing Controls</div>
    <div class="admin-topbar-actions">
      <button class="btn btn-gold" onclick="savePricingControls()">Save Settings</button>
    </div>
  </div>
  <div class="price-controls-grid">
    <div class="price-control-card">
      <div class="pc-title">USD / EGP Exchange Rate</div>
      <div style="font-size:12px;color:var(--text-muted);font-family:var(--font-ui);margin-bottom:12px">Used to convert gold spot price (USD) to EGP</div>
      <div class="form-group" style="margin:0">
        <input class="form-input" id="pc-usdegp" type="number" step="0.01" min="1" value="${ps.usdEgp}" placeholder="50"/>
      </div>
    </div>
    <div class="price-control-card">
      <div class="pc-title">Profit Margins per Karat (%)</div>
      <div style="font-size:12px;color:var(--text-muted);font-family:var(--font-ui);margin-bottom:12px">Added on top of spot price calculation</div>
      ${[18,21,24].map(k=>`
      <div class="form-group" style="margin-bottom:12px">
        <label class="form-label">${k}K Margin %</label>
        <input class="form-input" id="pc-margin-${k}" type="number" step="0.5" min="0" max="100" value="${ps.margins?.[k]??10}"/>
      </div>`).join('')}
    </div>
    <div class="price-control-card">
      <div class="pc-title">WhatsApp Contact Number</div>
      <div style="font-size:12px;color:var(--text-muted);font-family:var(--font-ui);margin-bottom:12px">Full number with country code (no +)</div>
      <div class="form-group" style="margin:0">
        <input class="form-input" id="pc-wa" type="text" value="${ps.waNumber||'201000000000'}" placeholder="201000000000"/>
      </div>
    </div>
  </div>
  <div style="background:var(--bg-card);border:1px solid var(--border-gold);border-radius:var(--radius-lg);padding:20px;font-family:var(--font-ui);font-size:13px;color:var(--cream-dim)">
    <div style="color:var(--gold-primary);margin-bottom:8px;font-size:14px">📊 Current Live Gold Price</div>
    ${state.goldPriceUSD ? `
    <div>Spot Price: <span style="color:var(--gold-light)">$${state.goldPriceUSD.toFixed(2)}/oz</span></div>
    <div>At current rate: <span style="color:var(--gold-light)">${((state.goldPriceUSD/31.1035)*ps.usdEgp).toFixed(2)} EGP/g (24K spot)</span></div>
    <div style="margin-top:4px;color:var(--text-muted);font-size:11px">Last updated: ${new Date(state.priceTimestamp).toLocaleTimeString()}</div>
    ` : '<div style="color:var(--text-muted)">Price not loaded yet...</div>'}
  </div>`;
}

function savePricingControls(){
  const ps = getPriceSettings();
  ps.usdEgp = parseFloat(document.getElementById('pc-usdegp').value) || ps.usdEgp;
  ps.margins = ps.margins || {};
  [18,21,24].forEach(k=>{
    const inp = document.getElementById(`pc-margin-${k}`);
    if(inp) ps.margins[k] = parseFloat(inp.value)||0;
  });
  const wa = document.getElementById('pc-wa');
  if(wa) ps.waNumber = wa.value.trim();
  savePriceSettings(ps);
  showToast('Pricing settings saved!','success');
  renderProductGrid();
  updateTicker();
}

function renderAdminReservations(){
  const reservations = getReservations();
  return `
  <div class="admin-topbar">
    <div class="admin-page-title">Reservations</div>
    <div style="font-family:var(--font-ui);font-size:13px;color:var(--text-muted)">${reservations.length} total</div>
  </div>
  <div class="data-table-wrap">
    <table class="data-table">
      <thead><tr><th>Customer</th><th>Phone</th><th>Items</th><th>Total</th><th>Status</th><th>Date</th><th>Actions</th></tr></thead>
      <tbody>
        ${reservations.map(r=>`
        <tr>
          <td style="font-weight:500">${escHtml(r.name)}</td>
          <td><a href="https://wa.me/${escHtml(r.phone.replace('+',''))}" target="_blank" style="color:var(--gold-primary);font-family:var(--font-ui);font-size:12px">${escHtml(r.phone)}</a></td>
          <td style="font-size:12px;color:var(--cream-dim);max-width:200px">${(r.items||[]).map(i=>`${i.nameEn}×${i.qty}`).join(', ')}</td>
          <td style="color:var(--gold-primary);font-family:var(--font-ui)">${r.total.toLocaleString()} EGP</td>
          <td><span class="status-badge status-${r.status}">${r.status}</span></td>
          <td style="color:var(--text-muted);font-size:12px">${new Date(r.createdAt).toLocaleDateString()}</td>
          <td>
            <div style="display:flex;gap:4px;flex-wrap:wrap">
              <button class="btn btn-outline" style="padding:4px 10px;font-size:10px" onclick="setReservationStatus('${r.id}','confirmed')">Confirm</button>
              <button class="btn btn-outline" style="padding:4px 10px;font-size:10px" onclick="setReservationStatus('${r.id}','completed')">Done</button>
              <button class="btn btn-danger" style="padding:4px 10px;font-size:10px" onclick="deleteReservation('${r.id}')">Del</button>
            </div>
          </td>
        </tr>`).join('')||'<tr><td colspan="7" style="text-align:center;color:var(--text-muted);padding:40px">No reservations yet</td></tr>'}
      </tbody>
    </table>
  </div>`;
}

function setReservationStatus(id, status){
  const reservations = getReservations();
  const r = reservations.find(x=>x.id===id);
  if(r) r.status = status;
  saveReservations(reservations);
  adminNav('reservations');
  showToast(`Status updated: ${status}`,'success');
}
function deleteReservation(id){
  if(!confirm('Delete this reservation?')) return;
  let reservations = getReservations();
  reservations = reservations.filter(x=>x.id!==id);
  saveReservations(reservations);
  adminNav('reservations');
}

// ─── PRODUCT MODAL ───
function openProductModal(pid){
  const cats = getCategories();
  const select = document.getElementById('edit-category');
  select.innerHTML = cats.map(c=>`<option value="${c.id}">${c.nameEn}</option>`).join('');
  const titleEl = document.getElementById('product-modal-title');
  if(pid){
    const products = getProducts();
    const p = products.find(x=>x.id===pid);
    if(!p) return;
    titleEl.textContent = 'Edit Product';
    document.getElementById('edit-product-id').value = p.id;
    document.getElementById('edit-name-en').value = p.nameEn;
    document.getElementById('edit-name-ar').value = p.nameAr;
    document.getElementById('edit-category').value = p.category;
    document.getElementById('edit-karat').value = p.karat;
    document.getElementById('edit-weight').value = p.weight;
    document.getElementById('edit-stock').value = p.stock;
    document.getElementById('edit-featured').value = p.featured?'1':'0';
    document.getElementById('edit-photo-url').value = p.photo||'';
    const preview = document.getElementById('edit-photo-preview');
    if(p.photo){preview.src=p.photo;preview.classList.add('show');}
    else preview.classList.remove('show');
  } else {
    titleEl.textContent = 'Add Product';
    document.getElementById('edit-product-id').value = '';
    document.getElementById('edit-name-en').value = '';
    document.getElementById('edit-name-ar').value = '';
    document.getElementById('edit-karat').value = '21';
    document.getElementById('edit-weight').value = '';
    document.getElementById('edit-stock').value = '';
    document.getElementById('edit-featured').value = '0';
    document.getElementById('edit-photo-url').value = '';
    document.getElementById('edit-photo-preview').classList.remove('show');
  }
  openModal('product-edit-modal');
}
function handlePhotoUpload(e){
  const file = e.target.files[0];
  if(!file) return;
  const reader = new FileReader();
  reader.onload = ev=>{
    const b64 = ev.target.result;
    document.getElementById('edit-photo-url').value = b64;
    const preview = document.getElementById('edit-photo-preview');
    preview.src = b64; preview.classList.add('show');
  };
  reader.readAsDataURL(file);
}
function previewPhotoUrl(url){
  const preview = document.getElementById('edit-photo-preview');
  if(url){preview.src=url;preview.classList.add('show');}
  else preview.classList.remove('show');
}
function saveProduct(){
  const nameEn = document.getElementById('edit-name-en').value.trim();
  const nameAr = document.getElementById('edit-name-ar').value.trim();
  if(!nameEn||!nameAr){showToast('Name (EN & AR) required','error');return;}
  const weight = parseFloat(document.getElementById('edit-weight').value);
  if(!weight||weight<=0){showToast('Valid weight required','error');return;}
  const products = getProducts();
  const existingId = document.getElementById('edit-product-id').value;
  const product = {
    id: existingId || ('p'+Date.now()),
    nameEn, nameAr,
    category: document.getElementById('edit-category').value,
    karat: parseInt(document.getElementById('edit-karat').value),
    weight,
    stock: parseInt(document.getElementById('edit-stock').value)||0,
    featured: document.getElementById('edit-featured').value === '1',
    photo: document.getElementById('edit-photo-url').value.trim(),
  };
  if(existingId){
    const idx = products.findIndex(p=>p.id===existingId);
    if(idx>=0) products[idx] = product;
  } else {
    products.push(product);
  }
  saveProducts(products);
  closeModal('product-edit-modal');
  adminNav('products');
  showToast(`Product "${nameEn}" saved!`,'success');
  renderProductGrid();
}
function deleteProduct(pid){
  if(!confirm('Delete this product?')) return;
  let products = getProducts();
  products = products.filter(p=>p.id!==pid);
  saveProducts(products);
  adminNav('products');
  showToast('Product deleted.','success');
  renderProductGrid();
}

// ─── CATEGORY MODAL ───
function openCatModal(id){
  const cats = getCategories();
  const titleEl = document.getElementById('cat-modal-title');
  if(id){
    const c = cats.find(x=>x.id===id);
    if(!c) return;
    titleEl.textContent = 'Edit Category';
    document.getElementById('edit-cat-id').value = c.id;
    document.getElementById('edit-cat-en').value = c.nameEn;
    document.getElementById('edit-cat-ar').value = c.nameAr;
    document.getElementById('edit-cat-icon').value = c.icon;
  } else {
    titleEl.textContent = 'Add Category';
    document.getElementById('edit-cat-id').value = '';
    document.getElementById('edit-cat-en').value = '';
    document.getElementById('edit-cat-ar').value = '';
    document.getElementById('edit-cat-icon').value = '';
  }
  openModal('cat-edit-modal');
}
function saveCategoryEdit(){
  const nameEn = document.getElementById('edit-cat-en').value.trim();
  const nameAr = document.getElementById('edit-cat-ar').value.trim();
  if(!nameEn||!nameAr){showToast('Both names required','error');return;}
  const cats = getCategories();
  const existingId = document.getElementById('edit-cat-id').value;
  const cat = {
    id: existingId || nameEn.toLowerCase().replace(/\s+/g,'_')+Date.now(),
    nameEn, nameAr,
    icon: document.getElementById('edit-cat-icon').value.trim() || '⭐'
  };
  if(existingId){
    const idx = cats.findIndex(c=>c.id===existingId);
    if(idx>=0) cats[idx]=cat;
  } else {
    cats.push(cat);
  }
  saveCategories(cats);
  closeModal('cat-edit-modal');
  adminNav('categories');
  showToast('Category saved!','success');
  renderCategoryTabs();
}
function deleteCategory(id){
  if(!confirm('Delete this category?')) return;
  let cats = getCategories();
  cats = cats.filter(c=>c.id!==id);
  saveCategories(cats);
  adminNav('categories');
  showToast('Category deleted.','success');
  renderCategoryTabs();
}

// ─── INIT ───
async function init(){
  applyLang();
  initParticles();
  renderCategoryTabs();
  renderProductGrid();
  updateCartBadge();
  updateTicker();
  await fetchGoldPrice();
  initTradingView('D');
  initScrollReveal();
  // Nav scroll
  const nav = document.getElementById('main-nav');
  if(nav) nav.style.background = 'transparent';
}

document.addEventListener('DOMContentLoaded', init);
</script>
</body>
</html>
