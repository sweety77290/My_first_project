# My_first_project
A simple python calculator t<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Florelle — Artisan Flower Boutique</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #faf6f0;
    --blush: #f2d9d0;
    --rose: #c8726a;
    --deep-rose: #a0504a;
    --sage: #8a9e7e;
    --dark-sage: #5c7052;
    --charcoal: #2c2c2c;
    --warm-gray: #8a8078;
    --white: #ffffff;
    --shadow: rgba(44,44,44,0.10);
    --shadow-lg: rgba(44,44,44,0.18);
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--charcoal);
    overflow-x: hidden;
  }
  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--cream); }
  ::-webkit-scrollbar-thumb { background: var(--rose); border-radius: 3px; }

  /* ── HEADER ── */
  header {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5vw;
    height: 70px;
    background: rgba(250,246,240,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(200,114,106,0.15);
    transition: box-shadow 0.3s;
  }
  header.scrolled { box-shadow: 0 4px 30px var(--shadow); }
  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.9rem; font-weight: 600; letter-spacing: 0.04em;
    color: var(--deep-rose); text-decoration: none;
  }
  .logo span { font-style: italic; color: var(--sage); }
  nav { display: flex; gap: 2rem; align-items: center; }
  nav a {
    font-size: 0.85rem; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase;
    color: var(--charcoal); text-decoration: none; position: relative; padding-bottom: 2px;
    transition: color 0.2s;
  }
  nav a::after {
    content: ''; position: absolute; bottom: 0; left: 0; width: 0; height: 1.5px;
    background: var(--rose); transition: width 0.3s;
  }
  nav a:hover::after { width: 100%; }
  nav a:hover { color: var(--rose); }
  .header-actions { display: flex; gap: 1rem; align-items: center; }
  .btn-icon {
    background: none; border: none; cursor: pointer; font-size: 1.2rem;
    color: var(--charcoal); position: relative; padding: 6px; transition: color 0.2s;
  }
  .btn-icon:hover { color: var(--rose); }
  .cart-count {
    position: absolute; top: 0; right: 0;
    background: var(--rose); color: white; font-size: 0.6rem; font-weight: 700;
    width: 16px; height: 16px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    transform: scale(0); transition: transform 0.2s;
  }
  .cart-count.show { transform: scale(1); }
  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px; }
  .hamburger span { width: 22px; height: 2px; background: var(--charcoal); transition: all 0.3s; border-radius: 2px; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh; display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center; padding: 100px 5vw 60px;
    gap: 4rem; overflow: hidden; position: relative;
  }
  .hero::before {
    content: '';
    position: absolute; top: -80px; right: -80px;
    width: 500px; height: 500px; border-radius: 50%;
    background: radial-gradient(circle, rgba(242,217,208,0.6) 0%, transparent 70%);
    pointer-events: none;
  }
  .hero-text { animation: fadeInUp 0.9s ease both; }
  .hero-badge {
    display: inline-block;
    font-size: 0.75rem; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase;
    color: var(--sage); background: rgba(138,158,126,0.12);
    border: 1px solid rgba(138,158,126,0.3);
    padding: 6px 14px; border-radius: 50px; margin-bottom: 1.5rem;
  }
  h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 5.5vw, 5.2rem);
    font-weight: 300; line-height: 1.1; color: var(--charcoal); margin-bottom: 1.5rem;
  }
  h1 em { font-style: italic; color: var(--rose); }
  .hero p {
    font-size: 1.05rem; color: var(--warm-gray); max-width: 420px;
    line-height: 1.7; margin-bottom: 2.5rem;
  }
  .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }
  .btn-primary {
    background: var(--rose); color: white; border: none; cursor: pointer;
    padding: 15px 36px; border-radius: 50px;
    font-family: 'DM Sans', sans-serif; font-size: 0.9rem; font-weight: 500; letter-spacing: 0.04em;
    transition: background 0.25s, transform 0.15s, box-shadow 0.25s;
    box-shadow: 0 6px 20px rgba(200,114,106,0.35);
    text-decoration: none; display: inline-block;
  }
  .btn-primary:hover { background: var(--deep-rose); transform: translateY(-2px); box-shadow: 0 10px 28px rgba(200,114,106,0.4); }
  .btn-secondary {
    background: transparent; color: var(--charcoal); cursor: pointer;
    padding: 14px 32px; border-radius: 50px;
    border: 1.5px solid rgba(44,44,44,0.25);
    font-family: 'DM Sans', sans-serif; font-size: 0.9rem; font-weight: 500; letter-spacing: 0.04em;
    transition: all 0.25s; text-decoration: none; display: inline-block;
  }
  .btn-secondary:hover { border-color: var(--rose); color: var(--rose); }
  .hero-visual {
    position: relative; animation: fadeInRight 0.9s 0.2s ease both;
    display: flex; align-items: center; justify-content: center;
  }
  .hero-img-wrap {
    width: min(420px, 90%); aspect-ratio: 3/4; border-radius: 40% 60% 60% 40% / 40% 40% 60% 60%;
    overflow: hidden; position: relative;
    box-shadow: 0 30px 80px rgba(44,44,44,0.18);
  }
  .hero-img-wrap img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s; }
  .hero-img-wrap:hover img { transform: scale(1.05); }
  .hero-stat {
    position: absolute; background: white; border-radius: 16px;
    box-shadow: 0 8px 30px var(--shadow); padding: 14px 18px; text-align: center;
  }
  .hero-stat.s1 { bottom: 10%; left: -8%; }
  .hero-stat.s2 { top: 8%; right: -6%; }
  .hero-stat strong { display: block; font-family: 'Cormorant Garamond', serif; font-size: 1.8rem; color: var(--rose); }
  .hero-stat span { font-size: 0.72rem; color: var(--warm-gray); text-transform: uppercase; letter-spacing: 0.05em; }

  /* ── SECTION HEADERS ── */
  .section-head { text-align: center; margin-bottom: 3.5rem; }
  .section-head .eyebrow {
    font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.12em;
    color: var(--sage); font-weight: 500; margin-bottom: 0.7rem; display: block;
  }
  .section-head h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 3.5vw, 3rem); font-weight: 400;
  }
  .section-head h2 em { font-style: italic; color: var(--rose); }

  /* ── CATEGORIES ── */
  .categories { padding: 80px 5vw; }
  .cat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 1.2rem; }
  .cat-card {
    background: white; border-radius: 20px; overflow: hidden; cursor: pointer;
    box-shadow: 0 4px 16px var(--shadow); transition: transform 0.25s, box-shadow 0.25s;
    position: relative; aspect-ratio: 1;
  }
  .cat-card:hover { transform: translateY(-6px); box-shadow: 0 12px 36px var(--shadow-lg); }
  .cat-card img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s; }
  .cat-card:hover img { transform: scale(1.07); }
  .cat-label {
    position: absolute; bottom: 0; left: 0; right: 0;
    background: linear-gradient(to top, rgba(44,44,44,0.75) 0%, transparent 100%);
    color: white; padding: 30px 14px 14px;
    font-family: 'Cormorant Garamond', serif; font-size: 1.15rem; font-weight: 600;
  }

  /* ── PRODUCTS ── */
  .products { padding: 80px 5vw; background: white; }
  .filter-tabs {
    display: flex; gap: 0.6rem; justify-content: center; flex-wrap: wrap; margin-bottom: 3rem;
  }
  .filter-tab {
    background: none; border: 1.5px solid rgba(44,44,44,0.15); border-radius: 50px;
    padding: 8px 20px; cursor: pointer; font-family: 'DM Sans', sans-serif;
    font-size: 0.82rem; font-weight: 500; color: var(--warm-gray); transition: all 0.2s;
  }
  .filter-tab.active, .filter-tab:hover {
    background: var(--rose); border-color: var(--rose); color: white;
  }
  .product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1.8rem; }
  .product-card {
    background: var(--cream); border-radius: 24px; overflow: hidden;
    box-shadow: 0 4px 18px var(--shadow); transition: transform 0.28s, box-shadow 0.28s;
    position: relative;
  }
  .product-card:hover { transform: translateY(-8px); box-shadow: 0 18px 45px var(--shadow-lg); }
  .product-img { position: relative; overflow: hidden; aspect-ratio: 1; }
  .product-img img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.45s; }
  .product-card:hover .product-img img { transform: scale(1.08); }
  .product-badge {
    position: absolute; top: 12px; left: 12px;
    background: var(--rose); color: white; font-size: 0.68rem; font-weight: 600;
    text-transform: uppercase; letter-spacing: 0.06em;
    padding: 4px 10px; border-radius: 50px;
  }
  .product-badge.sale { background: var(--sage); }
  .product-actions {
    position: absolute; top: 12px; right: 12px; display: flex; flex-direction: column; gap: 8px;
    transform: translateX(50px); transition: transform 0.3s;
  }
  .product-card:hover .product-actions { transform: translateX(0); }
  .action-btn {
    width: 36px; height: 36px; border-radius: 50%; background: white;
    border: none; cursor: pointer; display: flex; align-items: center; justify-content: center;
    font-size: 1rem; box-shadow: 0 2px 10px var(--shadow); transition: background 0.2s, color 0.2s;
  }
  .action-btn:hover { background: var(--rose); color: white; }
  .product-info { padding: 18px; }
  .product-info h3 {
    font-family: 'Cormorant Garamond', serif; font-size: 1.22rem; font-weight: 600;
    margin-bottom: 4px; color: var(--charcoal);
  }
  .product-sub { font-size: 0.78rem; color: var(--warm-gray); margin-bottom: 12px; }
  .product-footer { display: flex; align-items: center; justify-content: space-between; }
  .price { font-size: 1.12rem; font-weight: 600; color: var(--rose); }
  .price .old { font-size: 0.82rem; color: var(--warm-gray); text-decoration: line-through; margin-right: 6px; font-weight: 400; }
  .stars { font-size: 0.72rem; color: #f0a04b; letter-spacing: 1px; }
  .add-cart-btn {
    background: var(--charcoal); color: white; border: none; cursor: pointer;
    width: 36px; height: 36px; border-radius: 50%; font-size: 1.1rem;
    display: flex; align-items: center; justify-content: center;
    transition: background 0.2s, transform 0.15s;
  }
  .add-cart-btn:hover { background: var(--rose); transform: rotate(90deg); }

  /* ── BANNER ── */
  .promo-banner {
    margin: 0 5vw; padding: 60px 8%;
    background: linear-gradient(135deg, var(--deep-rose) 0%, var(--rose) 55%, #d98b7e 100%);
    border-radius: 32px; color: white; text-align: center;
    position: relative; overflow: hidden;
  }
  .promo-banner::before {
    content: '✿ ❀ ✿ ❀ ✿ ❀ ✿ ❀ ✿ ❀ ✿';
    position: absolute; top: 14px; left: 0; right: 0; text-align: center;
    font-size: 1rem; opacity: 0.2; letter-spacing: 0.3em;
  }
  .promo-banner h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3.5rem); font-weight: 300; margin-bottom: 0.8rem;
  }
  .promo-banner h2 em { font-style: italic; font-weight: 600; }
  .promo-banner p { font-size: 1rem; opacity: 0.9; margin-bottom: 2rem; }
  .promo-code {
    display: inline-flex; align-items: center; gap: 0.8rem;
    background: rgba(255,255,255,0.18); border: 1.5px dashed rgba(255,255,255,0.5);
    padding: 12px 24px; border-radius: 12px; margin-bottom: 2rem;
  }
  .promo-code code { font-size: 1.2rem; font-weight: 700; letter-spacing: 0.1em; }
  .promo-code button {
    background: white; color: var(--rose); border: none; cursor: pointer;
    font-size: 0.75rem; font-weight: 600; padding: 6px 14px; border-radius: 8px;
    transition: opacity 0.2s;
  }
  .promo-code button:hover { opacity: 0.85; }
  .btn-white {
    background: white; color: var(--rose); border: none; cursor: pointer;
    padding: 14px 36px; border-radius: 50px;
    font-family: 'DM Sans', sans-serif; font-size: 0.9rem; font-weight: 600;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 6px 20px rgba(0,0,0,0.15);
    text-decoration: none; display: inline-block;
  }
  .btn-white:hover { transform: translateY(-2px); box-shadow: 0 10px 28px rgba(0,0,0,0.2); }

  /* ── TESTIMONIALS ── */
  .testimonials { padding: 80px 5vw; }
  .testimonial-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.6rem; }
  .testimonial-card {
    background: white; padding: 28px; border-radius: 20px;
    box-shadow: 0 4px 18px var(--shadow);
    border-left: 4px solid var(--blush); transition: transform 0.25s;
  }
  .testimonial-card:hover { transform: translateY(-4px); }
  .t-stars { font-size: 0.9rem; color: #f0a04b; margin-bottom: 12px; }
  .t-text {
    font-family: 'Cormorant Garamond', serif; font-size: 1.08rem;
    font-style: italic; color: var(--charcoal); line-height: 1.7; margin-bottom: 20px;
  }
  .t-author { display: flex; align-items: center; gap: 12px; }
  .t-avatar {
    width: 44px; height: 44px; border-radius: 50%; object-fit: cover;
    border: 2px solid var(--blush);
  }
  .t-name { font-weight: 600; font-size: 0.88rem; }
  .t-loc { font-size: 0.75rem; color: var(--warm-gray); }

  /* ── NEWSLETTER ── */
  .newsletter { padding: 80px 5vw; background: var(--cream); text-align: center; }
  .newsletter-inner { max-width: 520px; margin: 0 auto; }
  .newsletter h2 { font-family: 'Cormorant Garamond', serif; font-size: 2.4rem; font-weight: 400; margin-bottom: 0.8rem; }
  .newsletter p { color: var(--warm-gray); margin-bottom: 2rem; }
  .email-form { display: flex; gap: 0; max-width: 440px; margin: 0 auto; }
  .email-form input {
    flex: 1; padding: 14px 20px; border: 1.5px solid rgba(44,44,44,0.15);
    border-radius: 50px 0 0 50px; outline: none;
    font-family: 'DM Sans', sans-serif; font-size: 0.9rem; background: white;
    transition: border-color 0.2s;
  }
  .email-form input:focus { border-color: var(--rose); }
  .email-form button {
    background: var(--rose); color: white; border: none; cursor: pointer;
    padding: 14px 28px; border-radius: 0 50px 50px 0;
    font-family: 'DM Sans', sans-serif; font-size: 0.88rem; font-weight: 500;
    transition: background 0.2s;
  }
  .email-form button:hover { background: var(--deep-rose); }

  /* ── FOOTER ── */
  footer {
    background: var(--charcoal); color: rgba(255,255,255,0.75);
    padding: 60px 5vw 30px;
  }
  .footer-grid { display: grid; grid-template-columns: 1.6fr repeat(3, 1fr); gap: 3rem; margin-bottom: 40px; }
  .footer-brand .logo { color: var(--blush); }
  .footer-brand p { margin-top: 14px; font-size: 0.88rem; line-height: 1.7; color: rgba(255,255,255,0.55); max-width: 260px; }
  .footer-socials { display: flex; gap: 10px; margin-top: 18px; }
  .social-btn {
    width: 36px; height: 36px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.2);
    display: flex; align-items: center; justify-content: center; font-size: 0.9rem;
    text-decoration: none; color: rgba(255,255,255,0.6); transition: all 0.2s;
  }
  .social-btn:hover { background: var(--rose); border-color: var(--rose); color: white; }
  .footer-col h4 {
    font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em;
    color: white; margin-bottom: 1.2rem; font-weight: 600;
  }
  .footer-col ul { list-style: none; }
  .footer-col ul li { margin-bottom: 10px; }
  .footer-col ul li a {
    color: rgba(255,255,255,0.55); text-decoration: none; font-size: 0.88rem;
    transition: color 0.2s;
  }
  .footer-col ul li a:hover { color: var(--blush); }
  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.1); padding-top: 24px;
    display: flex; align-items: center; justify-content: space-between; flex-wrap: gap;
    font-size: 0.8rem; color: rgba(255,255,255,0.4);
  }

  /* ── CART SIDEBAR ── */
  .cart-overlay {
    position: fixed; inset: 0; background: rgba(0,0,0,0.4);
    z-index: 200; opacity: 0; pointer-events: none; transition: opacity 0.3s;
  }
  .cart-overlay.open { opacity: 1; pointer-events: all; }
  .cart-sidebar {
    position: fixed; top: 0; right: -420px; width: min(420px, 100vw);
    height: 100vh; background: white; z-index: 201;
    display: flex; flex-direction: column;
    box-shadow: -10px 0 40px rgba(0,0,0,0.15);
    transition: right 0.35s cubic-bezier(0.4,0,0.2,1);
  }
  .cart-sidebar.open { right: 0; }
  .cart-head {
    display: flex; align-items: center; justify-content: space-between;
    padding: 22px 24px; border-bottom: 1px solid rgba(44,44,44,0.08);
  }
  .cart-head h3 { font-family: 'Cormorant Garamond', serif; font-size: 1.5rem; }
  .close-btn { background: none; border: none; cursor: pointer; font-size: 1.4rem; color: var(--warm-gray); transition: color 0.2s; }
  .close-btn:hover { color: var(--rose); }
  .cart-items { flex: 1; overflow-y: auto; padding: 20px 24px; }
  .cart-empty { text-align: center; padding: 60px 20px; color: var(--warm-gray); }
  .cart-empty .empty-icon { font-size: 3rem; margin-bottom: 1rem; }
  .cart-item {
    display: flex; gap: 14px; padding: 16px 0;
    border-bottom: 1px solid rgba(44,44,44,0.06); align-items: center;
  }
  .cart-item img { width: 72px; height: 72px; object-fit: cover; border-radius: 12px; flex-shrink: 0; }
  .cart-item-info { flex: 1; }
  .cart-item-info h4 { font-size: 0.92rem; font-weight: 600; margin-bottom: 4px; }
  .cart-item-info span { font-size: 0.82rem; color: var(--warm-gray); }
  .cart-item-price { font-weight: 600; color: var(--rose); font-size: 0.95rem; }
  .cart-qty { display: flex; align-items: center; gap: 8px; margin-top: 8px; }
  .qty-btn {
    width: 24px; height: 24px; border-radius: 50%; border: 1.5px solid rgba(44,44,44,0.2);
    background: none; cursor: pointer; font-size: 0.85rem; display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
  }
  .qty-btn:hover { background: var(--rose); border-color: var(--rose); color: white; }
  .qty-num { font-size: 0.88rem; font-weight: 600; min-width: 20px; text-align: center; }
  .remove-item { background: none; border: none; cursor: pointer; color: var(--warm-gray); font-size: 1rem; transition: color 0.2s; }
  .remove-item:hover { color: var(--rose); }
  .cart-foot { padding: 20px 24px; border-top: 1px solid rgba(44,44,44,0.08); }
  .cart-total { display: flex; justify-content: space-between; margin-bottom: 16px; font-size: 1rem; }
  .cart-total strong { font-size: 1.2rem; color: var(--rose); }
  .checkout-btn {
    width: 100%; background: var(--rose); color: white; border: none; cursor: pointer;
    padding: 16px; border-radius: 50px;
    font-family: 'DM Sans', sans-serif; font-size: 0.95rem; font-weight: 600;
    transition: background 0.2s; letter-spacing: 0.04em;
  }
  .checkout-btn:hover { background: var(--deep-rose); }

  /* ── TOAST ── */
  .toast {
    position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%) translateY(80px);
    background: var(--charcoal); color: white; padding: 14px 24px; border-radius: 50px;
    font-size: 0.88rem; font-weight: 500; z-index: 300;
    transition: transform 0.35s cubic-bezier(0.4,0,0.2,1), opacity 0.35s;
    opacity: 0; white-space: nowrap;
  }
  .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }
  .toast .t-icon { margin-right: 8px; }

  /* ── ANIMATIONS ── */
  @keyframes fadeInUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes fadeInRight { from { opacity: 0; transform: translateX(30px); } to { opacity: 1; transform: translateX(0); }o perform bac
