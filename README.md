<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>STARK AI STUDIO — Affordable Websites &amp; 24/7 AI Employees</title>
  <style>
    /* =========================================
       1. DESIGN TOKENS & RESET
       ========================================= */
    :root {
      --bg-obsidian: #06080f;
      --bg-panel: #0c111d;
      --bg-card: #111827;
      --bg-card-hover: #162033;
      --border-subtle: rgba(148, 163, 184, 0.14);
      --border-cyan: rgba(34, 211, 238, 0.45);
      --border-gold: rgba(251, 191, 36, 0.45);
      --cyan: #22d3ee;
      --cyan-dim: rgba(34, 211, 238, 0.12);
      --gold: #fbbf24;
      --gold-dim: rgba(251, 191, 36, 0.12);
      --green: #4ade80;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --text-dim: #64748b;
      --radius-sm: 10px;
      --radius-md: 16px;
      --radius-lg: 22px;
      --radius-full: 999px;
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --transition: 0.25s ease;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: var(--font-sans);
      background:
        radial-gradient(circle at 12% 10%, rgba(34, 211, 238, 0.08), transparent 36%),
        radial-gradient(circle at 88% 18%, rgba(251, 191, 36, 0.07), transparent 34%),
        var(--bg-obsidian);
      color: var(--text-main);
      line-height: 1.6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      background: none;
      color: inherit;
    }

    .container {
      width: 100%;
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 20px;
    }

    .section {
      padding: 72px 0;
    }

    .gradient-cyan {
      background: linear-gradient(135deg, #67e8f9, #06b6d4);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .gradient-gold {
      background: linear-gradient(135deg, #fde68a, #f59e0b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 14px;
      border-radius: var(--radius-full);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      background: var(--cyan-dim);
      border: 1px solid var(--border-cyan);
      color: var(--cyan);
    }

    .badge.gold {
      background: var(--gold-dim);
      border-color: var(--border-gold);
      color: var(--gold);
    }

    /* =========================================
       2. BUTTONS
       ========================================= */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 22px;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.94rem;
      transition: transform var(--transition), box-shadow var(--transition), background var(--transition);
      white-space: nowrap;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-sm {
      padding: 8px 14px;
      font-size: 0.84rem;
    }

    .btn-cyan {
      background: linear-gradient(135deg, #22d3ee, #0891b2);
      color: #041016;
      box-shadow: 0 8px 24px rgba(34, 211, 238, 0.25);
    }

    .btn-gold {
      background: linear-gradient(135deg, #fbbf24, #d97706);
      color: #160c02;
      box-shadow: 0 8px 24px rgba(251, 191, 36, 0.25);
    }

    .btn-outline {
      border: 1px solid var(--border-subtle);
      background: rgba(17, 24, 39, 0.7);
      color: var(--text-main);
    }

    .btn-outline:hover {
      border-color: var(--border-cyan);
      color: var(--cyan);
    }

    /* =========================================
       3. NAVBAR
       ========================================= */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 50;
      backdrop-filter: blur(14px);
      background: rgba(6, 8, 15, 0.84);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 70px;
      gap: 16px;
    }

    .brand {
      font-weight: 900;
      font-size: 1.15rem;
      letter-spacing: 0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 22px;
      font-size: 0.9rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .nav-links a:hover {
      color: var(--cyan);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .cart-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      background: var(--cyan-dim);
      border: 1px solid var(--border-cyan);
      color: var(--cyan);
      font-weight: 700;
      font-size: 0.86rem;
    }

    .cart-count {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 22px;
      height: 22px;
      padding: 0 6px;
      border-radius: var(--radius-full);
      background: var(--cyan);
      color: #041016;
      font-size: 0.76rem;
      font-weight: 900;
      font-family: var(--font-mono);
    }

    .mobile-menu-btn {
      display: none;
      font-size: 1.4rem;
      padding: 6px 10px;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
    }

    @media (max-width: 900px) {
      .nav-links {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        right: 0;
        flex-direction: column;
        background: var(--bg-panel);
        border-bottom: 1px solid var(--border-subtle);
        padding: 18px 20px;
      }
      .nav-links.open {
        display: flex;
      }
      .mobile-menu-btn {
        display: inline-flex;
      }
      .nav-actions .js-tel-link {
        display: none;
      }
    }

    /* =========================================
       4. HERO SECTION
       ========================================= */
    .hero {
      padding: 78px 0 60px;
      text-align: center;
    }

    .hero h1 {
      font-size: clamp(2.1rem, 5vw, 3.8rem);
      line-height: 1.12;
      font-weight: 900;
      margin: 18px auto 18px;
      max-width: 880px;
    }

    .hero p {
      font-size: clamp(1rem, 2vw, 1.18rem);
      color: var(--text-muted);
      max-width: 680px;
      margin: 0 auto 30px;
    }

    .hero-cta {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-bottom: 42px;
    }

    .hero-stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 16px;
      max-width: 820px;
      margin: 0 auto;
    }

    .stat-card {
      background: rgba(17, 24, 39, 0.72);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 18px;
    }

    .stat-value {
      font-size: 1.55rem;
      font-weight: 900;
      font-family: var(--font-mono);
      color: var(--cyan);
    }

    .stat-label {
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* =========================================
       5. SECTION HEADERS
       ========================================= */
    .section-header {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 40px;
    }

    .section-title {
      font-size: clamp(1.75rem, 3.5vw, 2.5rem);
      font-weight: 900;
      margin: 12px 0 10px;
      line-height: 1.2;
    }

    .section-subtitle {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* =========================================
       6. FILTER TABS & CATALOG
       ========================================= */
    .filter-tabs {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 32px;
    }

    .tab-btn {
      padding: 9px 18px;
      border-radius: var(--radius-full);
      border: 1px solid var(--border-subtle);
      background: var(--bg-card);
      color: var(--text-muted);
      font-weight: 700;
      font-size: 0.88rem;
      transition: var(--transition);
    }

    .tab-btn.active,
    .tab-btn:hover {
      border-color: var(--border-cyan);
      background: var(--cyan-dim);
      color: var(--cyan);
    }

    .catalog-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 22px;
    }

    .product-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
      display: flex;
      flex-direction: column;
      transition: transform var(--transition), border-color var(--transition), background var(--transition);
    }

    .product-card:hover {
      transform: translateY(-5px);
      border-color: var(--border-cyan);
      background: var(--bg-card-hover);
    }

    .product-card.featured {
      border-color: var(--border-gold);
      background: linear-gradient(180deg, rgba(251, 191, 36, 0.08), var(--bg-card) 55%);
    }

    .card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .card-icon {
      font-size: 1.9rem;
    }

    .card-tag {
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      padding: 4px 10px;
      border-radius: var(--radius-full);
      background: rgba(148, 163, 184, 0.14);
      color: var(--cyan);
    }

    .product-card.featured .card-tag {
      background: var(--gold-dim);
      color: var(--gold);
    }

    .card-title {
      font-size: 1.24rem;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .card-desc {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 16px;
    }

    .card-price {
      display: flex;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .price-amount {
      font-size: 2rem;
      font-weight: 900;
      color: var(--cyan);
      font-family: var(--font-mono);
    }

    .product-card.featured .price-amount {
      color: var(--gold);
    }

    .price-original {
      font-size: 0.95rem;
      color: var(--text-dim);
      text-decoration: line-through;
      font-family: var(--font-mono);
    }

    .save-pill {
      display: inline-block;
      margin-left: auto;
      padding: 3px 9px;
      border-radius: var(--radius-full);
      font-size: 0.72rem;
      font-weight: 800;
      background: rgba(34, 197, 94, 0.16);
      color: var(--green);
      border: 1px solid rgba(34, 197, 94, 0.35);
    }

    .price-period {
      font-size: 0.88rem;
      color: var(--text-dim);
      font-weight: 600;
    }

    .card-features {
      list-style: none;
      margin-bottom: 20px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      font-size: 0.88rem;
      color: #cbd5e1;
      flex: 1;
    }

    .card-features li::before {
      content: "✓ ";
      color: var(--green);
      font-weight: 900;
    }

    /* =========================================
       7. AI EMPLOYEE LIVE DEMO
       ========================================= */
    .demo-shell {
      background: var(--bg-panel);
      border: 1px solid var(--border-cyan);
      border-radius: var(--radius-lg);
      overflow: hidden;
      max-width: 820px;
      margin: 0 auto;
    }

    .demo-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 14px 18px;
      background: rgba(17, 24, 39, 0.9);
      border-bottom: 1px solid var(--border-subtle);
    }

    .persona-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .persona-btn {
      padding: 6px 12px;
      border-radius: var(--radius-full);
      font-size: 0.8rem;
      font-weight: 700;
      border: 1px solid var(--border-subtle);
      color: var(--text-muted);
    }

    .persona-btn.active {
      border-color: var(--border-gold);
      background: var(--gold-dim);
      color: var(--gold);
    }

    .chat-box {
      height: 290px;
      overflow-y: auto;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .msg {
      max-width: 82%;
      padding: 11px 15px;
      border-radius: 14px;
      font-size: 0.9rem;
      line-height: 1.5;
    }

    .msg.ai {
      align-self: flex-start;
      background: #172033;
      border: 1px solid var(--border-subtle);
      color: #e2e8f0;
    }

    .msg.user {
      align-self: flex-end;
      background: linear-gradient(135deg, #0891b2, #0e7490);
      color: #fff;
    }

    .chat-input-row {
      display: flex;
      gap: 10px;
      padding: 14px 18px;
      border-top: 1px solid var(--border-subtle);
      background: rgba(17, 24, 39, 0.7);
    }

    .chat-input-row input {
      flex: 1;
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      color: #fff;
      font-size: 0.92rem;
      outline: none;
    }

    .chat-input-row input:focus {
      border-color: var(--cyan);
    }

    /* =========================================
       8. PORTFOLIO
       ========================================= */
    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .portfolio-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 22px;
      transition: var(--transition);
    }

    .portfolio-card:hover {
      border-color: var(--border-gold);
      transform: translateY(-4px);
    }

    /* =========================================
       9. HOW IT WORKS, WHY US & FAQ
       ========================================= */
    .steps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
      margin-top: 24px;
    }

    .step-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 24px;
      transition: var(--transition);
    }

    .step-card:hover {
      border-color: var(--border-cyan);
      transform: translateY(-4px);
    }

    .step-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--cyan-dim);
      border: 1px solid var(--border-cyan);
      color: var(--cyan);
      font-weight: 900;
      font-family: var(--font-mono);
      margin-bottom: 14px;
    }

    .why-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
    }

    .why-card {
      background: rgba(17, 24, 39, 0.7);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 20px;
      text-align: center;
    }

    .why-icon {
      font-size: 1.8rem;
      margin-bottom: 10px;
    }

    .faq-list {
      max-width: 780px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .faq-item {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      overflow: hidden;
      transition: border-color var(--transition);
    }

    .faq-item.open {
      border-color: var(--border-cyan);
    }

    .faq-q {
      width: 100%;
      text-align: left;
      padding: 18px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
      font-size: 0.98rem;
      color: #fff;
    }

    .faq-a {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease, padding 0.3s ease;
      padding: 0 20px;
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .faq-item.open .faq-a {
      max-height: 220px;
      padding: 0 20px 18px;
    }

    /* =========================================
       10. CONTACT CTA & FOOTER
       ========================================= */
    .cta-box {
      text-align: center;
      padding: 52px 24px;
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-cyan);
      background:
        radial-gradient(circle at 50% 0%, rgba(34, 211, 238, 0.14), transparent 60%),
        var(--bg-card);
    }

    .cta-box h2 {
      font-size: clamp(1.6rem, 3vw, 2.3rem);
      font-weight: 900;
      margin-bottom: 12px;
    }

    .cta-box p {
      color: var(--text-muted);
      max-width: 600px;
      margin: 0 auto;
    }

    .contact-strip {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      margin: 22px 0 26px;
    }

    .contact-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 10px 18px;
      border-radius: var(--radius-full);
      background: rgba(6, 8, 15, 0.75);
      border: 1px solid var(--border-gold);
      color: var(--gold);
      font-weight: 700;
      font-family: var(--font-mono);
      font-size: 0.95rem;
    }

    footer {
      border-top: 1px solid var(--border-subtle);
      padding: 46px 0 28px;
      background: rgba(6, 8, 15, 0.9);
    }

    .footer-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 28px;
      text-align: left;
      margin-bottom: 28px;
    }

    .footer-links {
      display: flex;
      flex-direction: column;
      gap: 8px;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .footer-links a:hover {
      color: var(--cyan);
    }

    .footer-copy {
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    /* =========================================
       11. CART DRAWER & MODALS
       ========================================= */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.75);
      z-index: 90;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .overlay.open {
      opacity: 1;
      pointer-events: auto;
    }

    .drawer {
      position: fixed;
      top: 0;
      right: -420px;
      width: 100%;
      max-width: 400px;
      height: 100vh;
      background: var(--bg-panel);
      border-left: 1px solid var(--border-subtle);
      z-index: 100;
      display: flex;
      flex-direction: column;
      transition: right 0.28s ease;
    }

    .drawer.open {
      right: 0;
    }

    .drawer-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 20px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .drawer-body {
      flex: 1;
      overflow-y: auto;
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .drawer-footer {
      padding: 18px 20px;
      border-top: 1px solid var(--border-subtle);
      background: rgba(6, 8, 15, 0.65);
    }

    .cart-item {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      padding: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .field {
      width: 100%;
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      color: #fff;
      font-size: 0.9rem;
      margin-bottom: 8px;
      outline: none;
    }

    .field:focus {
      border-color: var(--cyan);
    }

    .modal {
      position: fixed;
      inset: 0;
      z-index: 110;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .modal.open {
      opacity: 1;
      pointer-events: auto;
    }

    .modal-card {
      width: 100%;
      max-width: 520px;
      max-height: 82vh;
      overflow-y: auto;
      background: var(--bg-panel);
      border: 1px solid var(--border-cyan);
      border-radius: var(--radius-lg);
      padding: 24px;
    }

    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: #0f172a;
      border: 1px solid var(--border-cyan);
      color: #f8fafc;
      padding: 11px 18px;
      border-radius: var(--radius-full);
      font-size: 0.88rem;
      font-weight: 700;
      z-index: 120;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>
  <!-- =========================================
       1. NAVIGATION BAR
       ========================================= -->
  <header class="navbar">
    <div class="container nav-inner">
      <a href="#top" class="brand">
        <span>⚡</span>
        <span>STARK <span style="color: var(--cyan);">AI STUDIO</span></span>
      </a>

      <nav class="nav-links" id="navLinks">
        <a href="#services" onclick="closeMobileMenu()">Pricing</a>
        <a href="#ai-demo" onclick="closeMobileMenu()">Live AI Demo</a>
        <a href="#portfolio" onclick="closeMobileMenu()">Portfolio</a>
        <a href="#faq" onclick="closeMobileMenu()">FAQ</a>
        <a href="#contact" onclick="closeMobileMenu()">Contact</a>
      </nav>

      <div class="nav-actions">
        <a href="tel:+917004428520" class="btn btn-outline btn-sm js-tel-link" title="Call Us">
          📞 <span class="js-contact-number">+91 70044 28520</span>
        </a>
        <button class="btn btn-outline btn-sm" onclick="openHistoryModal()" title="Order History">
          Orders
        </button>
        <button class="cart-btn" onclick="openCartDrawer()" aria-label="Open Quote Bag">
          <span>Bag</span>
          <span class="cart-count" id="cartCount">0</span>
        </button>
        <button class="mobile-menu-btn" onclick="toggleMobileMenu()" aria-label="Toggle Menu">
          ☰
        </button>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- =========================================
         2. HERO SECTION
         ========================================= -->
    <section class="hero">
      <div class="container">
        <span class="badge gold">🔥 Ultra-Affordable Indian Pricing</span>
        <h1>
          Custom <span class="gradient-cyan">Websites</span> &amp; 24/7
          <span class="gradient-gold">AI Employees</span> for Your Business
        </h1>
        <p>
          Stop paying expensive agency fees or full-time salaries. Launch a blazing-fast mobile-first website starting at <strong>₹999</strong> and hire a Hindi &amp; English AI Employee from <strong>₹599/mo</strong>.
        </p>
        <p style="margin-top: -16px; margin-bottom: 26px; font-size: 0.98rem; color: var(--gold); font-weight: 700;">
          💬 For negotiation, you can call <a href="tel:+917004428520" class="js-tel-link" style="text-decoration: underline;">7004428520</a> or WhatsApp us!
        </p>
        <div class="hero-cta">
          <a href="#services" class="btn btn-cyan">Explore Budget Plans</a>
          <a href="#ai-demo" class="btn btn-gold">Try Live AI Employee</a>
          <a href="https://wa.me/917004428520" target="_blank" rel="noopener" class="btn btn-outline js-wa-link">WhatsApp Us</a>
        </div>

        <div class="hero-stats">
          <div class="stat-card">
            <div class="stat-value">₹999</div>
            <div class="stat-label">Websites Starting Price</div>
          </div>
          <div class="stat-card">
            <div class="stat-value" style="color: var(--gold);">₹599/mo</div>
            <div class="stat-label">AI Employees Starting Price</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">24/7</div>
            <div class="stat-label">Instant Customer Replies</div>
          </div>
          <div class="stat-card">
            <div class="stat-value" style="color: var(--green);">3–7 Days</div>
            <div class="stat-label">Fast Launch Delivery</div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================
         3. STORE CATALOG
         ========================================= -->
    <section class="section" id="services">
      <div class="container">
        <div class="section-header">
          <span class="badge">Best Budget Deals</span>
          <h2 class="section-title">Choose Your <span class="gradient-cyan">Website</span> or <span class="gradient-gold">AI Employee</span></h2>
          <p class="section-subtitle">
            Transparent pricing with zero hidden fees. Add items to your Quote Bag and send your instant summary on WhatsApp.
          </p>
        </div>

        <div class="filter-tabs">
          <button class="tab-btn active" data-filter="all" onclick="filterCatalog('all', this)">All Plans</button>
          <button class="tab-btn" data-filter="websites" onclick="filterCatalog('websites', this)">Websites</button>
          <button class="tab-btn" data-filter="ai" onclick="filterCatalog('ai', this)">AI Employees</button>
          <button class="tab-btn" data-filter="bundles" onclick="filterCatalog('bundles', this)">Combo Bundle</button>
        </div>

        <div class="catalog-grid" id="catalogGrid"></div>
      </div>
    </section>

    <!-- =========================================
         4. LIVE AI EMPLOYEE DEMO
         ========================================= -->
    <section class="section" id="ai-demo">
      <div class="container">
        <div class="section-header">
          <span class="badge gold">Interactive Sandbox</span>
          <h2 class="section-title">Chat With a Live <span class="gradient-gold">AI Employee</span></h2>
          <p class="section-subtitle">
            Switch personas below and test how your future AI employee handles prices, orders, and customer questions 24/7.
          </p>
        </div>

        <div class="demo-shell">
          <div class="demo-bar">
            <div class="persona-tabs">
              <button class="persona-btn active" onclick="switchPersona('shop', this)">🧾 Shop Manager</button>
              <button class="persona-btn" onclick="switchPersona('support', this)">🎧 Support Agent</button>
              <button class="persona-btn" onclick="switchPersona('sales', this)">🚀 Sales Closer</button>
            </div>
            <button class="btn btn-outline btn-sm" onclick="resetChat()">Reset Chat</button>
          </div>
          <div class="chat-box" id="chatBox"></div>
          <form class="chat-input-row" onsubmit="handleChatSubmit(event)">
            <input type="text" id="chatInput" placeholder="Ask about prices, combo bundle, or delivery..." autocomplete="off" />
            <button type="submit" class="btn btn-cyan btn-sm">Send</button>
          </form>
        </div>
      </div>
    </section>

    <!-- =========================================
         5. PORTFOLIO
         ========================================= -->
    <section class="section" id="portfolio">
      <div class="container">
        <div class="section-header">
          <span class="badge">Recent Builds</span>
          <h2 class="section-title">Sample <span class="gradient-cyan">Projects</span></h2>
          <p class="section-subtitle">
            A glimpse of the fast, modern websites and AI assistants we craft for Indian businesses.
          </p>
        </div>
        <div class="portfolio-grid" id="portfolioGrid"></div>
      </div>
    </section>

    <!-- =========================================
         5B. HOW IT WORKS & WHY CHOOSE US
         ========================================= -->
    <section class="section" id="why-us">
      <div class="container">
        <div class="section-header">
          <span class="badge">Simple &amp; Fast Process</span>
          <h2 class="section-title">How It Works in <span class="gradient-cyan">3 Easy Steps</span></h2>
          <p class="section-subtitle">
            Go from idea to a live website and 24/7 AI Employee without technical headaches or high agency fees.
          </p>
        </div>

        <div class="steps-grid">
          <div class="step-card">
            <div class="step-num">01</div>
            <h3 style="margin-bottom: 8px; font-size: 1.12rem;">Pick Your Budget Plan</h3>
            <p style="color: var(--text-muted); font-size: 0.9rem;">
              Choose any website, AI employee, or combo bundle and add it to your Quote Bag.
            </p>
          </div>
          <div class="step-card">
            <div class="step-num" style="border-color: var(--border-gold); color: var(--gold); background: var(--gold-dim);">02</div>
            <h3 style="margin-bottom: 8px; font-size: 1.12rem;">Call or WhatsApp Us</h3>
            <p style="color: var(--text-muted); font-size: 0.9rem;">
              Send your quote summary directly on WhatsApp or call Amrit Srivastav to share your business details.
            </p>
          </div>
          <div class="step-card">
            <div class="step-num">03</div>
            <h3 style="margin-bottom: 8px; font-size: 1.12rem;">Go Live in 3–7 Days</h3>
            <p style="color: var(--text-muted); font-size: 0.9rem;">
              We design, test, and launch your custom website &amp; AI Employee so you start getting leads right away.
            </p>
          </div>
        </div>

        <div class="why-grid" style="margin-top: 28px;">
          <div class="why-card">
            <div class="why-icon">💸</div>
            <h4 style="margin-bottom: 4px;">Pocket-Friendly Rates</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">Transparent Indian pricing starting at just ₹599/mo.</p>
          </div>
          <div class="why-card">
            <div class="why-icon">⚡</div>
            <h4 style="margin-bottom: 4px;">Blazing Fast Speed</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">Lightweight, mobile-first code that opens instantly.</p>
          </div>
          <div class="why-card">
            <div class="why-icon">🤖</div>
            <h4 style="margin-bottom: 4px;">Hindi &amp; English AI</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">AI employees trained to talk naturally with your customers.</p>
          </div>
          <div class="why-card">
            <div class="why-icon">🤝</div>
            <h4 style="margin-bottom: 4px;">Direct Founder Support</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">Talk straight to Amrit Srivastav for quick updates.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================
         5C. FAQ ACCORDION
         ========================================= -->
    <section class="section" id="faq" style="padding-top: 24px;">
      <div class="container">
        <div class="section-header">
          <span class="badge gold">Got Questions?</span>
          <h2 class="section-title">Frequently Asked <span class="gradient-gold">Questions</span></h2>
        </div>

        <div class="faq-list">
          <div class="faq-item">
            <button class="faq-q" onclick="toggleFaq(this)">
              <span>Are there any hidden charges after paying the listed price?</span>
              <span>+</span>
            </button>
            <div class="faq-a">
              No hidden charges! Every website price is a clear one-time fee, and AI Employee plans are billed monthly with zero lock-in. You can upgrade or pause anytime.
            </div>
          </div>
          <div class="faq-item">
            <button class="faq-q" onclick="toggleFaq(this)">
              <span>How fast will I get my website or AI Employee?</span>
              <span>+</span>
            </button>
            <div class="faq-a">
              Starter Landing Pages are usually delivered in 2–3 days. Business Websites, E-Commerce Stores, and AI Employees take 4–7 days depending on your custom requirements.
            </div>
          </div>
          <div class="faq-item">
            <button class="faq-q" onclick="toggleFaq(this)">
              <span>Can the AI Employee speak Hindi / Hinglish with customers?</span>
              <span>+</span>
            </button>
            <div class="faq-a">
              Yes! Our AI Shop Manager, Support Agent, and Sales Closer can be configured to reply smoothly in English, Hindi, or Hinglish.
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================
         6. ORDER / CONTACT CTA
         ========================================= -->
    <section class="section" id="contact">
      <div class="container">
        <div class="cta-box">
          <span class="badge gold" style="margin-bottom: 14px;">Direct Contact</span>
          <h2>Ready to Launch Your <span class="gradient-cyan">Website</span> or Hire an <span class="gradient-gold">AI Employee</span>?</h2>
          <p>
            Call or WhatsApp us directly for a free 5-minute consultation, or open your Quote Bag to copy your instant order summary.
          </p>
          <div class="contact-strip">
            <span class="contact-pill">📞 <span class="js-contact-number">+91 70044 28520</span></span>
          </div>
          <div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 14px;">
            <a href="tel:+917004428520" class="btn btn-gold js-tel-link">Call Now</a>
            <a href="https://wa.me/917004428520" target="_blank" rel="noopener" class="btn btn-cyan js-wa-link">Chat on WhatsApp</a>
            <button class="btn btn-outline" onclick="openCartDrawer()">Open Quote Bag</button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- =========================================
       7. FOOTER
       ========================================= -->
  <footer>
    <div class="container">
      <div class="footer-grid">
        <div>
          <div style="font-weight: 800; font-size: 1.1rem; margin-bottom: 8px;">
            STARK <span style="color: var(--cyan);">AI STUDIO</span>
          </div>
          <p style="font-size: 0.86rem; color: var(--text-muted); max-width: 280px;">
            Affordable custom websites and 24/7 AI Employees built for Indian shops, startups, and growing businesses.
          </p>
        </div>

        <div>
          <h4 style="margin-bottom: 10px; font-size: 0.92rem; color: #fff;">Quick Links</h4>
          <div class="footer-links">
            <a href="#services">Budget Pricing</a>
            <a href="#ai-demo">Live AI Demo</a>
            <a href="#portfolio">Portfolio</a>
            <a href="#faq">FAQ</a>
          </div>
        </div>

        <div>
          <h4 style="margin-bottom: 10px; font-size: 0.92rem; color: #fff;">Contact Us</h4>
          <div class="footer-links">
            <a href="tel:+917004428520" class="js-tel-link" style="color: var(--gold); font-family: var(--font-mono); font-weight: 700;">
              📞 <span class="js-contact-number">+91 70044 28520</span>
            </a>
            <a href="https://wa.me/917004428520" target="_blank" rel="noopener" class="js-wa-link" style="color: var(--cyan); font-weight: 600;">
              💬 WhatsApp Support (Fast Reply)
            </a>
            <button onclick="openCartDrawer()" style="text-align: left; color: var(--text-muted); font-size: 0.88rem;">
              🛍️ Open Quote Bag
            </button>
          </div>
        </div>
      </div>

      <div style="border-top: 1px solid var(--border-subtle); padding-top: 20px; text-align: center;">
        <p class="footer-copy">
          Built by <strong>Amrit Srivastav</strong> — Founder &amp; Creator of STARK AI STUDIO.
        </p>
        <p style="font-size: 0.78rem; color: var(--text-dim); margin-top: 4px;">
          © 2026 STARK AI STUDIO. All rights reserved.
        </p>
      </div>
    </div>
  </footer>

  <!-- =========================================
       8. OVERLAY, CART DRAWER & ORDER HISTORY MODAL
       ========================================= -->
  <div class="overlay" id="overlay" onclick="closeAllOverlays()"></div>

  <aside class="drawer" id="cartDrawer" aria-label="Quote Bag">
    <div class="drawer-header">
      <h3 style="font-size: 1.1rem; font-weight: 800;">🛍️ Your Quote Bag</h3>
      <button class="btn btn-outline btn-sm" onclick="closeAllOverlays()">✕</button>
    </div>
    <div class="drawer-body" id="cartItems"></div>
    <div class="drawer-footer">
      <div style="display: flex; justify-content: space-between; margin-bottom: 12px; font-weight: 800;">
        <span>Estimated Total</span>
        <span id="cartTotal" style="color: var(--cyan); font-family: var(--font-mono);">₹0</span>
      </div>
      <form onsubmit="submitOrderRequest(event)">
        <input class="field" type="text" id="custName" placeholder="Your Name" required />
        <input class="field" type="tel" id="custPhone" placeholder="Your Phone / WhatsApp" required />
        <div style="display: flex; gap: 10px; margin-top: 10px;">
          <a href="tel:+917004428520" class="btn btn-outline btn-sm js-tel-link" style="flex: 1;">Call Now</a>
          <a href="https://wa.me/917004428520" target="_blank" rel="noopener" class="btn btn-outline btn-sm js-wa-link" style="flex: 1; border-color: var(--border-cyan); color: var(--cyan);">WhatsApp</a>
        </div>
        <div style="display: flex; gap: 10px; margin-top: 10px;">
          <a href="tel:+919876543210" class="btn btn-outline btn-sm js-tel-link" style="flex: 1;">Call Now</a>
          <a href="https://wa.me/919876543210" target="_blank" rel="noopener" class="btn btn-outline btn-sm js-wa-link" style="flex: 1; border-color: var(--border-cyan); color: var(--cyan);">WhatsApp</a>
        </div>
      </form>
    </div>
  </aside>

  <div class="modal" id="historyModal" aria-label="Order History">
    <div class="modal-card">
      <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
        <h3 style="font-size: 1.15rem; font-weight: 800;">📜 Saved Order Requests</h3>
        <button class="btn btn-outline btn-sm" onclick="closeAllOverlays()">✕</button>
      </div>
      <div id="historyList" style="display: flex; flex-direction: column; gap: 10px;"></div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <!-- =========================================
       9. JAVASCRIPT APPLICATION
       ========================================= -->
  <script>
    /* =========================================
       EASY CONFIG: UPDATE YOUR CONTACT NUMBER HERE
       ========================================= */
    const CONTACT_NUMBER = "+91 70044 28520"; // Updated with your contact number
    const WA_NUMBER = CONTACT_NUMBER.replace(/[^\d]/g, "");

    /* =========================================
       DATA: CATALOG & PORTFOLIO
       ========================================= */
    const PRODUCTS = [
      {
        id: 'web-starter',
        category: 'websites',
        icon: '🌐',
        tag: 'Budget Deal',
        title: 'Starter Landing Page',
        desc: 'Modern, mobile-responsive landing page built to convert visitors into WhatsApp leads.',
        originalPrice: 2499,
        price: 999,
        saveText: 'Save 60%',
        period: 'one-time',
        features: ['Single-page responsive layout', 'Direct WhatsApp & Call CTA integration', 'SEO-ready structure & blazing speed', 'Free initial content & setup']
      },
      {
        id: 'web-business',
        category: 'websites',
        icon: '🏢',
        tag: 'Popular',
        title: 'Business Website',
        desc: 'Multi-section professional website designed to build trust and showcase your services.',
        originalPrice: 5999,
        price: 2499,
        saveText: 'Save 58%',
        period: 'one-time',
        features: ['Up to 5 custom sections / pages', 'Portfolio, FAQ & contact forms', 'Mobile-first dark or light theme', 'Fast delivery in 3–5 days']
      },
      {
        id: 'web-ecom',
        category: 'websites',
        icon: '🛒',
        tag: 'Best Seller',
        title: 'E-Commerce Store',
        desc: 'Complete online storefront with product filters, cart drawer, and UPI/COD order flow.',
        originalPrice: 12999,
        price: 4999,
        saveText: 'Save 62%',
        period: 'one-time',
        features: ['Unlimited product categories & search', 'Slide-out cart & checkout summary', 'Order history & invoice generation', 'Mobile-first shopping experience']
      },
      {
        id: 'ai-support',
        category: 'ai',
        icon: '🎧',
        tag: 'Budget AI',
        title: 'AI Support Agent',
        desc: 'Resolve customer FAQs, track orders, and book appointments automatically 24/7.',
        originalPrice: 1999,
        price: 599,
        saveText: 'Save 70%',
        period: '/month',
        features: ['Instant 0.5s replies day & night', 'Smart FAQ knowledge base training', 'Hindi / Hinglish / English friendly', 'Human handoff when needed']
      },
      {
        id: 'ai-shop',
        category: 'ai',
        icon: '🧾',
        tag: 'Retail AI',
        title: 'AI Shop Manager',
        desc: 'Automate billing, stock reminders, GST summaries, and daily sales reports 24/7.',
        originalPrice: 2499,
        price: 799,
        saveText: 'Save 68%',
        period: '/month',
        features: ['Instant bill & receipt generation', 'Low-stock alerts & inventory lookup', 'Hindi / Hinglish / English friendly', 'Works offline or with WhatsApp']
      },
      {
        id: 'ai-sales',
        category: 'ai',
        icon: '🚀',
        tag: 'High ROI',
        title: 'AI Sales Closer',
        desc: 'Qualify leads, pitch pricing packages, handle objections, and close more deals.',
        originalPrice: 2999,
        price: 999,
        saveText: 'Save 67%',
        period: '/month',
        features: ['Automated lead qualification flow', 'Dynamic quote & offer sharing', 'Follow-up reminders for hot leads', 'CRM / sheet summary export']
      },
      {
        id: 'combo-starter',
        category: 'bundles',
        icon: '👑',
        tag: 'Best Value',
        featured: true,
        title: 'Website + AI Combo Bundle',
        desc: 'Everything you need to look premium online AND automate customers 24/7 from day one.',
        originalPrice: 7999,
        price: 2999,
        saveText: 'Save 63%',
        period: 'bundle',
        features: ['Custom Business Website included', '1st Month AI Employee included', 'Lead capture + instant chat integration', 'Dedicated onboarding by Amrit Srivastav']
      }
    ];

    const PORTFOLIO = [
      { icon: '🛍️', title: 'Local Kirana E-Store', type: 'E-Commerce + AI Shop Manager', result: '3x faster daily orders via WhatsApp' },
      { icon: '🏥', title: 'City Dental Clinic', type: 'Business Website + AI Support', result: '24/7 automatic appointment booking' },
      { icon: '🎓', title: 'Coaching Institute Hub', type: 'Landing Page + AI Sales Closer', result: '45% more student demo inquiries' }
    ];

    /* =========================================
       STATE
       ========================================= */
    let cart = JSON.parse(localStorage.getItem('amrit_cart') || '[]');
    let orders = JSON.parse(localStorage.getItem('amrit_orders') || '[]');
    let activePersona = 'shop';

    /* =========================================
       HELPERS
       ========================================= */
    function formatINR(num) {
      return '₹' + Number(num).toLocaleString('en-IN');
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      setTimeout(() => el.classList.remove('show'), 2600);
    }

    /* =========================================
       CATALOG RENDER & FILTER
       ========================================= */
    function renderCatalog(filter = 'all') {
      const grid = document.getElementById('catalogGrid');
      const items = filter === 'all' ? PRODUCTS : PRODUCTS.filter(p => p.category === filter);
      grid.innerHTML = items.map(p => `
        <article class="product-card ${p.featured ? 'featured' : ''}">
          <div class="card-top">
            <span class="card-icon">${p.icon}</span>
            <span class="card-tag">${p.tag}</span>
          </div>
          <h3 class="card-title">${p.title}</h3>
          <p class="card-desc">${p.desc}</p>
          <div class="card-price">
            <span class="price-amount">${formatINR(p.price)}</span>
            ${p.originalPrice ? `<span class="price-original">${formatINR(p.originalPrice)}</span>` : ''}
            <span class="price-period">${p.period}</span>
            ${p.saveText ? `<span class="save-pill">${p.saveText}</span>` : ''}
          </div>
          <ul class="card-features">
            ${p.features.map(f => `<li>${f}</li>`).join('')}
          </ul>
          <button class="btn ${p.featured ? 'btn-gold' : 'btn-cyan'}" style="width: 100%;" onclick="addToCart('${p.id}')">
            Add to Quote Bag
          </button>
        </article>
      `).join('');
    }

    function filterCatalog(filter, btn) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      if (btn) btn.classList.add('active');
      renderCatalog(filter);
    }

    /* =========================================
       PORTFOLIO RENDER
       ========================================= */
    function renderPortfolio() {
      const grid = document.getElementById('portfolioGrid');
      grid.innerHTML = PORTFOLIO.map(item => `
        <div class="portfolio-card">
          <div style="font-size: 2rem; margin-bottom: 10px;">${item.icon}</div>
          <h3 style="font-size: 1.12rem; margin-bottom: 4px;">${item.title}</h3>
          <p style="font-size: 0.85rem; color: var(--cyan); font-weight: 600; margin-bottom: 8px;">${item.type}</p>
          <p style="font-size: 0.88rem; color: var(--text-muted);">${item.result}</p>
        </div>
      `).join('');
    }

    /* =========================================
       AI EMPLOYEE DEMO CHAT
       ========================================= */
    const PERSONA_GREETING = {
      shop: 'Namaste! I am your AI Shop Manager (₹799/mo). Ask me about pricing, billing, or our Combo Bundle!',
      support: 'Hello! I am your 24/7 AI Support Agent (₹599/mo). How can I help your customers today?',
      sales: 'Hey there! I am your AI Sales Closer (₹999/mo). Ask me about our Website + AI Combo Bundle to save 63%!'
    };

    function appendMessage(text, sender) {
      const box = document.getElementById('chatBox');
      const div = document.createElement('div');
      div.className = `msg ${sender}`;
      div.textContent = text;
      box.appendChild(div);
      box.scrollTop = box.scrollHeight;
    }

    function resetChat() {
      document.getElementById('chatBox').innerHTML = '';
      appendMessage(PERSONA_GREETING[activePersona], 'ai');
    }

    function switchPersona(persona, btn) {
      activePersona = persona;
      document.querySelectorAll('.persona-btn').forEach(b => b.classList.remove('active'));
      if (btn) btn.classList.add('active');
      resetChat();
    }

    function getAIReply(raw) {
      const m = raw.toLowerCase();
      if (m.includes('combo') || m.includes('bundle') || m.includes('deal')) {
        return 'Our Website + AI Combo Bundle (₹2,999) is our #1 bestseller (was ₹7,999)! You get a custom site + 1st month AI employee included. Want to add it to your Quote Bag?';
      }
      if (m.includes('website') || m.includes('price')) {
        return 'Custom Websites start at ₹999 (Starter Landing Page), ₹2,499 (Business Website), and ₹4,999 (E-Commerce Store).';
      }
      if (m.includes('ai') || m.includes('employee')) {
        return 'Hire an AI Employee starting at ₹599/mo (Support Agent), ₹799/mo (Shop Manager), or ₹999/mo (Sales Closer). Cheaper than a full-time salary and works 24/7!';
      }
      return 'Great question! Most businesses start with our ₹2,999 Combo Bundle so they get both a sleek website and a 24/7 AI assistant. Call us at ' + CONTACT_NUMBER + ' to get started!';
    }

    function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chatInput');
      const text = input.value.trim();
      if (!text) return;
      appendMessage(text, 'user');
      input.value = '';
      setTimeout(() => appendMessage(getAIReply(text), 'ai'), 350);
    }

    /* =========================================
       CART & ORDER MANAGEMENT
       ========================================= */
    function saveCart() {
      localStorage.setItem('amrit_cart', JSON.stringify(cart));
    }

    function addToCart(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const existing = cart.find(x => x.id === p.id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ id: p.id, title: p.title, price: p.price, period: p.period, qty: 1 });
      }
      saveCart();
      updateCartUI();
      showToast(`Added ${p.title} to Quote Bag`);
    }

    function removeFromCart(productId) {
      cart = cart.filter(x => x.id !== productId);
      saveCart();
      updateCartUI();
    }

    function updateCartUI() {
      const countEl = document.getElementById('cartCount');
      const totalEl = document.getElementById('cartTotal');
      const listEl = document.getElementById('cartItems');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalAmt = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      countEl.textContent = totalQty;
      totalEl.textContent = formatINR(totalAmt);

      if (cart.length === 0) {
        listEl.innerHTML = '<p style="color: var(--text-muted); text-align: center; margin-top: 40px;">Your Quote Bag is empty. Add a website or AI Employee to begin!</p>';
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="cart-item">
          <div>
            <div style="font-weight: 700; font-size: 0.92rem;">${item.title}</div>
            <div style="font-size: 0.8rem; color: var(--text-muted);">${formatINR(item.price)} (${item.period}) × ${item.qty}</div>
          </div>
          <button class="btn btn-outline btn-sm" onclick="removeFromCart('${item.id}')" title="Remove">✕</button>
        </div>
      `).join('');
    }

    function buildSummaryText() {
      const totalAmt = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const lines = cart.map(i => `• ${i.title} x${i.qty} — ${formatINR(i.price * i.qty)}`);
      return `Hello Amrit Srivastav (STARK AI STUDIO),\nI would like a quote for:\n${lines.join('\n')}\nEstimated Total: ${formatINR(totalAmt)}`;
    }

    function copyWhatsAppSummary() {
      if (cart.length === 0) {
        showToast('Add an item to your bag first!');
        return;
      }
      const textarea = document.createElement('textarea');
      textarea.value = buildSummaryText();
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand('copy');
      document.body.removeChild(textarea);
      showToast('Quote summary copied! Paste it in WhatsApp.');
    }

    function submitOrderRequest(e) {
      e.preventDefault();
      if (cart.length === 0) {
        showToast('Your Quote Bag is empty.');
        return;
      }
      const name = document.getElementById('custName').value.trim();
      const phone = document.getElementById('custPhone').value.trim();
      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const order = {
        id: 'ORD-' + Date.now().toString().slice(-5),
        date: new Date().toLocaleDateString('en-IN'),
        name,
        phone,
        total,
        items: [...cart]
      };
      orders.unshift(order);
      localStorage.setItem('amrit_orders', JSON.stringify(orders));
      cart = [];
      saveCart();
      updateCartUI();
      e.target.reset();
      closeAllOverlays();
      showToast(`Order ${order.id} saved! We will call you soon.`);
    }

    function openCartDrawer() {
      document.getElementById('overlay').classList.add('open');
      document.getElementById('cartDrawer').classList.add('open');
    }

    function openHistoryModal() {
      const list = document.getElementById('historyList');
      if (orders.length === 0) {
        list.innerHTML = '<p style="color: var(--text-muted); font-size: 0.9rem;">No saved order requests yet.</p>';
      } else {
        list.innerHTML = orders.map(o => `
          <div class="cart-item" style="flex-direction: column; align-items: flex-start;">
            <div style="display: flex; justify-content: space-between; width: 100%; font-weight: 800;">
              <span>${o.id}</span>
              <span style="color: var(--cyan);">${formatINR(o.total)}</span>
            </div>
            <div style="font-size: 0.8rem; color: var(--text-muted);">${o.date} • ${o.name} (${o.phone})</div>
          </div>
        `).join('');
      }
      document.getElementById('overlay').classList.add('open');
      document.getElementById('historyModal').classList.add('open');
    }

    function closeAllOverlays() {
      document.getElementById('overlay').classList.remove('open');
      document.getElementById('cartDrawer').classList.remove('open');
      document.getElementById('historyModal').classList.remove('open');
    }

    /* FAQ Accordion Toggle */
    function toggleFaq(btn) {
      const item = btn.closest('.faq-item');
      const isOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item').forEach(el => {
        el.classList.remove('open');
        const sign = el.querySelector('.faq-q span:last-child');
        if (sign) sign.textContent = '+';
      });
      if (!isOpen) {
        item.classList.add('open');
        btn.querySelector('span:last-child').textContent = '−';
      }
    }

    /* Wire single CONTACT_NUMBER config across the whole page */
    function applyContactConfig() {
      document.querySelectorAll('.js-contact-number').forEach(el => {
        el.textContent = CONTACT_NUMBER;
      });
      document.querySelectorAll('.js-tel-link').forEach(el => {
        el.href = `tel:+${WA_NUMBER}`;
      });
      document.querySelectorAll('.js-wa-link').forEach(el => {
        el.href = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent('Hello Amrit Srivastav (STARK AI STUDIO), I would like to discuss a website or AI Employee.')}`;
      });
    }

    /* Mobile Menu */
    function toggleMobileMenu() {
      document.getElementById('navLinks').classList.toggle('open');
    }
    function closeMobileMenu() {
      document.getElementById('navLinks').classList.remove('open');
    }

    /* Initialize App */
    applyContactConfig();
    renderCatalog('all');
    renderPortfolio();
    updateCartUI();
    resetChat();
  </script>
</body>
</html>
