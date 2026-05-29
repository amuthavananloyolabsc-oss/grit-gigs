<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Freelance Marketplace — Grit&Gigs</title>
<link rel="stylesheet" href="css/main.css"/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<style>
/* ── PAGE HERO ── */
.page-hero {
  padding: 140px 24px 80px;
  background: white;
  position: relative; overflow: hidden;
  border-bottom: 1px solid var(--border);
}
.page-hero-bg {
  position: absolute; inset: 0;
  background:
    radial-gradient(ellipse 50% 60% at 90% 20%, rgba(108,63,232,0.06) 0%, transparent 70%),
    radial-gradient(ellipse 40% 50% at 10% 80%, rgba(232,160,32,0.05) 0%, transparent 70%);
}
.page-hero-inner { max-width: 1200px; margin: 0 auto; position: relative; z-index: 1; }
.page-hero-top { display: flex; gap: 48px; align-items: center; margin-bottom: 48px; flex-wrap: wrap; }
.page-hero-left { flex: 1; min-width: 280px; }
.page-hero-title { margin-bottom: 14px; }
.page-hero-sub { font-size: 1.05rem; line-height: 1.75; max-width: 500px; margin-bottom: 28px; }
.page-hero-right {
  display: flex; gap: 16px; flex-wrap: wrap;
}
.stat-pill {
  background: var(--surface); border-radius: var(--radius-lg);
  padding: 18px 24px; border: 1px solid var(--border); text-align: center; min-width: 120px;
}
.stat-pill-num { font-family: var(--font-display); font-size: 1.6rem; font-weight: 700; color: var(--ink); }
.stat-pill-label { font-size: 0.78rem; color: var(--text-muted); margin-top: 3px; }

/* ── SEARCH HERO ── */
.search-hero {
  background: var(--ink); border-radius: var(--radius-xl);
  padding: 32px 36px; display: flex; gap: 16px; align-items: center;
  position: relative; overflow: hidden;
}
.search-hero::before {
  content: ''; position: absolute;
  width: 300px; height: 300px; border-radius: 50%;
  background: rgba(108,63,232,0.15); top: -100px; right: -60px;
}
.search-hero-label { color: white; font-family: var(--font-display); font-size: 1.1rem; font-weight: 600; white-space: nowrap; position: relative; z-index: 1; }
.search-hero-bar {
  flex: 1; display: flex; background: white; border-radius: var(--radius-md);
  overflow: hidden; position: relative; z-index: 1;
}
.search-hero-bar input {
  flex: 1; padding: 14px 18px; border: none; outline: none;
  font-family: var(--font-body); font-size: 0.95rem; color: var(--ink);
}
.search-hero-bar select {
  padding: 0 16px; border: none; border-left: 1px solid var(--border); outline: none;
  font-family: var(--font-body); font-size: 0.88rem; color: var(--text-secondary);
  background: white; cursor: pointer;
}
.search-hero-bar button {
  padding: 12px 24px; background: var(--violet); border: none;
  color: white; font-family: var(--font-body); font-weight: 600; font-size: 0.9rem;
  cursor: pointer; transition: background 0.2s; white-space: nowrap;
}
.search-hero-bar button:hover { background: var(--violet-deep); }

/* ── CATEGORY SECTION ── */
.category-section { padding: 48px 0; border-bottom: 1px solid var(--border); }
.cat-grid { display: grid; grid-template-columns: repeat(8, 1fr); gap: 12px; }
.cat-card {
  background: white; border-radius: var(--radius-lg);
  border: 1px solid var(--border); padding: 18px 12px;
  text-align: center; cursor: pointer; transition: all 0.25s;
  text-decoration: none;
}
.cat-card:hover { border-color: var(--violet); box-shadow: var(--shadow-sm); transform: translateY(-2px); }
.cat-card-img {
  width: 52px; height: 52px; border-radius: var(--radius-md);
  margin: 0 auto 10px; overflow: hidden;
}
.cat-card-img img { width: 100%; height: 100%; object-fit: cover; }
.cat-card-name { font-size: 0.78rem; font-weight: 600; color: var(--ink); line-height: 1.3; }
.cat-card-count { font-size: 0.7rem; color: var(--text-muted); margin-top: 3px; }

/* ── MAIN LAYOUT ── */
.marketplace-layout {
  max-width: 1200px; margin: 0 auto;
  padding: 40px 24px;
  display: grid; grid-template-columns: 260px 1fr; gap: 32px; align-items: start;
}

/* ── FILTERS SIDEBAR ── */
.filters-panel { background: white; border-radius: var(--radius-lg); border: 1px solid var(--border); padding: 24px; position: sticky; top: 88px; }
.filter-group { margin-bottom: 24px; padding-bottom: 24px; border-bottom: 1px solid var(--border); }
.filter-group:last-child { margin-bottom: 0; padding-bottom: 0; border-bottom: none; }
.filter-group-title { font-weight: 600; font-size: 0.88rem; color: var(--ink); margin-bottom: 14px; }
.filter-option { display: flex; align-items: center; gap: 9px; margin-bottom: 9px; cursor: pointer; }
.filter-option input[type=checkbox] {
  width: 16px; height: 16px; accent-color: var(--violet); cursor: pointer; flex-shrink: 0;
}
.filter-option-label { font-size: 0.85rem; color: var(--text-secondary); }
.filter-option-count { font-size: 0.75rem; color: var(--text-muted); margin-left: auto; }
.price-range { display: flex; gap: 8px; align-items: center; }
.price-input {
  flex: 1; padding: 8px 10px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); font-family: var(--font-body);
  font-size: 0.84rem; outline: none; transition: border-color 0.2s;
}
.price-input:focus { border-color: var(--violet); }
.price-sep { font-size: 0.82rem; color: var(--text-muted); }

/* ── SERVICES ── */
.services-toolbar {
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 20px; flex-wrap: wrap; gap: 12px;
}
.services-count { font-size: 0.88rem; color: var(--text-muted); }
.toolbar-right { display: flex; gap: 10px; align-items: center; }
.sort-select {
  padding: 8px 14px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); background: white;
  font-family: var(--font-body); font-size: 0.85rem; color: var(--ink);
  outline: none; cursor: pointer;
}
.view-toggle { display: flex; border: 1.5px solid var(--border-strong); border-radius: var(--radius-sm); overflow: hidden; }
.view-btn {
  padding: 7px 11px; background: white; border: none; cursor: pointer;
  color: var(--text-muted); transition: all 0.2s; display: flex; align-items: center;
}
.view-btn.active { background: var(--violet); color: white; }

/* Service cards */
.services-list { display: flex; flex-direction: column; gap: 16px; }
.service-list-card {
  background: white; border-radius: var(--radius-lg); border: 1px solid var(--border);
  display: flex; gap: 0; overflow: hidden; transition: all 0.25s; cursor: pointer;
}
.service-list-card:hover { box-shadow: var(--shadow-md); transform: translateY(-1px); border-color: rgba(108,63,232,0.2); }
.slc-img {
  width: 200px; flex-shrink: 0; overflow: hidden; position: relative; background: var(--surface);
}
.slc-img img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s; }
.service-list-card:hover .slc-img img { transform: scale(1.04); }
.slc-body { flex: 1; padding: 20px 24px; display: flex; flex-direction: column; }
.slc-top { display: flex; gap: 12px; align-items: flex-start; margin-bottom: 8px; }
.slc-seller { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; }
.slc-seller-name { font-size: 0.84rem; font-weight: 600; color: var(--ink); }
.slc-title { font-family: var(--font-display); font-size: 1.05rem; font-weight: 600; color: var(--ink); margin-bottom: 8px; line-height: 1.35; }
.slc-desc { font-size: 0.85rem; color: var(--text-secondary); line-height: 1.55; flex: 1; margin-bottom: 14px; }
.slc-footer { display: flex; align-items: center; justify-content: space-between; padding-top: 14px; border-top: 1px solid var(--border); }
.slc-rating { display: flex; align-items: center; gap: 6px; font-size: 0.85rem; }
.slc-rating-num { font-weight: 700; color: var(--ink); }
.slc-rating-count { color: var(--text-muted); }
.slc-meta { display: flex; gap: 14px; }
.slc-meta-item { font-size: 0.8rem; color: var(--text-muted); display: flex; align-items: center; gap: 5px; }
.slc-price-area { display: flex; flex-direction: column; align-items: flex-end; justify-content: space-between; padding: 20px; min-width: 140px; border-left: 1px solid var(--border); }
.slc-level { margin-bottom: auto; }
.slc-from { font-size: 0.75rem; color: var(--text-muted); text-align: right; margin-bottom: 2px; }
.slc-price { font-family: var(--font-display); font-size: 1.4rem; font-weight: 700; color: var(--violet); text-align: right; }
.slc-price-sub { font-size: 0.72rem; color: var(--text-muted); text-align: right; }

/* ── SERVICE DETAIL MODAL ── */
.service-modal .modal { max-width: 640px; max-height: 90vh; overflow-y: auto; }
.service-modal-img {
  width: 100%; height: 240px; border-radius: var(--radius-lg); overflow: hidden; margin-bottom: 20px;
}
.service-modal-img img { width: 100%; height: 100%; object-fit: cover; }
.pkg-tabs { display: flex; gap: 6px; background: var(--surface); border-radius: var(--radius-md); padding: 4px; margin-bottom: 16px; }
.pkg-tab {
  flex: 1; padding: 10px; border-radius: var(--radius-sm); border: none;
  font-family: var(--font-body); font-size: 0.85rem; font-weight: 500;
  cursor: pointer; background: transparent; color: var(--text-muted); transition: all 0.2s;
}
.pkg-tab.active { background: white; color: var(--ink); box-shadow: var(--shadow-sm); }
.pkg-content { background: var(--surface); border-radius: var(--radius-lg); padding: 20px; margin-bottom: 20px; }
.pkg-price { font-family: var(--font-display); font-size: 2rem; font-weight: 700; color: var(--ink); margin-bottom: 6px; }
.pkg-desc { font-size: 0.88rem; color: var(--text-secondary); margin-bottom: 14px; line-height: 1.55; }
.pkg-features { display: flex; flex-direction: column; gap: 8px; }
.pkg-feature { display: flex; align-items: center; gap: 8px; font-size: 0.85rem; color: var(--text-secondary); }
.pkg-feature svg { flex-shrink: 0; }

/* ── SELLER SPOTLIGHT ── */
.seller-spotlight {
  background: var(--ink); border-radius: var(--radius-xl);
  padding: 40px; margin: 48px 0; position: relative; overflow: hidden;
}
.seller-spotlight::before {
  content: ''; position: absolute; width: 400px; height: 400px; border-radius: 50%;
  background: rgba(108,63,232,0.12); top: -100px; right: -100px;
}
.seller-spotlight-inner { position: relative; z-index: 1; display: flex; gap: 48px; align-items: center; flex-wrap: wrap; }
.seller-spotlight-text h2 { color: white; margin-bottom: 12px; }
.seller-spotlight-text p { color: rgba(255,255,255,0.6); line-height: 1.7; margin-bottom: 24px; max-width: 480px; }
.seller-steps { display: flex; gap: 24px; flex-wrap: wrap; }
.seller-step { flex: 1; min-width: 140px; }
.seller-step-num {
  width: 32px; height: 32px; border-radius: var(--radius-sm);
  background: rgba(108,63,232,0.4); color: white;
  font-family: var(--font-display); font-size: 13px; font-weight: 700;
  display: flex; align-items: center; justify-content: center; margin-bottom: 10px;
}
.seller-step-title { font-weight: 600; font-size: 0.9rem; color: white; margin-bottom: 4px; }
.seller-step-desc { font-size: 0.82rem; color: rgba(255,255,255,0.5); line-height: 1.5; }

@media (max-width: 1024px) { .marketplace-layout { grid-template-columns: 1fr; } .filters-panel { position: static; } .cat-grid { grid-template-columns: repeat(4,1fr); } }
@media (max-width: 768px) {
  .service-list-card { flex-direction: column; }
  .slc-img { width: 100%; height: 180px; }
  .slc-price-area { flex-direction: row; border-left: none; border-top: 1px solid var(--border); }
  .cat-grid { grid-template-columns: repeat(3,1fr); }
  .search-hero { flex-direction: column; }
  .search-hero-bar { width: 100%; }
}
@media (max-width: 480px) { .cat-grid { grid-template-columns: repeat(2,1fr); } }
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav" id="mainNav">
  <div class="nav-inner">
    <a href="index.html" class="nav-logo">
      <div class="nav-logo-mark">SE</div>
      <span class="nav-logo-text">Grit&Gigs</span>
    </a>
    <div class="nav-links">
      <a href="index.html#how-it-works">How it works</a>
      <a href="barter.html">Skill Exchange</a>
      <a href="freelance.html" style="color:var(--violet);font-weight:600;">Freelance</a>
      <a href="index.html#about">About</a>
    </div>
    <div class="nav-actions">
      <button class="btn btn-secondary btn-sm" onclick="openModal('loginModal')">Sign in</button>
      <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Join free</button>
    </div>
    <div class="nav-hamburger"><span></span><span></span><span></span></div>
  </div>
</nav>

<!-- PAGE HERO -->
<section class="page-hero">
  <div class="page-hero-bg"></div>
  <div class="page-hero-inner">
    <div class="page-hero-top">
      <div class="page-hero-left">
        <span class="badge badge-gold" style="margin-bottom:16px;">Freelance Marketplace</span>
        <h1 class="page-hero-title">Hire India's best.<br/>Get paid for your skills.</h1>
        <p class="page-hero-sub">2,000+ verified professionals across design, development, writing, marketing, and more. Secure escrow payments. Guaranteed results.</p>
        <button class="btn btn-primary btn-lg" onclick="openModal('signupModal')">
          Start selling your skills
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </button>
      </div>
      <div class="page-hero-right">
        <div class="stat-pill"><div class="stat-pill-num">2,000+</div><div class="stat-pill-label">Active freelancers</div></div>
        <div class="stat-pill"><div class="stat-pill-num">&#8377;4Cr+</div><div class="stat-pill-label">Total paid out</div></div>
        <div class="stat-pill"><div class="stat-pill-num">4.8</div><div class="stat-pill-label">Avg rating</div></div>
        <div class="stat-pill"><div class="stat-pill-num">24h</div><div class="stat-pill-label">Avg delivery</div></div>
      </div>
    </div>
    <!-- Search hero -->
    <div class="search-hero">
      <span class="search-hero-label">Find a service</span>
      <div class="search-hero-bar">
        <input type="text" placeholder="Try &quot;logo design&quot;, &quot;React developer&quot;, &quot;video editing&quot;..."/>
        <select>
          <option>All categories</option>
          <option>Design</option>
          <option>Development</option>
          <option>Writing</option>
          <option>Marketing</option>
          <option>Video</option>
        </select>
        <button type="button" onclick="showToast('Search results loading...')">Search</button>
      </div>
    </div>
  </div>
</section>

<!-- CATEGORIES -->
<section class="category-section">
  <div class="container">
    <h3 style="margin-bottom:24px;font-size:1.1rem;">Browse by category</h3>
    <div class="cat-grid">
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=100&q=70" alt="Design"/></div>
        <div class="cat-card-name">Design &amp; Creative</div>
        <div class="cat-card-count">482 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=100&q=70" alt="Dev"/></div>
        <div class="cat-card-name">Development</div>
        <div class="cat-card-count">364 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1455390582262-044cdead277a?w=100&q=70" alt="Writing"/></div>
        <div class="cat-card-name">Writing &amp; Content</div>
        <div class="cat-card-count">291 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?w=100&q=70" alt="Marketing"/></div>
        <div class="cat-card-name">Digital Marketing</div>
        <div class="cat-card-count">218 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?w=100&q=70" alt="Video"/></div>
        <div class="cat-card-name">Video &amp; Animation</div>
        <div class="cat-card-count">176 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&q=70" alt="Business"/></div>
        <div class="cat-card-name">Business</div>
        <div class="cat-card-count">134 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=100&q=70" alt="Music"/></div>
        <div class="cat-card-name">Music &amp; Audio</div>
        <div class="cat-card-count">89 services</div>
      </a>
      <a class="cat-card" href="#">
        <div class="cat-card-img"><img src="https://images.unsplash.com/photo-1488190211105-8b0e65b80b4e?w=100&q=70" alt="Education"/></div>
        <div class="cat-card-name">Education</div>
        <div class="cat-card-count">72 services</div>
      </a>
    </div>
  </div>
</section>

<!-- MAIN LAYOUT -->
<div class="marketplace-layout">

  <!-- Filters sidebar -->
  <aside>
    <div class="filters-panel">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;">
        <span style="font-weight:700;font-size:1rem;color:var(--ink);">Filters</span>
        <button class="btn btn-ghost btn-sm" onclick="showToast('Filters cleared')">Clear all</button>
      </div>

      <div class="filter-group">
        <div class="filter-group-title">Category</div>
        <label class="filter-option"><input type="checkbox" checked/><span class="filter-option-label">Design &amp; Creative</span><span class="filter-option-count">482</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Development</span><span class="filter-option-count">364</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Writing &amp; Content</span><span class="filter-option-count">291</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Digital Marketing</span><span class="filter-option-count">218</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Video &amp; Animation</span><span class="filter-option-count">176</span></label>
      </div>

      <div class="filter-group">
        <div class="filter-group-title">Seller level</div>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Top Rated</span><span class="filter-option-count">128</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Level 2</span><span class="filter-option-count">310</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Level 1</span><span class="filter-option-count">487</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">New seller</span><span class="filter-option-count">1,075</span></label>
      </div>

      <div class="filter-group">
        <div class="filter-group-title">Budget (&#8377;)</div>
        <div class="price-range">
          <input class="price-input" type="number" placeholder="Min" value="500"/>
          <span class="price-sep">—</span>
          <input class="price-input" type="number" placeholder="Max" value="50000"/>
        </div>
      </div>

      <div class="filter-group">
        <div class="filter-group-title">Delivery time</div>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Express (24 hours)</span></label>
        <label class="filter-option"><input type="checkbox" checked/><span class="filter-option-label">Up to 3 days</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Up to 7 days</span></label>
        <label class="filter-option"><input type="checkbox"/><span class="filter-option-label">Any</span></label>
      </div>

      <div class="filter-group">
        <div class="filter-group-title">Minimum rating</div>
        <label class="filter-option"><input type="radio" name="rating"/><span class="filter-option-label">Any rating</span></label>
        <label class="filter-option"><input type="radio" name="rating" checked/><span class="filter-option-label">4.5 and above</span></label>
        <label class="filter-option"><input type="radio" name="rating"/><span class="filter-option-label">4.8 and above</span></label>
        <label class="filter-option"><input type="radio" name="rating"/><span class="filter-option-label">5.0 only</span></label>
      </div>

      <button class="btn btn-primary" style="width:100%;justify-content:center;" onclick="showToast('Filters applied — showing results...')">Apply filters</button>
    </div>
  </aside>

  <!-- Services list -->
  <div>
    <div class="services-toolbar">
      <span class="services-count">Showing <strong>482 services</strong> in Design &amp; Creative</span>
      <div class="toolbar-right">
        <select class="sort-select">
          <option>Best match</option>
          <option>Best rated</option>
          <option>Price: Low to high</option>
          <option>Price: High to low</option>
          <option>Newest first</option>
        </select>
        <div class="view-toggle">
          <button class="view-btn active" title="List view">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
          </button>
          <button class="view-btn" title="Grid view">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
          </button>
        </div>
      </div>
    </div>

    <div class="services-list" id="freelanceServicesList"><div style="text-align:center;padding:40px;color:var(--text-muted);">Loading services...</div></div>

    <!-- Seller spotlight -->
    <div class="seller-spotlight">
      <div class="seller-spotlight-inner">
        <div class="seller-spotlight-text" style="flex:1;">
          <h2>Start earning from your skills today</h2>
          <p>Join 2,000+ freelancers who earn consistent income on Grit&Gigs. Set your own prices, work on your own schedule, and get paid securely.</p>
          <button class="btn btn-white btn-lg" onclick="openModal('signupModal')">
            Create your seller profile
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
          </button>
        </div>
        <div class="seller-steps" style="flex:1;">
          <div class="seller-step">
            <div class="seller-step-num">1</div>
            <div class="seller-step-title">Create a service</div>
            <div class="seller-step-desc">List your skill, set packages and prices. Takes 5 minutes.</div>
          </div>
          <div class="seller-step">
            <div class="seller-step-num">2</div>
            <div class="seller-step-title">Get orders</div>
            <div class="seller-step-desc">Buyers find your service and pay credits into secure escrow.</div>
          </div>
          <div class="seller-step">
            <div class="seller-step-num">3</div>
            <div class="seller-step-title">Get paid</div>
            <div class="seller-step-desc">Deliver, get credits released, withdraw to your bank in 3–5 days.</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Pagination -->
    <div class="pagination">
      <button class="page-btn disabled">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M15 18l-6-6 6-6"/></svg>
      </button>
      <button class="page-btn active">1</button>
      <button class="page-btn">2</button>
      <button class="page-btn">3</button>
      <span style="font-size:0.85rem;color:var(--text-muted);padding:0 4px;">...</span>
      <button class="page-btn">97</button>
      <button class="page-btn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M9 18l6-6-6-6"/></svg>
      </button>
    </div>
  </div><!-- end services -->
</div><!-- end layout -->

<!-- ── MODALS ── -->
<div class="modal-overlay" id="signupModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('signupModal')">&times;</button>
    <div class="modal-logo"><div class="nav-logo-mark">SE</div><span class="nav-logo-text">Grit&Gigs</span></div>
    <h2>Create your account</h2>
    <p class="modal-sub">Free forever. No credit card needed.</p>
    <form onsubmit="event.preventDefault();closeModal('signupModal');showToast('Account created! Welcome to Grit&Gigs.')">
      <div class="form-row">
        <div class="form-group"><label class="form-label">First name</label><input class="form-input" type="text" placeholder="Arjun" required/></div>
        <div class="form-group"><label class="form-label">Last name</label><input class="form-input" type="text" placeholder="Kumar" required/></div>
      </div>
      <div class="form-group"><label class="form-label">Email</label><input class="form-input" type="email" placeholder="arjun@email.com" required/></div>
      <div class="form-group"><label class="form-label">Password</label><input class="form-input" type="password" placeholder="Min. 8 characters" required/></div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Create account</button>
    </form>
    <p class="modal-footer-text">Already a member? <a onclick="closeModal('signupModal');openModal('loginModal')">Sign in</a></p>
  </div>
</div>

<div class="modal-overlay" id="loginModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('loginModal')">&times;</button>
    <div class="modal-logo"><div class="nav-logo-mark">G&G</div><span class="nav-logo-text">Grit&Gigs</span></div>
    <h2>Welcome back</h2>
    <form onsubmit="event.preventDefault();closeModal('loginModal');showToast('Welcome back!')">
      <div class="form-group"><label class="form-label">Email</label><input class="form-input" type="email" required/></div>
      <div class="form-group"><label class="form-label">Password</label><input class="form-input" type="password" required/></div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Sign in</button>
    </form>
    <p class="modal-footer-text">No account? <a onclick="closeModal('loginModal');openModal('signupModal')">Join free</a></p>
  </div>
</div>

<!-- Service detail modal -->
<div class="modal-overlay service-modal" id="serviceModal">
  <div class="modal" style="max-width:620px;">
    <button class="modal-close" onclick="closeModal('serviceModal')">&times;</button>
    <div class="service-modal-img">
      <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=640&q=80" alt="Service preview"/>
    </div>
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:16px;">
      <div class="avatar-placeholder avatar-v">PK</div>
      <div>
        <div style="font-weight:600;font-size:0.95rem;color:var(--ink);">Priya K.</div>
        <div style="font-size:0.78rem;color:var(--text-muted);">Chennai · Top Rated · 142 reviews</div>
      </div>
      <div style="margin-left:auto;display:flex;align-items:center;gap:5px;">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
        <span style="font-weight:700;color:var(--ink);">4.9</span>
        <span style="color:var(--text-muted);font-size:0.82rem;">(142)</span>
      </div>
    </div>
    <h3 style="margin-bottom:16px;font-size:1.1rem;">I will design a professional modern logo with unlimited revisions</h3>
    <!-- Packages -->
    <div class="pkg-tabs">
      <button class="pkg-tab active" onclick="this.closest('.pkg-tabs').querySelectorAll('.pkg-tab').forEach(t=>t.classList.remove('active'));this.classList.add('active')">Basic</button>
      <button class="pkg-tab" onclick="this.closest('.pkg-tabs').querySelectorAll('.pkg-tab').forEach(t=>t.classList.remove('active'));this.classList.add('active')">Standard</button>
      <button class="pkg-tab" onclick="this.closest('.pkg-tabs').querySelectorAll('.pkg-tab').forEach(t=>t.classList.remove('active'));this.classList.add('active')">Premium</button>
    </div>
    <div class="pkg-content">
      <div class="pkg-price">&#8377;1,500 <span style="font-size:1rem;font-weight:400;color:var(--text-muted);">· 15 credits</span></div>
      <p class="pkg-desc">1 logo concept, 3 revisions, PNG and JPG formats delivered within 2 days.</p>
      <div class="pkg-features">
        <div class="pkg-feature"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>1 logo concept</div>
        <div class="pkg-feature"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>3 revisions included</div>
        <div class="pkg-feature"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>PNG &amp; JPG files</div>
        <div class="pkg-feature"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="var(--success)" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>2 day delivery</div>
      </div>
    </div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-primary" style="flex:1;justify-content:center;" onclick="closeModal('serviceModal');openModal('signupModal')">
        Continue — &#8377;1,500
      </button>
      <button class="btn btn-secondary" onclick="closeModal('serviceModal')">Cancel</button>
    </div>
  </div>
</div>

<div id="toast" class="toast"></div>
<script src="js/main.js"></script>
</body>
</html>
this is freelance.html, 



<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>Dashboard — Grit&Gigs</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --ink:#0A0A0F;--ink2:#1C1C2E;--bg:#F4F3EF;--bg2:#ECEAE4;
  --white:#fff;--violet:#6C3FE8;--vd:#4A25B8;--vl:#EDE8FC;
  --gold:#E8A020;--gl:#FEF3DC;--ok:#1A7A5E;--okl:#E1F5EE;
  --err:#C0392B;--errl:#FCEBEB;--muted:#6B6880;--sec:#3D3A50;
  --bd:rgba(10,10,15,0.08);--bd2:rgba(10,10,15,0.14);
  --sh:0 1px 4px rgba(10,10,15,0.06);--shm:0 4px 16px rgba(10,10,15,0.09);
  --shl:0 12px 40px rgba(10,10,15,0.12);
  --r:8px;--rm:12px;--rl:18px;--rxl:24px;--fw:248px;
  font-family:'DM Sans',sans-serif;
}
html,body{height:100%;background:var(--bg);color:var(--ink);-webkit-font-smoothing:antialiased;}
h1,h2,h3,h4{font-family:'Syne',sans-serif;letter-spacing:-.02em;}
a{text-decoration:none;color:inherit;}
.app{display:flex;min-height:100vh;}

/* ── NOTIFICATION BANNER (top of page, auto-dismiss) ── */
#notifBanner{
  position:fixed;top:0;left:0;right:0;z-index:9999;
  display:flex;flex-direction:column;gap:0;
  pointer-events:none;
}
.nb-item{
  display:flex;align-items:center;gap:12px;
  padding:14px 20px;
  background:var(--ink2);color:white;
  font-size:.84rem;line-height:1.4;
  border-bottom:1px solid rgba(255,255,255,0.1);
  transform:translateY(-100%);
  transition:transform .35s cubic-bezier(0.34,1.56,0.64,1);
  pointer-events:all;cursor:pointer;
}
.nb-item.show{transform:translateY(0);}
.nb-item.ok{background:#1A7A5E;}
.nb-item.err{background:#C0392B;}
.nb-icon{font-size:18px;flex-shrink:0;}
.nb-content{flex:1;}
.nb-title{font-weight:600;font-size:.85rem;}
.nb-msg{font-size:.76rem;opacity:.75;margin-top:1px;}
.nb-close{cursor:pointer;opacity:.5;font-size:18px;padding:2px 4px;background:none;border:none;color:white;}
.nb-close:hover{opacity:1;}

/* ── SIDEBAR ── */
.sb{width:var(--fw);flex-shrink:0;background:var(--ink2);display:flex;flex-direction:column;position:fixed;top:0;left:0;bottom:0;z-index:100;overflow-y:auto;transition:transform .3s ease;}
.sb-logo{padding:18px 16px 14px;border-bottom:1px solid rgba(255,255,255,0.06);display:flex;align-items:center;gap:9px;}
.lm{width:32px;height:32px;border-radius:8px;background:white;
border:1px solid rgba(255,255,255,.12);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-weight:800;font-size:12px;color:#fff;}
.lt{font-family:'Syne',sans-serif;font-weight:700;font-size:.9rem;color:#fff;}
.sb-nav{flex:1;padding:10px 8px;overflow-y:auto;}
.ns{font-size:.6rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:rgba(255,255,255,0.2);padding:10px 10px 4px;}
.ni{display:flex;align-items:center;gap:8px;padding:9px 10px;border-radius:var(--r);font-size:.82rem;font-weight:500;color:rgba(255,255,255,0.5);cursor:pointer;transition:all .15s;border:none;background:none;width:100%;text-align:left;text-decoration:none;margin-bottom:1px;position:relative;}
.ni svg{flex-shrink:0;opacity:.55;}
.ni:hover{background:rgba(255,255,255,.06);color:rgba(255,255,255,.85);}
.ni.active{background:rgba(108,63,232,.2);color:#fff;}
.ni.active svg{opacity:1;}
.ni .stg{font-size:.58rem;margin-left:auto;background:rgba(232,160,32,.2);color:#E8A020;padding:2px 5px;border-radius:3px;font-weight:700;}
.ni.danger{color:rgba(255,100,100,.65);}
.ni-badge{position:absolute;right:8px;top:50%;transform:translateY(-50%);background:var(--err);color:white;font-size:.58rem;font-weight:700;padding:1px 5px;border-radius:100px;min-width:16px;text-align:center;}
.sb-foot{padding:10px 8px;border-top:1px solid rgba(255,255,255,.06);}
.uc{display:flex;align-items:center;gap:8px;padding:8px 10px;}
.av{width:28px;height:28px;border-radius:50%;background:var(--vl);color:var(--violet);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-size:9px;font-weight:700;flex-shrink:0;}
.un{font-size:.78rem;font-weight:600;color:#fff;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.ue{font-size:.65rem;color:rgba(255,255,255,.28);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}

/* ── TOPBAR ── */
.topbar{position:sticky;top:0;z-index:50;background:rgba(244,243,239,.92);backdrop-filter:blur(12px);border-bottom:1px solid var(--bd);padding:0 28px;height:54px;display:flex;align-items:center;justify-content:space-between;}
.topbar-title{font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;}
.main{margin-left:var(--fw);flex:1;min-height:100vh;display:flex;flex-direction:column;}
.pb{flex:1;padding:22px 26px;}

/* ── BUTTONS ── */
.btn{display:inline-flex;align-items:center;gap:6px;padding:8px 16px;border-radius:var(--r);font-family:'DM Sans',sans-serif;font-weight:500;font-size:.82rem;cursor:pointer;border:none;transition:all .18s;white-space:nowrap;}
.bp{background:var(--violet);color:#fff;box-shadow:0 3px 10px rgba(108,63,232,.22);}
.bp:hover{background:var(--vd);transform:translateY(-1px);}
.bs{background:var(--white);color:var(--ink);border:1px solid var(--bd2);}
.bs:hover{border-color:var(--violet);color:var(--violet);}
.bg2{background:transparent;color:var(--violet);padding:6px 10px;}
.bg2:hover{background:var(--vl);}
.btn-sm{padding:5px 12px;font-size:.76rem;}
.btn-xs{padding:4px 9px;font-size:.7rem;}
.btn-lg{padding:11px 22px;font-size:.88rem;}

/* ── BADGES ── */
.bdg{display:inline-flex;align-items:center;padding:3px 8px;border-radius:100px;font-size:.66rem;font-weight:600;}
.bdg-v{background:var(--vl);color:var(--violet);}
.bdg-g{background:var(--gl);color:var(--gold);}
.bdg-ok{background:var(--okl);color:var(--ok);}
.bdg-err{background:var(--errl);color:var(--err);}
.bdg-ink{background:rgba(10,10,15,.07);color:var(--sec);}
.bdg-coming{background:var(--gl);color:#9B5E00;border:1px dashed var(--gold);}

/* ── CARDS ── */
.card{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);padding:18px;}
.card-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;}
.card-title{font-family:'Syne',sans-serif;font-size:.88rem;font-weight:600;color:var(--ink);}

/* ── STAT GRID ── */
.sg{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:18px;}
.sc{background:var(--white);border-radius:var(--rl);padding:16px 18px;border:1px solid var(--bd);}
.sl{font-size:.64rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);margin-bottom:7px;}
.sv{font-family:'Syne',sans-serif;font-size:1.7rem;font-weight:700;color:var(--ink);line-height:1;}
.sc2{font-size:.68rem;margin-top:5px;font-weight:500;}
.sc2.up{color:var(--ok);}.sc2.nt{color:var(--muted);}

.two-col{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px;}

/* ── WALLET ── */
.wallet-card{background:var(--ink2);border-radius:var(--rl);padding:18px;position:relative;overflow:hidden;margin-bottom:12px;}
.wallet-card::before{content:'';position:absolute;width:130px;height:130px;border-radius:50%;background:rgba(108,63,232,.22);top:-35px;right:-25px;}
.wallet-card::after{content:'';position:absolute;width:60px;height:60px;border-radius:50%;background:rgba(232,160,32,.1);bottom:-12px;left:12px;}
.wl{font-size:.62rem;color:rgba(255,255,255,.4);margin-bottom:2px;position:relative;z-index:1;}
.wb{font-family:'Syne',sans-serif;font-size:2rem;font-weight:800;color:#fff;position:relative;z-index:1;line-height:1;}
.ws{font-size:.68rem;color:rgba(255,255,255,.38);margin-top:2px;position:relative;z-index:1;}
.wa{display:flex;gap:7px;margin-top:12px;position:relative;z-index:1;}
.wbtn{flex:1;padding:8px;border-radius:var(--r);border:1px solid rgba(255,255,255,.16);background:transparent;color:#fff;font-family:'DM Sans',sans-serif;font-size:.74rem;font-weight:500;cursor:pointer;transition:all .2s;text-align:center;}
.wbtn:hover{background:rgba(255,255,255,.08);}
.wbtn.p{background:var(--violet);border-color:var(--violet);}

/* ── TRANSACTIONS ── */
.tl{display:flex;flex-direction:column;}
.ti{display:flex;align-items:center;gap:9px;padding:8px 0;border-bottom:1px solid var(--bd);}
.ti:last-child{border-bottom:none;}
.tic{width:28px;height:28px;border-radius:var(--r);display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:12px;font-weight:700;}
.tit{font-size:.78rem;font-weight:500;color:var(--ink);}
.tis{font-size:.65rem;color:var(--muted);}
.tam{font-family:'Syne',sans-serif;font-size:.78rem;font-weight:700;margin-left:auto;white-space:nowrap;}
.ai{color:var(--ok);}.ao{color:var(--err);}

/* ── BARTER CARDS ── */
.ei{display:flex;align-items:center;gap:9px;padding:8px 0;border-bottom:1px solid var(--bd);}
.ei:last-child{border-bottom:none;}
.esk{font-size:.77rem;font-weight:600;color:var(--ink);}
.ewh{font-size:.65rem;color:var(--muted);}
.pill{font-size:.63rem;padding:3px 7px;border-radius:100px;font-weight:600;}
.pa{background:var(--vl);color:var(--violet);}
.pp{background:var(--gl);color:var(--gold);}
.pd{background:var(--okl);color:var(--ok);}
.perr{background:var(--errl);color:var(--err);}

/* ── TABLES ── */
.tbl{width:100%;border-collapse:collapse;}
.tbl th{font-size:.62rem;text-transform:uppercase;letter-spacing:.05em;color:var(--muted);font-weight:700;padding:7px 9px;text-align:left;border-bottom:1px solid var(--bd);}
.tbl td{font-size:.78rem;padding:9px;border-bottom:1px solid var(--bd);color:var(--sec);vertical-align:middle;}
.tbl tr:last-child td{border-bottom:none;}
.tbl tr:hover td{background:var(--bg);}
.tdt{font-weight:500;color:var(--ink);}

/* ── GIG CARDS ── */
.gig-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:14px;}
.gig-card{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);overflow:hidden;cursor:pointer;transition:all .22s;}
.gig-card:hover{box-shadow:var(--shm);transform:translateY(-2px);}
.gig-img{height:120px;overflow:hidden;background:var(--bg2);}
.gig-img img{width:100%;height:100%;object-fit:cover;transition:transform .4s;}
.gig-card:hover .gig-img img{transform:scale(1.04);}
.gig-body{padding:11px;}
.gig-seller{display:flex;align-items:center;gap:5px;margin-bottom:5px;}
.gig-sn{font-size:.72rem;font-weight:600;}
.gig-title{font-size:.78rem;color:var(--sec);line-height:1.4;margin-bottom:7px;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;}
.gig-footer{display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--bd);padding-top:7px;}
.gig-rating{display:flex;align-items:center;gap:3px;font-size:.7rem;font-weight:600;}
.gig-price{font-family:'Syne',sans-serif;font-size:.82rem;font-weight:700;color:var(--violet);}

/* ── BARTER GRID ── */
.barter-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px;margin-top:14px;}
.bc{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);padding:14px;transition:all .22s;cursor:pointer;}
.bc:hover{box-shadow:var(--shm);transform:translateY(-2px);}
.bex{display:grid;grid-template-columns:1fr 22px 1fr;gap:6px;align-items:center;background:var(--bg);border-radius:var(--rm);padding:10px;margin:8px 0;}
.bsl{font-size:.58rem;text-transform:uppercase;letter-spacing:.07em;color:var(--muted);font-weight:700;margin-bottom:2px;}
.bsk{font-size:.84rem;font-weight:700;color:var(--ink);}
.bct{width:22px;height:22px;border-radius:50%;background:var(--vl);color:var(--violet);display:flex;align-items:center;justify-content:center;}
.bu{display:flex;gap:7px;align-items:center;margin-bottom:7px;}
.bn{font-weight:600;font-size:.8rem;}
.blo{font-size:.65rem;color:var(--muted);}
.bf{display:flex;align-items:center;justify-content:space-between;}
.bti{font-size:.65rem;color:var(--muted);}

/* ── MATCH REQUEST CARD (accept/reject) ── */
.match-req-card{
  background:var(--white);border-radius:var(--rl);
  border:2px solid var(--gold);
  padding:16px;margin-bottom:10px;
}
.match-req-badge{font-size:.68rem;font-weight:700;color:var(--gold);margin-bottom:8px;display:flex;align-items:center;gap:5px;}

/* ── ORDER CARDS ── */
.order-card{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);padding:14px;display:flex;gap:11px;align-items:center;flex-wrap:wrap;margin-bottom:9px;transition:box-shadow .2s;}
.order-card:hover{box-shadow:var(--shm);}

/* ── FORMS ── */
.fg{margin-bottom:12px;}
.fl{display:block;font-size:.76rem;font-weight:600;color:var(--ink);margin-bottom:3px;}
.fi{width:100%;padding:8px 10px;border-radius:var(--r);border:1.5px solid var(--bd2);font-family:'DM Sans',sans-serif;font-size:.82rem;color:var(--ink);background:var(--bg);transition:border-color .2s;outline:none;}
.fi:focus{border-color:var(--violet);background:var(--white);}
textarea.fi{resize:vertical;}
.fr2{display:grid;grid-template-columns:1fr 1fr;gap:10px;}

/* ── MODALS ── */
.mo{position:fixed;inset:0;z-index:2000;background:rgba(10,10,15,.5);backdrop-filter:blur(8px);display:flex;align-items:center;justify-content:center;padding:16px;opacity:0;pointer-events:none;transition:opacity .22s;}
.mo.open{opacity:1;pointer-events:all;}
.md{background:var(--white);border-radius:var(--rxl);width:100%;max-width:460px;padding:26px;transform:translateY(20px);transition:transform .22s;position:relative;max-height:90vh;overflow-y:auto;}
.mo.open .md{transform:translateY(0);}
.mc{position:absolute;top:12px;right:12px;width:26px;height:26px;border-radius:50%;background:var(--bg2);border:none;cursor:pointer;font-size:15px;display:flex;align-items:center;justify-content:center;color:var(--muted);}
.mh{font-size:1.2rem;margin-bottom:3px;}
.ms{font-size:.8rem;color:var(--muted);margin-bottom:16px;}

/* ── POST EXCHANGE ── */
.pe-layout{display:grid;grid-template-columns:1fr 320px;gap:18px;align-items:start;}
.tips-col{display:flex;flex-direction:column;gap:11px;}
.tip-card{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);padding:14px;}
.tip-t{font-family:'Syne',sans-serif;font-size:.82rem;font-weight:600;color:var(--ink);margin-bottom:9px;display:flex;align-items:center;gap:5px;}
.tip-item{display:flex;gap:6px;align-items:flex-start;margin-bottom:6px;font-size:.75rem;color:var(--sec);line-height:1.5;}
.tip-n{width:14px;height:14px;border-radius:50%;background:var(--vl);color:var(--violet);font-size:.56rem;font-weight:700;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px;}
.tr-wrap{display:flex;flex-wrap:wrap;gap:4px;}
.trp{font-size:.7rem;padding:4px 9px;border-radius:100px;border:1px solid var(--bd2);background:var(--white);color:var(--sec);cursor:pointer;transition:all .15s;}
.trp:hover{border-color:var(--violet);color:var(--violet);background:var(--vl);}
.sm{display:grid;grid-template-columns:1fr 1fr;gap:7px;}
.smc{background:var(--bg);border-radius:var(--rm);padding:10px;text-align:center;}
.smn{font-family:'Syne',sans-serif;font-size:1.1rem;font-weight:700;color:var(--ink);}
.sml{font-size:.62rem;color:var(--muted);margin-top:1px;}

/* ── PROFILE ── */
.profile-layout{display:grid;grid-template-columns:280px 1fr;gap:18px;align-items:start;}
.p-card{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);overflow:hidden;}
.p-cover{height:72px;background:linear-gradient(135deg,var(--violet),var(--vd));}
.p-av-wrap{position:relative;margin:-28px 0 0 14px;margin-bottom:6px;width:fit-content;}
.p-av-big{width:56px;height:56px;border-radius:50%;background:var(--vl);color:var(--violet);font-family:'Syne',sans-serif;font-size:18px;font-weight:700;display:flex;align-items:center;justify-content:center;border:3px solid var(--white);}
.p-av-btn{position:absolute;bottom:0;right:0;width:18px;height:18px;border-radius:50%;background:var(--violet);border:2px solid var(--white);display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:9px;color:#fff;}
.p-info{padding:3px 14px 14px;}
.p-name{font-family:'Syne',sans-serif;font-size:.98rem;font-weight:700;}
.p-role{font-size:.72rem;color:var(--muted);margin-top:1px;}
.p-stats{display:flex;gap:14px;margin-top:10px;padding-top:10px;border-top:1px solid var(--bd);}
.pst{text-align:center;}
.pstn{font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;}
.pstl{font-size:.6rem;color:var(--muted);}
.skill-wrap{display:flex;flex-wrap:wrap;gap:4px;margin-top:8px;}
.sp{font-size:.7rem;padding:4px 9px;border-radius:100px;background:var(--vl);color:var(--violet);font-weight:500;cursor:pointer;}
.sp:hover{background:var(--errl);color:var(--err);}
.sa{font-size:.7rem;padding:4px 9px;border-radius:100px;border:1.5px dashed var(--bd2);color:var(--muted);cursor:pointer;background:none;font-family:'DM Sans',sans-serif;}
.sa:hover{border-color:var(--violet);color:var(--violet);}
.sec-c{background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);padding:14px;margin-bottom:11px;}
.sec-t{font-family:'Syne',sans-serif;font-size:.84rem;font-weight:600;color:var(--ink);margin-bottom:10px;display:flex;align-items:center;justify-content:space-between;}
.exp-item{display:flex;gap:9px;padding:9px 0;border-bottom:1px solid var(--bd);}
.exp-item:last-child{border-bottom:none;}
.exp-ico{width:32px;height:32px;border-radius:var(--r);background:var(--bg2);display:flex;align-items:center;justify-content:center;font-size:14px;flex-shrink:0;}
.exp-tl{font-size:.8rem;font-weight:600;}
.exp-sb{font-size:.66rem;color:var(--muted);margin-top:1px;}
.cert-item{display:flex;align-items:center;gap:9px;padding:8px 0;border-bottom:1px solid var(--bd);}
.cert-item:last-child{border-bottom:none;}
.cert-ico{width:30px;height:30px;border-radius:var(--r);background:var(--gl);color:var(--gold);display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.resume-box{background:var(--bg);border-radius:var(--rm);border:2px dashed var(--bd2);padding:16px;text-align:center;cursor:pointer;transition:all .2s;}
.resume-box:hover{border-color:var(--violet);background:var(--vl);}
.img-upload{border:2px dashed var(--bd2);border-radius:var(--rm);padding:14px;text-align:center;cursor:pointer;transition:all .2s;background:var(--bg);position:relative;overflow:hidden;}
.img-upload:hover{border-color:var(--violet);}
.img-upload input{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%;}
.img-prev{width:100%;height:100px;object-fit:cover;border-radius:var(--r);margin-top:6px;display:none;}
.port-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;}

/* ── PLANS ── */
.it{background:var(--ink2);border-radius:var(--rxl);padding:26px;text-align:center;border:1px solid rgba(108,63,232,.2);position:relative;overflow:hidden;}
.it::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 60% 60% at 50% 50%,rgba(108,63,232,.1) 0%,transparent 70%);}
.iti{position:relative;z-index:1;}
.it h3{color:#fff;font-size:1.05rem;margin-bottom:5px;}
.it p{color:rgba(255,255,255,.45);max-width:360px;margin:0 auto 14px;font-size:.78rem;line-height:1.6;}
.plan-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px;}
.plan-card{background:var(--white);border-radius:var(--rl);border:2px solid var(--bd);padding:20px;transition:all .22s;position:relative;}
.plan-card.popular{border-color:var(--violet);box-shadow:0 0 0 3px rgba(108,63,232,.08);}
.plan-pop{position:absolute;top:-9px;left:50%;transform:translateX(-50%);background:var(--violet);color:#fff;font-size:.62rem;font-weight:700;padding:2px 10px;border-radius:100px;}
.plan-name{font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;}
.plan-price{font-family:'Syne',sans-serif;font-size:1.8rem;font-weight:800;margin:7px 0 3px;}
.plan-price span{font-size:.75rem;font-weight:400;color:var(--muted);}
.plan-comm{font-size:.68rem;color:var(--muted);margin-bottom:12px;}
.plan-feature{display:flex;gap:6px;align-items:flex-start;font-size:.75rem;color:var(--sec);margin-bottom:6px;line-height:1.4;}
.plan-check{width:13px;height:13px;border-radius:50%;background:var(--okl);color:var(--ok);display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px;font-size:8px;}

/* ── MISC ── */
.toast{position:fixed;bottom:18px;right:18px;z-index:8000;background:var(--ink2);color:#fff;padding:11px 15px;border-radius:var(--rm);font-size:.8rem;box-shadow:var(--shl);transform:translateY(80px);opacity:0;transition:all .3s ease;max-width:250px;line-height:1.5;}
.toast.show{transform:translateY(0);opacity:1;}
.mob-toggle{display:none;position:fixed;top:11px;left:11px;z-index:200;width:34px;height:34px;border-radius:var(--r);background:var(--ink2);border:none;cursor:pointer;flex-direction:column;align-items:center;justify-content:center;gap:4px;}
.mob-toggle span{width:15px;height:2px;background:#fff;border-radius:1px;}
.sb-ov{display:none;position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:99;}
.ps{display:none;}.ps.active{display:block;}
.empty{text-align:center;padding:36px 16px;}
.empty-icon{font-size:32px;margin-bottom:8px;}
.empty-title{font-family:'Syne',sans-serif;font-size:.9rem;font-weight:600;color:var(--ink);margin-bottom:4px;}
.empty-sub{font-size:.76rem;color:var(--muted);}
.search-wrap{position:relative;display:flex;align-items:center;max-width:380px;margin-bottom:14px;}
.search-wrap svg{position:absolute;left:9px;color:var(--muted);}
.search-wrap input{padding-left:32px;}
.notif-btn{width:32px;height:32px;border-radius:var(--r);background:var(--white);border:1px solid var(--bd2);display:flex;align-items:center;justify-content:center;cursor:pointer;transition:all .2s;position:relative;}
.notif-btn:hover{border-color:var(--violet);}
.notif-dot{position:absolute;top:5px;right:5px;width:7px;height:7px;background:var(--err);border-radius:50%;border:1.5px solid var(--bg);display:none;}
.re-item{display:flex;align-items:center;gap:7px;padding:7px;background:var(--bg);border-radius:var(--r);margin-bottom:5px;}
.re-av{width:24px;height:24px;border-radius:50%;background:var(--vl);color:var(--violet);font-family:'Syne',sans-serif;font-size:8px;font-weight:700;display:flex;align-items:center;justify-content:center;flex-shrink:0;}

/* ── NOTIFICATION DRAWER ── */
.notif-drawer{position:fixed;top:54px;right:16px;width:340px;background:var(--white);border-radius:var(--rl);border:1px solid var(--bd);box-shadow:var(--shl);z-index:500;display:none;max-height:500px;overflow:hidden;flex-direction:column;}
.notif-drawer.open{display:flex;}
.notif-drawer-header{padding:14px 16px;border-bottom:1px solid var(--bd);display:flex;align-items:center;justify-content:space-between;}
.notif-drawer-title{font-family:'Syne',sans-serif;font-size:.88rem;font-weight:700;}
.notif-drawer-body{overflow-y:auto;flex:1;}
.notif-item{padding:12px 16px;border-bottom:1px solid var(--bd);cursor:pointer;transition:background .15s;}
.notif-item:hover{background:var(--bg);}
.notif-item.unread{background:rgba(108,63,232,.04);}
.notif-item-title{font-size:.8rem;font-weight:600;color:var(--ink);margin-bottom:2px;}
.notif-item-msg{font-size:.73rem;color:var(--muted);line-height:1.4;}
.notif-item-time{font-size:.65rem;color:var(--muted);margin-top:3px;}

@media(max-width:1100px){.sg{grid-template-columns:repeat(2,1fr);}.two-col,.pe-layout,.profile-layout{grid-template-columns:1fr;}.plan-grid{grid-template-columns:1fr 1fr;}}
@media(max-width:768px){.sb{transform:translateX(-100%);}.sb.open{transform:translateX(0);}.sb-ov.open{display:block;}.mob-toggle{display:flex;}.main{margin-left:0;}.pb{padding:14px;}.topbar{padding:0 14px;}.sg{grid-template-columns:1fr 1fr;}.gig-grid,.barter-grid{grid-template-columns:1fr;}.plan-grid{grid-template-columns:1fr;}}
@media(max-width:480px){.sg{grid-template-columns:1fr;}.fr2{grid-template-columns:1fr;}}
</style>
</head>
<body>

<!-- ── NOTIFICATION BANNER (top, real-time) ── -->
<div id="notifBanner"></div>

<!-- ── NOTIFICATION DRAWER ── -->
<div class="notif-drawer" id="notifDrawer">
  <div class="notif-drawer-header">
    <span class="notif-drawer-title">Notifications</span>
    <button class="btn bg2 btn-xs" onclick="markAllNotifRead()">Mark all read</button>
  </div>
  <div class="notif-drawer-body" id="notifDrawerBody">
    <div class="empty"><div class="empty-sub">Loading...</div></div>
  </div>
</div>

<button class="mob-toggle" id="mobT"><span></span><span></span><span></span></button>
<div class="sb-ov" id="sbOv"></div>

<div class="app">
<aside class="sb" id="sb">
  <div class="sb-logo">

  <div class="lm">
    <span style="color:black;">G</span><span style="color:#C4B5FD;">G</span>
  </div>

  <span class="lt">
    <span style="color:black;">Grit</span><span style="color:#8B5CF6;">Gigs</span>
  </span>

</div>
  <nav class="sb-nav">
    <div class="ns">Overview</div>
    <button class="ni active" data-p="overview">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
      Dashboard
    </button>
    <div class="ns">Skill Exchange</div>
    <button class="ni" data-p="my-exchanges">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
      My Exchanges
      <span class="ni-badge" id="pendingMatchBadge" style="display:none;">0</span>
    </button>
    <button class="ni" data-p="browse-barter">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
      Browse Matches
    </button>
    <button class="ni" data-p="post-exchange">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      Post Exchange
    </button>
    <div class="ns">Messages</div>
    <button class="ni" data-p="inbox">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
      Inbox
      <span class="ni-badge" id="inboxBadge" style="display:none;">0</span>
    </button>
    <div class="ns">Freelance</div>
    <button class="ni" data-p="my-gigs">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 00-2-2h-4a2 2 0 00-2 2v16"/></svg>
      My Gigs
    </button>
    <button class="ni" data-p="my-orders">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"/></svg>
      Orders
    </button>
    <button class="ni" data-p="browse-gigs">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 001.99 1.61h9.72a2 2 0 001.99-1.61L23 6H6"/></svg>
      Browse Gigs
    </button>
    <button class="ni" data-p="wallet">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>
      Wallet
    </button>
    <div class="ns">Grow</div>
    <button class="ni" data-p="plans">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
      Upgrade Plan
    </button>
    <button class="ni" data-p="invest" style="opacity:.42;">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 7 13.5 15.5 8.5 10.5 1 18"/></svg>
      MicroEquity<span class="stg">Soon</span>
    </button>
    <div class="ns">Account</div>
    <button class="ni" data-p="profile">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
      My Profile
    </button>
    <a href="index.html" class="ni">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/></svg>
      Back to Site
    </a>
    <button class="ni danger" id="logoutBtn">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
      Sign Out
    </button>
  </nav>
  <div class="sb-foot">
    <div class="uc">
      <div class="av" id="sbAv">?</div>
      <div style="min-width:0;">
        <div class="un" id="sbName">...</div>
        <div class="ue" id="sbEmail">...</div>
      </div>
    </div>
  </div>
</aside>

<main class="main">
  <div class="topbar">
    <div class="topbar-title" id="topTitle">Dashboard</div>
    <div style="display:flex;align-items:center;gap:8px;">
      <div class="notif-btn" id="notifBtn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 01-3.46 0"/></svg>
        <div class="notif-dot" id="notifDot"></div>
      </div>
      <a href="index.html" class="btn bs btn-sm">← Site</a>
    </div>
  </div>

  <div class="pb">

    <!-- OVERVIEW -->
    <div class="ps active" id="ps-overview">
      <div style="margin-bottom:18px;">
        <h1 style="font-size:1.4rem;" id="greet">Good morning</h1>
        <p style="font-size:.82rem;color:var(--muted);margin-top:2px;">Here's what's happening with your account today.</p>
      </div>
      <div class="sg">
        <div class="sc"><div class="sl">Credit Balance</div><div class="sv" id="stCr">—</div><div class="sc2 nt" id="stCrN">Loading...</div></div>
        <div class="sc"><div class="sl">Active Exchanges</div><div class="sv" id="stEx">—</div><div class="sc2 nt">Skill barters</div></div>
        <div class="sc"><div class="sl">Total Earned</div><div class="sv" id="stEa">—</div><div class="sc2 up">From gigs</div></div>
        <div class="sc"><div class="sl">Reputation</div><div class="sv" id="stRp">—</div><div class="sc2 up">Platform score</div></div>
      </div>
      <div class="two-col">
        <div>
          <div class="wallet-card">
            <div class="wl">Available Credits</div>
            <div class="wb" id="wBal">— cr</div>
            <div class="ws" id="wSub">= ₹0 withdrawable</div>
            <div class="wa">
              <button class="wbtn p" onclick="openMod('buyCredMod')">Buy Credits</button>
              <button class="wbtn" onclick="openMod('withdrawMod')">Withdraw</button>
            </div>
          </div>
          <div class="card">
            <div class="card-hdr"><span class="card-title">Recent Transactions</span><button class="btn bg2 btn-sm" onclick="showPage('wallet')">All</button></div>
            <div class="tl" id="txnL"><div class="empty"><div class="empty-sub">Loading...</div></div></div>
          </div>
        </div>
        <div class="card">
          <div class="card-hdr"><span class="card-title">Active Exchanges</span><button class="btn bp btn-sm" onclick="showPage('post-exchange')">+ Post</button></div>
          <div id="matchL"><div class="empty"><div class="empty-sub">Loading...</div></div></div>
        </div>
      </div>
      <div class="card" style="margin-bottom:16px;">
        <div class="card-hdr"><span class="card-title">My Active Gigs</span><button class="btn bp btn-sm" onclick="openMod('createGigMod')">+ Create gig</button></div>
        <div style="overflow-x:auto;">
          <table class="tbl">
            <thead><tr><th>Gig Title</th><th>Category</th><th>Price</th><th>Orders</th><th>Rating</th><th>Status</th><th></th></tr></thead>
            <tbody id="gigTb"><tr><td colspan="7" style="text-align:center;padding:16px;color:var(--muted);">Loading...</td></tr></tbody>
          </table>
        </div>
      </div>
      <div class="it">
        <div class="iti">
          <span class="bdg bdg-coming" style="margin-bottom:9px;">Coming Q3 2026</span>
          <h3>MicroEquity — Invest in local businesses</h3>
          <p>Invest from ₹10,000 in verified local businesses and earn quarterly dividends.</p>
          <button class="btn bp" onclick="showToast('Added to MicroEquity waitlist!','ok')">Join the waitlist</button>
        </div>
      </div>
    </div>

    <!-- INBOX -->
    <div class="ps" id="ps-inbox">
      <div style="display:grid;grid-template-columns:280px 1fr;gap:0;height:calc(100vh - 100px);background:white;border-radius:18px;border:1px solid var(--bd);overflow:hidden;">
        <div style="border-right:1px solid var(--bd);display:flex;flex-direction:column;">
          <div style="padding:14px 16px;border-bottom:1px solid var(--bd);font-family:'Syne',sans-serif;font-weight:600;font-size:.9rem;">Messages</div>
          <div id="convList" style="flex:1;overflow-y:auto;">
            <div class="empty"><div class="empty-sub">Loading...</div></div>
          </div>
        </div>
        <div style="display:flex;flex-direction:column;">
          <div id="chatHeader" style="padding:14px 16px;border-bottom:1px solid var(--bd);font-family:'Syne',sans-serif;font-weight:600;font-size:.9rem;color:var(--muted);">Select a conversation</div>
          <div id="chatMessages" style="flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px;">
            <div class="empty" style="margin:auto;">
              <div class="empty-icon">💬</div>
              <div class="empty-sub">No conversation selected</div>
            </div>
          </div>
          <div id="chatInput" style="padding:12px 16px;border-top:1px solid var(--bd);display:none;">
            <div style="display:flex;gap:8px;align-items:center;">
              <input class="fi" id="msgInput" placeholder="Type a message..." style="flex:1;" onkeydown="if(event.key==='Enter'&&!event.shiftKey){event.preventDefault();sendMsg();}"/>
              <button class="btn bp btn-sm" onclick="sendMsg()">Send</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- MY EXCHANGES -->
    <div class="ps" id="ps-my-exchanges">
      <div class="card-hdr" style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">My Exchanges</h2>
        <button class="btn bp" onclick="showPage('post-exchange')">+ Post new</button>
      </div>
      <!-- Pending match requests (action needed) -->
      <div id="pendingMatchesSection" style="display:none;margin-bottom:16px;">
        <div style="font-family:'Syne',sans-serif;font-size:.82rem;font-weight:600;color:var(--gold);margin-bottom:8px;">⚡ Action required — match requests</div>
        <div id="pendingMatchesList"></div>
      </div>
      <div class="barter-grid" id="myExGrid">
        <div class="empty" style="grid-column:1/-1;">
          <div class="empty-icon">🤝</div>
          <div class="empty-title">No exchanges yet</div>
          <div class="empty-sub">Post an exchange to get matched</div>
        </div>
      </div>
    </div>

    <!-- BROWSE MATCHES -->
    <div class="ps" id="ps-browse-barter">
      <div class="card-hdr" style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">Browse Matches</h2>
        <button class="btn bp" onclick="showPage('post-exchange')">Post your exchange</button>
      </div>
      <div class="search-wrap">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
        <input class="fi" type="text" placeholder="Search skills..." oninput="debounceBarter(this.value)"/>
      </div>
      <div class="barter-grid" id="brBarGrid">
        <div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Loading exchanges...</div></div>
      </div>
    </div>

    <!-- POST EXCHANGE -->
    <div class="ps" id="ps-post-exchange">
      <div style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">Post an Exchange</h2>
        <p style="font-size:.8rem;color:var(--muted);margin-top:2px;">Tell us what you offer and what you need. Our AI finds your perfect match.</p>
      </div>
      <div class="pe-layout">
        <div class="card">
          <form id="postBF">
            <div class="fg"><label class="fl">I am offering (your skill)</label><input class="fi" type="text" placeholder="e.g. React development, Logo design, SEO writing" required/></div>
            <div class="fg"><label class="fl">I need in return</label><input class="fi" type="text" placeholder="e.g. Video editing, UI design, Copywriting" required/></div>
            <div class="fg"><label class="fl">Description</label><textarea class="fi" rows="3" placeholder="Describe what you'll deliver and what you're looking for..."></textarea></div>
            <div class="fr2">
              <div class="fg"><label class="fl">Timeline</label><select class="fi"><option>1–3 days</option><option>1 week</option><option>2 weeks</option><option>1 month</option><option>Flexible</option></select></div>
              <div class="fg"><label class="fl">Your city</label><input class="fi" type="text" placeholder="Chennai"/></div>
            </div>
            <div class="fg"><label class="fl">Category</label><select class="fi"><option>Design & Creative</option><option>Development</option><option>Writing & Content</option><option>Digital Marketing</option><option>Video & Animation</option><option>Business</option><option>Education</option></select></div>
            <button type="submit" class="btn bp btn-lg" style="width:100%;justify-content:center;">Post exchange request</button>
          </form>
        </div>
        <div class="tips-col">
          <div class="tip-card">
            <div class="tip-t">💡 Tips for a great exchange</div>
            <div class="tip-item"><div class="tip-n">1</div>Be specific — "React landing page" beats "web dev"</div>
            <div class="tip-item"><div class="tip-n">2</div>Match value — offer equal time and effort</div>
            <div class="tip-item"><div class="tip-n">3</div>Add description and timeline for faster matching</div>
          </div>
          <div class="tip-card">
            <div class="tip-t">🔥 Trending skills</div>
            <div class="tr-wrap">
              <span class="trp" onclick="fillSkill(this)">React Dev</span>
              <span class="trp" onclick="fillSkill(this)">Logo Design</span>
              <span class="trp" onclick="fillSkill(this)">Video Editing</span>
              <span class="trp" onclick="fillSkill(this)">SEO Writing</span>
              <span class="trp" onclick="fillSkill(this)">Flutter Dev</span>
              <span class="trp" onclick="fillSkill(this)">UI/UX Design</span>
              <span class="trp" onclick="fillSkill(this)">Copywriting</span>
              <span class="trp" onclick="fillSkill(this)">Social Media</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- MY GIGS -->
    <div class="ps" id="ps-my-gigs">
      <div class="card-hdr" style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">My Gigs</h2>
        <button class="btn bp" onclick="openMod('createGigMod')">+ Create new gig</button>
      </div>
      <div class="gig-grid" id="myGigGrid">
        <div class="empty" style="grid-column:1/-1;">
          <div class="empty-icon">🎨</div>
          <div class="empty-title">No gigs yet</div>
          <div class="empty-sub">Create your first gig to start earning</div>
          <button class="btn bp" style="margin-top:10px;" onclick="openMod('createGigMod')">Create gig</button>
        </div>
      </div>
    </div>

    <!-- ORDERS -->
    <div class="ps" id="ps-my-orders">
      <div style="margin-bottom:14px;"><h2 style="font-size:1.1rem;">Orders</h2></div>
      <div style="display:flex;gap:7px;margin-bottom:14px;">
        <button class="btn bp btn-sm" onclick="loadOrders('buyer')" id="buyTab">Buying</button>
        <button class="btn bs btn-sm" onclick="loadOrders('seller')" id="selTab">Selling</button>
      </div>
      <div id="ordersContainer"><div class="empty"><div class="empty-sub">Loading...</div></div></div>
    </div>

    <!-- BROWSE GIGS -->
    <div class="ps" id="ps-browse-gigs">
      <div class="card-hdr" style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">Browse Gigs</h2>
        <a href="freelance.html" class="btn bs btn-sm">Full marketplace ↗</a>
      </div>
      <div class="search-wrap">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
        <input class="fi" type="text" placeholder="Search gigs..." oninput="debounceGigs(this.value)"/>
      </div>
      <div class="gig-grid" id="brGigGrid">
        <div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Loading gigs...</div></div>
      </div>
    </div>

    <!-- WALLET -->
    <div class="ps" id="ps-wallet">
      <div style="margin-bottom:14px;"><h2 style="font-size:1.1rem;">Wallet</h2></div>
      <div style="max-width:600px;">
        <div class="wallet-card" style="margin-bottom:14px;">
          <div class="wl">Available Credits</div>
          <div class="wb" id="wBal2">— cr</div>
          <div class="ws" id="wSub2">Loading...</div>
          <div class="wa">
            <button class="wbtn p" onclick="openMod('buyCredMod')">Buy Credits</button>
            <button class="wbtn" onclick="openMod('withdrawMod')">Withdraw to Bank</button>
          </div>
        </div>
        <div class="card">
          <div class="card-hdr"><span class="card-title">All Transactions</span></div>
          <div class="tl" id="txnFull"><div class="empty"><div class="empty-sub">Loading...</div></div></div>
        </div>
      </div>
    </div>

    <!-- PLANS -->
    <div class="ps" id="ps-plans">
      <div style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">Subscription Plans</h2>
        <p style="font-size:.8rem;color:var(--muted);margin-top:2px;">Upgrade to reduce commission fees and unlock premium features.</p>
      </div>
      <div class="plan-grid" id="planGrid"><div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Loading plans...</div></div></div>
    </div>

    <!-- INVEST -->
    <div class="ps" id="ps-invest">
      <div style="margin-bottom:14px;"><h2 style="font-size:1.1rem;">MicroEquity</h2></div>
      <div class="it" style="max-width:480px;">
        <div class="iti">
          <span class="bdg bdg-coming" style="margin-bottom:9px;">Launching Q3 2026</span>
          <h3>Invest in businesses you believe in</h3>
          <p>Invest from ₹10,000 in verified local businesses and earn quarterly dividends.</p>
          <button class="btn bp" onclick="showToast('Added to waitlist!','ok')">Join the waitlist</button>
        </div>
      </div>
    </div>

    <!-- PROFILE -->
    <div class="ps" id="ps-profile">
      <div style="margin-bottom:14px;">
        <h2 style="font-size:1.1rem;">My Profile</h2>
        <p style="font-size:.8rem;color:var(--muted);margin-top:2px;">This is what other members see.</p>
      </div>
      <div class="profile-layout">
        <div style="display:flex;flex-direction:column;gap:12px;">
          <div class="p-card">
            <div class="p-cover"></div>
            <div class="p-av-wrap">
              <div class="p-av-big" id="pAvBig">?</div>
              <label class="p-av-btn"><input type="file" accept="image/*" style="display:none;" onchange="uploadAv(this)"/>+</label>
            </div>
            <div class="p-info">
              <div class="p-name" id="pName">Loading...</div>
              <div class="p-role">Grit&Gigs Member</div>
              <div style="margin-top:7px;"><span class="bdg bdg-v" id="pCityB">India</span></div>
              <div class="p-stats">
                <div class="pst"><div class="pstn" id="pRep">0</div><div class="pstl">Rep</div></div>
                <div class="pst"><div class="pstn" id="pExCnt">0</div><div class="pstl">Exchanges</div></div>
                <div class="pst"><div class="pstn" id="pOrdCnt">0</div><div class="pstl">Orders</div></div>
              </div>
              <div style="margin-top:10px;">
                <div style="font-size:.6rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);margin-bottom:5px;">Skills I offer</div>
                <div class="skill-wrap" id="sOWrap"><button class="sa" onclick="addSkill('offered')">+ Add</button></div>
              </div>
              <div style="margin-top:8px;">
                <div style="font-size:.6rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);margin-bottom:5px;">Skills I need</div>
                <div class="skill-wrap" id="sNWrap"><button class="sa" onclick="addSkill('needed')">+ Add</button></div>
              </div>
            </div>
          </div>
        </div>
        <div>
          <div class="sec-c">
            <div class="sec-t">Basic Information</div>
            <form id="profileForm">
              <div class="fr2">
                <div class="fg"><label class="fl">First name</label><input class="fi" id="pFirst"/></div>
                <div class="fg"><label class="fl">Last name</label><input class="fi" id="pLast"/></div>
              </div>
              <div class="fg"><label class="fl">Email</label><input class="fi" id="pEmail" disabled style="opacity:.6;"/></div>
              <div class="fr2">
                <div class="fg"><label class="fl">Phone</label><input class="fi" id="pPhone" placeholder="+91 98765 43210"/></div>
                <div class="fg"><label class="fl">City</label><input class="fi" id="pCity" placeholder="Chennai"/></div>
              </div>
              <div class="fg"><label class="fl">Bio</label><textarea class="fi" rows="3" id="pBio" placeholder="Tell people what you do..."></textarea></div>
              <div class="fg"><label class="fl">Languages</label><input class="fi" id="pLangs" placeholder="English, Tamil, Hindi"/></div>
              <button type="submit" class="btn bp btn-lg" style="width:100%;justify-content:center;">Save profile</button>
            </form>
          </div>
        </div>
      </div>
    </div>

  </div><!-- pb -->
</main>
</div><!-- app -->

<!-- MODALS -->
<div class="mo" id="withdrawMod">
  <div class="md">
    <button class="mc" onclick="closeMod('withdrawMod')">✕</button>
    <h2 class="mh">Withdraw to Bank</h2>
    <p class="ms">Minimum 100 credits (₹10,000). 3–5 business days.</p>
    <form id="withdrawF">
      <div class="fg"><label class="fl">Credits to withdraw (min 100)</label><input class="fi" type="number" min="100" placeholder="100" required id="wAmt"/></div>
      <div class="fg"><label class="fl">Bank name</label><input class="fi" placeholder="HDFC Bank" required id="wBank"/></div>
      <div class="fg"><label class="fl">Account number</label><input class="fi" placeholder="1234567890" required id="wAccN"/></div>
      <div class="fr2">
        <div class="fg"><label class="fl">IFSC code</label><input class="fi" placeholder="HDFC0001234" required id="wIfsc"/></div>
        <div class="fg"><label class="fl">Account holder name</label><input class="fi" placeholder="Your name" required id="wAccNm"/></div>
      </div>
      <button type="submit" class="btn bp btn-lg" style="width:100%;justify-content:center;">Request Withdrawal</button>
    </form>
  </div>
</div>

<div class="mo" id="buyCredMod">
  <div class="md">
    <button class="mc" onclick="closeMod('buyCredMod')">✕</button>
    <h2 class="mh">Buy Credits</h2>
    <p class="ms">1 credit = ₹100. Use credits to hire freelancers.</p>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:14px;">
      <div class="smc" style="cursor:pointer;border:2px solid var(--bd);" onclick="selCreds(10,this)"><div class="smn">10 cr</div><div class="sml">₹1,050</div></div>
      <div class="smc" style="cursor:pointer;border:2px solid var(--bd);" onclick="selCreds(25,this)"><div class="smn">25 cr</div><div class="sml">₹2,625</div></div>
      <div class="smc" style="cursor:pointer;border:2px solid var(--violet);" onclick="selCreds(50,this)"><div class="smn">50 cr</div><div class="sml">₹5,250</div><div style="font-size:.58rem;color:var(--violet);font-weight:700;">POPULAR</div></div>
      <div class="smc" style="cursor:pointer;border:2px solid var(--bd);" onclick="selCreds(100,this)"><div class="smn">100 cr</div><div class="sml">₹10,500</div></div>
    </div>
    <input class="fi" type="number" min="1" placeholder="Custom amount" id="customCreds" style="margin-bottom:11px;" oninput="document.getElementById('credTotal').textContent='₹'+(parseInt(this.value||0)*105).toLocaleString('en-IN')"/>
    <div style="font-size:.82rem;font-weight:600;margin-bottom:12px;">Total: <span id="credTotal">₹5,250</span></div>
    <button class="btn bp btn-lg" style="width:100%;justify-content:center;" onclick="buyCredits()">Pay & Add Credits</button>
    <p style="font-size:.68rem;color:var(--muted);margin-top:8px;text-align:center;">Secured by Razorpay. Sandbox mode active in dev.</p>
  </div>
</div>

<div class="mo" id="createGigMod">
  <div class="md" style="max-width:500px;">
    <button class="mc" onclick="closeMod('createGigMod')">✕</button>
    <h2 class="mh">Create a Gig</h2>
    <p class="ms">List your skill and start earning.</p>
    <form id="createGigF">
      <div class="fg"><label class="fl">Gig title (I will...)</label><input class="fi" placeholder="I will design a professional logo with unlimited revisions" required id="gTitle" maxlength="120"/></div>
      <div class="fg"><label class="fl">Category</label><select class="fi" id="gCat"><option>Design & Creative</option><option>Development</option><option>Writing & Content</option><option>Digital Marketing</option><option>Video & Animation</option><option>Business</option><option>Music & Audio</option></select></div>
      <div class="fg"><label class="fl">Description (min 20 chars)</label><textarea class="fi" rows="3" placeholder="Describe your service in detail..." required id="gDesc" minlength="20"></textarea></div>
      <div style="font-family:'Syne',sans-serif;font-weight:600;font-size:.82rem;margin-bottom:8px;">Pricing Package</div>
      <div class="fr2">
        <div class="fg"><label class="fl">Price (credits)</label><input class="fi" type="number" min="1" placeholder="15" required id="gPrice"/></div>
        <div class="fg"><label class="fl">Delivery (days)</label><input class="fi" type="number" min="1" max="90" placeholder="3" required id="gDays"/></div>
      </div>
      <div class="fr2">
        <div class="fg"><label class="fl">Revisions</label><input class="fi" type="number" min="0" placeholder="3" id="gRevisions" value="3"/></div>
        <div class="fg"><label class="fl">Package</label><select class="fi" id="gPkgType"><option value="basic">Basic</option><option value="standard">Standard</option><option value="premium">Premium</option></select></div>
      </div>
      <div class="fg"><label class="fl">Package description</label><input class="fi" placeholder="1 concept, 3 revisions, PNG + SVG files" required id="gPkgDesc"/></div>
      <button type="submit" class="btn bp btn-lg" style="width:100%;justify-content:center;">Publish Gig</button>
    </form>
  </div>
</div>

<div class="mo" id="serviceModal"><div class="md" style="max-width:540px;"></div></div>

<div class="toast" id="toast"></div>

<script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
<script>
// ══════════════════════════════════════════════
//  CORE UTILITIES
// ══════════════════════════════════════════════
const API = '/api';
const gT  = () => localStorage.getItem('se_token');
const gU  = () => JSON.parse(localStorage.getItem('se_user') || 'null');
const sU  = u => localStorage.setItem('se_user', JSON.stringify(u));

// Redirect if not logged in
if (!gU()) window.location.href = 'index.html';

const api = async (ep, o = {}) => {
  try {
    const r = await fetch(API + ep, {
      ...o,
      headers: {
        'Content-Type': 'application/json',
        ...(gT() && { Authorization: 'Bearer ' + gT() }),
        ...(o.headers || {})
      }
    });
    const data = await r.json();
    // Handle token expiry
    if (r.status === 401 && ep !== '/auth/login') {
      localStorage.clear();
      window.location.href = 'index.html';
      return { success: false };
    }
    return data;
  } catch (e) {
    return { success: false, message: 'Network error' };
  }
};

// Toast (bottom right, subtle)
function showToast(m, t = 'info') {
  const el = document.getElementById('toast');
  el.textContent = m;
  el.style.background = t === 'ok' ? '#1A7A5E' : t === 'err' ? '#C0392B' : '#1C1C2E';
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), 3500);
}

// ══════════════════════════════════════════════
//  NOTIFICATION BANNER (top of page, real-time)
// ══════════════════════════════════════════════
function showNotifBanner(title, msg, type = 'info', linkUrl = null) {
  const banner = document.getElementById('notifBanner');
  const item = document.createElement('div');
  item.className = `nb-item ${type}`;

  const icon = type === 'ok' ? '✅' : type === 'err' ? '❌' : '🔔';
  item.innerHTML = `
    <span class="nb-icon">${icon}</span>
    <div class="nb-content">
      <div class="nb-title">${title}</div>
      ${msg ? `<div class="nb-msg">${msg}</div>` : ''}
    </div>
    <button class="nb-close" onclick="this.closest('.nb-item').remove()">×</button>
  `;

  if (linkUrl) {
    item.addEventListener('click', (e) => {
      if (e.target.classList.contains('nb-close')) return;
      item.remove();
      // Navigate to correct page
      const hash = linkUrl.includes('#') ? linkUrl.split('#')[1] : null;
      if (hash) showPage(hash);
    });
  }

  banner.appendChild(item);
  requestAnimationFrame(() => item.classList.add('show'));

  // Auto-dismiss after 5 seconds
  setTimeout(() => {
    item.classList.remove('show');
    setTimeout(() => item.remove(), 400);
  }, 5000);
}

// ══════════════════════════════════════════════
//  SOCKET.IO — REAL-TIME
// ══════════════════════════════════════════════
let socket = null;
let activeCovId = null;

function connectSocket() {
  if (!gT()) return;

  socket = io({ auth: { token: gT() } });

  socket.on('connect', () => {
    console.log('🔌 Socket connected');
  });

  socket.on('connect_error', (err) => {
    console.warn('Socket error:', err.message);
  });

  // ── REAL-TIME NOTIFICATION BANNER ──
  socket.on('notification:new', (notif) => {
    showNotifBanner(notif.title, notif.message, 'info', notif.linkUrl);
    // Update dot
    document.getElementById('notifDot').style.display = 'block';
    // Update inbox badge if it's a message
    if (notif.type === 'NEW_MESSAGE') {
      const badge = document.getElementById('inboxBadge');
      const current = parseInt(badge.textContent || '0');
      badge.textContent = current + 1;
      badge.style.display = 'inline';
      // If inbox is open, refresh it
      if (document.getElementById('ps-inbox').classList.contains('active')) {
        loadInbox();
      }
    }
    // Update pending match badge
    if (notif.type === 'MATCH_REQUEST') {
      const badge = document.getElementById('pendingMatchBadge');
      const current = parseInt(badge.textContent || '0');
      badge.textContent = current + 1;
      badge.style.display = 'inline';
    }
  });

  // Update unread count from server
  socket.on('notification:count', ({ count }) => {
    const dot = document.getElementById('notifDot');
    dot.style.display = count > 0 ? 'block' : 'none';
  });

  // Real-time new message in chat
  socket.on('message:new', (msg) => {
    if (activeCovId && msg.conversationId === activeCovId) {
      appendMessage(msg);
    }
  });

  // Match accepted - show banner and redirect to inbox
  socket.on('match:accepted', ({ acceptedBy }) => {
    showNotifBanner('🎉 Match accepted!', `${acceptedBy} accepted your request. Go to Inbox to chat!`, 'ok', '/dashboard.html#inbox');
  });

  // Typing indicators
  socket.on('message:typing', ({ firstName, conversationId }) => {
    if (conversationId === activeCovId) {
      document.getElementById('chatHeader').innerHTML = `
        <div style="display:flex;align-items:center;gap:9px;">
          <span>${firstName}</span>
          <span style="font-size:.72rem;color:var(--muted);">typing...</span>
        </div>`;
    }
  });

  socket.on('message:stop-typing', ({ conversationId }) => {
    // Restore header (will be re-rendered on next message)
  });
}

connectSocket();

// ══════════════════════════════════════════════
//  MODAL HELPERS
// ══════════════════════════════════════════════
function openMod(id) {
  document.getElementById(id)?.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeMod(id) {
  document.getElementById(id)?.classList.remove('open');
  document.body.style.overflow = '';
}

document.querySelectorAll('.mo').forEach(o => {
  o.addEventListener('click', e => { if (e.target === o) closeMod(o.id); });
});
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') document.querySelectorAll('.mo.open').forEach(m => closeMod(m.id));
});

// ══════════════════════════════════════════════
//  PAGE NAVIGATION
// ══════════════════════════════════════════════
const titles = {
  overview: 'Dashboard', inbox: 'Inbox', 'my-exchanges': 'My Exchanges',
  'browse-barter': 'Browse Matches', 'post-exchange': 'Post Exchange',
  'my-gigs': 'My Gigs', 'my-orders': 'Orders', 'browse-gigs': 'Browse Gigs',
  wallet: 'Wallet', plans: 'Upgrade Plan', invest: 'MicroEquity', profile: 'My Profile'
};

function showPage(n) {
  document.querySelectorAll('.ps').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.ni[data-p]').forEach(b => b.classList.remove('active'));
  document.getElementById('ps-' + n)?.classList.add('active');
  document.querySelector(`.ni[data-p="${n}"]`)?.classList.add('active');
  document.getElementById('topTitle').textContent = titles[n] || n;
  document.getElementById('sb').classList.remove('open');
  document.getElementById('sbOv').classList.remove('open');
  // Close notification drawer
  document.getElementById('notifDrawer').classList.remove('open');
  loadPage(n);
}

document.querySelectorAll('.ni[data-p]').forEach(b => {
  b.addEventListener('click', () => showPage(b.dataset.p));
});

// Mobile sidebar
document.getElementById('mobT').addEventListener('click', () => {
  document.getElementById('sb').classList.toggle('open');
  document.getElementById('sbOv').classList.toggle('open');
});
document.getElementById('sbOv').addEventListener('click', () => {
  document.getElementById('sb').classList.remove('open');
  document.getElementById('sbOv').classList.remove('open');
});

// Logout
document.getElementById('logoutBtn').addEventListener('click', () => {
  api('/auth/logout', { method: 'POST', body: JSON.stringify({ refreshToken: localStorage.getItem('se_refresh') }) });
  localStorage.clear();
  window.location.href = 'index.html';
});

// ══════════════════════════════════════════════
//  NOTIFICATION DRAWER
// ══════════════════════════════════════════════
document.getElementById('notifBtn').addEventListener('click', (e) => {
  e.stopPropagation();
  const drawer = document.getElementById('notifDrawer');
  drawer.classList.toggle('open');
  if (drawer.classList.contains('open')) loadNotifDrawer();
});

document.addEventListener('click', (e) => {
  const drawer = document.getElementById('notifDrawer');
  const btn = document.getElementById('notifBtn');
  if (!drawer.contains(e.target) && !btn.contains(e.target)) {
    drawer.classList.remove('open');
  }
});

async function loadNotifDrawer() {
  const d = await api('/users/me/notifications?limit=20');
  if (!d.success) return;
  const ns = d.data.notifications || [];
  const body = document.getElementById('notifDrawerBody');

  // Update dot
  const dot = document.getElementById('notifDot');
  dot.style.display = d.data.unreadCount > 0 ? 'block' : 'none';

  if (!ns.length) {
    body.innerHTML = '<div class="empty"><div class="empty-icon">🔔</div><div class="empty-sub">No notifications yet</div></div>';
    return;
  }

  body.innerHTML = ns.map(n => `
    <div class="notif-item ${!n.isRead ? 'unread' : ''}" onclick="handleNotifClick('${n.id}','${n.linkUrl||''}')">
      <div class="notif-item-title">${n.title}</div>
      <div class="notif-item-msg">${n.message}</div>
      <div class="notif-item-time">${timeAgo(n.createdAt)}</div>
    </div>
  `).join('');
}

async function handleNotifClick(id, linkUrl) {
  // Mark as read
  await api(`/users/me/notifications/${id}/read`, { method: 'PUT' });
  document.getElementById('notifDrawer').classList.remove('open');
  if (linkUrl) {
    const hash = linkUrl.includes('#') ? linkUrl.split('#')[1] : null;
    if (hash) showPage(hash);
    else if (linkUrl.startsWith('/')) window.location.href = linkUrl;
  }
  loadNotifDrawer();
}

async function markAllNotifRead() {
  await api('/users/me/notifications/all/read', { method: 'PUT' });
  document.getElementById('notifDot').style.display = 'none';
  loadNotifDrawer();
  showToast('All notifications marked as read', 'ok');
}

function timeAgo(date) {
  const d = new Date(date);
  const diff = Math.floor((Date.now() - d) / 1000);
  if (diff < 60) return 'just now';
  if (diff < 3600) return Math.floor(diff / 60) + 'm ago';
  if (diff < 86400) return Math.floor(diff / 3600) + 'h ago';
  return Math.floor(diff / 86400) + 'd ago';
}

// ══════════════════════════════════════════════
//  POPULATE USER INFO
// ══════════════════════════════════════════════
function popUser(u) {
  const ini = ((u.firstName || '?')[0] + ((u.lastName || '')[0] || '')).toUpperCase();
  document.getElementById('sbAv').textContent = ini;
  document.getElementById('sbName').textContent = u.firstName + ' ' + (u.lastName || '');
  document.getElementById('sbEmail').textContent = u.email;
  const h = new Date().getHours();
  document.getElementById('greet').textContent = (h < 12 ? 'Good morning' : h < 17 ? 'Good afternoon' : 'Good evening') + ', ' + u.firstName + '!';
  document.getElementById('pAvBig').textContent = ini;
  document.getElementById('pName').textContent = u.firstName + ' ' + (u.lastName || '');
  document.getElementById('pCityB').textContent = u.city || 'India';
  document.getElementById('pRep').textContent = u.reputationScore || 0;
  ['pFirst', 'pLast', 'pEmail', 'pCity', 'pBio'].forEach(id => {
    const el = document.getElementById(id);
    if (!el) return;
    if (id === 'pFirst') el.value = u.firstName || '';
    else if (id === 'pLast') el.value = u.lastName || '';
    else if (id === 'pEmail') el.value = u.email || '';
    else if (id === 'pCity') el.value = u.city || '';
    else if (id === 'pBio') el.value = u.bio || '';
  });
  if (u.skillsOffered?.length) renderSkills(u.skillsOffered, 'offered');
  if (u.skillsNeeded?.length) renderSkills(u.skillsNeeded, 'needed');
}

popUser(gU());

// ══════════════════════════════════════════════
//  OVERVIEW PAGE
// ══════════════════════════════════════════════
async function loadOverview() {
  // Load in parallel — much faster!
  const [me, wal, mat, svcs] = await Promise.all([
    api('/auth/me'),
    api('/users/me/wallet'),
    api('/barter/matches'),
    api('/services/mine'),
  ]);

  if (me.success) {
    const u = me.data.user;
    sU({ ...gU(), ...u });
    popUser({ ...gU(), ...u });
    document.getElementById('stRp').textContent = u.reputationScore || 0;
    document.getElementById('pExCnt').textContent = u._count?.barterRequests || 0;
    document.getElementById('pOrdCnt').textContent = (u._count?.ordersAsBuyer || 0) + (u._count?.ordersAsSeller || 0);
  }

  if (wal.success) {
    const w = wal.data.wallet;
    const b = Math.floor(w?.balance || 0);
    const ea = Math.floor(w?.totalEarned || 0);
    document.getElementById('stCr').textContent = b;
    document.getElementById('stCrN').textContent = '= ₹' + (b * 100).toLocaleString('en-IN');
    document.getElementById('stEa').textContent = '₹' + (ea * 100).toLocaleString('en-IN');
    ['wBal', 'wBal2'].forEach(id => { const el = document.getElementById(id); if (el) el.textContent = b + ' cr'; });
    ['wSub', 'wSub2'].forEach(id => { const el = document.getElementById(id); if (el) el.textContent = '= ₹' + (b * 100 * 0.95).toLocaleString('en-IN') + ' withdrawable'; });
    renderTxns(wal.data.recentTransactions || [], 'txnL');
    renderTxns(wal.data.recentTransactions || [], 'txnFull');
  }

  if (mat.success) {
    const ms = mat.data.matches || [];
    const active = ms.filter(m => ['ACCEPTED', 'IN_PROGRESS'].includes(m.status)).length;
    document.getElementById('stEx').textContent = active;
    renderMatchSummary(ms);

    // Check for pending match requests (to me)
    const u = gU();
    const pending = ms.filter(m => m.status === 'PENDING' && m.user2Id === u.id);
    if (pending.length > 0) {
      const badge = document.getElementById('pendingMatchBadge');
      badge.textContent = pending.length;
      badge.style.display = 'inline';
    }
  }

  if (svcs.success) {
    renderGigTable(svcs.data.services || []);
    renderGigCards(svcs.data.services || [], 'myGigGrid');
  }

  // Check notification count
  const nc = await api('/users/me/notifications?limit=1');
  if (nc.success && nc.data.unreadCount > 0) {
    document.getElementById('notifDot').style.display = 'block';
  }
}

function renderTxns(txns, cId) {
  const c = document.getElementById(cId);
  if (!c) return;
  const cols = {
    SERVICE_EARNING: 'var(--okl)', CREDIT_PURCHASE: 'var(--vl)',
    CREDIT_WITHDRAWAL: 'var(--errl)', REFUND: 'var(--gl)', SERVICE_PAYMENT: 'var(--errl)'
  };
  c.innerHTML = txns.length ? txns.map(t => {
    const isIn = ['SERVICE_EARNING', 'REFUND', 'CREDIT_PURCHASE'].includes(t.type);
    return `<div class="ti">
      <div class="tic" style="background:${cols[t.type] || 'var(--bg2)'};">${isIn ? '↑' : '↓'}</div>
      <div><div class="tit">${t.description || t.type}</div><div class="tis">${new Date(t.createdAt).toLocaleDateString('en-IN')}</div></div>
      <div class="tam ${isIn ? 'ai' : 'ao'}">${isIn ? '+' : '-'}${t.creditsAmount || 0} cr</div>
    </div>`;
  }).join('') : '<div class="empty"><div class="empty-icon">💳</div><div class="empty-sub">No transactions yet</div></div>';
}

function renderMatchSummary(ms) {
  const u = gU();
  const c = document.getElementById('matchL');
  if (!c) return;
  c.innerHTML = ms.slice(0, 4).map(m => {
    const o = m.user1Id === u.id ? m.user2 : m.user1;
    const r1 = m.user1Id === u.id ? m.request1 : m.request2;
    const r2 = m.user1Id === u.id ? m.request2 : m.request1;
    const ini = ((o?.firstName || '?')[0] + (o?.lastName || '')[0] || '').toUpperCase();
    const pc = m.status === 'COMPLETED' ? 'pd' : m.status === 'PENDING' ? 'pp' : 'pa';
    return `<div class="ei">
      <div class="av" style="width:24px;height:24px;font-size:8px;">${ini}</div>
      <div style="flex:1;min-width:0;">
        <div class="esk">${r1?.skillOffered || '—'} ⇄ ${r2?.skillOffered || '—'}</div>
        <div class="ewh">${o?.firstName || '?'} ${o?.lastName || ''}</div>
      </div>
      <span class="pill ${pc}">${m.status}</span>
    </div>`;
  }).join('') || '<div class="empty"><div class="empty-icon">🤝</div><div class="empty-title">No exchanges yet</div><button class="btn bp btn-sm" style="margin-top:8px;" onclick="showPage(\'post-exchange\')">Post first exchange</button></div>';
}

// ══════════════════════════════════════════════
//  BARTER PAGES
// ══════════════════════════════════════════════
function renderBarterCards(reqs, c) {
  const u = gU();
  if (!reqs.length) {
    c.innerHTML = '<div class="empty" style="grid-column:1/-1;"><div class="empty-icon">🔍</div><div class="empty-title">No exchanges found</div><div class="empty-sub">Be the first to post!</div></div>';
    return;
  }
  c.innerHTML = reqs.map(r => {
    const ini = ((r.user?.firstName || '?')[0] + (r.user?.lastName || '')[0] || '').toUpperCase();
    const isOwn = r.userId === u?.id;
    return `<div class="bc" onclick="openBarterDet('${r.id}')">
      <div class="bu">
        <div class="av" style="width:28px;height:28px;font-size:9px;">${ini}</div>
        <div>
          <div class="bn">${r.user?.firstName || '?'} ${r.user?.lastName || ''}</div>
          <div class="blo">${r.city || 'India'} · Rep ${r.user?.reputationScore || 0}</div>
        </div>
        <span class="pill pa" style="margin-left:auto;font-size:.6rem;">Active</span>
      </div>
      <div class="bex">
        <div><div class="bsl">I need</div><div class="bsk">${r.skillNeeded}</div></div>
        <div class="bct"><svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg></div>
        <div><div class="bsl">I offer</div><div class="bsk">${r.skillOffered}</div></div>
      </div>
      ${r.description ? `<div style="font-size:.72rem;color:var(--sec);line-height:1.5;margin-bottom:8px;">${r.description.slice(0, 90)}${r.description.length > 90 ? '...' : ''}</div>` : ''}
      <div class="bf">
        <span class="bti">${r.timeline} · ${r.isRemote ? 'Remote' : 'Local'}</span>
        ${isOwn
          ? `<span class="pill pa">Your post</span>`
          : `<button class="btn bp btn-xs" onclick="event.stopPropagation();sendMatch('${r.id}')">Match me</button>`
        }
      </div>
    </div>`;
  }).join('');
}

async function loadBarterPage(q = '') {
  const c = document.getElementById('brBarGrid');
  if (!c) return;
  c.innerHTML = '<div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Loading...</div></div>';
  const d = await api('/barter/requests?limit=18' + (q ? '&q=' + encodeURIComponent(q) : ''));
  if (!d.success) { c.innerHTML = '<div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Failed to load. Please refresh.</div></div>'; return; }
  renderBarterCards(d.data.requests || [], c);
}

async function loadMyExchanges() {
  const u = gU();
  const c = document.getElementById('myExGrid');

  // Load both in parallel
  const [myReqs, myMatches] = await Promise.all([
    api('/barter/requests/mine'),
    api('/barter/matches'),
  ]);

  // Pending match requests (action needed from ME)
  if (myMatches.success) {
    const pending = myMatches.data.matches.filter(m => m.status === 'PENDING' && m.user2Id === u.id);
    const section = document.getElementById('pendingMatchesSection');
    const list = document.getElementById('pendingMatchesList');

    if (pending.length > 0) {
      section.style.display = 'block';
      const badge = document.getElementById('pendingMatchBadge');
      badge.textContent = pending.length;
      badge.style.display = 'inline';

      list.innerHTML = pending.map(m => `
        <div class="match-req-card">
          <div class="match-req-badge">⚡ Match request — action needed</div>
          <div class="bu">
            <div class="av" style="width:28px;height:28px;font-size:9px;">${((m.user1?.firstName || '?')[0]).toUpperCase()}</div>
            <div>
              <div class="bn">${m.user1?.firstName || '?'} ${m.user1?.lastName || ''}</div>
              <div class="blo">wants to exchange with you</div>
            </div>
          </div>
          <div class="bex">
            <div><div class="bsl">They offer</div><div class="bsk">${m.request1?.skillOffered || '—'}</div></div>
            <div class="bct">⇄</div>
            <div><div class="bsl">They need</div><div class="bsk">${m.request1?.skillNeeded || '—'}</div></div>
          </div>
          ${m.request1?.description ? `<div style="font-size:.73rem;color:var(--sec);margin-bottom:8px;">${m.request1.description.slice(0, 100)}</div>` : ''}
          <div style="display:flex;gap:7px;margin-top:8px;">
            <button class="btn bp btn-sm" style="flex:1;justify-content:center;" onclick="respondMatch('${m.id}','accept')">✓ Accept & Start Chatting</button>
            <button class="btn bs btn-sm" onclick="respondMatch('${m.id}','reject')">✗ Decline</button>
          </div>
        </div>
      `).join('');
    } else {
      section.style.display = 'none';
    }
  }

  // My own exchange requests
  if (!myReqs.success) {
    c.innerHTML = '<div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Failed to load</div></div>';
    return;
  }
  renderBarterCards(myReqs.data.requests || [], c);
}

async function openBarterDet(id) {
  const d = await api('/barter/requests/' + id);
  if (!d.success) { showToast('Could not load', 'err'); return; }
  const r = d.data.request;
  const u = gU();
  const isOwn = r.userId === u?.id;
  const ini = ((r.user?.firstName || '?')[0] + (r.user?.lastName || '')[0] || '').toUpperCase();

  const div = document.createElement('div');
  div.className = 'mo open';
  div.innerHTML = `<div class="md" style="max-width:480px;">
    <button class="mc" onclick="this.closest('.mo').remove();document.body.style.overflow='';">✕</button>
    <div style="display:flex;gap:9px;align-items:center;margin-bottom:14px;">
      <div class="av" style="width:32px;height:32px;font-size:11px;">${ini}</div>
      <div>
        <div style="font-weight:600;font-size:.86rem;">${r.user?.firstName || '?'} ${r.user?.lastName || ''}</div>
        <div style="font-size:.7rem;color:var(--muted);">${r.city || 'India'} · Rep ${r.user?.reputationScore || 0}</div>
      </div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto 1fr;gap:9px;align-items:center;background:var(--bg);border-radius:var(--rm);padding:13px;margin-bottom:12px;">
      <div><div style="font-size:.6rem;text-transform:uppercase;font-weight:700;color:var(--muted);margin-bottom:2px;">Needs</div><div style="font-size:.95rem;font-weight:700;">${r.skillNeeded}</div></div>
      <div style="width:26px;height:26px;border-radius:50%;background:var(--vl);color:var(--violet);display:flex;align-items:center;justify-content:center;">⇅</div>
      <div><div style="font-size:.6rem;text-transform:uppercase;font-weight:700;color:var(--muted);margin-bottom:2px;">Offers</div><div style="font-size:.95rem;font-weight:700;">${r.skillOffered}</div></div>
    </div>
    ${r.description ? `<p style="font-size:.8rem;color:var(--sec);line-height:1.65;margin-bottom:12px;">${r.description}</p>` : ''}
    <div style="display:flex;gap:14px;margin-bottom:14px;">
      <div><div style="font-size:.65rem;color:var(--muted);">Timeline</div><div style="font-size:.82rem;font-weight:600;">${r.timeline}</div></div>
      <div><div style="font-size:.65rem;color:var(--muted);">Location</div><div style="font-size:.82rem;font-weight:600;">${r.isRemote ? 'Remote' : 'Local'}</div></div>
    </div>
    ${isOwn
      ? `<div style="background:var(--gl);border-radius:var(--r);padding:10px;font-size:.78rem;color:var(--gold);text-align:center;font-weight:600;">This is your own post</div>`
      : `<div style="display:flex;gap:8px;">
          <button class="btn bp btn-lg" style="flex:1;justify-content:center;" onclick="this.closest('.mo').remove();document.body.style.overflow='';sendMatch('${r.id}')">Send match request</button>
          <button class="btn bs" onclick="this.closest('.mo').remove();document.body.style.overflow='';">Close</button>
        </div>`
    }
  </div>`;

  div.addEventListener('click', e => { if (e.target === div) { div.remove(); document.body.style.overflow = ''; } });
  document.body.appendChild(div);
  document.body.style.overflow = 'hidden';
}

async function sendMatch(id) {
  if (!gT()) { showToast('Sign in first', 'err'); return; }
  const d = await api('/barter/matches', { method: 'POST', body: JSON.stringify({ targetRequestId: id }) });
  showToast(
    d.success ? '✅ Match request sent! They will be notified.' : d.message || 'Could not send request',
    d.success ? 'ok' : 'err'
  );
}

async function respondMatch(matchId, action) {
  const d = await api('/barter/matches/' + matchId + '/respond', {
    method: 'PUT', body: JSON.stringify({ action })
  });

  showToast(
    d.success
      ? (action === 'accept' ? '✅ Match accepted! Go to Inbox to chat.' : 'Match declined.')
      : d.message || 'Failed',
    d.success ? 'ok' : 'err'
  );

  if (d.success && action === 'accept') {
    showNotifBanner('🎉 Match accepted!', 'You can now chat in your Inbox', 'ok', '/dashboard.html#inbox');
    setTimeout(() => showPage('inbox'), 2000);
  } else {
    loadMyExchanges();
  }
}

// ══════════════════════════════════════════════
//  INBOX — gated after acceptance
// ══════════════════════════════════════════════
async function loadInbox() {
  const d = await api('/messages/conversations');
  const c = document.getElementById('convList');
  if (!d.success || !d.data.conversations?.length) {
    c.innerHTML = `<div class="empty">
      <div class="empty-icon">💬</div>
      <div class="empty-title">No messages yet</div>
      <div class="empty-sub">Accept a match request to start chatting</div>
    </div>`;
    return;
  }

  const totalUnread = d.data.totalUnread || 0;
  const badge = document.getElementById('inboxBadge');
  badge.textContent = totalUnread;
  badge.style.display = totalUnread > 0 ? 'inline' : 'none';

  const u = gU();
  c.innerHTML = d.data.conversations.map(conv => {
    const other = conv.user1Id === u.id ? conv.user2 : conv.user1;
    const ini = ((other?.firstName || '?')[0]).toUpperCase();
    const last = conv.messages?.[0];
    const unread = conv.unreadCount > 0;
    return `<div onclick="openConv('${conv.id}','${(other?.firstName || '?') + ' ' + (other?.lastName || '')}','${ini}')"
      style="display:flex;gap:10px;align-items:center;padding:13px 16px;cursor:pointer;border-bottom:1px solid var(--bd);transition:background .15s;${activeCovId === conv.id ? 'background:var(--vl);' : ''}">
      <div class="av" style="width:34px;height:34px;font-size:12px;flex-shrink:0;${unread ? 'background:var(--violet);color:white;' : ''}">${ini}</div>
      <div style="flex:1;min-width:0;">
        <div style="font-weight:${unread ? '700' : '500'};font-size:.82rem;color:var(--ink);">${other?.firstName || '?'} ${other?.lastName || ''}</div>
        <div style="font-size:.7rem;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${last?.messageText || 'Start conversation'}</div>
      </div>
      ${unread ? `<div style="width:8px;height:8px;border-radius:50%;background:var(--violet);flex-shrink:0;"></div>` : ''}
    </div>`;
  }).join('');
}

async function openConv(convId, name, ini) {
  activeCovId = convId;

  // Join socket room
  if (socket) socket.emit('conversation:join', { conversationId: convId });

  document.getElementById('chatHeader').innerHTML = `
    <div style="display:flex;align-items:center;gap:9px;">
      <div class="av" style="width:28px;height:28px;font-size:10px;">${ini}</div>
      <span>${name.trim()}</span>
    </div>`;
  document.getElementById('chatInput').style.display = 'block';
  document.getElementById('msgInput').focus();

  loadInbox(); // Refresh list to show selected

  const d = await api('/messages/conversations/' + convId + '/messages');
  const u = gU();
  const msgDiv = document.getElementById('chatMessages');

  if (!d.success) {
    msgDiv.innerHTML = '<div class="empty"><div class="empty-sub">Failed to load messages</div></div>';
    return;
  }

  const msgs = d.data.messages || [];
  msgDiv.innerHTML = msgs.length
    ? msgs.map(m => renderMsg(m, u.id)).join('')
    : '<div class="empty"><div class="empty-sub">No messages yet. Say hello! 👋</div></div>';

  msgDiv.scrollTop = msgDiv.scrollHeight;

  // Mark as read
  api('/messages/conversations/' + convId + '/read', { method: 'PUT' }).catch(() => {});
  if (socket) socket.emit('message:read', { conversationId: convId });
}

function renderMsg(m, myId) {
  const mine = m.senderId === myId;
  return `<div style="display:flex;justify-content:${mine ? 'flex-end' : 'flex-start'};">
    <div style="max-width:70%;padding:9px 13px;border-radius:${mine ? '14px 14px 4px 14px' : '14px 14px 14px 4px'};background:${mine ? 'var(--violet)' : 'var(--bg2)'};color:${mine ? 'white' : 'var(--ink)'};font-size:.82rem;line-height:1.5;">
      ${m.messageText}
      <div style="font-size:.62rem;opacity:.6;margin-top:3px;text-align:right;">${new Date(m.createdAt).toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' })}</div>
    </div>
  </div>`;
}

function appendMessage(m) {
  const u = gU();
  const msgDiv = document.getElementById('chatMessages');
  // Remove empty state
  const empty = msgDiv.querySelector('.empty');
  if (empty) empty.remove();
  msgDiv.insertAdjacentHTML('beforeend', renderMsg(m, u.id));
  msgDiv.scrollTop = msgDiv.scrollHeight;
}

let typingTimer = null;
async function sendMsg() {
  const inp = document.getElementById('msgInput');
  const text = inp.value.trim();
  if (!text || !activeCovId) return;
  inp.value = '';

  if (socket && socket.connected) {
    // Prefer socket for real-time
    socket.emit('message:send', { conversationId: activeCovId, messageText: text });
  } else {
    // Fallback to REST
    const d = await api('/messages/conversations/' + activeCovId + '/messages', {
      method: 'POST', body: JSON.stringify({ messageText: text })
    });
    if (d.success) appendMessage(d.data.message);
    else showToast('Failed to send message', 'err');
  }
}

// ══════════════════════════════════════════════
//  GIGS
// ══════════════════════════════════════════════
function getDefImg(cat) {
  const m = {
    'Design & Creative': 'https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400&q=60',
    'Development': 'https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=400&q=60',
    'Writing & Content': 'https://images.unsplash.com/photo-1455390582262-044cdead277a?w=400&q=60',
    'Digital Marketing': 'https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?w=400&q=60',
    'Video & Animation': 'https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?w=400&q=60',
  };
  return m[cat] || 'https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=400&q=60';
}

function renderGigTable(svcs) {
  document.getElementById('gigTb').innerHTML = svcs.length
    ? svcs.map(s => `<tr>
        <td class="tdt" style="max-width:180px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${s.title}</td>
        <td>${s.category}</td>
        <td>${s.packages?.[0] ? '₹' + (s.packages[0].priceCredits * 100) : '—'}</td>
        <td>${s.orderCount || 0}</td>
        <td style="color:#F59E0B;font-weight:600;">${s.ratingAvg?.toFixed(1) || '—'}</td>
        <td><span class="pill ${s.status === 'ACTIVE' ? 'pa' : 'pp'}">${s.status}</span></td>
        <td><button class="btn bg2 btn-xs" onclick="showToast('Edit gig — coming soon')">Edit</button></td>
      </tr>`).join('')
    : '<tr><td colspan="7" style="text-align:center;padding:14px;color:var(--muted);">No gigs — <button onclick="openMod(\'createGigMod\')" style="background:none;border:none;color:var(--violet);cursor:pointer;font-weight:600;">create one!</button></td></tr>';
}

function renderGigCards(svcs, cId) {
  const c = document.getElementById(cId);
  if (!c) return;
  if (!svcs.length) {
    c.innerHTML = `<div class="empty" style="grid-column:1/-1;">
      <div class="empty-icon">🎨</div>
      <div class="empty-title">No gigs yet</div>
      <div class="empty-sub">Create your first gig to start earning</div>
      <button class="btn bp" style="margin-top:10px;" onclick="openMod('createGigMod')">Create gig</button>
    </div>`;
    return;
  }
  const u = gU();
  c.innerHTML = svcs.map(s => {
    const ini = ((s.seller?.firstName || u?.firstName || '?')[0]).toUpperCase();
    const img = s.images?.[0] || getDefImg(s.category);
    const price = s.packages?.[0]?.priceCredits || 0;
    return `<div class="gig-card" onclick="openGigModal('${s.id}')">
      <div class="gig-img"><img src="${img}" alt="" loading="lazy"/></div>
      <div class="gig-body">
        <div class="gig-seller">
          <div class="av" style="width:16px;height:16px;font-size:6px;">${ini}</div>
          <span class="gig-sn">${s.seller?.firstName || u?.firstName || '?'} ${s.seller?.lastName || u?.lastName || ''}</span>
        </div>
        <div class="gig-title">${s.title}</div>
        <div class="gig-footer">
          <div class="gig-rating">
            <svg width="9" height="9" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
            ${s.ratingAvg?.toFixed(1) || 'New'} <span style="color:var(--muted);font-weight:400;">(${s.reviewCount || 0})</span>
          </div>
          <div class="gig-price">₹${(price * 100).toLocaleString('en-IN')}</div>
        </div>
      </div>
    </div>`;
  }).join('');
}

async function openGigModal(id) {
  const d = await api('/services/' + id);
  if (!d.success) { showToast('Failed to load gig', 'err'); return; }
  const s = d.data.service;
  const u = gU();
  const img = s.images?.[0] || getDefImg(s.category);
  const ini = ((s.seller?.firstName || '?')[0]).toUpperCase();

  const pkgs = s.packages.map(p => `
    <div style="background:var(--bg);border-radius:var(--rm);padding:12px;border:2px solid var(--bd);cursor:pointer;margin-bottom:7px;" onclick="selPkg('${p.id}',${p.priceCredits},this)">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:3px;">
        <span style="font-weight:600;font-size:.82rem;text-transform:capitalize;">${p.packageType}</span>
        <span style="font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;color:var(--violet);">₹${(p.priceCredits * 100).toLocaleString('en-IN')}</span>
      </div>
      <div style="font-size:.74rem;color:var(--sec);">${p.description}</div>
      <div style="display:flex;gap:10px;margin-top:4px;font-size:.67rem;color:var(--muted);">
        <span>⏱ ${p.deliveryDays} days</span>
        <span>🔄 ${p.revisions === 999 ? 'Unlimited' : p.revisions} revisions</span>
      </div>
    </div>`).join('');

  document.querySelector('#serviceModal .md').innerHTML = `
    <button class="mc" onclick="closeMod('serviceModal')">✕</button>
    <img src="${img}" alt="" style="width:100%;height:170px;object-fit:cover;border-radius:var(--rm);margin-bottom:13px;"/>
    <div style="display:flex;gap:8px;align-items:center;margin-bottom:10px;">
      <div class="av" style="width:28px;height:28px;font-size:9px;">${ini}</div>
      <div>
        <div style="font-weight:600;font-size:.84rem;">${s.seller?.firstName || '?'} ${s.seller?.lastName || ''}</div>
        <div style="font-size:.68rem;color:var(--muted);">${s.seller?.city || 'India'} · Rep ${s.seller?.reputationScore || 0}</div>
      </div>
      <div style="margin-left:auto;">
        <span style="color:#F59E0B;font-weight:700;font-size:.82rem;">${s.ratingAvg?.toFixed(1) || 'New'}</span>
        <span style="color:var(--muted);font-size:.7rem;"> (${s.reviewCount || 0})</span>
      </div>
    </div>
    <h3 style="font-size:.9rem;line-height:1.4;margin-bottom:5px;">${s.title}</h3>
    <p style="font-size:.77rem;color:var(--sec);line-height:1.6;margin-bottom:12px;">${s.description?.slice(0, 160) || ''}...</p>
    <div style="margin-bottom:12px;">
      <div style="font-weight:600;font-size:.8rem;margin-bottom:7px;">Select package</div>
      ${pkgs}
    </div>
    <input type="hidden" id="selPkgId" value="${s.packages?.[0]?.id || ''}"/>
    <input type="hidden" id="selPkgPr" value="${s.packages?.[0]?.priceCredits || 0}"/>
    <input type="hidden" id="curSvcId" value="${s.id}"/>
    <div style="margin-bottom:12px;">
      <label style="font-weight:600;font-size:.8rem;display:block;margin-bottom:4px;">Your requirements</label>
      <textarea id="orderReq" class="fi" rows="3" placeholder="Describe what you need specifically..."></textarea>
    </div>
    ${s.sellerId === u?.id
      ? `<div style="background:var(--gl);border-radius:var(--r);padding:10px;font-size:.78rem;color:var(--gold);text-align:center;font-weight:600;">This is your own gig</div>`
      : `<button class="btn bp btn-lg" style="width:100%;justify-content:center;" onclick="placeOrder()">
          Continue — ₹<span id="mdPr">${((s.packages?.[0]?.priceCredits || 0) * 100).toLocaleString('en-IN')}</span>
        </button>`
    }
  `;
  openMod('serviceModal');
}

function selPkg(id, price, el) {
  document.querySelectorAll('#serviceModal .md div[onclick*="selPkg"]').forEach(d => d.style.borderColor = 'var(--bd)');
  el.style.borderColor = 'var(--violet)';
  document.getElementById('selPkgId').value = id;
  document.getElementById('selPkgPr').value = price;
  const p = document.getElementById('mdPr');
  if (p) p.textContent = (price * 100).toLocaleString('en-IN');
}

async function placeOrder() {
  if (!gT()) { closeMod('serviceModal'); showToast('Sign in first', 'err'); return; }
  const sid = document.getElementById('curSvcId')?.value;
  const pid = document.getElementById('selPkgId')?.value;
  const req = document.getElementById('orderReq')?.value;
  if (!pid) { showToast('Select a package', 'err'); return; }

  const btn = document.querySelector('#serviceModal .btn.bp');
  const orig = btn.textContent;
  btn.textContent = 'Placing...';
  btn.disabled = true;

  const d = await api('/orders', { method: 'POST', body: JSON.stringify({ serviceId: sid, packageId: pid, requirements: req }) });
  btn.textContent = orig;
  btn.disabled = false;

  if (d.success) {
    closeMod('serviceModal');
    showNotifBanner('✅ Order placed!', 'Check My Orders to track progress.', 'ok');
    showPage('my-orders');
  } else {
    showToast(d.message || 'Failed — check wallet balance', 'err');
  }
}

// ══════════════════════════════════════════════
//  ORDERS
// ══════════════════════════════════════════════
async function loadOrders(role) {
  document.getElementById('buyTab').className = role === 'buyer' ? 'btn bp btn-sm' : 'btn bs btn-sm';
  document.getElementById('selTab').className = role === 'seller' ? 'btn bp btn-sm' : 'btn bs btn-sm';

  const d = await api('/orders?role=' + role);
  const c = document.getElementById('ordersContainer');

  if (!d.success || !d.data.orders?.length) {
    c.innerHTML = `<div class="empty"><div class="empty-icon">📦</div><div class="empty-title">No ${role} orders yet</div></div>`;
    return;
  }

  c.innerHTML = d.data.orders.map(o => {
    const other = role === 'buyer' ? o.seller : o.buyer;
    const ini = ((other?.firstName || '?')[0] + (other?.lastName || '')[0] || '').toUpperCase();
    const sc = o.status === 'COMPLETED' ? 'pd' : o.status === 'CANCELLED' ? 'perr' : o.status === 'DELIVERED' ? 'pa' : 'pp';

    let actions = '';
    if (role === 'seller' && o.status === 'PENDING') {
      actions = `<button class="btn bp btn-xs" onclick="oAction('${o.id}','accept')">Accept</button>`;
    } else if (role === 'seller' && o.status === 'ACCEPTED') {
      actions = `<button class="btn bp btn-xs" onclick="oAction('${o.id}','deliver')">Mark Delivered</button>`;
    } else if (role === 'buyer' && o.status === 'DELIVERED') {
      actions = `<button class="btn bp btn-xs" onclick="oAction('${o.id}','complete')">Accept & Pay</button> <button class="btn bs btn-xs" onclick="oAction('${o.id}','revision')">Revision</button>`;
    } else if (o.status === 'COMPLETED' && !o.review && role === 'buyer') {
      actions = `<button class="btn bs btn-xs" onclick="reviewOrder('${o.id}')">Leave review</button>`;
    }

    return `<div class="order-card">
      <div class="av" style="width:32px;height:32px;font-size:11px;">${ini}</div>
      <div style="flex:1;min-width:0;">
        <div style="font-weight:600;font-size:.8rem;color:var(--ink);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:260px;">${o.service?.title || 'Service'}</div>
        <div style="font-size:.68rem;color:var(--muted);margin-top:1px;">${role === 'buyer' ? 'Seller' : 'Buyer'}: ${other?.firstName || '?'} ${other?.lastName || ''} · ${o.package?.packageType || ''}</div>
      </div>
      <div style="text-align:right;margin-right:8px;">
        <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:.86rem;color:var(--violet);">${o.priceCredits} cr</div>
        <div style="font-size:.65rem;color:var(--muted);">₹${(o.priceCredits * 100).toLocaleString('en-IN')}</div>
      </div>
      <span class="pill ${sc}">${o.status}</span>
      ${actions ? `<div style="display:flex;gap:5px;flex-wrap:wrap;margin-top:4px;">${actions}</div>` : ''}
    </div>`;
  }).join('');
}

async function oAction(id, action) {
  const d = await api('/orders/' + id + '/' + action, { method: 'PUT', body: JSON.stringify({}) });
  showToast(d.success ? '✅ Done!' : d.message || 'Failed', d.success ? 'ok' : 'err');
  if (d.success) loadOrders(document.getElementById('buyTab').className.includes('bp') ? 'buyer' : 'seller');
}

function reviewOrder(id) {
  const rt = prompt('Rate 1-5 stars:');
  if (!rt || isNaN(rt) || parseInt(rt) < 1 || parseInt(rt) > 5) return;
  const tx = prompt('Review text (optional):');
  api('/orders/' + id + '/review', { method: 'POST', body: JSON.stringify({ rating: parseInt(rt), reviewText: tx || '' }) })
    .then(d => { showToast(d.success ? '✅ Review submitted!' : d.message || 'Failed', d.success ? 'ok' : 'err'); if (d.success) loadOrders('buyer'); });
}

// ══════════════════════════════════════════════
//  BROWSE GIGS
// ══════════════════════════════════════════════
async function loadBrowseGigs(q = '') {
  const c = document.getElementById('brGigGrid');
  if (!c) return;
  c.innerHTML = '<div class="empty" style="grid-column:1/-1;"><div class="empty-sub">Loading...</div></div>';
  const d = await api('/services?limit=12' + (q ? '&q=' + encodeURIComponent(q) : ''));
  if (!d.success) return;
  renderGigCards(d.data.services || [], 'brGigGrid');
}

// ══════════════════════════════════════════════
//  PLANS
// ══════════════════════════════════════════════
async function loadPlans() {
  const d = await api('/subscriptions/plans');
  if (!d.success) return;
  document.getElementById('planGrid').innerHTML = d.data.plans.map((p, i) => `
    <div class="plan-card ${i === 1 ? 'popular' : ''}">
      ${i === 1 ? '<div class="plan-pop">Most Popular</div>' : ''}
      <div class="plan-name">${p.name}</div>
      <div class="plan-price">${p.price === 0 ? 'Free' : '₹' + p.price.toLocaleString('en-IN')}<span>/${p.billingCycle}</span></div>
      <div class="plan-comm">${p.commission}% commission on transactions</div>
      ${p.features.map(f => `<div class="plan-feature"><div class="plan-check">✓</div>${f}</div>`).join('')}
      <button class="btn ${p.price === 0 ? 'bs' : 'bp'} btn-lg" style="width:100%;justify-content:center;margin-top:14px;" onclick="subscribePlan('${p.id}')">
        ${p.price === 0 ? 'Current plan' : 'Upgrade to ' + p.name}
      </button>
    </div>`).join('');
}

async function subscribePlan(id) {
  if (id === 'free') { showToast('You are on the free plan', 'ok'); return; }
  const d = await api('/subscriptions/subscribe', { method: 'POST', body: JSON.stringify({ planId: id }) });
  showToast(d.success ? '✅ Plan activated! Commission reduced.' : d.message || 'Failed', d.success ? 'ok' : 'err');
}

// ══════════════════════════════════════════════
//  CREDITS / PAYMENTS
// ══════════════════════════════════════════════
let selCr = 50;
function selCreds(n, el) {
  selCr = n;
  document.querySelectorAll('#buyCredMod .smc').forEach(c => c.style.borderColor = 'var(--bd)');
  el.style.borderColor = 'var(--violet)';
  document.getElementById('credTotal').textContent = '₹' + (n * 105).toLocaleString('en-IN');
}

async function buyCredits() {
  const n = parseInt(document.getElementById('customCreds').value) || selCr;
  if (!n || n < 1) { showToast('Enter valid amount', 'err'); return; }

  const d = await api('/credits/create-order', { method: 'POST', body: JSON.stringify({ credits: n }) });
  if (!d.success) { showToast(d.message || 'Payment error', 'err'); return; }

  const verify = async (orderId, paymentId, sig, sandbox) => {
    const v = await api('/credits/verify-payment', {
      method: 'POST',
      body: JSON.stringify({ razorpayOrderId: orderId, razorpayPaymentId: paymentId, razorpaySignature: sig || '', credits: n, sandbox: !!sandbox })
    });
    closeMod('buyCredMod');
    if (v.success) {
      showNotifBanner('✅ ' + n + ' credits added!', 'Your wallet has been topped up.', 'ok');
      loadOverview();
    } else {
      showToast(v.message || 'Failed', 'err');
    }
  };

  if (d.data.sandbox) {
    await verify(d.data.order.id, 'sandbox_' + Date.now(), '', true);
  } else {
    const opts = {
      key: d.data.razorpayKeyId,
      amount: d.data.order.amount,
      currency: 'INR',
      name: 'Grit&Gigs',
      description: n + ' Credits',
      order_id: d.data.order.id,
      handler: r => verify(r.razorpay_order_id, r.razorpay_payment_id, r.razorpay_signature, false)
    };
    if (window.Razorpay) {
      new window.Razorpay(opts).open();
    } else {
      const s = document.createElement('script');
      s.src = 'https://checkout.razorpay.com/v1/checkout.js';
      s.onload = () => new window.Razorpay(opts).open();
      document.body.appendChild(s);
    }
  }
}

// ══════════════════════════════════════════════
//  SKILLS
// ══════════════════════════════════════════════
function renderSkills(skills, type) {
  const wrap = document.getElementById(type === 'offered' ? 'sOWrap' : 'sNWrap');
  if (!wrap) return;
  wrap.innerHTML = skills.map(s => `<span class="sp" onclick="removeSkill('${s}','${type}')" title="Click to remove">${s} ×</span>`).join('')
    + `<button class="sa" onclick="addSkill('${type}')">+ Add</button>`;
}

async function addSkill(type) {
  const s = prompt(type === 'offered' ? 'Enter a skill you offer:' : 'Enter a skill you need:');
  if (!s?.trim()) return;
  const u = gU();
  const field = type === 'offered' ? 'skillsOffered' : 'skillsNeeded';
  const updated = [...(u[field] || []), s.trim()];
  const d = await api('/users/me', { method: 'PUT', body: JSON.stringify({ [field]: updated }) });
  if (d.success) { sU({ ...u, ...d.data.user }); renderSkills(updated, type); showToast('Skill added!', 'ok'); }
}

async function removeSkill(skill, type) {
  const u = gU();
  const field = type === 'offered' ? 'skillsOffered' : 'skillsNeeded';
  const updated = (u[field] || []).filter(s => s !== skill);
  const d = await api('/users/me', { method: 'PUT', body: JSON.stringify({ [field]: updated }) });
  if (d.success) { sU({ ...u, ...d.data.user }); renderSkills(updated, type); }
}

// ══════════════════════════════════════════════
//  CREATE GIG FORM
// ══════════════════════════════════════════════
document.getElementById('createGigF').addEventListener('submit', async e => {
  e.preventDefault();
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Publishing...';
  btn.disabled = true;

  const d = await api('/services', {
    method: 'POST',
    body: JSON.stringify({
      title: document.getElementById('gTitle').value,
      category: document.getElementById('gCat').value,
      description: document.getElementById('gDesc').value,
      packages: [{
        packageType: document.getElementById('gPkgType').value,
        priceCredits: parseFloat(document.getElementById('gPrice').value),
        deliveryDays: parseInt(document.getElementById('gDays').value),
        description: document.getElementById('gPkgDesc').value,
        revisions: parseInt(document.getElementById('gRevisions').value) || 3
      }]
    })
  });

  btn.textContent = orig;
  btn.disabled = false;

  if (d.success) {
    closeMod('createGigMod');
    showNotifBanner('✅ Gig published!', 'Your service is now live.', 'ok');
    e.target.reset();
    loadOverview();
    showPage('my-gigs');
  } else {
    showToast(d.message || 'Failed', 'err');
  }
});

// ══════════════════════════════════════════════
//  POST BARTER FORM
// ══════════════════════════════════════════════
document.getElementById('postBF').addEventListener('submit', async e => {
  e.preventDefault();
  const inp = e.target.querySelectorAll('input,textarea,select');
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Posting...';
  btn.disabled = true;

  const d = await api('/barter/requests', {
    method: 'POST',
    body: JSON.stringify({
      skillOffered: inp[0].value,
      skillNeeded: inp[1].value,
      description: inp[2].value,
      timeline: inp[3].value,
      city: inp[4].value,
      offerCategory: inp[5].value,
    })
  });

  btn.textContent = orig;
  btn.disabled = false;

  if (d.success) {
    showNotifBanner('✅ Exchange posted!', 'Finding matches now...', 'ok');
    e.target.reset();
    showPage('browse-barter');
  } else {
    showToast(d.message || 'Failed to post', 'err');
  }
});

// ══════════════════════════════════════════════
//  WITHDRAWAL FORM
// ══════════════════════════════════════════════
document.getElementById('withdrawF').addEventListener('submit', async e => {
  e.preventDefault();
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Processing...';
  btn.disabled = true;

  const d = await api('/users/me/wallet/withdraw', {
    method: 'POST',
    body: JSON.stringify({
      amount: parseInt(document.getElementById('wAmt').value),
      bankName: document.getElementById('wBank').value,
      accountNumber: document.getElementById('wAccN').value,
      ifscCode: document.getElementById('wIfsc').value,
      accountName: document.getElementById('wAccNm').value,
    })
  });

  btn.textContent = orig;
  btn.disabled = false;
  closeMod('withdrawMod');

  if (d.success) {
    showNotifBanner('✅ Withdrawal requested!', '3–5 business days.', 'ok');
    loadOverview();
  } else {
    showToast(d.message || 'Failed', 'err');
  }
});

// ══════════════════════════════════════════════
//  PROFILE FORM
// ══════════════════════════════════════════════
document.getElementById('profileForm').addEventListener('submit', async e => {
  e.preventDefault();
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Saving...';
  btn.disabled = true;

  const d = await api('/users/me', {
    method: 'PUT',
    body: JSON.stringify({
      firstName: document.getElementById('pFirst').value,
      lastName: document.getElementById('pLast').value,
      city: document.getElementById('pCity').value,
      bio: document.getElementById('pBio').value,
    })
  });

  btn.textContent = orig;
  btn.disabled = false;

  if (d.success) {
    sU({ ...gU(), ...d.data.user });
    popUser({ ...gU(), ...d.data.user });
    showToast('✅ Profile saved!', 'ok');
  } else {
    showToast(d.message || 'Failed', 'err');
  }
});

// ══════════════════════════════════════════════
//  MISC HELPERS
// ══════════════════════════════════════════════
function fillSkill(el) {
  const inp = document.querySelectorAll('#postBF input');
  if (!inp[0].value) inp[0].value = el.textContent;
  else if (!inp[1].value) inp[1].value = el.textContent;
}

function uploadAv(i) {
  if (!i.files?.[0]) return;
  const r = new FileReader();
  r.onload = e => {
    const a = document.getElementById('pAvBig');
    a.style.backgroundImage = 'url(' + e.target.result + ')';
    a.style.backgroundSize = 'cover';
    a.style.backgroundPosition = 'center';
    a.textContent = '';
    showToast('Photo updated!', 'ok');
  };
  r.readAsDataURL(i.files[0]);
}

// Debounce search
let bt, gt;
function debounceBarter(v) { clearTimeout(bt); bt = setTimeout(() => loadBarterPage(v), 400); }
function debounceGigs(v)   { clearTimeout(gt); gt = setTimeout(() => loadBrowseGigs(v), 400); }

// Page loader dispatcher
function loadPage(n) {
  if (n === 'overview')       loadOverview();
  else if (n === 'inbox')     loadInbox();
  else if (n === 'my-exchanges') loadMyExchanges();
  else if (n === 'browse-barter') loadBarterPage();
  else if (n === 'my-gigs')  { api('/services/mine').then(d => { if (d.success) renderGigCards(d.data.services || [], 'myGigGrid'); }); }
  else if (n === 'my-orders') loadOrders('buyer');
  else if (n === 'browse-gigs') loadBrowseGigs();
  else if (n === 'wallet')    loadOverview();
  else if (n === 'plans')     loadPlans();
  else if (n === 'profile')   loadOverview();
}

// Poll for notifications every 30 seconds
setInterval(async () => {
  const d = await api('/users/me/notifications?limit=1');
  if (!d.success) return;
  const unread = d.data.unreadCount || 0;
  document.getElementById('notifDot').style.display = unread > 0 ? 'block' : 'none';
}, 30000);

// Initial load
loadOverview();
</script>
</body>
</html> this is dashboard.html, 


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Grit&Gigs — Exchange Skills. Build Wealth.</title>
<meta name="description" content="Trade skills without money, freelance for real income, and invest in local businesses — all on one platform."/>
<link rel="stylesheet" href="css/main.css"/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
</head>
<body>

<!-- ── NAVBAR ── -->
<nav class="nav" id="mainNav">
  <div class="nav-inner">
    <a href="#" class="nav-logo">
  
  <div class="nav-logo-mark">
    <span class="logo-g-black">G</span>
    <span class="logo-g-blue">G</span>
  </div>

  <span class="nav-logo-text">
    <span class="logo-text-black">Grit</span>
    <span class="logo-text-blue">Gigs</span>
  </span>

</a>
    <div class="nav-links">
      <a href="#how-it-works">How it works</a>
      <a href="#barter">Skill Exchange</a>
      <a href="#freelance">Freelance</a>
      <a href="#about">About</a>
    </div>
    <div class="nav-actions">
      <button class="btn btn-secondary btn-sm" onclick="openModal('loginModal')">Sign in</button>
      <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Join free</button>
    </div>
    <div class="nav-hamburger" aria-label="Menu">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- ── MOBILE MENU ── -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#how-it-works">How it works</a>
  <a href="#barter">Skill Exchange</a>
  <a href="#freelance">Freelance</a>
  <a href="#about">About</a>
  <button class="btn btn-secondary" onclick="openModal('loginModal')">Sign in</button>
  <button class="btn btn-primary" onclick="openModal('signupModal')">Join free</button>
</div>

<!-- ── HERO ── -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-inner">
    <div class="hero-content">
      <div class="hero-eyebrow anim-fade-up">
        <span class="badge badge-violet">
          <svg width="8" height="8" viewBox="0 0 8 8" fill="none"><circle cx="4" cy="4" r="4" fill="#6C3FE8"/></svg>
          India's first all-in-one skills platform
        </span>
      </div>
      <h1 class="hero-title anim-fade-up anim-delay-1">
        Exchange skills.<br/>
        <span class="accent">Earn freely.</span><br/>
        Build wealth.
      </h1>
      <p class="hero-sub anim-fade-up anim-delay-2">
        Trade your skills without money, work as a freelancer to earn real income, or invest in local businesses — all from one powerful platform built for India.
      </p>
      <div class="hero-actions anim-fade-up anim-delay-3">
        <button class="btn btn-primary btn-lg" onclick="openModal('signupModal')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
          Start for free
        </button>
        <a href="#how-it-works" class="btn btn-secondary btn-lg">See how it works</a>
      </div>
      <div class="hero-stats anim-fade-up anim-delay-4">
        <div>
          <div class="hero-stat-num"><span data-target="28000" data-suffix="+">0+</span></div>
          <div class="hero-stat-label">Active members</div>
        </div>
        <div>
          <div class="hero-stat-num"><span data-target="9400" data-suffix="+">0+</span></div>
          <div class="hero-stat-label">Exchanges completed</div>
        </div>
        <div>
          <div class="hero-stat-num">&#8377;<span data-target="4" data-suffix="Cr+">0</span></div>
          <div class="hero-stat-label">Earned by freelancers</div>
        </div>
      </div>
    </div>

    <!-- Hero visual -->
    <div class="hero-visual anim-fade-up anim-delay-2">
      <div class="hero-card-stack">
        <div class="hero-main-card">
          <div class="hero-video-thumb">
            <video autoplay muted loop playsinline poster="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=600&q=80">
              <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4"/>
            </video>
            <div style="position:absolute;inset:0;background:linear-gradient(135deg,rgba(108,63,232,0.5),rgba(10,10,15,0.4));"></div>
            <div style="position:absolute;bottom:16px;left:16px;">
              <div style="font-family:var(--font-display);color:white;font-weight:700;font-size:1rem;">Skills meet opportunity</div>
              <div style="color:rgba(255,255,255,0.75);font-size:0.78rem;">Join 28,000+ members across India</div>
            </div>
          </div>
          <div class="hero-card-body">
            <div class="hero-card-meta">
              <div class="hero-user">
                <div class="avatar-placeholder avatar-v">PK</div>
                <div>
                  <div class="user-name">Priya K.</div>
                  <div class="user-meta">UI Designer — Chennai</div>
                </div>
              </div>
              <div>
                <div class="stars">★★★★★</div>
                <div style="font-size:0.72rem;color:var(--text-muted);text-align:right">4.9 (142)</div>
              </div>
            </div>
            <div style="font-size:0.85rem;color:var(--text-secondary);line-height:1.55;">
              "Exchanged my design skills for web development help — saved ₹30,000 and made a great connection."
            </div>
          </div>
        </div>

        <!-- Float card 1 -->
        <div class="hero-float-card" style="bottom:90px;right:-16px;width:180px;">
          <div class="float-label">This week's earnings</div>
          <div class="float-val">&#8377;18,400</div>
          <div class="float-sub">+23% vs last week</div>
        </div>

        <!-- Float card 2 -->
        <div class="hero-float-card" style="bottom:10px;left:-16px;width:185px;">
          <div class="float-label">New match found</div>
          <div style="display:flex;align-items:center;gap:8px;margin-top:4px;">
            <div class="avatar-placeholder avatar-g" style="width:28px;height:28px;font-size:11px;">RV</div>
            <div>
              <div style="font-size:0.82rem;font-weight:600;color:var(--ink);">Ravi V.</div>
              <div style="font-size:0.72rem;color:var(--text-muted);">React Dev — Bangalore</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── TRUST BAR ── -->
<div class="trust-bar">
  <div class="trust-track">
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">28,000+ active members</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">9,400+ skills exchanged</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Launched in Chennai</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">&#8377;4 Crore+ paid to freelancers</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Razorpay secured payments</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">2,000+ verified freelancers</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Free to start, no card needed</span></div>
    <!-- duplicate for seamless loop -->
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">28,000+ active members</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">9,400+ skills exchanged</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Launched in Chennai</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">&#8377;4 Crore+ paid to freelancers</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Razorpay secured payments</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">2,000+ verified freelancers</span></div>
    <div class="trust-item"><div class="trust-dot"></div><span class="trust-item-label">Free to start, no card needed</span></div>
  </div>
</div>

<!-- ── HOW IT WORKS ── -->
<section class="section" id="how-it-works">
  <div class="container">
    <div class="section-header">
      <span class="badge badge-violet">How it works</span>
      <h2>Three systems, one platform</h2>
      <p>Whether you have money or not, Grit&Gigs has a path for you — from your first skill trade to your first paycheck.</p>
    </div>
    <div class="how-grid">
      <div class="how-card anim-fade-up">
        <div class="how-card-video">
          <video muted loop playsinline poster="https://images.unsplash.com/photo-1552664730-d307ca884978?w=500&q=70">
            <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4"/>
          </video>
          <div class="how-card-video-overlay"></div>
          <div class="how-card-num">01</div>
        </div>
        <div class="how-card-body">
          <div class="badge badge-violet" style="margin-bottom:10px;font-size:0.72rem;">Free &amp; zero money</div>
          <div class="how-card-title">Skill Exchange</div>
          <div class="how-card-desc">Post what you need and what you offer. Our AI matches you with the right person. Trade skills directly — no credits, no cash, no barriers.</div>
        </div>
      </div>
      <div class="how-card anim-fade-up anim-delay-1">
        <div class="how-card-video">
          <video muted loop playsinline poster="https://images.unsplash.com/photo-1600880292089-90a7e086ee0c?w=500&q=70">
            <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4"/>
          </video>
          <div class="how-card-video-overlay"></div>
          <div class="how-card-num">02</div>
        </div>
        <div class="how-card-body">
          <div class="badge badge-gold" style="margin-bottom:10px;font-size:0.72rem;">Earn real money</div>
          <div class="how-card-title">Freelance Marketplace</div>
          <div class="how-card-desc">List your services, get hired, get paid. Use our secure credit system tied to real rupees. Withdraw directly to your bank account.</div>
        </div>
      </div>
      <div class="how-card anim-fade-up anim-delay-2" style="position:relative;">
        <div class="how-card-video">
          <video muted loop playsinline poster="https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?w=500&q=70">
            <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4"/>
          </video>
          <div class="how-card-video-overlay"></div>
          <div class="how-card-num">03</div>
        </div>
        <div class="how-card-body">
          <div class="badge badge-coming" style="margin-bottom:10px;font-size:0.72rem;">Coming soon</div>
          <div class="how-card-title">MicroEquity Investment</div>
          <div class="how-card-desc">Invest from ₹10,000 in verified local businesses and earn quarterly dividends. Build long-term wealth with businesses you know and trust.</div>
        </div>
        <div class="coming-soon-overlay">
          <div style="text-align:center;">
            <span class="badge badge-coming" style="font-size:0.85rem;padding:8px 20px;">Coming Soon</span>
            <div style="margin-top:10px;font-size:0.82rem;color:var(--text-muted);">Launching Q3 2026</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── SYSTEMS DEEP DIVE ── -->
<section class="section" style="background:white;" id="systems">
  <div class="container">
    <div class="section-header" style="text-align:left;max-width:none;margin-bottom:36px;">
      <span class="badge badge-violet">Platform features</span>
      <h2 style="margin-top:10px;">Everything you need to grow</h2>
    </div>
    <div class="systems-tabs" id="sysTabs">
      <button class="sys-tab active" data-tab="panel-barter">Skill Exchange</button>
      <button class="sys-tab" data-tab="panel-freelance">Freelance</button>
      <button class="sys-tab" data-tab="panel-invest" style="opacity:0.5;cursor:default;" disabled>Invest (Soon)</button>
    </div>

    <!-- Barter Panel -->
    <div class="sys-panel active" id="panel-barter">
      <div class="sys-content">
        <h2>Trade skills, not money</h2>
        <p>No bank account needed. No credit card. No subscription fee. Just two people who need what the other has. It's the world's oldest economy — reimagined for 2026.</p>
        <div class="sys-steps">
          <div class="sys-step">
            <div class="sys-step-dot">1</div>
            <div class="sys-step-text"><strong>Post your exchange.</strong> Tell us what skill you're offering and what you need in return.</div>
          </div>
          <div class="sys-step">
            <div class="sys-step-dot">2</div>
            <div class="sys-step-text"><strong>Get AI-matched.</strong> Our algorithm finds the best complementary match based on skills, location, and availability.</div>
          </div>
          <div class="sys-step">
            <div class="sys-step-dot">3</div>
            <div class="sys-step-text"><strong>Chat, agree, deliver.</strong> Discuss terms, complete the work, and both parties confirm. Build your reputation with every trade.</div>
          </div>
        </div>
        <div style="display:flex;gap:12px;flex-wrap:wrap;">
          <button class="btn btn-primary" onclick="openModal('barterModal')">Post an exchange</button>
          <a href="#barter" class="btn btn-secondary">Browse matches</a>
        </div>
      </div>
      <div class="sys-visual">
        <div class="sys-visual-video">
          <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=640&q=80" alt="Team collaboration" style="width:100%;height:100%;object-fit:cover;"/>
        </div>
        <div class="sys-visual-footer">
          <div style="display:flex;align-items:center;justify-content:space-between;">
            <div>
              <div style="font-weight:600;font-size:0.9rem;color:var(--ink);">9,400+ exchanges completed</div>
              <div style="font-size:0.8rem;color:var(--text-muted);">Zero fees. Pure skill trade.</div>
            </div>
            <div class="badge badge-violet">Free forever</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Freelance Panel -->
    <div class="sys-panel" id="panel-freelance">
      <div class="sys-content">
        <h2>Your skills are worth real money</h2>
        <p>List your services, get discovered by thousands of buyers, and get paid securely. Our credit system keeps everything transparent — 1 credit always equals ₹100.</p>
        <div class="sys-steps">
          <div class="sys-step">
            <div class="sys-step-dot">1</div>
            <div class="sys-step-text"><strong>Create your service.</strong> Set your packages, prices, and delivery time. Takes under 5 minutes.</div>
          </div>
          <div class="sys-step">
            <div class="sys-step-dot">2</div>
            <div class="sys-step-text"><strong>Get hired.</strong> Buyers pay credits into escrow. You only start working after payment is secured.</div>
          </div>
          <div class="sys-step">
            <div class="sys-step-dot">3</div>
            <div class="sys-step-text"><strong>Deliver and withdraw.</strong> Complete the work, get credits released, and withdraw to your bank in 3–5 days.</div>
          </div>
        </div>
        <div style="display:flex;gap:12px;flex-wrap:wrap;">
          <button class="btn btn-primary" onclick="openModal('signupModal')">Start selling</button>
          <a href="#freelance" class="btn btn-secondary">Browse services</a>
        </div>
      </div>
      <div class="sys-visual">
        <div class="sys-visual-video">
          <img src="https://images.unsplash.com/photo-1551434678-e076c223a692?w=640&q=80" alt="Working on laptop" style="width:100%;height:100%;object-fit:cover;"/>
        </div>
        <div class="sys-visual-footer">
          <div style="display:flex;align-items:center;justify-content:space-between;">
            <div>
              <div style="font-weight:600;font-size:0.9rem;color:var(--ink);">&#8377;4 Crore+ paid to freelancers</div>
              <div style="font-size:0.8rem;color:var(--text-muted);">10% platform fee. 90% yours.</div>
            </div>
            <div class="badge badge-gold">Secure escrow</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── BARTER SECTION ── -->
<section class="section" id="barter">
  <div class="container">
    <div style="display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:40px;flex-wrap:wrap;gap:16px;">
      <div>
        <span class="badge badge-violet" style="margin-bottom:12px;">Skill Exchange</span>
        <h2 style="margin:0;">Live exchange requests</h2>
        <p style="margin-top:8px;">These people are looking for someone exactly like you.</p>
      </div>
      <button class="btn btn-primary" onclick="openModal('barterModal')">Post your exchange</button>
    </div>

    <div class="barter-grid">
      <!-- Card 1 -->
      <div class="barter-card anim-fade-up">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder avatar-v">AM</div>
            <div>
              <div class="barter-name">Arun M.</div>
              <div class="barter-loc">Chennai, Tamil Nadu</div>
            </div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side">
            <div class="barter-label">I need</div>
            <div class="barter-skill">Logo Design</div>
          </div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side">
            <div class="barter-label">I offer</div>
            <div class="barter-skill">React Development</div>
          </div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">Posted 2 hours ago</span>
          <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Match me</button>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="barter-card anim-fade-up anim-delay-1">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder avatar-g">SL</div>
            <div>
              <div class="barter-name">Sneha L.</div>
              <div class="barter-loc">Bangalore, Karnataka</div>
            </div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side">
            <div class="barter-label">I need</div>
            <div class="barter-skill">SEO Content</div>
          </div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side">
            <div class="barter-label">I offer</div>
            <div class="barter-skill">UI/UX Design</div>
          </div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">Posted 5 hours ago</span>
          <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Match me</button>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="barter-card anim-fade-up anim-delay-2">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder avatar-a">RK</div>
            <div>
              <div class="barter-name">Rahul K.</div>
              <div class="barter-loc">Mumbai, Maharashtra</div>
            </div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side">
            <div class="barter-label">I need</div>
            <div class="barter-skill">Video Editing</div>
          </div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side">
            <div class="barter-label">I offer</div>
            <div class="barter-skill">Copywriting</div>
          </div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">Posted 1 day ago</span>
          <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Match me</button>
        </div>
      </div>

      <!-- Card 4 -->
      <div class="barter-card anim-fade-up">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder avatar-v" style="background:#FCE8F0;color:#A0205A;">NP</div>
            <div>
              <div class="barter-name">Nisha P.</div>
              <div class="barter-loc">Pune, Maharashtra</div>
            </div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side">
            <div class="barter-label">I need</div>
            <div class="barter-skill">Python Dev</div>
          </div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side">
            <div class="barter-label">I offer</div>
            <div class="barter-skill">Social Media</div>
          </div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">Posted 2 days ago</span>
          <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Match me</button>
        </div>
      </div>

      <!-- Card 5 -->
      <div class="barter-card anim-fade-up anim-delay-1">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder avatar-g" style="background:#E8F4FF;color:#1560A8;">VT</div>
            <div>
              <div class="barter-name">Vikram T.</div>
              <div class="barter-loc">Hyderabad, Telangana</div>
            </div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side">
            <div class="barter-label">I need</div>
            <div class="barter-skill">Brand Strategy</div>
          </div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side">
            <div class="barter-label">I offer</div>
            <div class="barter-skill">Mobile Dev</div>
          </div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">Posted 3 days ago</span>
          <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Match me</button>
        </div>
      </div>

      <!-- Card 6 — CTA -->
      <div class="barter-card" style="background:var(--violet);border-color:transparent;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;min-height:200px;">
        <div style="font-family:var(--font-display);font-size:1.2rem;font-weight:700;color:white;margin-bottom:8px;">Have a skill to offer?</div>
        <div style="font-size:0.88rem;color:rgba(255,255,255,0.75);margin-bottom:20px;line-height:1.5;">Post your exchange request and get matched in minutes.</div>
        <button class="btn btn-white" onclick="openModal('barterModal')">Post exchange</button>
      </div>
    </div>
  </div>
</section>

<!-- ── FREELANCE SECTION ── -->
<section class="section" style="background:white;" id="freelance">
  <div class="container">
    <div style="display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:32px;flex-wrap:wrap;gap:16px;">
      <div>
        <span class="badge badge-gold" style="margin-bottom:12px;">Freelance Marketplace</span>
        <h2 style="margin:0;">Hire a skilled professional</h2>
        <p style="margin-top:8px;">Browse verified services from talented Indian professionals.</p>
      </div>
      <button class="btn btn-primary" onclick="openModal('signupModal')">Sell your skills</button>
    </div>

    <!-- Category pills -->
    <div class="categories-scroll">
      <div class="cat-pill active">All</div>
      <div class="cat-pill">Design &amp; Creative</div>
      <div class="cat-pill">Development</div>
      <div class="cat-pill">Writing</div>
      <div class="cat-pill">Marketing</div>
      <div class="cat-pill">Video &amp; Animation</div>
      <div class="cat-pill">Business</div>
      <div class="cat-pill">Music</div>
    </div>

    <!-- Search bar -->
    <div style="margin-bottom:36px;">
      <div class="search-bar" style="max-width:560px;">
        <input type="text" placeholder="Search for any service — logo design, video editing, copywriting..."/>
        <button type="button">Search</button>
      </div>
    </div>

    <div class="services-grid">
      <!-- Service 1 -->
      <div class="service-card">
        <div class="service-card-img">
          <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400&q=70" alt="Logo design"/>
        </div>
        <div class="service-card-body">
          <div class="service-card-seller">
            <div class="avatar-placeholder avatar-v" style="width:24px;height:24px;font-size:10px;">PK</div>
            <span class="service-card-seller-name">Priya K.</span>
            <span class="badge badge-violet" style="font-size:0.68rem;padding:2px 7px;">Top Rated</span>
          </div>
          <div class="service-card-title">I will design a modern professional logo with unlimited revisions</div>
          <div class="service-card-footer">
            <div class="service-card-rating">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              4.9 <span style="color:var(--text-muted);font-weight:400;">(142)</span>
            </div>
            <div class="service-card-price">From &#8377;1,500</div>
          </div>
        </div>
      </div>

      <!-- Service 2 -->
      <div class="service-card">
        <div class="service-card-img">
          <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=400&q=70" alt="Web development"/>
        </div>
        <div class="service-card-body">
          <div class="service-card-seller">
            <div class="avatar-placeholder avatar-g" style="width:24px;height:24px;font-size:10px;">RV</div>
            <span class="service-card-seller-name">Ravi V.</span>
            <span class="badge badge-gold" style="font-size:0.68rem;padding:2px 7px;">Level 2</span>
          </div>
          <div class="service-card-title">I will build a full-stack React web application with clean code</div>
          <div class="service-card-footer">
            <div class="service-card-rating">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              4.8 <span style="color:var(--text-muted);font-weight:400;">(88)</span>
            </div>
            <div class="service-card-price">From &#8377;5,000</div>
          </div>
        </div>
      </div>

      <!-- Service 3 -->
      <div class="service-card">
        <div class="service-card-img">
          <img src="https://images.unsplash.com/photo-1504711434969-e33886168f5c?w=400&q=70" alt="Video editing"/>
        </div>
        <div class="service-card-body">
          <div class="service-card-seller">
            <div class="avatar-placeholder avatar-a" style="width:24px;height:24px;font-size:10px;">KS</div>
            <span class="service-card-seller-name">Kiran S.</span>
            <span class="badge badge-surface" style="font-size:0.68rem;padding:2px 7px;">Level 1</span>
          </div>
          <div class="service-card-title">I will edit your YouTube or Instagram reels with professional motion graphics</div>
          <div class="service-card-footer">
            <div class="service-card-rating">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              4.7 <span style="color:var(--text-muted);font-weight:400;">(56)</span>
            </div>
            <div class="service-card-price">From &#8377;800</div>
          </div>
        </div>
      </div>

      <!-- Service 4 -->
      <div class="service-card">
        <div class="service-card-img">
          <img src="https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?w=400&q=70" alt="SEO writing"/>
        </div>
        <div class="service-card-body">
          <div class="service-card-seller">
            <div class="avatar-placeholder avatar-v" style="width:24px;height:24px;font-size:10px;background:#FCE8F0;color:#A0205A;">MD</div>
            <span class="service-card-seller-name">Meera D.</span>
            <span class="badge badge-violet" style="font-size:0.68rem;padding:2px 7px;">Top Rated</span>
          </div>
          <div class="service-card-title">I will write SEO-optimised blog posts and articles that rank on Google</div>
          <div class="service-card-footer">
            <div class="service-card-rating">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              5.0 <span style="color:var(--text-muted);font-weight:400;">(203)</span>
            </div>
            <div class="service-card-price">From &#8377;1,200</div>
          </div>
        </div>
      </div>
    </div>

    <div style="text-align:center;margin-top:40px;">
      <button class="btn btn-secondary" onclick="openModal('signupModal')">
        View all 2,000+ services
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </button>
    </div>
  </div>
</section>

<!-- ── DASHBOARD PREVIEW ── -->
<section class="section" id="about">
  <div class="container">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;">
      <div>
        <span class="badge badge-violet" style="margin-bottom:16px;">Your command centre</span>
        <h2 style="margin-bottom:16px;">One dashboard for everything</h2>
        <p style="margin-bottom:24px;line-height:1.75;">Track your exchanges, manage orders, watch your earnings grow — all in a clean, fast dashboard designed to help you move quickly.</p>
        <div style="display:flex;flex-direction:column;gap:14px;margin-bottom:32px;">
          <div style="display:flex;gap:12px;align-items:flex-start;">
            <div style="width:28px;height:28px;border-radius:50%;background:var(--violet-light);color:var(--violet);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>
            </div>
            <div style="font-size:0.92rem;color:var(--text-secondary);"><strong style="color:var(--ink);">Real-time notifications</strong> for every match, order, payment, and message.</div>
          </div>
          <div style="display:flex;gap:12px;align-items:flex-start;">
            <div style="width:28px;height:28px;border-radius:50%;background:var(--violet-light);color:var(--violet);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>
            </div>
            <div style="font-size:0.92rem;color:var(--text-secondary);"><strong style="color:var(--ink);">Earnings analytics</strong> with charts showing your income over time.</div>
          </div>
          <div style="display:flex;gap:12px;align-items:flex-start;">
            <div style="width:28px;height:28px;border-radius:50%;background:var(--violet-light);color:var(--violet);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M20 6L9 17l-5-5"/></svg>
            </div>
            <div style="font-size:0.92rem;color:var(--text-secondary);"><strong style="color:var(--ink);">Separate wallets</strong> for freelance credits and future investment funds.</div>
          </div>
        </div>
        <button class="btn btn-primary" onclick="openModal('signupModal')">Open your dashboard</button>
      </div>
      <div class="dashboard-preview">
        <div class="db-topbar">
          <div class="db-dot" style="background:#FF6B6B;"></div>
          <div class="db-dot" style="background:#FFD93D;"></div>
          <div class="db-dot" style="background:#6BCB77;"></div>
          <span style="font-size:0.72rem;color:rgba(255,255,255,0.3);margin-left:12px;">Grit&Gigs Dashboard</span>
        </div>
        <div class="db-body">
          <div class="db-sidebar">
            <div class="db-nav-item active">Overview</div>
            <div class="db-nav-item">Exchanges</div>
            <div class="db-nav-item">Orders</div>
            <div class="db-nav-item">Wallet</div>
            <div class="db-nav-item">Messages</div>
            <div class="db-nav-item" style="margin-top:auto;opacity:0.4;font-size:0.75rem;">MicroEquity <span style="font-size:0.65rem;">(Soon)</span></div>
          </div>
          <div class="db-main">
            <div class="db-stats">
              <div class="db-stat-card">
                <div class="db-stat-label">Credits</div>
                <div class="db-stat-val">380</div>
                <div class="db-stat-change">+45 this week</div>
              </div>
              <div class="db-stat-card">
                <div class="db-stat-label">Exchanges</div>
                <div class="db-stat-val">12</div>
                <div class="db-stat-change">3 active</div>
              </div>
              <div class="db-stat-card">
                <div class="db-stat-label">Earned (&#8377;)</div>
                <div class="db-stat-val">38K</div>
                <div class="db-stat-change">This month</div>
              </div>
            </div>
            <div style="background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.07);border-radius:var(--radius-md);padding:16px;">
              <div style="font-size:0.75rem;color:rgba(255,255,255,0.4);margin-bottom:12px;text-transform:uppercase;letter-spacing:0.05em;">Recent activity</div>
              <div style="display:flex;flex-direction:column;gap:10px;">
                <div style="display:flex;justify-content:space-between;align-items:center;">
                  <span style="font-size:0.82rem;color:rgba(255,255,255,0.7);">Order #1082 completed</span>
                  <span style="font-size:0.78rem;color:#1A7A5E;font-weight:600;">+90 credits</span>
                </div>
                <div style="display:flex;justify-content:space-between;align-items:center;">
                  <span style="font-size:0.82rem;color:rgba(255,255,255,0.7);">New barter match</span>
                  <span style="font-size:0.78rem;color:rgba(108,63,232,0.9);font-weight:600;">Pending</span>
                </div>
                <div style="display:flex;justify-content:space-between;align-items:center;">
                  <span style="font-size:0.82rem;color:rgba(255,255,255,0.7);">Withdrawal processed</span>
                  <span style="font-size:0.78rem;color:rgba(255,255,255,0.4);font-weight:500;">&#8377;9,000</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── TESTIMONIALS ── -->
<section class="section" style="background:white;">
  <div class="container">
    <div class="section-header">
      <span class="badge badge-violet">Stories</span>
      <h2>Real people. Real results.</h2>
      <p>From students to senior professionals, Grit&Gigs works for everyone.</p>
    </div>
    <div class="testimonials-grid">
      <div class="testimonial-card anim-fade-up">
        <div class="testimonial-quote">"</div>
        <p class="testimonial-text">I was a student with zero money but strong React skills. I traded web dev help for a complete brand identity. Saved at least ₹40,000 and built an amazing portfolio.</p>
        <div class="testimonial-user">
          <div class="avatar-placeholder avatar-v">AK</div>
          <div>
            <div class="testimonial-name">Arjun K.</div>
            <div class="testimonial-role">CS Student, Chennai</div>
          </div>
        </div>
      </div>
      <div class="testimonial-card anim-fade-up anim-delay-1">
        <div class="testimonial-quote">"</div>
        <p class="testimonial-text">I quit my agency job and went full freelance on Grit&Gigs. Within 3 months I was earning more than my salary and working from home.</p>
        <div class="testimonial-user">
          <div class="avatar-placeholder avatar-g">SR</div>
          <div>
            <div class="testimonial-name">Sunita R.</div>
            <div class="testimonial-role">Freelance Designer, Pune</div>
          </div>
        </div>
      </div>
      <div class="testimonial-card anim-fade-up anim-delay-2">
        <div class="testimonial-quote">"</div>
        <p class="testimonial-text">The platform is incredibly clean. I hired a video editor, a copywriter, and a developer in the same week. The escrow system makes me feel completely safe.</p>
        <div class="testimonial-user">
          <div class="avatar-placeholder avatar-a">VN</div>
          <div>
            <div class="testimonial-name">Varun N.</div>
            <div class="testimonial-role">Startup Founder, Bangalore</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── CTA ── -->
<section class="section-sm">
  <div class="cta-section">
    <div class="cta-bg"></div>
    <div class="cta-inner">
      <span class="badge badge-coming" style="margin-bottom:20px;">Join 28,000+ members</span>
      <h2>Start exchanging today.<br/>It's completely free.</h2>
      <p>No credit card. No hidden fees. Just sign up and start trading your skills for things you actually need.</p>
      <div style="display:flex;gap:14px;justify-content:center;flex-wrap:wrap;">
        <button class="btn btn-primary btn-lg" onclick="openModal('signupModal')">
          Create free account
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </button>
        <a href="#how-it-works" class="btn btn-lg" style="background:rgba(255,255,255,0.12);color:white;border:1.5px solid rgba(255,255,255,0.25);">Learn more</a>
      </div>
    </div>
  </div>
</section>

<!-- ── FOOTER ── -->
<footer class="footer">
  <div class="footer-grid">
    <div class="footer-brand">
     <div class="nav-logo">

  <div class="nav-logo-mark">
    <span class="logo-g-black">G</span>
    <span class="logo-g-blue">G</span>
  </div>

  <div class="nav-logo-text">
    <span class="logo-text-black" style="color:black;">Grit</span>
    <span class="logo-text-blue">Gigs</span>
  </div>

</div>
      <p>India's first platform that combines skill barter, freelancing, and business investment — built to empower every Indian with a skill.</p>
    </div>
    <div class="footer-col">
      <h4>Platform</h4>
      <a href="#barter">Skill Exchange</a>
      <a href="#freelance">Freelance</a>
      <a href="#">MicroEquity <span style="font-size:0.72rem;opacity:0.5;">(soon)</span></a>
      <a href="#">Pricing</a>
    </div>
    <div class="footer-col">
      <h4>Company</h4>
      <a href="#">About us</a>
      <a href="#">Blog</a>
      <a href="#">Careers</a>
      <a href="#">Press</a>
    </div>
    <div class="footer-col">
      <h4>Legal</h4>
      <a href="#">Terms of service</a>
      <a href="#">Privacy policy</a>
      <a href="#">Cookie policy</a>
      <a href="#">Refund policy</a>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 Grit&Gigs Technologies Pvt. Ltd. All rights reserved.</p>
    <p>Built with love in Chennai, India</p>
  </div>
</footer>

<!-- ── MODALS ── -->

<!-- Signup Modal -->
<div class="modal-overlay" id="signupModal">
  <div class="modal">

    <button class="modal-close" onclick="closeModal('signupModal')">&times;</button>

    <div class="modal-logo">
      <div class="nav-logo-mark">
  <span style="color:#0A0A0F;">G</span><span style="color:var(--violet);">G</span>
</div>
      <span class="nav-logo-text">
        Grit<span style="color:var(--violet);">Gigs</span>
      </span>
    </div>
    <h2>Create your account</h2>
    <p class="modal-sub">Free forever. No credit card needed.</p>
    <button class="btn-google">
      <svg width="18" height="18" viewBox="0 0 24 24"><path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/><path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/><path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" fill="#FBBC05"/><path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335"/></svg>
      Continue with Google
    </button>
    <div class="divider-or">or sign up with email</div>
    <form id="signupForm">
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">First name</label>
          <input class="form-input" type="text" placeholder="Arjun" required/>
        </div>
        <div class="form-group">
          <label class="form-label">Last name</label>
          <input class="form-input" type="text" placeholder="Kumar" required/>
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">Email address</label>
        <input class="form-input" type="email" placeholder="arjun@email.com" required/>
      </div>
      <div class="form-group">
        <label class="form-label">Password</label>
        <input class="form-input" type="password" placeholder="Min. 8 characters" required/>
      </div>
      <div class="form-group">
        <label class="form-label">Phone (for OTP verification)</label>
        <input class="form-input" type="tel" placeholder="+91 98765 43210"/>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Create account</button>
    </form>
    <p class="modal-footer-text">Already have an account?<a onclick="closeModal('signupModal');openModal('loginModal')">Sign in</a></p>
  </div>
</div>

<!-- Login Modal -->
<div class="modal-overlay" id="loginModal">
  <div class="modal">

    <button class="modal-close" onclick="closeModal('loginModal')">&times;</button>

    <div class="modal-logo">
      <div class="nav-logo-mark">
  <span style="color:#0A0A0F;">G</span><span style="color:var(--violet);">G</span>
</div>
      <span class="nav-logo-text">
        Grit<span style="color:var(--violet);">Gigs</span>
      </span>
    </div>
    <h2>Welcome back</h2>
    <p class="modal-sub">Sign in to your account.</p>
    <button class="btn-google">
      <svg width="18" height="18" viewBox="0 0 24 24"><path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/><path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/><path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" fill="#FBBC05"/><path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335"/></svg>
      Continue with Google
    </button>
    <div class="divider-or">or sign in with email</div>
    <form id="loginForm">
      <div class="form-group">
        <label class="form-label">Email address</label>
        <input class="form-input" type="email" placeholder="arjun@email.com" required/>
      </div>
      <div class="form-group">
        <label class="form-label">Password</label>
        <input class="form-input" type="password" placeholder="Your password" required/>
      </div>
      <div style="text-align:right;margin-top:-10px;margin-bottom:18px;">
        <a style="font-size:0.83rem;color:var(--violet);cursor:pointer;">Forgot password?</a>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Sign in</button>
    </form>
    <p class="modal-footer-text">New to Grit&Gigs? <a onclick="closeModal('loginModal');openModal('signupModal')">Create account</a></p>
  </div>
</div>

<!-- Barter Post Modal -->
<div class="modal-overlay" id="barterModal">
  <div class="modal" style="max-width:500px;">
    <button class="modal-close" onclick="closeModal('barterModal')">&times;</button>
    <h2 style="margin-bottom:6px;">Post an exchange</h2>
    <p class="modal-sub">Tell us what you need and what you're offering. We'll find your match.</p>
    <form id="barterForm">
      <div class="form-group">
        <label class="form-label">I am offering (your skill)</label>
        <input class="form-input" type="text" placeholder="e.g. React development, Logo design, Copywriting" required/>
      </div>
      <div class="form-group">
        <label class="form-label">I need (what you want in return)</label>
        <input class="form-input" type="text" placeholder="e.g. SEO content, Video editing, Mobile app" required/>
      </div>
      <div class="form-group">
        <label class="form-label">Description</label>
        <textarea class="form-input" rows="3" placeholder="Describe what you're looking for and what you'll deliver in exchange..." style="resize:vertical;"></textarea>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Timeline</label>
          <select class="form-input">
            <option>1–3 days</option>
            <option>1 week</option>
            <option>2 weeks</option>
            <option>1 month</option>
            <option>Flexible</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label">Your city</label>
          <input class="form-input" type="text" placeholder="Chennai"/>
        </div>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Post exchange request</button>
    </form>
  </div>
</div>

<!-- Service Detail Modal -->
<div class="modal-overlay" id="serviceModal">
  <div class="modal" style="max-width:580px;max-height:90vh;overflow-y:auto;position:relative;">
    <!-- filled dynamically by JS -->
  </div>
</div>

<!-- Toast -->
<div id="toast" class="toast"></div>

<script src="js/main.js"></script>
</body>
</html>
 this is index.html,
 
 
 
 <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Grit&Gigs — Grit&Gigs</title>
<link rel="stylesheet" href="css/main.css"/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<style>
/* ── PAGE HERO ── */
.page-hero {
  padding: 140px 24px 80px;
  position: relative; overflow: hidden;
  background: var(--ink);
}
.page-hero-bg {
  position: absolute; inset: 0;
  background:
    radial-gradient(ellipse 50% 60% at 20% 50%, rgba(108,63,232,0.25) 0%, transparent 70%),
    radial-gradient(ellipse 40% 50% at 80% 30%, rgba(232,160,32,0.08) 0%, transparent 70%);
}
.page-hero-grid {
  position: absolute; inset: 0; opacity: 0.04;
  background-image: linear-gradient(rgba(255,255,255,1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,1) 1px, transparent 1px);
  background-size: 60px 60px;
}
.page-hero-inner {
  max-width: 1200px; margin: 0 auto; position: relative; z-index: 1;
  display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
}
.page-hero-title { color: white; margin-bottom: 16px; }
.page-hero-sub { color: rgba(255,255,255,0.6); font-size: 1.05rem; line-height: 1.75; margin-bottom: 32px; }

/* ── FILTERS ── */
.filters-bar {
  background: white; border-bottom: 1px solid var(--border);
  padding: 16px 24px; position: sticky; top: 68px; z-index: 50;
}
.filters-inner {
  max-width: 1200px; margin: 0 auto;
  display: flex; gap: 14px; align-items: center; flex-wrap: wrap;
}
.filter-select {
  padding: 9px 14px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); background: var(--surface);
  font-family: var(--font-body); font-size: 0.85rem; color: var(--ink);
  cursor: pointer; outline: none; transition: border-color 0.2s;
}
.filter-select:focus { border-color: var(--violet); }
.filter-search {
  display: flex; align-items: center; background: var(--surface);
  border: 1.5px solid var(--border-strong); border-radius: var(--radius-sm);
  overflow: hidden; flex: 1; max-width: 360px; transition: border-color 0.2s;
}
.filter-search:focus-within { border-color: var(--violet); }
.filter-search input {
  flex: 1; padding: 9px 14px; border: none; outline: none;
  font-family: var(--font-body); font-size: 0.85rem; background: transparent;
}
.filter-search button {
  padding: 8px 14px; background: none; border: none;
  cursor: pointer; color: var(--text-muted);
}

/* ── MAIN LAYOUT ── */
.barter-layout {
  max-width: 1200px; margin: 0 auto; padding: 40px 24px;
  display: grid; grid-template-columns: 1fr 340px; gap: 28px; align-items: start;
}

/* ── BARTER GRID ── */
.barter-cards-grid {
  display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px;
}
.barter-full-card {
  background: white; border-radius: var(--radius-lg);
  border: 1px solid var(--border); padding: 22px;
  transition: all 0.25s ease; cursor: pointer;
}
.barter-full-card:hover {
  border-color: rgba(108,63,232,0.3);
  box-shadow: var(--shadow-md); transform: translateY(-2px);
}
.bfc-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 16px; }
.bfc-user { display: flex; gap: 10px; align-items: center; }
.bfc-name { font-weight: 600; font-size: 0.9rem; color: var(--ink); }
.bfc-meta { font-size: 0.76rem; color: var(--text-muted); margin-top: 1px; }
.bfc-exchange {
  display: grid; grid-template-columns: 1fr 28px 1fr;
  gap: 10px; align-items: center;
  background: var(--surface); border-radius: var(--radius-md); padding: 14px;
  margin-bottom: 14px;
}
.bfc-side-label { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-muted); font-weight: 600; margin-bottom: 4px; }
.bfc-skill-name { font-size: 0.95rem; font-weight: 700; color: var(--ink); }
.bfc-skill-cat { font-size: 0.75rem; color: var(--text-muted); margin-top: 2px; }
.bfc-center {
  width: 28px; height: 28px; border-radius: 50%;
  background: var(--violet-light); color: var(--violet);
  display: flex; align-items: center; justify-content: center;
}
.bfc-desc { font-size: 0.83rem; color: var(--text-secondary); line-height: 1.55; margin-bottom: 16px; }
.bfc-footer { display: flex; align-items: center; justify-content: space-between; }
.bfc-tags { display: flex; gap: 6px; flex-wrap: wrap; }
.bfc-tag { font-size: 0.72rem; padding: 3px 9px; border-radius: 100px; background: var(--surface-2); color: var(--text-muted); font-weight: 500; }
.bfc-time { font-size: 0.76rem; color: var(--text-muted); }

/* ── SIDEBAR ── */
.barter-sidebar { display: flex; flex-direction: column; gap: 20px; }
.sidebar-widget {
  background: white; border-radius: var(--radius-lg);
  border: 1px solid var(--border); padding: 24px;
}
.sw-title { font-family: var(--font-display); font-size: 1rem; font-weight: 600; color: var(--ink); margin-bottom: 16px; }

/* Post exchange form in sidebar */
.post-form .form-group { margin-bottom: 14px; }
.post-form .form-label { font-size: 0.82rem; font-weight: 500; color: var(--ink); margin-bottom: 5px; display: block; }
.post-form .form-input {
  width: 100%; padding: 10px 13px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); font-family: var(--font-body);
  font-size: 0.86rem; color: var(--ink); background: var(--surface);
  transition: border-color 0.2s; outline: none;
}
.post-form .form-input:focus { border-color: var(--violet); background: white; }

/* Stats widget */
.sw-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.sw-stat { text-align: center; padding: 14px; background: var(--surface); border-radius: var(--radius-md); }
.sw-stat-num { font-family: var(--font-display); font-size: 1.4rem; font-weight: 700; color: var(--ink); }
.sw-stat-label { font-size: 0.72rem; color: var(--text-muted); margin-top: 3px; }

/* Match notification */
.match-notif {
  background: linear-gradient(135deg, var(--violet), var(--violet-deep));
  border-radius: var(--radius-lg); padding: 20px;
  color: white; position: relative; overflow: hidden;
}
.match-notif::before {
  content: ''; position: absolute; width: 120px; height: 120px;
  border-radius: 50%; background: rgba(255,255,255,0.08);
  top: -30px; right: -30px;
}
.match-notif-title { font-family: var(--font-display); font-weight: 700; font-size: 0.95rem; margin-bottom: 6px; }
.match-notif-sub { font-size: 0.82rem; color: rgba(255,255,255,0.7); margin-bottom: 14px; line-height: 1.5; }

/* How barter works steps */
.how-steps { display: flex; flex-direction: column; gap: 14px; }
.how-step { display: flex; gap: 12px; align-items: flex-start; }
.how-step-num {
  width: 24px; height: 24px; border-radius: 50%; flex-shrink: 0;
  background: var(--violet-light); color: var(--violet);
  font-size: 0.72rem; font-weight: 700; display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.how-step-text { font-size: 0.84rem; color: var(--text-secondary); line-height: 1.5; }
.how-step-text strong { color: var(--ink); }

/* Trending skills */
.trending-pills { display: flex; flex-wrap: wrap; gap: 8px; }
.trending-pill {
  padding: 6px 14px; border-radius: 100px;
  border: 1.5px solid var(--border); background: white;
  font-size: 0.82rem; font-weight: 500; color: var(--text-secondary);
  cursor: pointer; transition: all 0.2s;
}
.trending-pill:hover { border-color: var(--violet); color: var(--violet); background: var(--violet-light); }

/* Pagination */
.pagination { display: flex; gap: 8px; align-items: center; justify-content: center; margin-top: 32px; }
.page-btn {
  width: 36px; height: 36px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border); background: white;
  font-family: var(--font-body); font-size: 0.86rem; font-weight: 500;
  cursor: pointer; transition: all 0.2s; display: flex; align-items: center; justify-content: center;
}
.page-btn:hover { border-color: var(--violet); color: var(--violet); }
.page-btn.active { background: var(--violet); border-color: var(--violet); color: white; }
.page-btn.disabled { opacity: 0.4; pointer-events: none; }

/* ── DETAIL MODAL ── */
.detail-modal .modal { max-width: 580px; }
.detail-exchange-visual {
  display: flex; gap: 16px; align-items: center;
  background: var(--surface); border-radius: var(--radius-lg); padding: 20px;
  margin-bottom: 20px;
}
.detail-skill-box {
  flex: 1; background: white; border-radius: var(--radius-md); padding: 16px;
  border: 1px solid var(--border); text-align: center;
}
.detail-skill-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-muted); font-weight: 600; margin-bottom: 6px; }
.detail-skill-name { font-family: var(--font-display); font-size: 1.1rem; font-weight: 700; color: var(--ink); }
.detail-arrow-circle {
  width: 36px; height: 36px; border-radius: 50%; flex-shrink: 0;
  background: var(--violet); color: white;
  display: flex; align-items: center; justify-content: center; font-size: 15px;
}

@media (max-width: 1024px) { .barter-layout { grid-template-columns: 1fr; } }
@media (max-width: 640px) { .barter-cards-grid { grid-template-columns: 1fr; } .page-hero-inner { grid-template-columns: 1fr; } }
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav" id="mainNav">
  <div class="nav-inner">
    <a href="index.html" class="nav-logo">
      <div class="nav-logo-mark">G&G</div>
      <span class="nav-logo-text">Grit&Gigs</span>
    </a>
    <div class="nav-links">
      <a href="index.html#how-it-works">How it works</a>
      <a href="barter.html" style="color:var(--violet);font-weight:600;">Skill Exchange</a>
      <a href="freelance.html">Freelance</a>
      <a href="index.html#about">About</a>
    </div>
    <div class="nav-actions">
      <button class="btn btn-secondary btn-sm" onclick="openModal('loginModal')">Sign in</button>
      <button class="btn btn-primary btn-sm" onclick="openModal('signupModal')">Join free</button>
    </div>
    <div class="nav-hamburger">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- PAGE HERO -->
<section class="page-hero">
  <div class="page-hero-bg"></div>
  <div class="page-hero-grid"></div>
  <div class="page-hero-inner">
    <div>
      <span class="badge badge-violet" style="margin-bottom:18px;">Zero money needed</span>
      <h1 class="page-hero-title">Trade skills.<br/>Build connections.</h1>
      <p class="page-hero-sub">Post what you need, offer what you have. Our AI finds your perfect match — and the exchange is completely free, forever.</p>
      <div style="display:flex;gap:12px;flex-wrap:wrap;">
        <button class="btn btn-primary btn-lg" onclick="openModal('barterModal')">Post an exchange</button>
        <a href="#exchanges" class="btn btn-lg" style="background:rgba(255,255,255,0.1);color:white;border:1.5px solid rgba(255,255,255,0.2);">Browse matches</a>
      </div>
    </div>
    <div>
      <img src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=600&q=80"
        alt="People collaborating"
        style="width:100%;border-radius:var(--radius-xl);box-shadow:var(--shadow-lg);object-fit:cover;height:320px;"/>
    </div>
  </div>
</section>

<!-- FILTERS -->
<div class="filters-bar" id="exchanges">
  <div class="filters-inner">
    <div class="filter-search">
      <input type="text" placeholder="Search skills, categories..."/>
      <button>
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
      </button>
    </div>
    <select class="filter-select">
      <option>All categories</option>
      <option>Design &amp; Creative</option>
      <option>Technology</option>
      <option>Writing &amp; Content</option>
      <option>Marketing</option>
      <option>Business</option>
      <option>Music &amp; Audio</option>
      <option>Education</option>
    </select>
    <select class="filter-select">
      <option>All locations</option>
      <option>Chennai</option>
      <option>Bangalore</option>
      <option>Mumbai</option>
      <option>Delhi</option>
      <option>Pune</option>
      <option>Hyderabad</option>
    </select>
    <select class="filter-select">
      <option>Sort: Newest first</option>
      <option>Sort: Best rated</option>
      <option>Sort: Most relevant</option>
    </select>
    <button class="btn btn-primary btn-sm" onclick="openModal('barterModal')">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      Post exchange
    </button>
  </div>
</div>

<!-- MAIN LAYOUT -->
<div class="barter-layout">
  <!-- Cards grid -->
  <div>
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;">
      <div style="font-size:0.88rem;color:var(--text-muted);">Showing <strong style="color:var(--ink);">124 active exchanges</strong></div>
      <div style="font-size:0.82rem;color:var(--text-muted);">Updated just now</div>
    </div>

    <div class="barter-cards-grid">

      <!-- Card 1 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder avatar-v">AM</div>
            <div>
              <div class="bfc-name">Arun M.</div>
              <div class="bfc-meta">Chennai · Rep 87</div>
            </div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">Logo Design</div>
            <div class="bfc-skill-cat">Design</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">React Dev</div>
            <div class="bfc-skill-cat">Technology</div>
          </div>
        </div>
        <p class="bfc-desc">Need a clean, modern logo for my SaaS product. I'll build a responsive React app or component in return. Happy to do a 1–2 week timeline.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">1 week</span><span class="bfc-tag">Remote</span></div>
          <span class="bfc-time">2h ago</span>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder avatar-g">SL</div>
            <div>
              <div class="bfc-name">Sneha L.</div>
              <div class="bfc-meta">Bangalore · Rep 92</div>
            </div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">SEO Content</div>
            <div class="bfc-skill-cat">Writing</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">UI/UX Design</div>
            <div class="bfc-skill-cat">Design</div>
          </div>
        </div>
        <p class="bfc-desc">Looking for 5 SEO blog posts (1500 words each) on tech topics. In exchange I'll design up to 5 screens in Figma with full components.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">2 weeks</span><span class="bfc-tag">Remote</span></div>
          <span class="bfc-time">5h ago</span>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder avatar-a">RK</div>
            <div>
              <div class="bfc-name">Rahul K.</div>
              <div class="bfc-meta">Mumbai · Rep 74</div>
            </div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">Video Editing</div>
            <div class="bfc-skill-cat">Video</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">Copywriting</div>
            <div class="bfc-skill-cat">Writing</div>
          </div>
        </div>
        <p class="bfc-desc">Need 3 short-form reels edited (under 90 seconds each). I'll write high-converting landing page copy or email sequences in exchange.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">1 week</span><span class="bfc-tag">Remote</span></div>
          <span class="bfc-time">1d ago</span>
        </div>
      </div>

      <!-- Card 4 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder avatar-v" style="background:#FCE8F0;color:#A0205A;">NP</div>
            <div>
              <div class="bfc-name">Nisha P.</div>
              <div class="bfc-meta">Pune · Rep 81</div>
            </div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">Python Script</div>
            <div class="bfc-skill-cat">Technology</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">Social Media</div>
            <div class="bfc-skill-cat">Marketing</div>
          </div>
        </div>
        <p class="bfc-desc">Need a Python automation script for data scraping. Will create 30 days of Instagram/LinkedIn content (graphics + captions) in exchange.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">Flexible</span><span class="bfc-tag">Remote</span></div>
          <span class="bfc-time">2d ago</span>
        </div>
      </div>

      <!-- Card 5 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder" style="background:#E8F4FF;color:#1560A8;">VT</div>
            <div>
              <div class="bfc-name">Vikram T.</div>
              <div class="bfc-meta">Hyderabad · Rep 68</div>
            </div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">Brand Strategy</div>
            <div class="bfc-skill-cat">Business</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">Flutter Dev</div>
            <div class="bfc-skill-cat">Technology</div>
          </div>
        </div>
        <p class="bfc-desc">Building a mobile app and need brand positioning + naming strategy. I'll build a Flutter mobile app (iOS/Android) for you in return.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">1 month</span><span class="bfc-tag">Remote</span></div>
          <span class="bfc-time">3d ago</span>
        </div>
      </div>

      <!-- Card 6 -->
      <div class="barter-full-card" onclick="openModal('detailModal')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder" style="background:#E0FAF2;color:#0A5A3A;">KR</div>
            <div>
              <div class="bfc-name">Kavya R.</div>
              <div class="bfc-meta">Delhi · Rep 95</div>
            </div>
          </div>
          <span class="badge badge-violet" style="font-size:0.7rem;">Top match</span>
        </div>
        <div class="bfc-exchange">
          <div>
            <div class="bfc-side-label">I need</div>
            <div class="bfc-skill-name">Web Design</div>
            <div class="bfc-skill-cat">Design</div>
          </div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div>
            <div class="bfc-side-label">I offer</div>
            <div class="bfc-skill-name">Photography</div>
            <div class="bfc-skill-cat">Creative</div>
          </div>
        </div>
        <p class="bfc-desc">Need a portfolio website designed. I'm a professional photographer and will do a full product/brand shoot (40+ photos) in exchange.</p>
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">2 weeks</span><span class="bfc-tag">Delhi only</span></div>
          <span class="bfc-time">4d ago</span>
        </div>
      </div>

    </div><!-- end grid -->

    <!-- Pagination -->
    <div class="pagination">
      <button class="page-btn disabled">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M15 18l-6-6 6-6"/></svg>
      </button>
      <button class="page-btn active">1</button>
      <button class="page-btn">2</button>
      <button class="page-btn">3</button>
      <span style="font-size:0.85rem;color:var(--text-muted);padding:0 4px;">...</span>
      <button class="page-btn">21</button>
      <button class="page-btn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M9 18l6-6-6-6"/></svg>
      </button>
    </div>
  </div><!-- end cards -->

  <!-- Sidebar -->
  <aside class="barter-sidebar">

    <!-- Match notification -->
    <div class="match-notif">
      <div style="position:relative;z-index:1;">
        <div class="match-notif-title">AI found 3 matches for you</div>
        <p class="match-notif-sub">Based on your profile, these users need what you offer and offer what you need.</p>
        <button class="btn btn-white btn-sm" onclick="openModal('signupModal')">See your matches</button>
      </div>
    </div>

    <!-- Post exchange widget -->
    <div class="sidebar-widget">
      <div class="sw-title">Post an exchange</div>
      <form class="post-form" onsubmit="event.preventDefault();showToast('Exchange posted! Finding your match now...')">
        <div class="form-group">
          <label class="form-label">I am offering</label>
          <input class="form-input" type="text" placeholder="e.g. Logo design, Copywriting" required/>
        </div>
        <div class="form-group">
          <label class="form-label">I need</label>
          <input class="form-input" type="text" placeholder="e.g. React development" required/>
        </div>
        <div class="form-group">
          <label class="form-label">Timeline</label>
          <select class="form-input">
            <option>1–3 days</option>
            <option>1 week</option>
            <option>2 weeks</option>
            <option>1 month</option>
            <option>Flexible</option>
          </select>
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;">Post exchange</button>
      </form>
    </div>

    <!-- Platform stats -->
    <div class="sidebar-widget">
      <div class="sw-title">Platform stats</div>
      <div class="sw-stats">
        <div class="sw-stat">
          <div class="sw-stat-num">9,400</div>
          <div class="sw-stat-label">Exchanges done</div>
        </div>
        <div class="sw-stat">
          <div class="sw-stat-num">124</div>
          <div class="sw-stat-label">Active now</div>
        </div>
        <div class="sw-stat">
          <div class="sw-stat-num">4.8</div>
          <div class="sw-stat-label">Avg rating</div>
        </div>
        <div class="sw-stat">
          <div class="sw-stat-num">96%</div>
          <div class="sw-stat-label">Success rate</div>
        </div>
      </div>
    </div>

    <!-- How it works -->
    <div class="sidebar-widget">
      <div class="sw-title">How barter works</div>
      <div class="how-steps">
        <div class="how-step"><div class="how-step-num">1</div><div class="how-step-text"><strong>Post your exchange</strong> — what you offer and what you need.</div></div>
        <div class="how-step"><div class="how-step-num">2</div><div class="how-step-text"><strong>AI matches you</strong> with someone who has what you need and needs what you have.</div></div>
        <div class="how-step"><div class="how-step-num">3</div><div class="how-step-text"><strong>Both confirm</strong> the terms, do the work, and leave reviews. No money changes hands.</div></div>
      </div>
    </div>

    <!-- Trending skills -->
    <div class="sidebar-widget">
      <div class="sw-title">Trending skills</div>
      <div class="trending-pills">
        <span class="trending-pill">React Dev</span>
        <span class="trending-pill">Logo Design</span>
        <span class="trending-pill">Copywriting</span>
        <span class="trending-pill">Video Editing</span>
        <span class="trending-pill">SEO</span>
        <span class="trending-pill">Flutter</span>
        <span class="trending-pill">UI/UX</span>
        <span class="trending-pill">Data Analysis</span>
        <span class="trending-pill">Photography</span>
        <span class="trending-pill">Motion Graphics</span>
      </div>
    </div>

  </aside>
</div><!-- end layout -->

<!-- ── MODALS ── -->
<div class="modal-overlay" id="signupModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('signupModal')">&times;</button>
    <div class="modal-logo"><div class="nav-logo-mark">G&G</div><span class="nav-logo-text">Grit&Gigs</span></div>
    <h2>Join for free</h2>
    <p class="modal-sub">No credit card. No hidden fees.</p>
    <form id="signupForm" onsubmit="event.preventDefault();closeModal('signupModal');showToast('Account created! Welcome to Grit&Gigs.')">
      <div class="form-row">
        <div class="form-group"><label class="form-label">First name</label><input class="form-input" type="text" placeholder="Arjun" required/></div>
        <div class="form-group"><label class="form-label">Last name</label><input class="form-input" type="text" placeholder="Kumar" required/></div>
      </div>
      <div class="form-group"><label class="form-label">Email</label><input class="form-input" type="email" placeholder="arjun@email.com" required/></div>
      <div class="form-group"><label class="form-label">Password</label><input class="form-input" type="password" placeholder="Min. 8 characters" required/></div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Create account</button>
    </form>
    <p class="modal-footer-text">Already have an account? <a onclick="closeModal('signupModal');openModal('loginModal')">Sign in</a></p>
  </div>
</div>

<div class="modal-overlay" id="loginModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('loginModal')">&times;</button>
    <div class="modal-logo"><div class="nav-logo-mark">G&G</div><span class="nav-logo-text">Grit&Gigs</span></div>
    <h2>Sign in</h2>
    <form id="loginForm" onsubmit="event.preventDefault();closeModal('loginModal');showToast('Welcome back!')">
      <div class="form-group"><label class="form-label">Email</label><input class="form-input" type="email" required/></div>
      <div class="form-group"><label class="form-label">Password</label><input class="form-input" type="password" required/></div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Sign in</button>
    </form>
    <p class="modal-footer-text">No account? <a onclick="closeModal('loginModal');openModal('signupModal')">Join free</a></p>
  </div>
</div>

<div class="modal-overlay" id="barterModal">
  <div class="modal" style="max-width:500px;">
    <button class="modal-close" onclick="closeModal('barterModal')">&times;</button>
    <h2 style="margin-bottom:6px;">Post an exchange</h2>
    <p class="modal-sub">Free forever. Get matched in minutes.</p>
    <form onsubmit="event.preventDefault();closeModal('barterModal');showToast('Exchange posted! Finding your match now...')">
      <div class="form-group"><label class="form-label">I am offering</label><input class="form-input" type="text" placeholder="e.g. React development, Logo design" required/></div>
      <div class="form-group"><label class="form-label">I need</label><input class="form-input" type="text" placeholder="e.g. SEO content, Video editing" required/></div>
      <div class="form-group"><label class="form-label">Description</label><textarea class="form-input" rows="3" placeholder="Describe what you'll deliver and what you're looking for..."></textarea></div>
      <div class="form-row">
        <div class="form-group"><label class="form-label">Timeline</label>
          <select class="form-input"><option>1–3 days</option><option>1 week</option><option>2 weeks</option><option>1 month</option><option>Flexible</option></select>
        </div>
        <div class="form-group"><label class="form-label">Your city</label><input class="form-input" type="text" placeholder="Chennai"/></div>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:13px;">Post exchange</button>
    </form>
  </div>
</div>

<!-- Exchange detail modal -->
<div class="modal-overlay detail-modal" id="detailModal">
  <div class="modal" style="max-width:560px;">
    <button class="modal-close" onclick="closeModal('detailModal')">&times;</button>
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:20px;">
      <div class="avatar-placeholder avatar-v">AM</div>
      <div>
        <div style="font-weight:600;font-size:1rem;color:var(--ink);">Arun M.</div>
        <div style="font-size:0.8rem;color:var(--text-muted);">Chennai · Reputation 87 · Member since 2025</div>
      </div>
      <div style="margin-left:auto;"><span class="stars">★★★★★</span><div style="font-size:0.72rem;color:var(--text-muted);text-align:right;">4.8 (23 trades)</div></div>
    </div>
    <div class="detail-exchange-visual">
      <div class="detail-skill-box">
        <div class="detail-skill-label">Needs</div>
        <div class="detail-skill-name">Logo Design</div>
        <div style="font-size:0.78rem;color:var(--text-muted);margin-top:4px;">Design category</div>
      </div>
      <div class="detail-arrow-circle">&#8597;</div>
      <div class="detail-skill-box">
        <div class="detail-skill-label">Offers</div>
        <div class="detail-skill-name">React Dev</div>
        <div style="font-size:0.78rem;color:var(--text-muted);margin-top:4px;">Technology</div>
      </div>
    </div>
    <div style="margin-bottom:16px;">
      <div style="font-weight:600;font-size:0.9rem;color:var(--ink);margin-bottom:6px;">Description</div>
      <p style="font-size:0.88rem;color:var(--text-secondary);line-height:1.65;">Need a clean, modern logo for my SaaS product. I'll build a responsive React app or component in return. Happy to do a 1–2 week timeline. Looking for someone who understands tech/startup brand aesthetics.</p>
    </div>
    <div style="display:flex;gap:20px;margin-bottom:20px;">
      <div><div style="font-size:0.72rem;color:var(--text-muted);margin-bottom:3px;">Timeline</div><div style="font-size:0.88rem;font-weight:600;color:var(--ink);">1 week</div></div>
      <div><div style="font-size:0.72rem;color:var(--text-muted);margin-bottom:3px;">Location</div><div style="font-size:0.88rem;font-weight:600;color:var(--ink);">Remote</div></div>
      <div><div style="font-size:0.72rem;color:var(--text-muted);margin-bottom:3px;">Posted</div><div style="font-size:0.88rem;font-weight:600;color:var(--ink);">2 hours ago</div></div>
    </div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-primary" style="flex:1;justify-content:center;" onclick="closeModal('detailModal');openModal('signupModal')">Send match request</button>
      <button class="btn btn-secondary" onclick="closeModal('detailModal')">Cancel</button>
    </div>
  </div>
</div>

<div id="toast" class="toast"></div>
<script src="js/main.js"></script>
</body>
</html>
 this is barter.html, 
 
 
 
 
 @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap');

:root {
  --ink: #0A0A0F;
  --ink-soft: #1C1C2E;
  --surface: #F7F6F2;
  --surface-2: #EFEDE8;
  --white: #FFFFFF;
  --violet: #6C3FE8;
  --violet-deep: #4A25B8;
  --violet-light: #EDE8FC;
  --gold: #E8A020;
  --gold-light: #FEF3DC;
  --success: #1A7A5E;
  --danger: #C0392B;
  --text-muted: #6B6880;
  --text-secondary: #3D3A50;
  --border: rgba(10,10,15,0.08);
  --border-strong: rgba(10,10,15,0.15);
  --shadow-sm: 0 2px 8px rgba(10,10,15,0.06);
  --shadow-md: 0 8px 32px rgba(10,10,15,0.10);
  --shadow-lg: 0 20px 60px rgba(10,10,15,0.12);
  --shadow-violet: 0 12px 40px rgba(108,63,232,0.20);
  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --radius-xl: 28px;
  --font-display: 'Syne', sans-serif;
  --font-body: 'DM Sans', sans-serif;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; font-size: 16px; }

body {
  font-family: var(--font-body);
  background: var(--surface);
  color: var(--ink);
  line-height: 1.6;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* ── TYPOGRAPHY ── */
h1, h2, h3, h4, h5 { font-family: var(--font-display); line-height: 1.15; letter-spacing: -0.02em; }
h1 { font-size: clamp(2.4rem, 5vw, 4.2rem); font-weight: 800; }
h2 { font-size: clamp(1.8rem, 3.5vw, 3rem); font-weight: 700; }
h3 { font-size: clamp(1.2rem, 2vw, 1.6rem); font-weight: 600; }
p { color: var(--text-secondary); }
a { text-decoration: none; color: inherit; }

/* ── LAYOUT ── */
.container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
.section { padding: 96px 0; }
.section-sm { padding: 60px 0; }

/* ── NAV ── */
.nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
  padding: 0 24px;
  background: rgba(247,246,242,0.88);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  transition: all 0.3s ease;
}
.nav.scrolled { background: rgba(247,246,242,0.97); box-shadow: var(--shadow-sm); }
.nav-inner {
  max-width: 1200px; margin: 0 auto;
  height: 68px; display: flex; align-items: center; justify-content: space-between;
}
.nav-logo { display: flex; align-items: center; gap: 10px; }
.nav-logo-mark {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: white;
  border: 1.5px solid rgba(108,63,232,0.12);

  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1px;

  font-family: var(--font-display);
  font-weight: 800;
  font-size: 18px;

  letter-spacing: -0.04em;

  box-shadow: 0 4px 14px rgba(10,10,15,0.06);

  transition: all 0.25s ease;
}

.nav-logo:hover .nav-logo-mark {
  transform: translateY(-1px);
  box-shadow: 0 8px 24px rgba(108,63,232,0.12);
  border-color: rgba(108,63,232,0.25);
}

.logo-g-black {
  color: #0A0A0F;
}

.logo-g-blue {
  color: var(--violet);
}

.nav-logo-text {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.15rem;
  letter-spacing: -0.04em;

  display: flex;
  align-items: center;
}

.logo-text-black {
  color: #0A0A0F;
}

.logo-text-blue {
  color: var(--violet);
  margin-left: 3px;
}

.nav-logo:hover .logo-text-blue,
.nav-logo:hover .logo-g-blue {
  text-shadow: 0 0 18px rgba(108,63,232,0.25);
}
.nav-links { display: flex; align-items: center; gap: 36px; }
.nav-links a { font-size: 0.9rem; font-weight: 500; color: var(--text-secondary); transition: color 0.2s; }
.nav-links a:hover { color: var(--violet); }
.nav-actions { display: flex; align-items: center; gap: 12px; }
.nav-hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px; }
.nav-hamburger span { width: 22px; height: 2px; background: var(--ink); border-radius: 2px; transition: all 0.3s; }

/* ── BUTTONS ── */
.btn {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 11px 22px; border-radius: var(--radius-sm);
  font-family: var(--font-body); font-weight: 500; font-size: 0.9rem;
  cursor: pointer; border: none; transition: all 0.22s ease;
  white-space: nowrap;
}
.btn-primary {
  background: var(--violet); color: white;
  box-shadow: 0 4px 14px rgba(108,63,232,0.35);
}
.btn-primary:hover { background: var(--violet-deep); transform: translateY(-1px); box-shadow: 0 6px 20px rgba(108,63,232,0.4); }
.btn-secondary { background: white; color: var(--ink); border: 1.5px solid var(--border-strong); }
.btn-secondary:hover { border-color: var(--violet); color: var(--violet); transform: translateY(-1px); }
.btn-ghost { background: transparent; color: var(--violet); }
.btn-ghost:hover { background: var(--violet-light); }
.btn-lg { padding: 14px 30px; font-size: 1rem; border-radius: var(--radius-md); }
.btn-sm { padding: 8px 16px; font-size: 0.82rem; }
.btn-white { background: white; color: var(--violet); font-weight: 600; }
.btn-white:hover { background: var(--violet-light); transform: translateY(-1px); }

/* ── BADGES ── */
.badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 5px 12px; border-radius: 100px;
  font-size: 0.78rem; font-weight: 500;
}
.badge-violet { background: var(--violet-light); color: var(--violet); }
.badge-gold { background: var(--gold-light); color: var(--gold); }
.badge-surface { background: var(--surface-2); color: var(--text-secondary); }
.badge-coming { background: #FEF3DC; color: #9B5E00; border: 1px dashed #E8A020; }

/* ── HERO ── */
.hero {
  min-height: 100vh;
  display: flex; flex-direction: column; justify-content: center;
  padding: 120px 24px 80px;
  position: relative; overflow: hidden;
}
.hero-bg {
  position: absolute; inset: 0; z-index: 0;
  background:
    radial-gradient(ellipse 60% 50% at 80% 20%, rgba(108,63,232,0.07) 0%, transparent 70%),
    radial-gradient(ellipse 40% 40% at 10% 80%, rgba(232,160,32,0.05) 0%, transparent 70%);
}
.hero-grid {
  position: absolute; inset: 0; z-index: 0; opacity: 0.035;
  background-image: linear-gradient(var(--ink) 1px, transparent 1px), linear-gradient(90deg, var(--ink) 1px, transparent 1px);
  background-size: 60px 60px;
}
.hero-inner {
  max-width: 1200px; margin: 0 auto; width: 100%; position: relative; z-index: 1;
  display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
}
.hero-eyebrow { margin-bottom: 20px; }
.hero-title { margin-bottom: 20px; }
.hero-title .accent { color: var(--violet); }
.hero-sub { font-size: 1.1rem; margin-bottom: 36px; max-width: 480px; line-height: 1.7; }
.hero-actions { display: flex; gap: 14px; flex-wrap: wrap; margin-bottom: 48px; }
.hero-stats { display: flex; gap: 36px; flex-wrap: wrap; }
.hero-stat-num { font-family: var(--font-display); font-size: 1.6rem; font-weight: 700; color: var(--ink); }
.hero-stat-label { font-size: 0.82rem; color: var(--text-muted); margin-top: 2px; }

/* Hero visual */
.hero-visual { position: relative; }
.hero-card-stack { position: relative; height: 460px; }
.hero-main-card {
  position: absolute; top: 0; left: 0; right: 0;
  background: white; border-radius: var(--radius-xl);
  box-shadow: var(--shadow-lg); overflow: hidden;
  border: 1px solid var(--border);
}
.hero-video-thumb {
  width: 100%; height: 240px; object-fit: cover;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  display: flex; align-items: center; justify-content: center;
  position: relative; overflow: hidden;
}
.hero-video-thumb video { width: 100%; height: 100%; object-fit: cover; }
.play-btn {
  position: absolute;
  width: 52px; height: 52px; border-radius: 50%;
  background: rgba(255,255,255,0.92); backdrop-filter: blur(10px);
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; transition: transform 0.2s;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
}
.play-btn:hover { transform: scale(1.08); }
.play-btn svg { margin-left: 3px; }
.hero-card-body { padding: 20px 24px; }
.hero-card-meta { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
.hero-user { display: flex; align-items: center; gap: 10px; }
.avatar { width: 36px; height: 36px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }
.avatar-placeholder {
  width: 36px; height: 36px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-size: 13px; font-weight: 700;
}
.avatar-v { background: var(--violet-light); color: var(--violet); }
.avatar-g { background: #E1F5EE; color: #0F6E56; }
.avatar-a { background: var(--gold-light); color: var(--gold); }
.user-name { font-size: 0.85rem; font-weight: 600; color: var(--ink); }
.user-meta { font-size: 0.75rem; color: var(--text-muted); }
.stars { color: #F59E0B; font-size: 0.8rem; letter-spacing: 1px; }

.hero-float-card {
  position: absolute; background: white; border-radius: var(--radius-lg);
  padding: 14px 18px; box-shadow: var(--shadow-md); border: 1px solid var(--border);
  animation: float 4s ease-in-out infinite;
}
.hero-float-card:nth-child(2) { bottom: 80px; right: -20px; animation-delay: -2s; }
.hero-float-card:nth-child(3) { bottom: 0; left: -20px; animation-delay: -1s; animation-duration: 5s; }
@keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-10px)} }
.float-label { font-size: 0.72rem; color: var(--text-muted); margin-bottom: 4px; }
.float-val { font-family: var(--font-display); font-size: 1.1rem; font-weight: 700; color: var(--ink); }
.float-sub { font-size: 0.72rem; color: var(--success); font-weight: 500; }

/* ── SECTION HEADER ── */
.section-header { text-align: center; max-width: 620px; margin: 0 auto 64px; }
.section-header .badge { margin-bottom: 16px; }
.section-header h2 { margin-bottom: 14px; }
.section-header p { font-size: 1.05rem; }

/* ── HOW IT WORKS ── */
.how-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 28px; }
.how-card {
  background: white; border-radius: var(--radius-xl);
  overflow: hidden; border: 1px solid var(--border);
  transition: all 0.3s ease; position: relative;
}
.how-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-md); }
.how-card-video {
  width: 100%; height: 180px; overflow: hidden; position: relative;
  background: #0A0A0F;
}
.how-card-video video { width: 100%; height: 100%; object-fit: cover; opacity: 0.85; }
.how-card-video-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to bottom, transparent 40%, rgba(10,10,15,0.6));
}
.how-card-num {
  position: absolute; top: 16px; left: 16px;
  width: 32px; height: 32px; border-radius: 8px;
  background: white; color: var(--violet);
  font-family: var(--font-display); font-size: 14px; font-weight: 700;
  display: flex; align-items: center; justify-content: center;
}
.how-card-body { padding: 24px; }
.how-card-title { font-size: 1.1rem; font-weight: 700; margin-bottom: 8px; color: var(--ink); }
.how-card-desc { font-size: 0.9rem; line-height: 1.65; color: var(--text-secondary); }

/* ── SYSTEMS ── */
.systems-tabs { display: flex; gap: 8px; background: white; border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 6px; margin-bottom: 40px; max-width: 500px; }
.sys-tab {
  flex: 1; padding: 10px 20px; border-radius: var(--radius-md);
  font-family: var(--font-body); font-size: 0.9rem; font-weight: 500;
  cursor: pointer; border: none; background: transparent; color: var(--text-muted);
  transition: all 0.2s;
}
.sys-tab.active { background: var(--violet); color: white; box-shadow: 0 4px 12px rgba(108,63,232,0.3); }
.sys-tab:hover:not(.active) { color: var(--ink); background: var(--surface-2); }
.sys-panel { display: none; }
.sys-panel.active { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
.sys-content h2 { margin-bottom: 16px; }
.sys-content p { margin-bottom: 28px; font-size: 1rem; line-height: 1.75; }
.sys-steps { display: flex; flex-direction: column; gap: 16px; margin-bottom: 32px; }
.sys-step { display: flex; gap: 14px; align-items: flex-start; }
.sys-step-dot {
  width: 28px; height: 28px; border-radius: 50%; flex-shrink: 0;
  background: var(--violet-light); color: var(--violet);
  font-family: var(--font-display); font-size: 12px; font-weight: 700;
  display: flex; align-items: center; justify-content: center; margin-top: 2px;
}
.sys-step-text { font-size: 0.92rem; color: var(--text-secondary); line-height: 1.5; }
.sys-step-text strong { color: var(--ink); font-weight: 600; }

.sys-visual {
  background: white; border-radius: var(--radius-xl);
  overflow: hidden; border: 1px solid var(--border);
  box-shadow: var(--shadow-md);
}
.sys-visual-video { width: 100%; height: 260px; overflow: hidden; position: relative; background: #0D0D1A; }
.sys-visual-video video { width: 100%; height: 100%; object-fit: cover; }
.sys-visual-footer { padding: 20px 24px; }

/* ── SERVICES GRID ── */
.services-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 20px; }
.service-card {
  background: white; border-radius: var(--radius-lg);
  overflow: hidden; border: 1px solid var(--border);
  transition: all 0.3s ease; cursor: pointer;
}
.service-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-md); border-color: rgba(108,63,232,0.2); }
.service-card-img {
  width: 100%; height: 140px; object-fit: cover;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  overflow: hidden; position: relative;
}
.service-card-img img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s ease; }
.service-card:hover .service-card-img img { transform: scale(1.06); }
.service-card-body { padding: 16px; }
.service-card-seller { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
.service-card-seller-name { font-size: 0.8rem; font-weight: 500; color: var(--ink); }
.service-card-title { font-size: 0.88rem; color: var(--text-secondary); line-height: 1.45; margin-bottom: 10px; }
.service-card-footer { display: flex; align-items: center; justify-content: space-between; border-top: 1px solid var(--border); padding-top: 10px; }
.service-card-rating { display: flex; align-items: center; gap: 4px; font-size: 0.78rem; font-weight: 600; color: var(--ink); }
.service-card-price { font-family: var(--font-display); font-size: 0.9rem; font-weight: 700; color: var(--violet); }

/* ── BARTER CARDS ── */
.barter-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; }
.barter-card {
  background: white; border-radius: var(--radius-lg);
  padding: 22px; border: 1px solid var(--border);
  transition: all 0.3s ease;
}
.barter-card:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }
.barter-card-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 16px; }
.barter-user-info { display: flex; gap: 10px; align-items: center; }
.barter-name { font-weight: 600; font-size: 0.88rem; color: var(--ink); }
.barter-loc { font-size: 0.75rem; color: var(--text-muted); }
.barter-exchange {
  display: flex; gap: 12px; align-items: center;
  background: var(--surface); border-radius: var(--radius-md); padding: 14px;
  margin-bottom: 16px;
}
.barter-side { flex: 1; }
.barter-label { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-muted); font-weight: 600; margin-bottom: 4px; }
.barter-skill { font-size: 0.92rem; font-weight: 600; color: var(--ink); }
.barter-arrow {
  width: 28px; height: 28px; border-radius: 50%;
  background: var(--violet-light); color: var(--violet);
  display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  font-size: 13px;
}
.barter-card-footer { display: flex; align-items: center; justify-content: space-between; }

/* ── CTA SECTION ── */
.cta-section {
  background: var(--ink); border-radius: var(--radius-xl); margin: 0 24px;
  padding: 80px 60px; text-align: center; position: relative; overflow: hidden;
}
.cta-section h2 { color: white; margin-bottom: 16px; }
.cta-section p { color: rgba(255,255,255,0.65); font-size: 1.05rem; margin-bottom: 36px; }
.cta-bg {
  position: absolute; inset: 0; z-index: 0;
  background: radial-gradient(ellipse 60% 80% at 50% 50%, rgba(108,63,232,0.25) 0%, transparent 70%);
}
.cta-inner { position: relative; z-index: 1; }

/* ── FOOTER ── */
.footer {
  background: var(--ink); color: rgba(255,255,255,0.6);
  padding: 64px 24px 32px;
}
.footer-grid { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 48px; margin-bottom: 48px; }
.footer-brand p { font-size: 0.9rem; line-height: 1.7; max-width: 280px; margin-top: 16px; color: rgba(255,255,255,0.5); }
.footer-col h4 { color: white; font-family: var(--font-display); font-size: 0.9rem; font-weight: 600; margin-bottom: 16px; }
.footer-col a { display: block; font-size: 0.85rem; color: rgba(255,255,255,0.5); margin-bottom: 10px; transition: color 0.2s; }
.footer-col a:hover { color: white; }
.footer-bottom { max-width: 1200px; margin: 0 auto; padding-top: 28px; border-top: 1px solid rgba(255,255,255,0.08); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
.footer-bottom p { font-size: 0.82rem; }


/* ── FOOTER LOGO FIX ── */

.footer .nav-logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.footer .nav-logo-mark {
  width: 38px;
  height: 38px;
  min-width: 38px;

  border-radius: 10px;

  background: white;

  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1px;

  font-size: 15px;

  flex-shrink: 0;
}

.footer .nav-logo-text {
  display: flex;
  align-items: center;

  font-size: 1.05rem;
  font-weight: 800;
  line-height: 1;
}


/* ── AUTH MODALS ── */
.modal-overlay {
  position: fixed; inset: 0; z-index: 2000;
  background: rgba(10,10,15,0.5); backdrop-filter: blur(8px);
  display: flex; align-items: center; justify-content: center; padding: 24px;
  opacity: 0; pointer-events: none; transition: opacity 0.25s;
}
.modal-overlay.open { opacity: 1; pointer-events: all; }
.modal {
  background: white; border-radius: var(--radius-xl);
  width: 100%; max-width: 440px; padding: 40px;
  transform: translateY(20px) scale(0.98); transition: transform 0.25s ease;
  box-shadow: var(--shadow-lg);
}
.modal-overlay.open .modal { transform: translateY(0) scale(1); }
.modal-logo { display: flex; align-items: center; gap: 10px; margin-bottom: 28px; }
.modal h2 { font-size: 1.6rem; margin-bottom: 6px; }
.modal-sub { font-size: 0.9rem; color: var(--text-muted); margin-bottom: 28px; }
.modal-close {
  position: absolute; top: 20px; right: 20px;
  width: 32px; height: 32px; border-radius: 50%;
  background: var(--surface-2); border: none; cursor: pointer;
  display: flex; align-items: center; justify-content: center; font-size: 16px;
}
.modal-close:hover { background: var(--surface); }
.modal { position: relative; }
.form-group { margin-bottom: 18px; }
.form-label { font-size: 0.85rem; font-weight: 500; color: var(--ink); margin-bottom: 6px; display: block; }
.form-input {
  width: 100%; padding: 11px 14px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); font-family: var(--font-body);
  font-size: 0.92rem; color: var(--ink); background: var(--surface);
  transition: border-color 0.2s, box-shadow 0.2s; outline: none;
}
.form-input:focus { border-color: var(--violet); box-shadow: 0 0 0 3px rgba(108,63,232,0.12); background: white; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.modal-footer-text { text-align: center; font-size: 0.85rem; color: var(--text-muted); margin-top: 20px; }
.modal-footer-text a { color: var(--violet); font-weight: 500; cursor: pointer; }
.divider-or { display: flex; align-items: center; gap: 12px; margin: 20px 0; color: var(--text-muted); font-size: 0.82rem; }
.divider-or::before, .divider-or::after { content:''; flex:1; height:1px; background: var(--border); }
.btn-google {
  width: 100%; padding: 11px; border-radius: var(--radius-sm);
  border: 1.5px solid var(--border-strong); background: white; cursor: pointer;
  display: flex; align-items: center; justify-content: center; gap: 10px;
  font-family: var(--font-body); font-size: 0.9rem; font-weight: 500; color: var(--ink);
  transition: all 0.2s;
}
.btn-google:hover { border-color: var(--violet); box-shadow: var(--shadow-sm); }

/* ── TESTIMONIALS ── */
.testimonials-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 24px; }
.testimonial-card {
  background: white; border-radius: var(--radius-lg); padding: 28px;
  border: 1px solid var(--border); position: relative;
}
.testimonial-quote { font-size: 2.5rem; font-family: Georgia, serif; color: var(--violet-light); line-height: 1; margin-bottom: 12px; }
.testimonial-text { font-size: 0.93rem; line-height: 1.7; color: var(--text-secondary); margin-bottom: 20px; }
.testimonial-user { display: flex; align-items: center; gap: 12px; }
.testimonial-name { font-weight: 600; font-size: 0.88rem; color: var(--ink); }
.testimonial-role { font-size: 0.78rem; color: var(--text-muted); }

/* ── TRUST BAR ── */
.trust-bar {
  background: white; border-top: 1px solid var(--border); border-bottom: 1px solid var(--border);
  padding: 20px 0; overflow: hidden;
}
.trust-track {
  display: flex; gap: 60px; align-items: center;
  animation: marquee 30s linear infinite; width: max-content;
}
.trust-track:hover { animation-play-state: paused; }
@keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }
.trust-item { display: flex; align-items: center; gap: 10px; white-space: nowrap; }
.trust-item-label { font-size: 0.82rem; font-weight: 600; color: var(--text-muted); }
.trust-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--border-strong); }

/* ── CATEGORY PILLS ── */
.categories-scroll { display: flex; gap: 10px; overflow-x: auto; padding-bottom: 4px; margin-bottom: 32px; scrollbar-width: none; }
.categories-scroll::-webkit-scrollbar { display: none; }
.cat-pill {
  display: inline-flex; align-items: center; gap: 8px; padding: 9px 18px;
  border-radius: 100px; border: 1.5px solid var(--border); background: white;
  font-size: 0.85rem; font-weight: 500; color: var(--text-secondary);
  cursor: pointer; white-space: nowrap; transition: all 0.2s; flex-shrink: 0;
}
.cat-pill:hover, .cat-pill.active { border-color: var(--violet); color: var(--violet); background: var(--violet-light); }
.cat-pill-icon { font-size: 1rem; }

/* ── COMING SOON BADGE ── */
.coming-soon-overlay {
  position: absolute; inset: 0; background: rgba(247,246,242,0.9); backdrop-filter: blur(4px);
  display: flex; align-items: center; justify-content: center; border-radius: var(--radius-xl);
  z-index: 10;
}

/* ── DASHBOARD PREVIEW ── */
.dashboard-preview {
  background: var(--ink); border-radius: var(--radius-xl); overflow: hidden;
  box-shadow: var(--shadow-lg); border: 1px solid rgba(255,255,255,0.06);
}
.db-topbar {
  background: rgba(255,255,255,0.04); border-bottom: 1px solid rgba(255,255,255,0.06);
  padding: 14px 20px; display: flex; align-items: center; gap: 8px;
}
.db-dot { width: 11px; height: 11px; border-radius: 50%; }
.db-body { padding: 24px; display: grid; grid-template-columns: 200px 1fr; gap: 20px; min-height: 300px; }
.db-sidebar { display: flex; flex-direction: column; gap: 4px; }
.db-nav-item {
  padding: 10px 14px; border-radius: var(--radius-sm); font-size: 0.82rem;
  color: rgba(255,255,255,0.5); cursor: pointer; transition: all 0.2s; font-weight: 500;
}
.db-nav-item.active { background: rgba(108,63,232,0.25); color: white; }
.db-nav-item:hover:not(.active) { background: rgba(255,255,255,0.05); color: rgba(255,255,255,0.8); }
.db-main { display: flex; flex-direction: column; gap: 16px; }
.db-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; }
.db-stat-card {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.07);
  border-radius: var(--radius-md); padding: 16px;
}
.db-stat-label { font-size: 0.72rem; color: rgba(255,255,255,0.4); margin-bottom: 6px; text-transform: uppercase; letter-spacing: 0.05em; }
.db-stat-val { font-family: var(--font-display); font-size: 1.4rem; font-weight: 700; color: white; }
.db-stat-change { font-size: 0.72rem; color: #1A7A5E; margin-top: 4px; }

/* ── ANIMATIONS ── */
@keyframes fadeUp { from{opacity:0;transform:translateY(24px)} to{opacity:1;transform:translateY(0)} }
@keyframes fadeIn { from{opacity:0} to{opacity:1} }
.anim-fade-up { animation: fadeUp 0.6s ease both; }
.anim-delay-1 { animation-delay: 0.1s; }
.anim-delay-2 { animation-delay: 0.2s; }
.anim-delay-3 { animation-delay: 0.3s; }
.anim-delay-4 { animation-delay: 0.4s; }

/* ── RESPONSIVE ── */
@media (max-width: 1024px) {
  .hero-inner { grid-template-columns: 1fr; }
  .hero-visual { display: none; }
  .how-grid { grid-template-columns: repeat(2,1fr); }
  .services-grid { grid-template-columns: repeat(2,1fr); }
  .barter-grid { grid-template-columns: repeat(2,1fr); }
  .testimonials-grid { grid-template-columns: 1fr 1fr; }
  .footer-grid { grid-template-columns: 1fr 1fr; }
  .sys-panel.active { grid-template-columns: 1fr; }
  .sys-visual { order: -1; }
}
@media (max-width: 768px) {
  .nav-links, .nav-actions .btn-secondary { display: none; }
  .nav-hamburger { display: flex; }
  .how-grid { grid-template-columns: 1fr; }
  .services-grid { grid-template-columns: repeat(2,1fr); }
  .barter-grid { grid-template-columns: 1fr; }
  .testimonials-grid { grid-template-columns: 1fr; }
  .footer-grid { grid-template-columns: 1fr; gap: 32px; }
  .cta-section { padding: 52px 28px; }
  .section { padding: 64px 0; }
  .hero { padding: 100px 24px 60px; }
  .db-body { grid-template-columns: 1fr; }
  .db-sidebar { flex-direction: row; overflow-x: auto; }
  .systems-tabs { max-width: 100%; }
}
@media (max-width: 480px) {
  .services-grid { grid-template-columns: 1fr; }
  .form-row { grid-template-columns: 1fr; }
  .hero-stats { gap: 24px; }
}

/* ── NOTIFICATION TOAST ── */
.toast {
  position: fixed; bottom: 24px; right: 24px; z-index: 3000;
  background: var(--ink); color: white;
  padding: 14px 20px; border-radius: var(--radius-md);
  font-size: 0.88rem; box-shadow: var(--shadow-lg);
  transform: translateY(80px); opacity: 0; transition: all 0.35s ease;
  max-width: 320px;
}
.toast.show { transform: translateY(0); opacity: 1; }
.toast strong { color: white; }

/* ── SEARCH BAR ── */
.search-bar {
  display: flex; align-items: center; background: white;
  border: 2px solid var(--border-strong); border-radius: var(--radius-md);
  overflow: hidden; transition: border-color 0.2s, box-shadow 0.2s;
  max-width: 500px;
}
.search-bar:focus-within { border-color: var(--violet); box-shadow: 0 0 0 4px rgba(108,63,232,0.1); }
.search-bar input {
  flex: 1; padding: 12px 16px; border: none; outline: none;
  font-family: var(--font-body); font-size: 0.93rem; color: var(--ink); background: transparent;
}
.search-bar button {
  padding: 10px 18px; background: var(--violet); border: none; cursor: pointer;
  color: white; font-family: var(--font-body); font-size: 0.88rem; font-weight: 600;
  transition: background 0.2s; white-space: nowrap;
}
.search-bar button:hover { background: var(--violet-deep); }

/* ── MOBILE NAV MENU ── */
.mobile-menu {
  display: none; position: fixed; top: 68px; left: 0; right: 0; z-index: 999;
  background: white; border-bottom: 1px solid var(--border); padding: 20px 24px;
  box-shadow: var(--shadow-md);
}
.mobile-menu.open { display: block; }
.mobile-menu a { display: block; padding: 12px 0; font-weight: 500; color: var(--text-secondary); border-bottom: 1px solid var(--border); }
.mobile-menu a:last-child { border-bottom: none; }
.mobile-menu .btn { width: 100%; justify-content: center; margin-top: 12px; }

/* ── FADE UP SCROLL TRIGGER ── */
.anim-fade-up {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.anim-fade-up.visible {
  opacity: 1;
  transform: translateY(0);
}

/* ── SERVICE MODAL fix ── */
#serviceModal .modal {
  padding: 28px;
}
#serviceModal .modal-close {
  position: absolute;
  top: 14px; right: 14px;
  width: 30px; height: 30px;
  border-radius: 50%;
  background: var(--surface-2);
  border: none; cursor: pointer;
  font-size: 18px;
  display: flex; align-items: center; justify-content: center;
  z-index: 10;
}

/* ── BARTER CARDS GRID ── */
.barter-cards-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 18px;
  margin-bottom: 32px;
}
@media(max-width: 680px) { .barter-cards-grid { grid-template-columns: 1fr; } }

/* ── SERVICES LIST (freelance page) dynamic ── */
.services-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
 this is public/css/main.css,
 
 
 
 // ═══════════════════════════════════════════════════════
//  SwiftExchange — main.js  (fully wired to backend)
// ═══════════════════════════════════════════════════════
const API = '/api';

/* ── helpers ── */
const $  = (sel, ctx = document) => ctx.querySelector(sel);
const $$ = (sel, ctx = document) => [...ctx.querySelectorAll(sel)];
const gT = () => localStorage.getItem('se_token');
const gU = () => JSON.parse(localStorage.getItem('se_user') || 'null');
const sU = u  => localStorage.setItem('se_user', JSON.stringify(u));

async function api(endpoint, opts = {}) {
  try {
    const r = await fetch(API + endpoint, {
      ...opts,
      headers: {
        'Content-Type': 'application/json',
        ...(gT() && { Authorization: 'Bearer ' + gT() }),
        ...opts.headers,
      },
    });
    return r.json();
  } catch (e) {
    return { success: false, message: 'Cannot reach server. Make sure backend is running on port 5000.' };
  }
}

/* ── toast ── */
function showToast(msg, type = 'info') {
  let t = document.getElementById('toast');
  if (!t) { t = document.createElement('div'); t.id = 'toast'; document.body.appendChild(t); }
  t.style.cssText = `position:fixed;bottom:24px;right:24px;z-index:9999;padding:13px 18px;border-radius:12px;font-size:0.86rem;font-family:'DM Sans',sans-serif;max-width:300px;line-height:1.5;box-shadow:0 8px 32px rgba(0,0,0,0.18);transform:translateY(80px);opacity:0;transition:all 0.32s ease;`;
  t.style.background = type === 'error' ? '#C0392B' : type === 'success' ? '#1A7A5E' : '#1C1C2E';
  t.style.color = 'white';
  t.innerHTML = msg;
  requestAnimationFrame(() => { t.style.transform = 'translateY(0)'; t.style.opacity = '1'; });
  setTimeout(() => { t.style.transform = 'translateY(80px)'; t.style.opacity = '0'; }, 3500);
}

/* ── modal ── */
window.openModal = function(id) {
  const m = document.getElementById(id);
  if (m) { m.classList.add('open'); document.body.style.overflow = 'hidden'; }
};
window.closeModal = function(id) {
  const m = document.getElementById(id);
  if (m) { m.classList.remove('open'); document.body.style.overflow = ''; }
};
$$('.modal-overlay').forEach(o => o.addEventListener('click', e => { if (e.target === o) closeModal(o.id); }));
document.addEventListener('keydown', e => { if (e.key === 'Escape') $$('.modal-overlay.open').forEach(m => closeModal(m.id)); });

/* ── nav scroll ── */
const nav = $('.nav');
window.addEventListener('scroll', () => nav?.classList.toggle('scrolled', scrollY > 20));

/* ── mobile menu ── */
const hamburger = $('.nav-hamburger');
const mobileMenu = document.getElementById('mobileMenu');
hamburger?.addEventListener('click', () => mobileMenu?.classList.toggle('open'));
document.addEventListener('click', e => {
  if (!hamburger?.contains(e.target) && !mobileMenu?.contains(e.target)) mobileMenu?.classList.remove('open');
});

/* ── smooth scroll ── */
$$('a[href^="#"]').forEach(a => a.addEventListener('click', e => {
  const t = document.querySelector(a.getAttribute('href'));
  if (t) { e.preventDefault(); t.scrollIntoView({ behavior: 'smooth', block: 'start' }); }
}));

/* ── category pills ── */
$$('.cat-pill').forEach(p => p.addEventListener('click', () => {
  $$('.cat-pill').forEach(x => x.classList.remove('active'));
  p.classList.add('active');
}));

/* ── counter animation ── */
const counterObs = new IntersectionObserver(entries => {
  entries.forEach(en => {
    if (en.isIntersecting && !en.target.dataset.animated) {
      en.target.dataset.animated = 'true';
      const target = parseInt(en.target.dataset.target);
      const suffix = en.target.dataset.suffix || '';
      const dur = 1800;
      const start = performance.now();
      const tick = now => {
        const p = Math.min((now - start) / dur, 1);
        const ease = 1 - Math.pow(1 - p, 3);
        en.target.textContent = Math.floor(ease * target).toLocaleString('en-IN') + suffix;
        if (p < 1) requestAnimationFrame(tick);
      };
      requestAnimationFrame(tick);
    }
  });
}, { threshold: 0.5 });
$$('[data-target]').forEach(el => counterObs.observe(el));

/* ── fade-up animation ── */
const fadeObs = new IntersectionObserver(entries => {
  entries.forEach(en => { if (en.isIntersecting) en.target.classList.add('visible'); });
}, { threshold: 0.08 });
$$('.anim-fade-up').forEach(el => fadeObs.observe(el));

/* ── systems tabs ── */
$$('.sys-tab').forEach(tab => tab.addEventListener('click', () => {
  $$('.sys-tab').forEach(t => t.classList.remove('active'));
  $$('.sys-panel').forEach(p => p.classList.remove('active'));
  tab.classList.add('active');
  document.getElementById(tab.dataset.tab)?.classList.add('active');
}));

/* ── expose globals ── */
window.showToast = showToast;

// ═══════════════════════════════════════════════════════
//  UPDATE NAV based on login state
// ═══════════════════════════════════════════════════════
function updateNav() {
  const user = gU();
  const actions = $('.nav-actions');
  if (!actions) return;
  if (user) {
    actions.innerHTML = `
      <a href="dashboard.html" class="btn btn-secondary btn-sm">Hi, ${user.firstName}</a>
      <button class="btn btn-primary btn-sm" onclick="doLogout()">Sign out</button>`;
  }
}
window.doLogout = function() {
  api('/auth/logout', { method: 'POST', body: JSON.stringify({ refreshToken: localStorage.getItem('se_refresh') }) });
  localStorage.clear();
  window.location.href = 'index.html';
};
updateNav();

// ═══════════════════════════════════════════════════════
//  SIGN UP
// ═══════════════════════════════════════════════════════
document.getElementById('signupForm')?.addEventListener('submit', async e => {
  e.preventDefault();
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Creating account...'; btn.disabled = true;

  const inputs = e.target.querySelectorAll('input');
  const payload = {
    firstName: inputs[0].value.trim(),
    lastName:  inputs[1].value.trim(),
    email:     inputs[2].value.trim(),
    password:  inputs[3].value,
    phone:     inputs[4]?.value?.trim() || undefined,
  };

  const data = await api('/auth/register', { method: 'POST', body: JSON.stringify(payload) });
  btn.textContent = orig; btn.disabled = false;

  if (data.success) {
    localStorage.setItem('se_token',   data.data.accessToken);
    localStorage.setItem('se_refresh', data.data.refreshToken);
    sU(data.data.user);
    closeModal('signupModal');
    showToast(`Welcome to Grit&Gigs, ${data.data.user.firstName}!`, 'success');
    setTimeout(() => window.location.href = 'dashboard.html', 1000);
  } else {
    showToast(data.message || 'Signup failed. Please try again.', 'error');
  }
});

// ═══════════════════════════════════════════════════════
//  LOGIN
// ═══════════════════════════════════════════════════════
document.getElementById('loginForm')?.addEventListener('submit', async e => {
  e.preventDefault();
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Signing in...'; btn.disabled = true;

  const email    = e.target.querySelector('input[type=email]').value.trim();
  const password = e.target.querySelector('input[type=password]').value;

  const data = await api('/auth/login', { method: 'POST', body: JSON.stringify({ email, password }) });
  btn.textContent = orig; btn.disabled = false;

  if (data.success) {
    localStorage.setItem('se_token',   data.data.accessToken);
    localStorage.setItem('se_refresh', data.data.refreshToken);
    sU(data.data.user);
    closeModal('loginModal');
    showToast(`Welcome back, ${data.data.user.firstName}!`, 'success');
    setTimeout(() => window.location.href = 'dashboard.html', 1000);
  } else {
    showToast(data.message || 'Invalid email or password.', 'error');
  }
});

// ═══════════════════════════════════════════════════════
//  POST BARTER (real)
// ═══════════════════════════════════════════════════════
document.getElementById('barterForm')?.addEventListener('submit', async e => {
  e.preventDefault();
  if (!gT()) { closeModal('barterModal'); openModal('signupModal'); return; }
  const btn = e.target.querySelector('button[type=submit]');
  const orig = btn.textContent;
  btn.textContent = 'Posting...'; btn.disabled = true;

  const inputs = e.target.querySelectorAll('input, textarea, select');
  const data = await api('/barter/requests', {
    method: 'POST',
    body: JSON.stringify({
      skillOffered: inputs[0].value,
      skillNeeded:  inputs[1].value,
      description:  inputs[2].value,
      timeline:     inputs[3].value,
      city:         inputs[4]?.value || '',
    }),
  });
  btn.textContent = orig; btn.disabled = false;
  closeModal('barterModal');
  showToast(data.success ? 'Exchange posted! Finding matches now.' : (data.message || 'Failed'), data.success ? 'success' : 'error');
});

// ═══════════════════════════════════════════════════════
//  LOAD LIVE BARTER CARDS on index page
// ═══════════════════════════════════════════════════════
async function loadLiveBarterCards() {
  const grid = document.querySelector('.barter-grid');
  if (!grid) return;
  const data = await api('/barter/requests?limit=5&sort=newest');
  if (!data.success || !data.data.requests?.length) return;

  const cards = data.data.requests.map(r => {
    const initials = ((r.user?.firstName || '?')[0] + (r.user?.lastName || '?')[0]).toUpperCase();
    const bgColors = ['avatar-v', 'avatar-g', 'avatar-a'];
    const bg = bgColors[Math.floor(Math.random() * bgColors.length)];
    const timeAgo = getTimeAgo(r.createdAt);
    return `
      <div class="barter-card">
        <div class="barter-card-top">
          <div class="barter-user-info">
            <div class="avatar-placeholder ${bg}">${initials}</div>
            <div><div class="barter-name">${r.user?.firstName || '?'} ${r.user?.lastName || ''}</div><div class="barter-loc">${r.city || 'India'}</div></div>
          </div>
          <span class="badge badge-surface">Active</span>
        </div>
        <div class="barter-exchange">
          <div class="barter-side"><div class="barter-label">I need</div><div class="barter-skill">${r.skillNeeded}</div></div>
          <div class="barter-arrow">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div class="barter-side"><div class="barter-label">I offer</div><div class="barter-skill">${r.skillOffered}</div></div>
        </div>
        <div class="barter-card-footer">
          <span style="font-size:0.78rem;color:var(--text-muted);">${timeAgo}</span>
          <button class="btn btn-primary btn-sm" onclick="matchOrLogin('${r.id}')">Match me</button>
        </div>
      </div>`;
  });

  // Add the CTA card
  cards.push(`
    <div class="barter-card" style="background:var(--violet);border-color:transparent;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;min-height:200px;">
      <div style="font-family:var(--font-display);font-size:1.2rem;font-weight:700;color:white;margin-bottom:8px;">Have a skill to offer?</div>
      <div style="font-size:0.88rem;color:rgba(255,255,255,0.75);margin-bottom:20px;line-height:1.5;">Post your exchange and get matched in minutes.</div>
      <button class="btn btn-white" onclick="if(window.gT && window.gT()){openModal('barterModal')}else{openModal('signupModal')}">Post exchange</button>
    </div>`);

  grid.innerHTML = cards.join('');
}

window.matchOrLogin = async function(requestId) {
  if (!gT()) { openModal('signupModal'); return; }
  const data = await api('/barter/matches', { method: 'POST', body: JSON.stringify({ targetRequestId: requestId }) });
  showToast(data.success ? 'Match request sent!' : (data.message || 'Post your own exchange request first.'), data.success ? 'success' : 'error');
};

// ═══════════════════════════════════════════════════════
//  LOAD LIVE SERVICES on index + freelance page
// ═══════════════════════════════════════════════════════
async function loadLiveServices() {
  const grid = document.querySelector('.services-grid');
  if (!grid) return;
  const data = await api('/services?limit=4');
  if (!data.success || !data.data.services?.length) return;

  grid.innerHTML = data.data.services.map(s => {
    const initials = ((s.seller?.firstName || '?')[0] + (s.seller?.lastName || '')[0]).toUpperCase();
    const img = s.images?.[0] || getDefaultImg(s.category);
    const price = s.packages?.[0]?.priceCredits || 0;
    const levelBadge = s.orderCount > 200 ? 'Top Rated' : s.orderCount > 50 ? 'Level 2' : s.orderCount > 10 ? 'Level 1' : 'New';
    const levelClass = levelBadge === 'Top Rated' ? 'badge-violet' : levelBadge === 'Level 2' ? 'badge-gold' : 'badge-surface';
    return `
      <div class="service-card" onclick="openServiceModal('${s.id}','${s.title.replace(/'/g,"\\'")}',${price},'${initials}','${s.seller?.firstName||'?'} ${s.seller?.lastName||''}')">
        <div class="service-card-img">
          <img src="${img}" alt="${s.title}" loading="lazy"/>
        </div>
        <div class="service-card-body">
          <div class="service-card-seller">
            <div class="avatar-placeholder avatar-v" style="width:24px;height:24px;font-size:10px;">${initials}</div>
            <span class="service-card-seller-name">${s.seller?.firstName || '?'} ${s.seller?.lastName || ''}</span>
            <span class="badge ${levelClass}" style="font-size:0.68rem;padding:2px 7px;">${levelBadge}</span>
          </div>
          <div class="service-card-title">${s.title}</div>
          <div class="service-card-footer">
            <div class="service-card-rating">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              ${s.ratingAvg?.toFixed(1) || 'New'} <span style="color:var(--text-muted);font-weight:400;">(${s.reviewCount || 0})</span>
            </div>
            <div class="service-card-price">From ₹${(price * 100).toLocaleString('en-IN')}</div>
          </div>
        </div>
      </div>`;
  }).join('');
}

// ═══════════════════════════════════════════════════════
//  SERVICE DETAIL MODAL (real — buy or login)
// ═══════════════════════════════════════════════════════
window.openServiceModal = async function(serviceId, title, price, initials, sellerName) {
  // Fetch full service details
  const data = await api('/services/' + serviceId);
  if (!data.success) { showToast('Failed to load service', 'error'); return; }
  const s = data.data.service;

  // Build modal HTML
  const modal = document.getElementById('serviceModal');
  if (!modal) return;

  const img = s.images?.[0] || getDefaultImg(s.category);
  const pkgHtml = s.packages.map(p => `
    <div style="background:var(--surface);border-radius:12px;padding:16px;border:1px solid var(--border);cursor:pointer;" onclick="selectPackage('${p.id}', ${p.priceCredits}, this)">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
        <span style="font-weight:600;font-size:0.9rem;text-transform:capitalize;">${p.packageType}</span>
        <span style="font-family:var(--font-display);font-size:1.1rem;font-weight:700;color:var(--violet);">₹${(p.priceCredits*100).toLocaleString('en-IN')}</span>
      </div>
      <div style="font-size:0.82rem;color:var(--text-secondary);margin-bottom:8px;">${p.description}</div>
      <div style="display:flex;gap:12px;font-size:0.75rem;color:var(--text-muted);">
        <span>⏱ ${p.deliveryDays} days</span><span>🔄 ${p.revisions === 999 ? 'Unlimited' : p.revisions} revisions</span>
      </div>
    </div>`).join('');

  const reviewsHtml = s.reviews?.length ? s.reviews.slice(0,3).map(r => {
    const ri = ((r.reviewer?.firstName||'?')[0]+(r.reviewer?.lastName||'')[0]).toUpperCase();
    return `<div style="padding:12px 0;border-bottom:1px solid var(--border);">
      <div style="display:flex;gap:10px;align-items:center;margin-bottom:6px;">
        <div class="avatar-placeholder avatar-v" style="width:28px;height:28px;font-size:10px;">${ri}</div>
        <span style="font-weight:600;font-size:0.84rem;">${r.reviewer?.firstName||'?'} ${r.reviewer?.lastName||''}</span>
        <span style="color:#F59E0B;margin-left:auto;">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</span>
      </div>
      <p style="font-size:0.82rem;color:var(--text-secondary);">${r.reviewText||''}</p>
    </div>`;
  }).join('') : '<div style="padding:12px 0;color:var(--muted);font-size:0.84rem;">No reviews yet — be the first buyer!</div>';

  modal.querySelector('.modal').innerHTML = `
    <button class="modal-close" onclick="closeModal('serviceModal')">×</button>
    <img src="${img}" alt="${s.title}" style="width:100%;height:200px;object-fit:cover;border-radius:14px;margin-bottom:18px;"/>
    <div style="display:flex;gap:10px;align-items:center;margin-bottom:12px;">
      <div class="avatar-placeholder avatar-v" style="width:34px;height:34px;font-size:12px;">${initials}</div>
      <div><div style="font-weight:600;font-size:0.9rem;">${sellerName}</div><div style="font-size:0.75rem;color:var(--text-muted);">${s.seller?.city||'India'} · Rep ${s.seller?.reputationScore||0}</div></div>
      <div style="margin-left:auto;"><span style="color:#F59E0B;font-weight:700;">${s.ratingAvg?.toFixed(1)||'New'}</span> <span style="color:var(--text-muted);font-size:0.8rem;">(${s.reviewCount||0})</span></div>
    </div>
    <h3 style="font-size:1.05rem;margin-bottom:8px;line-height:1.4;">${s.title}</h3>
    <p style="font-size:0.86rem;color:var(--text-secondary);line-height:1.65;margin-bottom:18px;">${s.description?.slice(0,200)}...</p>
    <div style="margin-bottom:18px;"><div style="font-weight:600;margin-bottom:10px;font-size:0.9rem;">Choose a package</div><div style="display:flex;flex-direction:column;gap:10px;" id="pkgList">${pkgHtml}</div></div>
    <input type="hidden" id="selectedPkgId" value="${s.packages?.[0]?.id||''}"/>
    <input type="hidden" id="selectedPkgPrice" value="${s.packages?.[0]?.priceCredits||0}"/>
    <input type="hidden" id="currentServiceId" value="${s.id}"/>
    <div style="margin-bottom:18px;"><div style="font-weight:600;margin-bottom:10px;font-size:0.9rem;">Your requirements</div><textarea id="orderRequirements" style="width:100%;padding:10px 12px;border-radius:8px;border:1.5px solid rgba(10,10,15,0.15);font-family:'DM Sans',sans-serif;font-size:0.86rem;outline:none;resize:vertical;" rows="3" placeholder="Describe what you need specifically..."></textarea></div>
    <button class="btn btn-primary btn-lg" style="width:100%;justify-content:center;" onclick="placeOrder()">
      Continue — ₹<span id="modalPrice">${(s.packages?.[0]?.priceCredits*100||0).toLocaleString('en-IN')}</span>
    </button>
    <div style="margin-top:16px;border-top:1px solid var(--border);padding-top:16px;"><div style="font-weight:600;margin-bottom:8px;font-size:0.9rem;">Reviews</div>${reviewsHtml}</div>`;

  openModal('serviceModal');
};

window.selectPackage = function(pkgId, price, el) {
  $$('#pkgList > div').forEach(d => d.style.borderColor = 'var(--border)');
  el.style.borderColor = 'var(--violet)';
  document.getElementById('selectedPkgId').value = pkgId;
  document.getElementById('selectedPkgPrice').value = price;
  document.getElementById('modalPrice').textContent = (price * 100).toLocaleString('en-IN');
};

window.placeOrder = async function() {
  if (!gT()) { closeModal('serviceModal'); openModal('signupModal'); return; }
  const serviceId = document.getElementById('currentServiceId').value;
  const packageId = document.getElementById('selectedPkgId').value;
  const requirements = document.getElementById('orderRequirements').value;
  if (!packageId) { showToast('Please select a package', 'error'); return; }

  const btn = document.querySelector('#serviceModal button.btn-primary');
  const orig = btn.textContent; btn.textContent = 'Placing order...'; btn.disabled = true;

  const data = await api('/orders', { method: 'POST', body: JSON.stringify({ serviceId, packageId, requirements }) });
  btn.textContent = orig; btn.disabled = false;

  if (data.success) {
    closeModal('serviceModal');
    showToast('Order placed successfully! Check your dashboard.', 'success');
    setTimeout(() => window.location.href = 'dashboard.html', 1500);
  } else {
    showToast(data.message || 'Failed to place order', 'error');
  }
};

// ═══════════════════════════════════════════════════════
//  FREELANCE PAGE — load real services + filters
// ═══════════════════════════════════════════════════════
async function loadFreelanceServices(category = '', q = '', sort = 'relevant') {
  const grid = document.querySelector('.services-list');
  if (!grid) return;
  grid.innerHTML = '<div style="text-align:center;padding:40px;color:var(--text-muted);">Loading services...</div>';

  let endpoint = '/services?limit=10';
  if (category) endpoint += '&category=' + encodeURIComponent(category);
  if (q) endpoint += '&q=' + encodeURIComponent(q);
  if (sort) endpoint += '&sort=' + sort;

  const data = await api(endpoint);
  if (!data.success) { grid.innerHTML = '<div style="text-align:center;padding:40px;color:var(--text-muted);">Failed to load services.</div>'; return; }

  const svcs = data.data.services;
  if (!svcs.length) { grid.innerHTML = '<div style="text-align:center;padding:40px;color:var(--text-muted);">No services found. Try a different search.</div>'; return; }

  grid.innerHTML = svcs.map(s => {
    const initials = ((s.seller?.firstName||'?')[0]+(s.seller?.lastName||'')[0]).toUpperCase();
    const img = s.images?.[0] || getDefaultImg(s.category);
    const price = s.packages?.[0]?.priceCredits || 0;
    const levelBadge = s.orderCount > 200 ? 'Top Rated' : s.orderCount > 50 ? 'Level 2' : s.orderCount > 10 ? 'Level 1' : 'New';
    const levelClass = levelBadge === 'Top Rated' ? 'badge-violet' : levelBadge === 'Level 2' ? 'badge-gold' : 'badge-surface';
    return `
      <div class="service-list-card" onclick="openServiceModal('${s.id}','${s.title.replace(/'/g,"\\'")}',${price},'${initials}','${(s.seller?.firstName||'?')+' '+(s.seller?.lastName||'')}')">
        <div class="slc-img"><img src="${img}" alt="${s.title}" loading="lazy"/></div>
        <div class="slc-body">
          <div class="slc-seller">
            <div class="avatar-placeholder avatar-v" style="width:28px;height:28px;font-size:11px;">${initials}</div>
            <span class="slc-seller-name">${s.seller?.firstName||'?'} ${s.seller?.lastName||''}</span>
            <span class="badge ${levelClass}" style="font-size:0.68rem;padding:2px 8px;">${levelBadge}</span>
          </div>
          <div class="slc-title">${s.title}</div>
          <p class="slc-desc">${s.description?.slice(0,120)||''}...</p>
          <div class="slc-footer">
            <div class="slc-rating">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="#F59E0B"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              <span class="slc-rating-num">${s.ratingAvg?.toFixed(1)||'New'}</span>
              <span class="slc-rating-count">(${s.reviewCount||0})</span>
            </div>
            <div class="slc-meta">
              <span class="slc-meta-item">⏱ ${s.packages?.[0]?.deliveryDays||'?'} day delivery</span>
            </div>
          </div>
        </div>
        <div class="slc-price-area">
          <div class="slc-level"><span class="badge ${levelClass}" style="font-size:0.68rem;">${levelBadge}</span></div>
          <div><div class="slc-from">Starting from</div><div class="slc-price">₹${(price*100).toLocaleString('en-IN')}</div><div class="slc-price-sub">${price} credits</div></div>
          <button class="btn btn-primary btn-sm" onclick="event.stopPropagation();openServiceModal('${s.id}','${s.title.replace(/'/g,"\\'")}',${price},'${initials}','${(s.seller?.firstName||'?')+' '+(s.seller?.lastName||'')}')">View</button>
        </div>
      </div>`;
  }).join('');

  // update count
  const countEl = document.querySelector('.services-count');
  if (countEl) countEl.innerHTML = `Showing <strong>${data.data.total} services</strong>${category ? ' in ' + category : ''}`;
}

// ═══════════════════════════════════════════════════════
//  BARTER PAGE — load real exchanges
// ═══════════════════════════════════════════════════════
async function loadBarterPage(q = '', category = '', city = '') {
  const grid = document.querySelector('.barter-cards-grid');
  if (!grid) return;
  grid.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:40px;color:var(--text-muted);">Loading exchanges...</div>';

  let endpoint = '/barter/requests?limit=12&sort=newest';
  if (q) endpoint += '&q=' + encodeURIComponent(q);
  if (category) endpoint += '&category=' + encodeURIComponent(category);
  if (city) endpoint += '&city=' + encodeURIComponent(city);

  const data = await api(endpoint);
  if (!data.success) { grid.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:40px;color:var(--text-muted);">Failed to load. Is the backend running?</div>'; return; }

  const reqs = data.data.requests;
  if (!reqs.length) { grid.innerHTML = '<div style="grid-column:1/-1;text-align:center;padding:40px;color:var(--text-muted);">No exchanges found. Be the first to post!</div>'; return; }

  grid.innerHTML = reqs.map(r => {
    const initials = ((r.user?.firstName||'?')[0]+(r.user?.lastName||'?')[0]).toUpperCase();
    const timeAgo = getTimeAgo(r.createdAt);
    return `
      <div class="barter-full-card" onclick="openBarterDetail('${r.id}')">
        <div class="bfc-header">
          <div class="bfc-user">
            <div class="avatar-placeholder avatar-v">${initials}</div>
            <div><div class="bfc-name">${r.user?.firstName||'?'} ${r.user?.lastName||''}</div><div class="bfc-meta">${r.city||'India'} · Rep ${r.user?.reputationScore||0}</div></div>
          </div>
          <span class="badge badge-surface" style="font-size:0.7rem;">Active</span>
        </div>
        <div class="bfc-exchange">
          <div><div class="bfc-side-label">I need</div><div class="bfc-skill-name">${r.skillNeeded}</div><div class="bfc-skill-cat">${r.needCategory||''}</div></div>
          <div class="bfc-center">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M7 16V4m0 0L3 8m4-4 4 4M17 8v12m0 0 4-4m-4 4-4-4"/></svg>
          </div>
          <div><div class="bfc-side-label">I offer</div><div class="bfc-skill-name">${r.skillOffered}</div><div class="bfc-skill-cat">${r.offerCategory||''}</div></div>
        </div>
        ${r.description ? `<p class="bfc-desc">${r.description.slice(0,100)}...</p>` : ''}
        <div class="bfc-footer">
          <div class="bfc-tags"><span class="bfc-tag">${r.timeline}</span><span class="bfc-tag">${r.isRemote?'Remote':'Local'}</span></div>
          <span class="bfc-time">${timeAgo}</span>
        </div>
      </div>`;
  }).join('');

  const countEl = document.querySelector('.services-count, [data-barter-count]');
  if (countEl) countEl.innerHTML = `Showing <strong>${data.data.total} active exchanges</strong>`;
}

window.openBarterDetail = async function(requestId) {
  const data = await api('/barter/requests/' + requestId);
  if (!data.success) { showToast('Could not load exchange details', 'error'); return; }
  const r = data.data.request;
  const modal = document.getElementById('detailModal');
  if (!modal) return;
  const initials = ((r.user?.firstName||'?')[0]+(r.user?.lastName||'?')[0]).toUpperCase();
  modal.querySelector('.modal').innerHTML = `
    <button class="modal-close" onclick="closeModal('detailModal')">×</button>
    <div style="display:flex;gap:12px;align-items:center;margin-bottom:18px;">
      <div class="avatar-placeholder avatar-v">${initials}</div>
      <div><div style="font-weight:600;font-size:1rem;">${r.user?.firstName||'?'} ${r.user?.lastName||''}</div><div style="font-size:0.8rem;color:var(--text-muted);">${r.city||'India'} · Rep ${r.user?.reputationScore||0}</div></div>
    </div>
    <div class="detail-exchange-visual">
      <div class="detail-skill-box"><div class="detail-skill-label">Needs</div><div class="detail-skill-name">${r.skillNeeded}</div></div>
      <div class="detail-arrow-circle">⇅</div>
      <div class="detail-skill-box"><div class="detail-skill-label">Offers</div><div class="detail-skill-name">${r.skillOffered}</div></div>
    </div>
    ${r.description ? `<p style="font-size:0.88rem;color:var(--text-secondary);margin-bottom:16px;line-height:1.65;">${r.description}</p>` : ''}
    <div style="display:flex;gap:20px;margin-bottom:20px;flex-wrap:wrap;">
      <div><div style="font-size:0.72rem;color:var(--text-muted);margin-bottom:3px;">Timeline</div><div style="font-size:0.88rem;font-weight:600;">${r.timeline}</div></div>
      <div><div style="font-size:0.72rem;color:var(--text-muted);margin-bottom:3px;">Location</div><div style="font-size:0.88rem;font-weight:600;">${r.isRemote?'Remote':'Local – '+r.city}</div></div>
    </div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-primary" style="flex:1;justify-content:center;" onclick="closeModal('detailModal');matchOrLogin('${r.id}')">Send match request</button>
      <button class="btn btn-secondary" onclick="closeModal('detailModal')">Cancel</button>
    </div>`;
  openModal('detailModal');
};

// ═══════════════════════════════════════════════════════
//  UTILITIES
// ═══════════════════════════════════════════════════════
function getTimeAgo(dateStr) {
  if (!dateStr) return '';
  const diff = Date.now() - new Date(dateStr).getTime();
  const m = Math.floor(diff / 60000);
  if (m < 60) return m + 'm ago';
  const h = Math.floor(m / 60);
  if (h < 24) return h + 'h ago';
  return Math.floor(h / 24) + 'd ago';
}

function getDefaultImg(category) {
  const imgs = {
    'Design & Creative': 'https://images.unsplash.com/photo-1561070791-2526d30994b5?w=400&q=60',
    'Development': 'https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=400&q=60',
    'Writing & Content': 'https://images.unsplash.com/photo-1455390582262-044cdead277a?w=400&q=60',
    'Digital Marketing': 'https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?w=400&q=60',
    'Video & Animation': 'https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?w=400&q=60',
    'Business': 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&q=60',
    'Music & Audio': 'https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=400&q=60',
  };
  return imgs[category] || 'https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=400&q=60';
}

// ═══════════════════════════════════════════════════════
//  PAGE-SPECIFIC INIT
// ═══════════════════════════════════════════════════════
const path = window.location.pathname;

if (path.includes('index') || path === '/' || path.endsWith('/')) {
  loadLiveBarterCards();
  loadLiveServices();
}

if (path.includes('freelance')) {
  loadFreelanceServices();

  // Search bar
  document.querySelector('.search-hero-bar button')?.addEventListener('click', () => {
    const q = document.querySelector('.search-hero-bar input')?.value || '';
    loadFreelanceServices('', q);
  });
  document.querySelector('.search-hero-bar input')?.addEventListener('keydown', e => {
    if (e.key === 'Enter') { const q = e.target.value; loadFreelanceServices('', q); }
  });

  // Category cards
  $$('.cat-card').forEach(card => {
    card.addEventListener('click', () => {
      const cat = card.querySelector('.cat-card-name')?.textContent?.trim();
      if (cat) loadFreelanceServices(cat);
    });
  });

  // Sort
  document.querySelector('.sort-select')?.addEventListener('change', e => {
    const sortMap = { 'Best match':'relevant','Best rated':'rating','Price: Low to high':'price_asc','Newest first':'newest' };
    loadFreelanceServices('', '', sortMap[e.target.value] || 'relevant');
  });

  // Filter button
  document.querySelector('.filters-panel .btn-primary')?.addEventListener('click', () => {
    const cat = [...$$('.filter-option input[type=checkbox]:checked')].map(c => c.nextElementSibling?.textContent?.trim()).filter(Boolean)[0] || '';
    loadFreelanceServices(cat);
  });
}

if (path.includes('barter')) {
  loadBarterPage();

  // Search
  document.querySelector('.filter-search input')?.addEventListener('input', e => {
    loadBarterPage(e.target.value, document.querySelector('.filter-select')?.value || '');
  });

  // Category filter
  $$('.filter-select').forEach(sel => sel.addEventListener('change', () => {
    const q = document.querySelector('.filter-search input')?.value || '';
    loadBarterPage(q, $$('.filter-select')[0]?.value || '', $$('.filter-select')[1]?.value || '');
  }));
}

// Make sure serviceModal exists on all pages
if (!document.getElementById('serviceModal')) {
  const mo = document.createElement('div');
  mo.className = 'modal-overlay';
  mo.id = 'serviceModal';
  mo.innerHTML = '<div class="modal" style="max-width:580px;max-height:90vh;overflow-y:auto;"></div>';
  mo.addEventListener('click', e => { if (e.target === mo) closeModal('serviceModal'); });
  document.body.appendChild(mo);
}

// Google login note
$$('[onclick*="google"], .btn-google').forEach(btn => {
  btn.addEventListener('click', e => {
    e.preventDefault();
    showToast('Google login requires OAuth setup. Use email/password for now.', 'info');
  });
});
public/js/main.js,



// src/index.js — FIXED VERSION: exposes io on app for controllers
require('dotenv').config();
const express    = require('express');
const http       = require('http');
const { Server } = require('socket.io');
const cors       = require('cors');
const helmet     = require('helmet');
const morgan     = require('morgan');
const rateLimit  = require('express-rate-limit');
const path       = require('path');

const routes      = require('./routes/index');
const setupSocket = require('./socket');
const prisma      = require('./config/db');

const app    = express();
const server = http.createServer(app);

const io = new Server(server, {
  cors: {
    origin: '*',
    methods: ['GET', 'POST'],
    credentials: true
  }
});

// ── CRITICAL FIX: expose io on app so controllers can emit events ──
app.set('io', io);

setupSocket(io);

// ── MIDDLEWARE ──
app.use(helmet({ contentSecurityPolicy: false, crossOriginResourcePolicy: false }));
app.use(cors({
  origin: '*',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS']
}));
app.use(morgan(process.env.NODE_ENV === 'production' ? 'combined' : 'dev'));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));
app.use('/uploads', express.static(path.join(__dirname, '../uploads')));

// ── SERVE FRONTEND ──
const publicPath = path.join(__dirname, '../public');
app.use(express.static(publicPath));

// ── RATE LIMITING ──
app.use('/api', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 mins
  max: 300,
  standardHeaders: true,
  legacyHeaders: false,
  message: { success: false, message: 'Too many requests, please try again later.' }
}));
app.use('/api/auth/login',    rateLimit({ windowMs: 15 * 60 * 1000, max: 20 }));
app.use('/api/auth/register', rateLimit({ windowMs: 15 * 60 * 1000, max: 15 }));

// ── API ROUTES ──
app.use('/api', routes);

// ── HEALTH CHECK ──
app.get('/health', async (req, res) => {
  try {
    await prisma.$queryRaw`SELECT 1`;
    res.json({
      status: 'ok',
      uptime: Math.floor(process.uptime()),
      database: 'connected',
      timestamp: new Date().toISOString()
    });
  } catch (e) {
    res.status(503).json({ status: 'error', database: 'disconnected' });
  }
});

// ── FRONTEND SPA FALLBACK ──
app.get('*', (req, res) => {
  if (req.path.startsWith('/api')) {
    return res.status(404).json({
      success: false,
      message: `Route ${req.method} ${req.path} not found`
    });
  }
  res.sendFile(path.join(publicPath, 'index.html'));
});

// ── GLOBAL ERROR HANDLER ──
app.use((err, req, res, next) => {
  console.error('Unhandled error:', err.message);

  if (err.code === 'P2002') {
    return res.status(409).json({ success: false, message: 'Record already exists' });
  }
  if (err.code === 'P2025') {
    return res.status(404).json({ success: false, message: 'Record not found' });
  }
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ success: false, message: 'Invalid JSON body' });
  }

  res.status(500).json({
    success: false,
    message: process.env.NODE_ENV === 'production' ? 'Internal server error' : err.message
  });
});

// ── START SERVER ──
const PORT = parseInt(process.env.PORT) || 5000;
server.listen(PORT, () => {
  console.log('\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━');
  console.log(`  🚀 SwiftExchange running!`);
  console.log(`  🌐 http://localhost:${PORT}`);
  console.log(`  📡 API: http://localhost:${PORT}/api`);
  console.log(`  ❤️  Health: http://localhost:${PORT}/health`);
  console.log('━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n');
});

module.exports = { app, server, io }; this is src/index.js,


// src/controllers/auth.controller.js
const bcrypt = require('bcryptjs');
const { v4: uuidv4 } = require('uuid');
const prisma = require('../config/db');
const { generateAccessToken, generateRefreshToken, rotateRefreshToken } = require('../utils/jwt');
const { sendEmail } = require('../utils/email');
const { success, created, error, unauthorized, badRequest, notFound } = require('../utils/response');

// ── REGISTER ──
const register = async (req, res) => {
  try {
    const { firstName, lastName, email, password, phone, city } = req.body;

    // Check email exists
    const existing = await prisma.user.findUnique({ where: { email: email.toLowerCase() } });
    if (existing) return badRequest(res, 'An account with this email already exists');

    // Hash password
    const rounds = parseInt(process.env.BCRYPT_ROUNDS) || 12;
    const passwordHash = await bcrypt.hash(password, rounds);

    // Create user + wallet in transaction
    const user = await prisma.$transaction(async (tx) => {
      const newUser = await tx.user.create({
        data: {
          firstName,
          lastName,
          email: email.toLowerCase(),
          passwordHash,
          phone: phone || null,
          city: city || null,
        }
      });

      // Create wallet
      await tx.freelanceWallet.create({ data: { userId: newUser.id, balance: 0 } });

      // Welcome notification
      await tx.notification.create({
        data: {
          userId: newUser.id,
          type: 'WELCOME',
          title: 'Welcome to SwiftExchange!',
          message: 'Start by posting a skill exchange or browsing services.',
          linkUrl: '/dashboard',
        }
      });

      return newUser;
    });

    // Generate tokens
    const accessToken = generateAccessToken(user.id);
    const refreshToken = await generateRefreshToken(user.id);

    // Send welcome email (non-blocking)
    sendEmail(user.email, 'welcome', [user.firstName]);

    return created(res, {
      accessToken,
      refreshToken,
      user: {
        id: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        email: user.email,
        city: user.city,
        reputationScore: user.reputationScore,
        emailVerified: user.emailVerified,
      }
    }, 'Account created successfully');

  } catch (err) {
    console.error('Register error:', err);
    // Prisma unique constraint violation
    if (err.code === 'P2002') {
      const field = err.meta?.target?.[0] || 'field';
      return badRequest(res, `An account with this ${field} already exists.`);
    }
    return error(res, 'Registration failed: ' + (err.message || 'Unknown error'));
  }
};

// ── LOGIN ──
const login = async (req, res) => {
  try {
    const { email, password } = req.body;

    const user = await prisma.user.findUnique({
      where: { email: email.toLowerCase() },
      include: { freelanceWallet: { select: { balance: true } } }
    });

    if (!user) return unauthorized(res, 'Invalid email or password');
    if (!user.isActive) return unauthorized(res, 'Account has been deactivated');

    const isValid = await bcrypt.compare(password, user.passwordHash);
    if (!isValid) return unauthorized(res, 'Invalid email or password');

    // Update last login
    await prisma.user.update({
      where: { id: user.id },
      data: { lastLoginAt: new Date() }
    });

    const accessToken = generateAccessToken(user.id);
    const refreshToken = await generateRefreshToken(user.id);

    return success(res, {
      accessToken,
      refreshToken,
      user: {
        id: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        email: user.email,
        profilePhoto: user.profilePhoto,
        city: user.city,
        role: user.role,
        reputationScore: user.reputationScore,
        emailVerified: user.emailVerified,
        walletBalance: user.freelanceWallet?.balance || 0,
      }
    }, 'Login successful');

  } catch (err) {
    console.error('Login error:', err);
    return error(res, 'Login failed: ' + (err.message || 'Unknown error'));
  }
};

// ── REFRESH TOKEN ──
const refresh = async (req, res) => {
  try {
    const { refreshToken } = req.body;
    if (!refreshToken) return badRequest(res, 'Refresh token required');

    const tokens = await rotateRefreshToken(refreshToken);

    const user = await prisma.user.findUnique({
      where: { id: tokens.userId },
      select: { id: true, firstName: true, lastName: true, email: true, role: true }
    });

    return success(res, { ...tokens, user }, 'Token refreshed');
  } catch (err) {
    return unauthorized(res, err.message || 'Invalid refresh token');
  }
};

// ── LOGOUT ──
const logout = async (req, res) => {
  try {
    const { refreshToken } = req.body;
    if (refreshToken) {
      await prisma.refreshToken.deleteMany({ where: { token: refreshToken } });
    }
    return success(res, {}, 'Logged out successfully');
  } catch (err) {
    return error(res, 'Logout failed');
  }
};

// ── LOGOUT ALL DEVICES ──
const logoutAll = async (req, res) => {
  try {
    await prisma.refreshToken.deleteMany({ where: { userId: req.user.id } });
    return success(res, {}, 'Logged out from all devices');
  } catch (err) {
    return error(res, 'Logout failed');
  }
};

// ── GET CURRENT USER ──
const me = async (req, res) => {
  try {
    const user = await prisma.user.findUnique({
      where: { id: req.user.id },
      select: {
        id: true, firstName: true, lastName: true,
        email: true, phone: true, profilePhoto: true,
        bio: true, city: true, country: true, languages: true,
        skillsOffered: true, skillsNeeded: true,
        reputationScore: true, emailVerified: true,
        phoneVerified: true, kycVerified: true, role: true,
        createdAt: true, lastLoginAt: true,
        freelanceWallet: { select: { balance: true, totalEarned: true, totalWithdrawn: true } },
        _count: {
          select: {
            barterRequests: true,
            ordersAsBuyer: true,
            ordersAsSeller: true,
            reviewsReceived: true,
          }
        }
      }
    });

    if (!user) return notFound(res, 'User not found');
    return success(res, { user });
  } catch (err) {
    return error(res, 'Failed to fetch user');
  }
};

// ── REQUEST PASSWORD RESET ──
const forgotPassword = async (req, res) => {
  try {
    const { email } = req.body;
    const user = await prisma.user.findUnique({ where: { email: email.toLowerCase() } });

    // Always return success to prevent email enumeration
    if (!user) return success(res, {}, 'If that email exists, a reset link has been sent');

    // Invalidate old tokens
    await prisma.passwordReset.updateMany({
      where: { userId: user.id, used: false },
      data: { used: true }
    });

    const token = uuidv4();
    const expiresAt = new Date(Date.now() + 60 * 60 * 1000); // 1 hour

    await prisma.passwordReset.create({ data: { userId: user.id, token, expiresAt } });

    const resetUrl = `${process.env.FRONTEND_URL}/reset-password?token=${token}`;
    sendEmail(user.email, 'passwordReset', [user.firstName, resetUrl]);

    return success(res, {}, 'If that email exists, a reset link has been sent');
  } catch (err) {
    return error(res, 'Failed to process request');
  }
};

// ── RESET PASSWORD ──
const resetPassword = async (req, res) => {
  try {
    const { token, password } = req.body;

    const record = await prisma.passwordReset.findUnique({ where: { token } });
    if (!record || record.used) return badRequest(res, 'Invalid or expired reset token');
    if (new Date() > record.expiresAt) return badRequest(res, 'Reset token has expired');

    const passwordHash = await bcrypt.hash(password, parseInt(process.env.BCRYPT_ROUNDS) || 12);

    await prisma.$transaction([
      prisma.user.update({ where: { id: record.userId }, data: { passwordHash } }),
      prisma.passwordReset.update({ where: { token }, data: { used: true } }),
      // Invalidate all refresh tokens for security
      prisma.refreshToken.deleteMany({ where: { userId: record.userId } }),
    ]);

    return success(res, {}, 'Password reset successful. Please log in.');
  } catch (err) {
    return error(res, 'Password reset failed');
  }
};

// ── CHANGE PASSWORD (authenticated) ──
const changePassword = async (req, res) => {
  try {
    const { currentPassword, newPassword } = req.body;

    const user = await prisma.user.findUnique({ where: { id: req.user.id } });
    const isValid = await bcrypt.compare(currentPassword, user.passwordHash);
    if (!isValid) return badRequest(res, 'Current password is incorrect');

    const passwordHash = await bcrypt.hash(newPassword, parseInt(process.env.BCRYPT_ROUNDS) || 12);
    await prisma.user.update({ where: { id: req.user.id }, data: { passwordHash } });

    return success(res, {}, 'Password changed successfully');
  } catch (err) {
    return error(res, 'Failed to change password');
  }
};

module.exports = {
  register, login, refresh, logout, logoutAll,
  me, forgotPassword, resetPassword, changePassword
};
 this is src/controllers/auth.controller.js,
 
 // src/controllers/user.controller.js — FIXED with real file upload
const prisma = require('../config/db');
const { success, error, notFound, badRequest } = require('../utils/response');
const { uploadProfile, runMiddleware, fileUrl } = require('../middleware/upload');
const path = require('path');
const fs   = require('fs');

// ── GET PUBLIC PROFILE ──
const getProfile = async (req, res) => {
  try {
    const user = await prisma.user.findUnique({
      where: { id: req.params.id },
      select: {
        id: true, firstName: true, lastName: true,
        profilePhoto: true, bio: true, city: true, country: true,
        languages: true, skillsOffered: true, skillsNeeded: true,
        reputationScore: true, emailVerified: true, createdAt: true,
        _count: {
          select: {
            reviewsReceived: true,
            ordersAsSeller: true,
            barterRequests: true,
          }
        },
        reviewsReceived: {
          take: 5, orderBy: { createdAt: 'desc' },
          select: {
            id: true, rating: true, reviewText: true, type: true, createdAt: true,
            reviewer: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
          }
        },
        servicesAsSeller: {
          where: { status: 'ACTIVE' }, take: 6,
          select: { id: true, title: true, category: true, images: true, ratingAvg: true, reviewCount: true }
        }
      }
    });

    if (!user) return notFound(res, 'User not found');
    return success(res, { user });
  } catch (err) {
    return error(res, 'Failed to fetch profile');
  }
};

// ── UPDATE MY PROFILE (text fields) ──
const updateProfile = async (req, res) => {
  try {
    const {
      firstName, lastName, bio, city, country,
      languages, skillsOffered, skillsNeeded,
      phone
    } = req.body;

    const updated = await prisma.user.update({
      where: { id: req.user.id },
      data: {
        ...(firstName && { firstName }),
        ...(lastName && { lastName }),
        ...(bio !== undefined && { bio }),
        ...(city !== undefined && { city }),
        ...(country && { country }),
        ...(phone !== undefined && { phone }),
        ...(languages && { languages: Array.isArray(languages) ? languages : [languages] }),
        ...(skillsOffered && { skillsOffered: Array.isArray(skillsOffered) ? skillsOffered : [skillsOffered] }),
        ...(skillsNeeded && { skillsNeeded: Array.isArray(skillsNeeded) ? skillsNeeded : [skillsNeeded] }),
      },
      select: {
        id: true, firstName: true, lastName: true,
        bio: true, city: true, country: true, phone: true,
        languages: true, skillsOffered: true, skillsNeeded: true,
        profilePhoto: true, reputationScore: true,
      }
    });

    return success(res, { user: updated }, 'Profile updated');
  } catch (err) {
    console.error(err);
    return error(res, 'Failed to update profile');
  }
};

// ── UPLOAD PROFILE PHOTO — REAL FILE UPLOAD ──
const uploadProfilePhoto = async (req, res) => {
  try {
    // Run multer middleware
    await runMiddleware(req, res, uploadProfile);

    if (!req.file) {
      return badRequest(res, 'No image file uploaded');
    }

    const photoUrl = fileUrl(req, req.file);

    // Delete old profile photo if it exists and is not a default
    const existingUser = await prisma.user.findUnique({
      where: { id: req.user.id },
      select: { profilePhoto: true }
    });

    if (existingUser?.profilePhoto && existingUser.profilePhoto.startsWith('/uploads/')) {
      const oldPath = path.join(__dirname, '../../', existingUser.profilePhoto);
      if (fs.existsSync(oldPath)) {
        fs.unlinkSync(oldPath);
      }
    }

    // Save URL to database
    const updated = await prisma.user.update({
      where: { id: req.user.id },
      data: { profilePhoto: photoUrl },
      select: {
        id: true, firstName: true, lastName: true,
        profilePhoto: true, email: true,
      }
    });

    return success(res, { user: updated, photoUrl }, 'Profile photo updated successfully');
  } catch (err) {
    console.error('Upload error:', err);
    return error(res, err.message || 'Failed to upload photo');
  }
};

// ── GET NOTIFICATIONS ──
const getNotifications = async (req, res) => {
  try {
    const { page = 1, limit = 20 } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const [notifications, total, unreadCount] = await Promise.all([
      prisma.notification.findMany({
        where: { userId: req.user.id },
        orderBy: { createdAt: 'desc' },
        skip,
        take: parseInt(limit),
      }),
      prisma.notification.count({ where: { userId: req.user.id } }),
      prisma.notification.count({ where: { userId: req.user.id, isRead: false } }),
    ]);

    return success(res, { notifications, total, unreadCount, page: parseInt(page) });
  } catch (err) {
    return error(res, 'Failed to fetch notifications');
  }
};

// ── MARK NOTIFICATION(S) READ ──
const markNotificationRead = async (req, res) => {
  try {
    const { id } = req.params;

    if (id === 'all') {
      await prisma.notification.updateMany({
        where: { userId: req.user.id, isRead: false },
        data: { isRead: true }
      });
      return success(res, {}, 'All notifications marked as read');
    }

    await prisma.notification.updateMany({
      where: { id, userId: req.user.id },
      data: { isRead: true }
    });

    return success(res, {}, 'Notification marked as read');
  } catch (err) {
    return error(res, 'Failed to update notification');
  }
};

// ── GET WALLET ──
const getWallet = async (req, res) => {
  try {
    const [wallet, recentTxns] = await Promise.all([
      prisma.freelanceWallet.findUnique({ where: { userId: req.user.id } }),
      prisma.transaction.findMany({
        where: { userId: req.user.id },
        orderBy: { createdAt: 'desc' },
        take: 15,
      }),
    ]);

    return success(res, { wallet, recentTransactions: recentTxns });
  } catch (err) {
    return error(res, 'Failed to fetch wallet');
  }
};

// ── REQUEST WITHDRAWAL ──
const requestWithdrawal = async (req, res) => {
  try {
    const { amount, bankName, accountNumber, ifscCode, accountName } = req.body;

    const wallet = await prisma.freelanceWallet.findUnique({
      where: { userId: req.user.id }
    });

    if (!wallet) return notFound(res, 'Wallet not found');

    const MIN_WITHDRAWAL = 100;
    if (amount < MIN_WITHDRAWAL) {
      return badRequest(res, `Minimum withdrawal is ${MIN_WITHDRAWAL} credits (₹${MIN_WITHDRAWAL * 100})`);
    }
    if (wallet.balance < amount) {
      return badRequest(res, `Insufficient credits. You have ${wallet.balance} credits but requested ${amount}.`);
    }

    await prisma.$transaction(async (tx) => {
      await tx.freelanceWallet.update({
        where: { userId: req.user.id },
        data: {
          balance: { decrement: amount },
          totalWithdrawn: { increment: amount },
        }
      });

      await tx.withdrawalRequest.create({
        data: {
          walletId: wallet.id,
          amount,
          bankName,
          accountNumber,
          ifscCode,
          accountName,
        }
      });

      await tx.transaction.create({
        data: {
          userId: req.user.id,
          type: 'CREDIT_WITHDRAWAL',
          amount: amount * 100,
          creditsAmount: amount,
          status: 'PENDING',
          description: `Withdrawal of ${amount} credits to ${bankName}`,
        }
      });

      await tx.notification.create({
        data: {
          userId: req.user.id,
          type: 'WITHDRAWAL_REQUESTED',
          title: 'Withdrawal requested',
          message: `Your withdrawal of ${amount} credits (₹${(amount * 95).toLocaleString('en-IN')}) is being processed.`,
          linkUrl: '/dashboard.html#wallet',
        }
      });
    });

    return success(res, {}, 'Withdrawal requested. Bank transfer in 3–5 business days.');
  } catch (err) {
    return error(res, 'Withdrawal request failed');
  }
};

// ── SEARCH USERS ──
const searchUsers = async (req, res) => {
  try {
    const { q, skill, city, page = 1, limit = 20 } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const where = {
      isActive: true,
      ...(q && {
        OR: [
          { firstName: { contains: q, mode: 'insensitive' } },
          { lastName:  { contains: q, mode: 'insensitive' } },
          { bio:       { contains: q, mode: 'insensitive' } },
        ]
      }),
      ...(skill && {
        OR: [
          { skillsOffered: { has: skill } },
          { skillsNeeded:  { has: skill } },
        ]
      }),
      ...(city && { city: { contains: city, mode: 'insensitive' } }),
    };

    const [users, total] = await Promise.all([
      prisma.user.findMany({
        where, skip, take: parseInt(limit),
        select: {
          id: true, firstName: true, lastName: true,
          profilePhoto: true, city: true,
          skillsOffered: true, skillsNeeded: true,
          reputationScore: true,
        },
        orderBy: { reputationScore: 'desc' },
      }),
      prisma.user.count({ where }),
    ]);

    return success(res, { users, total, page: parseInt(page) });
  } catch (err) {
    return error(res, 'Search failed');
  }
};

module.exports = {
  getProfile, updateProfile, uploadProfilePhoto,
  getNotifications, markNotificationRead,
  getWallet, requestWithdrawal, searchUsers
}; this is src/controllers/user.controller.js,


// src/controllers/service.controller.js — FIXED with real image upload
const prisma = require('../config/db');
const { success, created, error, notFound, badRequest, forbidden } = require('../utils/response');
const { uploadGigImages, runMiddleware, fileUrl } = require('../middleware/upload');
const fs   = require('fs');
const path = require('path');

// ── CREATE SERVICE WITH IMAGE UPLOAD ──
const createService = async (req, res) => {
  try {
    // Handle file upload first
    await runMiddleware(req, res, uploadGigImages);

    const { title, category, subcategory, description, tags, packages } = req.body;

    // Validate required fields
    if (!title || !category || !description) {
      return badRequest(res, 'Title, category, and description are required');
    }
    if (!packages) {
      return badRequest(res, 'At least one package is required');
    }

    // Parse packages (comes as JSON string from FormData)
    let parsedPackages;
    try {
      parsedPackages = typeof packages === 'string' ? JSON.parse(packages) : packages;
    } catch (e) {
      return badRequest(res, 'Invalid packages format');
    }

    // Parse tags
    let parsedTags = [];
    try {
      parsedTags = tags ? (typeof tags === 'string' ? JSON.parse(tags) : tags) : [];
    } catch (e) {
      parsedTags = tags ? [tags] : [];
    }

    if (!Array.isArray(parsedPackages) || parsedPackages.length === 0) {
      return badRequest(res, 'At least one package is required');
    }

    // Get uploaded image URLs
    const imageUrls = (req.files || []).map(f => fileUrl(req, f));

    const service = await prisma.service.create({
      data: {
        sellerId: req.user.id,
        title: title.trim(),
        category,
        subcategory: subcategory || null,
        description: description.trim(),
        images: imageUrls,
        tags: parsedTags,
        packages: {
          create: parsedPackages.map(p => ({
            packageType: p.packageType || 'basic',
            priceCredits: parseFloat(p.priceCredits),
            description: p.description,
            deliveryDays: parseInt(p.deliveryDays),
            revisions: parseInt(p.revisions) || 2,
            features: Array.isArray(p.features) ? p.features : [],
          }))
        }
      },
      include: {
        packages: true,
        seller: {
          select: {
            id: true, firstName: true, lastName: true,
            profilePhoto: true, reputationScore: true, city: true,
          }
        }
      }
    });

    return created(res, { service }, 'Gig created successfully!');
  } catch (err) {
    console.error('Create service error:', err);
    return error(res, err.message || 'Failed to create service');
  }
};

// ── UPLOAD ADDITIONAL IMAGES TO EXISTING SERVICE ──
const uploadServiceImages = async (req, res) => {
  try {
    const service = await prisma.service.findUnique({ where: { id: req.params.id } });
    if (!service) return notFound(res, 'Service not found');
    if (service.sellerId !== req.user.id) return forbidden(res);

    await runMiddleware(req, res, uploadGigImages);

    const newImageUrls = (req.files || []).map(f => fileUrl(req, f));
    const allImages = [...(service.images || []), ...newImageUrls].slice(0, 5); // max 5 images

    const updated = await prisma.service.update({
      where: { id: req.params.id },
      data: { images: allImages },
      select: { id: true, images: true }
    });

    return success(res, { service: updated, newImages: newImageUrls }, 'Images uploaded successfully');
  } catch (err) {
    return error(res, err.message || 'Failed to upload images');
  }
};

// ── GET ALL SERVICES (browse with search + filters) ──
const getServices = async (req, res) => {
  try {
    const {
      page = 1, limit = 12, category, q,
      minPrice, maxPrice, minRating,
      deliveryDays, sort = 'relevant'
    } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const where = {
      status: 'ACTIVE',
      ...(category && { category: { contains: category, mode: 'insensitive' } }),
      ...(q && {
        OR: [
          { title: { contains: q, mode: 'insensitive' } },
          { description: { contains: q, mode: 'insensitive' } },
          { tags: { has: q.toLowerCase() } },
          { category: { contains: q, mode: 'insensitive' } },
        ]
      }),
      ...(minRating && { ratingAvg: { gte: parseFloat(minRating) } }),
      ...((minPrice || maxPrice) ? {
        packages: {
          some: {
            priceCredits: {
              ...(minPrice && { gte: parseFloat(minPrice) }),
              ...(maxPrice && { lte: parseFloat(maxPrice) }),
            }
          }
        }
      } : {}),
    };

    const orderBy =
      sort === 'rating'     ? { ratingAvg: 'desc' } :
      sort === 'newest'     ? { createdAt: 'desc' } :
      sort === 'popular'    ? { orderCount: 'desc' } :
      { orderCount: 'desc' }; // default: most ordered

    const [services, total] = await Promise.all([
      prisma.service.findMany({
        where, skip, take: parseInt(limit), orderBy,
        include: {
          packages: { orderBy: { priceCredits: 'asc' } },
          seller: {
            select: {
              id: true, firstName: true, lastName: true,
              profilePhoto: true, city: true, reputationScore: true,
            }
          },
        }
      }),
      prisma.service.count({ where }),
    ]);

    return success(res, {
      services,
      total,
      page: parseInt(page),
      totalPages: Math.ceil(total / parseInt(limit))
    });
  } catch (err) {
    return error(res, 'Failed to fetch services');
  }
};

// ── GET SINGLE SERVICE ──
const getService = async (req, res) => {
  try {
    const service = await prisma.service.findUnique({
      where: { id: req.params.id },
      include: {
        packages: true,
        seller: {
          select: {
            id: true, firstName: true, lastName: true,
            profilePhoto: true, bio: true, city: true,
            reputationScore: true, createdAt: true,
            _count: { select: { ordersAsSeller: true, reviewsReceived: true } }
          }
        },
        reviews: {
          take: 10,
          orderBy: { createdAt: 'desc' },
          include: {
            reviewer: {
              select: {
                id: true, firstName: true, lastName: true, profilePhoto: true
              }
            }
          }
        }
      }
    });

    if (!service) return notFound(res, 'Service not found');
    if (service.status === 'DELETED') return notFound(res, 'Service no longer available');

    // Increment view count (non-blocking)
    prisma.service.update({
      where: { id: req.params.id },
      data: { viewCount: { increment: 1 } }
    }).catch(() => {});

    return success(res, { service });
  } catch (err) {
    return error(res, 'Failed to fetch service');
  }
};

// ── UPDATE SERVICE ──
const updateService = async (req, res) => {
  try {
    const service = await prisma.service.findUnique({ where: { id: req.params.id } });
    if (!service) return notFound(res);
    if (service.sellerId !== req.user.id) return forbidden(res);

    const { title, category, subcategory, description, tags, status } = req.body;

    const updated = await prisma.service.update({
      where: { id: req.params.id },
      data: {
        ...(title && { title }),
        ...(category && { category }),
        ...(subcategory !== undefined && { subcategory }),
        ...(description && { description }),
        ...(tags && { tags }),
        ...(status && { status }),
      },
      include: { packages: true }
    });

    return success(res, { service: updated }, 'Service updated');
  } catch (err) {
    return error(res, 'Failed to update service');
  }
};

// ── DELETE (soft) SERVICE ──
const deleteService = async (req, res) => {
  try {
    const service = await prisma.service.findUnique({ where: { id: req.params.id } });
    if (!service) return notFound(res);
    if (service.sellerId !== req.user.id) return forbidden(res);

    await prisma.service.update({
      where: { id: req.params.id },
      data: { status: 'DELETED' }
    });

    return success(res, {}, 'Service deleted');
  } catch (err) {
    return error(res, 'Failed to delete service');
  }
};

// ── GET MY SERVICES ──
const getMyServices = async (req, res) => {
  try {
    const services = await prisma.service.findMany({
      where: { sellerId: req.user.id, status: { not: 'DELETED' } },
      orderBy: { createdAt: 'desc' },
      include: {
        packages: true,
        _count: { select: { orders: true, reviews: true } }
      }
    });
    return success(res, { services });
  } catch (err) {
    return error(res, 'Failed to fetch your services');
  }
};

// ── PAUSE / ACTIVATE SERVICE ──
const toggleServiceStatus = async (req, res) => {
  try {
    const service = await prisma.service.findUnique({ where: { id: req.params.id } });
    if (!service) return notFound(res);
    if (service.sellerId !== req.user.id) return forbidden(res);

    const newStatus = service.status === 'ACTIVE' ? 'PAUSED' : 'ACTIVE';
    await prisma.service.update({ where: { id: req.params.id }, data: { status: newStatus } });

    return success(res, { status: newStatus }, `Service ${newStatus === 'ACTIVE' ? 'activated' : 'paused'}`);
  } catch (err) {
    return error(res, 'Failed to update service');
  }
};

module.exports = {
  createService, uploadServiceImages,
  getServices, getService,
  updateService, deleteService,
  getMyServices, toggleServiceStatus
}; this is src/controllers/service.controller.js,


// src/controllers/order.controller.js
const prisma = require('../config/db');
const { success, created, error, notFound, badRequest, forbidden } = require('../utils/response');
const { sendEmail } = require('../utils/email');

const PLATFORM_COMMISSION = 0.10; // 10%

// ── PLACE ORDER ──
const placeOrder = async (req, res) => {
  try {
    const { serviceId, packageId, requirements } = req.body;

    const pkg = await prisma.servicePackage.findUnique({
      where: { id: packageId },
      include: { service: { include: { seller: true } } }
    });

    if (!pkg) return notFound(res, 'Package not found');
    if (pkg.service.status !== 'ACTIVE') return badRequest(res, 'Service is not available');
    if (pkg.service.sellerId === req.user.id) return badRequest(res, 'You cannot buy your own service');

    // Check buyer wallet balance
    const wallet = await prisma.freelanceWallet.findUnique({ where: { userId: req.user.id } });
    if (!wallet || wallet.balance < pkg.priceCredits) {
      return badRequest(res, `Insufficient credits. You need ${pkg.priceCredits} credits but have ${wallet?.balance || 0}.`);
    }

    const deliveryDate = new Date();
    deliveryDate.setDate(deliveryDate.getDate() + pkg.deliveryDays);

    // Atomic transaction: deduct buyer wallet, create order
    const order = await prisma.$transaction(async (tx) => {
      // Deduct from buyer (escrow)
      await tx.freelanceWallet.update({
        where: { userId: req.user.id },
        data: {
          balance: { decrement: pkg.priceCredits },
          totalSpent: { increment: pkg.priceCredits },
        }
      });

      // Log transaction
      await tx.transaction.create({
        data: {
          userId: req.user.id,
          type: 'SERVICE_PAYMENT',
          amount: pkg.priceCredits * 100,
          creditsAmount: pkg.priceCredits,
          status: 'COMPLETED',
          description: `Order: ${pkg.service.title} (${pkg.packageType})`,
        }
      });

      // Create order
      const newOrder = await tx.order.create({
        data: {
          serviceId,
          packageId,
          buyerId: req.user.id,
          sellerId: pkg.service.sellerId,
          priceCredits: pkg.priceCredits,
          requirements: requirements || {},
          status: 'PENDING',
          deliveryDate,
        },
        include: {
          service: { select: { title: true } },
          package: true,
          seller: { select: { id: true, firstName: true, email: true } },
          buyer: { select: { id: true, firstName: true } },
        }
      });

      // Update service order count
      await tx.service.update({
        where: { id: serviceId },
        data: { orderCount: { increment: 1 } }
      });

      // Create conversation
      await tx.conversation.create({
        data: {
          user1Id: req.user.id,
          user2Id: pkg.service.sellerId,
          orderId: newOrder.id,
          lastMessageAt: new Date(),
        }
      });

      // Notify seller
      await tx.notification.create({
        data: {
          userId: pkg.service.sellerId,
          type: 'NEW_ORDER',
          title: 'New order received!',
          message: `${req.user.firstName} placed an order for "${pkg.service.title}"`,
          linkUrl: `/dashboard/orders/${newOrder.id}`,
        }
      });

      return newOrder;
    });

    // Email seller (non-blocking)
    sendEmail(pkg.service.seller.email, 'orderPlaced', [
      pkg.service.seller.firstName,
      {
        serviceTitle: pkg.service.title,
        packageType: pkg.packageType,
        priceCredits: pkg.priceCredits,
        deliveryDate,
      }
    ]);

    return created(res, { order }, 'Order placed successfully!');
  } catch (err) {
    console.error(err);
    return error(res, 'Failed to place order');
  }
};

// ── GET MY ORDERS (buyer + seller) ──
const getMyOrders = async (req, res) => {
  try {
    const { role = 'buyer', status, page = 1, limit = 10 } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const where = {
      ...(role === 'buyer' ? { buyerId: req.user.id } : { sellerId: req.user.id }),
      ...(status && { status }),
    };

    const [orders, total] = await Promise.all([
      prisma.order.findMany({
        where, skip, take: parseInt(limit),
        orderBy: { createdAt: 'desc' },
        include: {
          service: { select: { id: true, title: true, images: true, category: true } },
          package: true,
          buyer: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } },
          seller: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } },
          deliveries: { orderBy: { createdAt: 'desc' }, take: 1 },
          review: true,
        }
      }),
      prisma.order.count({ where }),
    ]);

    return success(res, { orders, total, page: parseInt(page) });
  } catch (err) {
    return error(res, 'Failed to fetch orders');
  }
};

// ── GET SINGLE ORDER ──
const getOrder = async (req, res) => {
  try {
    const order = await prisma.order.findUnique({
      where: { id: req.params.id },
      include: {
        service: true,
        package: true,
        buyer: { select: { id: true, firstName: true, lastName: true, profilePhoto: true, city: true } },
        seller: { select: { id: true, firstName: true, lastName: true, profilePhoto: true, city: true } },
        deliveries: { orderBy: { createdAt: 'desc' } },
        review: true,
        conversation: { include: { messages: { orderBy: { createdAt: 'asc' }, take: 50 } } }
      }
    });

    if (!order) return notFound(res, 'Order not found');
    if (order.buyerId !== req.user.id && order.sellerId !== req.user.id) return forbidden(res);

    return success(res, { order });
  } catch (err) {
    return error(res, 'Failed to fetch order');
  }
};

// ── ACCEPT ORDER (seller) ──
const acceptOrder = async (req, res) => {
  try {
    const order = await prisma.order.findUnique({ where: { id: req.params.id } });
    if (!order) return notFound(res);
    if (order.sellerId !== req.user.id) return forbidden(res);
    if (order.status !== 'PENDING') return badRequest(res, 'Order is not in pending state');

    await prisma.order.update({ where: { id: order.id }, data: { status: 'ACCEPTED' } });

    await prisma.notification.create({
      data: {
        userId: order.buyerId,
        type: 'ORDER_ACCEPTED',
        title: 'Order accepted!',
        message: `Your order has been accepted and work has started.`,
        linkUrl: `/dashboard/orders/${order.id}`,
      }
    });

    return success(res, {}, 'Order accepted');
  } catch (err) {
    return error(res, 'Failed to accept order');
  }
};

// ── DELIVER ORDER (seller) ──
const deliverOrder = async (req, res) => {
  try {
    const { message, files } = req.body;
    const order = await prisma.order.findUnique({ where: { id: req.params.id } });
    if (!order) return notFound(res);
    if (order.sellerId !== req.user.id) return forbidden(res);
    if (!['ACCEPTED', 'IN_PROGRESS', 'REVISION_REQUESTED'].includes(order.status)) {
      return badRequest(res, 'Order cannot be delivered in its current state');
    }

    const lastDelivery = await prisma.orderDelivery.findFirst({
      where: { orderId: order.id }, orderBy: { revisionNumber: 'desc' }
    });
    const revisionNumber = lastDelivery ? lastDelivery.revisionNumber + 1 : 0;

    await prisma.$transaction(async (tx) => {
      await tx.orderDelivery.create({
        data: { orderId: order.id, message: message || '', files: files || [], revisionNumber }
      });
      await tx.order.update({ where: { id: order.id }, data: { status: 'DELIVERED' } });
      await tx.notification.create({
        data: {
          userId: order.buyerId,
          type: 'ORDER_DELIVERED',
          title: 'Work delivered!',
          message: `Your order has been delivered. Please review and accept or request changes.`,
          linkUrl: `/dashboard/orders/${order.id}`,
        }
      });
    });

    return success(res, {}, 'Order delivered successfully');
  } catch (err) {
    return error(res, 'Failed to deliver order');
  }
};

// ── REQUEST REVISION (buyer) ──
const requestRevision = async (req, res) => {
  try {
    const { revisionNote } = req.body;
    const order = await prisma.order.findUnique({
      where: { id: req.params.id },
      include: { package: true }
    });
    if (!order) return notFound(res);
    if (order.buyerId !== req.user.id) return forbidden(res);
    if (order.status !== 'DELIVERED') return badRequest(res, 'Order has not been delivered yet');

    const deliveryCount = await prisma.orderDelivery.count({ where: { orderId: order.id } });
    if (deliveryCount > order.package.revisions) {
      return badRequest(res, `Maximum revisions (${order.package.revisions}) reached`);
    }

    await prisma.$transaction(async (tx) => {
      await tx.order.update({ where: { id: order.id }, data: { status: 'REVISION_REQUESTED' } });
      await tx.notification.create({
        data: {
          userId: order.sellerId,
          type: 'REVISION_REQUESTED',
          title: 'Revision requested',
          message: revisionNote || 'The buyer requested a revision.',
          linkUrl: `/dashboard/orders/${order.id}`,
        }
      });
    });

    return success(res, {}, 'Revision requested');
  } catch (err) {
    return error(res, 'Failed to request revision');
  }
};

// ── COMPLETE ORDER (buyer) — releases escrow ──
const completeOrder = async (req, res) => {
  try {
    const order = await prisma.order.findUnique({ where: { id: req.params.id } });
    if (!order) return notFound(res);
    if (order.buyerId !== req.user.id) return forbidden(res);
    if (order.status !== 'DELIVERED') return badRequest(res, 'Order has not been delivered yet');

    const commission = order.priceCredits * PLATFORM_COMMISSION;
    const sellerEarning = order.priceCredits - commission;

    await prisma.$transaction(async (tx) => {
      // Complete order
      await tx.order.update({
        where: { id: order.id },
        data: { status: 'COMPLETED', completedAt: new Date() }
      });

      // Release credits to seller
      await tx.freelanceWallet.update({
        where: { userId: order.sellerId },
        data: {
          balance: { increment: sellerEarning },
          totalEarned: { increment: sellerEarning },
        }
      });

      // Log earning transaction
      await tx.transaction.create({
        data: {
          userId: order.sellerId,
          type: 'SERVICE_EARNING',
          amount: sellerEarning * 100,
          creditsAmount: sellerEarning,
          status: 'COMPLETED',
          description: `Earnings from order #${order.id.slice(-8)}`,
        }
      });

      // Notify seller
      await tx.notification.create({
        data: {
          userId: order.sellerId,
          type: 'ORDER_COMPLETED',
          title: 'Payment released!',
          message: `${sellerEarning} credits have been added to your wallet.`,
          linkUrl: `/dashboard/wallet`,
        }
      });
    });

    return success(res, {}, 'Order completed. Please leave a review for the seller!');
  } catch (err) {
    return error(res, 'Failed to complete order');
  }
};

// ── CANCEL ORDER ──
const cancelOrder = async (req, res) => {
  try {
    const { reason } = req.body;
    const order = await prisma.order.findUnique({ where: { id: req.params.id } });
    if (!order) return notFound(res);
    if (order.buyerId !== req.user.id && order.sellerId !== req.user.id) return forbidden(res);
    if (['COMPLETED', 'CANCELLED'].includes(order.status)) {
      return badRequest(res, 'Order cannot be cancelled');
    }

    await prisma.$transaction(async (tx) => {
      await tx.order.update({
        where: { id: order.id },
        data: { status: 'CANCELLED', cancelledAt: new Date() }
      });

      // Refund buyer
      await tx.freelanceWallet.update({
        where: { userId: order.buyerId },
        data: {
          balance: { increment: order.priceCredits },
          totalSpent: { decrement: order.priceCredits },
        }
      });

      await tx.transaction.create({
        data: {
          userId: order.buyerId,
          type: 'REFUND',
          amount: order.priceCredits * 100,
          creditsAmount: order.priceCredits,
          status: 'COMPLETED',
          description: `Refund for cancelled order #${order.id.slice(-8)}`,
        }
      });

      const otherUserId = req.user.id === order.buyerId ? order.sellerId : order.buyerId;
      await tx.notification.create({
        data: {
          userId: otherUserId,
          type: 'ORDER_CANCELLED',
          title: 'Order cancelled',
          message: reason || 'An order has been cancelled and payment refunded.',
          linkUrl: `/dashboard/orders`,
        }
      });
    });

    return success(res, {}, 'Order cancelled and credits refunded');
  } catch (err) {
    return error(res, 'Failed to cancel order');
  }
};

// ── LEAVE REVIEW ──
const leaveReview = async (req, res) => {
  try {
    const { rating, reviewText } = req.body;
    const order = await prisma.order.findUnique({
      where: { id: req.params.id },
      include: { review: true }
    });

    if (!order) return notFound(res);
    if (order.buyerId !== req.user.id) return forbidden(res, 'Only the buyer can leave a review');
    if (order.status !== 'COMPLETED') return badRequest(res, 'Order must be completed before reviewing');
    if (order.review) return badRequest(res, 'Review already submitted');

    const review = await prisma.$transaction(async (tx) => {
      const newReview = await tx.review.create({
        data: {
          reviewerId: req.user.id,
          revieweeId: order.sellerId,
          type: 'service',
          serviceId: order.serviceId,
          orderId: order.id,
          rating: parseInt(rating),
          reviewText: reviewText || null,
        }
      });

      // Update service rating
      const allReviews = await tx.review.findMany({
        where: { serviceId: order.serviceId, type: 'service' },
        select: { rating: true }
      });
      const avgRating = allReviews.reduce((sum, r) => sum + r.rating, 0) / allReviews.length;

      await tx.service.update({
        where: { id: order.serviceId },
        data: { ratingAvg: avgRating, reviewCount: allReviews.length }
      });

      // Bump seller reputation
      await tx.user.update({
        where: { id: order.sellerId },
        data: { reputationScore: { increment: parseInt(rating) >= 4 ? 3 : 1 } }
      });

      await tx.notification.create({
        data: {
          userId: order.sellerId,
          type: 'NEW_REVIEW',
          title: 'New review received!',
          message: `You received a ${rating}-star review.`,
          linkUrl: `/services/${order.serviceId}`,
        }
      });

      return newReview;
    });

    return created(res, { review }, 'Review submitted, thank you!');
  } catch (err) {
    return error(res, 'Failed to submit review');
  }
};

module.exports = {
  placeOrder, getMyOrders, getOrder,
  acceptOrder, deliverOrder, requestRevision,
  completeOrder, cancelOrder, leaveReview
};
 this is src/controllers/order.controller.js,
 
 
 // src/controllers/barter.controller.js — FIXED with image upload
const prisma = require('../config/db');
const { success, created, error, notFound, badRequest, forbidden } = require('../utils/response');
const { uploadBarterImage, runMiddleware, fileUrl } = require('../middleware/upload');

// ── CREATE BARTER REQUEST WITH IMAGE ──
const createRequest = async (req, res) => {
  try {
    // Handle file upload first
    await runMiddleware(req, res, uploadBarterImage);

    const {
      skillOffered, skillNeeded, offerCategory, needCategory,
      description, timeline, city, isRemote
    } = req.body;

    if (!skillOffered || !skillNeeded) {
      return badRequest(res, 'Skill offered and skill needed are required');
    }

    // Get uploaded image URL
    const imageUrl = req.file ? fileUrl(req, req.file) : null;

    const request = await prisma.barterRequest.create({
      data: {
        userId: req.user.id,
        skillOffered: skillOffered.trim(),
        skillNeeded: skillNeeded.trim(),
        offerCategory: offerCategory || null,
        needCategory: needCategory || null,
        description: description || null,
        timeline: timeline || 'Flexible',
        city: city || req.user.city || null,
        isRemote: isRemote === 'false' ? false : true,
        // Store image in description as a workaround (or add imageUrl field to schema)
        // Better: use the images field if you add it to schema
      },
      include: {
        user: {
          select: {
            id: true, firstName: true, lastName: true,
            profilePhoto: true, city: true, reputationScore: true
          }
        }
      }
    });

    // Non-blocking: find matches and notify
    findPotentialMatches(request).then(async (matches) => {
      if (matches.length > 0) {
        await prisma.notification.create({
          data: {
            userId: req.user.id,
            type: 'NEW_MATCH',
            title: `${matches.length} potential match${matches.length > 1 ? 'es' : ''} found!`,
            message: `We found people who need "${skillOffered}" and offer "${skillNeeded}".`,
            linkUrl: '/dashboard.html#browse-barter',
          }
        });
      }
    }).catch(() => {});

    return created(res, { request, imageUrl }, 'Exchange request posted!');
  } catch (err) {
    console.error('Create barter error:', err);
    return error(res, err.message || 'Failed to create request');
  }
};

// ── FIND POTENTIAL MATCHES ──
const findPotentialMatches = async (request) => {
  return prisma.barterRequest.findMany({
    where: {
      userId: { not: request.userId },
      status: 'ACTIVE',
      skillOffered: { contains: request.skillNeeded, mode: 'insensitive' },
      skillNeeded: { contains: request.skillOffered, mode: 'insensitive' },
    },
    take: 5,
  });
};

// ── GET ALL REQUESTS (browse - excludes own) ──
const getRequests = async (req, res) => {
  try {
    const { page = 1, limit = 12, category, city, q, sort = 'newest' } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const where = {
      status: 'ACTIVE',
      // Always exclude the logged-in user's own posts
      ...(req.user && { userId: { not: req.user.id } }),
      ...(category && {
        OR: [
          { offerCategory: { contains: category, mode: 'insensitive' } },
          { needCategory:  { contains: category, mode: 'insensitive' } },
        ]
      }),
      ...(city && { city: { contains: city, mode: 'insensitive' } }),
      ...(q && {
        OR: [
          { skillOffered: { contains: q, mode: 'insensitive' } },
          { skillNeeded:  { contains: q, mode: 'insensitive' } },
          { description:  { contains: q, mode: 'insensitive' } },
        ]
      }),
    };

    const orderBy = sort === 'popular' ? { viewCount: 'desc' } : { createdAt: 'desc' };

    const [requests, total] = await Promise.all([
      prisma.barterRequest.findMany({
        where, skip, take: parseInt(limit), orderBy,
        include: {
          user: {
            select: {
              id: true, firstName: true, lastName: true,
              profilePhoto: true, city: true, reputationScore: true
            }
          }
        }
      }),
      prisma.barterRequest.count({ where }),
    ]);

    return success(res, {
      requests,
      total,
      page: parseInt(page),
      totalPages: Math.ceil(total / parseInt(limit))
    });
  } catch (err) {
    return error(res, 'Failed to fetch requests');
  }
};

// ── GET SINGLE REQUEST ──
const getRequest = async (req, res) => {
  try {
    const request = await prisma.barterRequest.findUnique({
      where: { id: req.params.id },
      include: {
        user: {
          select: {
            id: true, firstName: true, lastName: true,
            profilePhoto: true, city: true, reputationScore: true,
            skillsOffered: true,
            _count: { select: { reviewsReceived: true } }
          }
        }
      }
    });

    if (!request) return notFound(res, 'Request not found');

    // Increment view count non-blocking
    prisma.barterRequest.update({
      where: { id: req.params.id },
      data: { viewCount: { increment: 1 } }
    }).catch(() => {});

    const isOwn = req.user?.id === request.userId;

    return success(res, { request, isOwn });
  } catch (err) {
    return error(res, 'Failed to fetch request');
  }
};

// ── GET MY REQUESTS ──
const getMyRequests = async (req, res) => {
  try {
    const requests = await prisma.barterRequest.findMany({
      where: { userId: req.user.id, status: { not: 'CANCELLED' } },
      orderBy: { createdAt: 'desc' },
      include: {
        matchesAsReq1: {
          include: {
            user2: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
          }
        },
        matchesAsReq2: {
          include: {
            user1: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
          }
        },
      }
    });
    return success(res, { requests });
  } catch (err) {
    return error(res, 'Failed to fetch your requests');
  }
};

// ── SEND MATCH REQUEST ──
const sendMatchRequest = async (req, res) => {
  try {
    const { targetRequestId } = req.body;

    const targetRequest = await prisma.barterRequest.findUnique({
      where: { id: targetRequestId },
      include: { user: { select: { id: true, firstName: true } } }
    });

    if (!targetRequest) return notFound(res, 'Target request not found');

    // PREVENT SELF-MATCH
    if (targetRequest.userId === req.user.id) {
      return badRequest(res, 'You cannot send a match request to your own post');
    }

    if (targetRequest.status !== 'ACTIVE') {
      return badRequest(res, 'This exchange is no longer active');
    }

    // Get or create user's active request
    let myRequest = await prisma.barterRequest.findFirst({
      where: { userId: req.user.id, status: 'ACTIVE' }
    });

    if (!myRequest) {
      myRequest = await prisma.barterRequest.create({
        data: {
          userId: req.user.id,
          skillOffered: targetRequest.skillNeeded || 'My Skills',
          skillNeeded: targetRequest.skillOffered || 'Your Skills',
          description: 'Interested in exchanging skills',
          timeline: 'Flexible',
          city: req.user.city || null,
        }
      });
    }

    // Check if match already exists
    const existing = await prisma.barterMatch.findFirst({
      where: {
        OR: [
          { user1Id: req.user.id, user2Id: targetRequest.userId },
          { user1Id: targetRequest.userId, user2Id: req.user.id },
        ]
      }
    });

    if (existing) {
      if (existing.status === 'REJECTED') return badRequest(res, 'This match was previously declined');
      return badRequest(res, 'Match request already sent');
    }

    const match = await prisma.barterMatch.create({
      data: {
        request1Id: myRequest.id,
        request2Id: targetRequestId,
        user1Id: req.user.id,
        user2Id: targetRequest.userId,
        status: 'PENDING',
      }
    });

    // Notify target user
    await prisma.notification.create({
      data: {
        userId: targetRequest.userId,
        type: 'MATCH_REQUEST',
        title: 'New match request!',
        message: `${req.user.firstName} wants to exchange "${myRequest.skillOffered}" for your "${targetRequest.skillOffered}"`,
        linkUrl: '/dashboard.html#my-exchanges',
      }
    });

    // Emit real-time
    if (req.app.get('io')) {
      req.app.get('io').to(`user:${targetRequest.userId}`).emit('notification:new', {
        type: 'MATCH_REQUEST',
        title: '🤝 New match request!',
        message: `${req.user.firstName} wants to exchange with you`,
        linkUrl: '/dashboard.html#my-exchanges',
      });
    }

    return created(res, { match }, 'Match request sent!');
  } catch (err) {
    console.error(err);
    return error(res, 'Failed to send match request');
  }
};

// ── ACCEPT / REJECT MATCH ──
const respondToMatch = async (req, res) => {
  try {
    const { action } = req.body;

    const match = await prisma.barterMatch.findUnique({
      where: { id: req.params.id },
      include: {
        user1: { select: { id: true, firstName: true } },
        user2: { select: { id: true, firstName: true } },
      }
    });

    if (!match) return notFound(res, 'Match not found');

    // Only the RECEIVER (user2) can accept/reject
    if (match.user2Id !== req.user.id) {
      return forbidden(res, 'Only the person who received the match request can respond');
    }

    if (match.status !== 'PENDING') {
      return badRequest(res, `Match is already ${match.status.toLowerCase()}`);
    }

    const newStatus = action === 'accept' ? 'ACCEPTED' : 'REJECTED';

    await prisma.barterMatch.update({
      where: { id: match.id },
      data: { status: newStatus }
    });

    if (action === 'accept') {
      // Update requests status
      await prisma.barterRequest.updateMany({
        where: { id: { in: [match.request1Id, match.request2Id] } },
        data: { status: 'MATCHED' }
      });

      // Create conversation
      const existingConv = await prisma.conversation.findFirst({ where: { matchId: match.id } });
      if (!existingConv) {
        await prisma.conversation.create({
          data: {
            user1Id: match.user1Id,
            user2Id: match.user2Id,
            matchId: match.id,
            lastMessageAt: new Date()
          }
        });
      }

      // Notify initiator
      await prisma.notification.create({
        data: {
          userId: match.user1Id,
          type: 'MATCH_ACCEPTED',
          title: '🎉 Match accepted!',
          message: `${req.user.firstName} accepted your exchange request. Start chatting in Inbox!`,
          linkUrl: '/dashboard.html#inbox',
        }
      });

      if (req.app.get('io')) {
        req.app.get('io').to(`user:${match.user1Id}`).emit('notification:new', {
          type: 'MATCH_ACCEPTED',
          title: '🎉 Match accepted!',
          message: `${req.user.firstName} accepted your request. Go to Inbox!`,
          linkUrl: '/dashboard.html#inbox',
        });
        req.app.get('io').to(`user:${match.user1Id}`).emit('match:accepted', {
          matchId: match.id,
          acceptedBy: req.user.firstName,
        });
      }
    }

    return success(res, {}, `Match ${action === 'accept' ? 'accepted! You can now chat.' : 'declined.'}`);
  } catch (err) {
    return error(res, 'Failed to respond to match');
  }
};

// ── COMPLETE EXCHANGE ──
const completeExchange = async (req, res) => {
  try {
    const match = await prisma.barterMatch.findUnique({ where: { id: req.params.id } });
    if (!match) return notFound(res, 'Match not found');
    if (![match.user1Id, match.user2Id].includes(req.user.id)) return forbidden(res);
    if (match.status !== 'ACCEPTED') return badRequest(res, 'Exchange must be accepted first');

    const isUser1 = match.user1Id === req.user.id;
    const updated = await prisma.barterMatch.update({
      where: { id: match.id },
      data: isUser1 ? { confirmedByUser1: true } : { confirmedByUser2: true }
    });

    if (updated.confirmedByUser1 && updated.confirmedByUser2) {
      await prisma.barterMatch.update({
        where: { id: match.id },
        data: { status: 'COMPLETED', completedAt: new Date() }
      });

      await prisma.user.updateMany({
        where: { id: { in: [match.user1Id, match.user2Id] } },
        data: { reputationScore: { increment: 5 } }
      });

      for (const userId of [match.user1Id, match.user2Id]) {
        await prisma.notification.create({
          data: {
            userId,
            type: 'EXCHANGE_COMPLETED',
            title: '🎉 Exchange completed!',
            message: 'Please leave a review for your exchange partner.',
            linkUrl: `/dashboard.html#my-exchanges`,
          }
        });
      }
    }

    const waiting = (isUser1 && !updated.confirmedByUser2) || (!isUser1 && !updated.confirmedByUser1);
    return success(res, {}, waiting ? 'Marked complete. Waiting for partner to confirm.' : 'Exchange completed!');
  } catch (err) {
    return error(res, 'Failed to complete exchange');
  }
};

// ── GET MY MATCHES ──
const getMyMatches = async (req, res) => {
  try {
    const matches = await prisma.barterMatch.findMany({
      where: { OR: [{ user1Id: req.user.id }, { user2Id: req.user.id }] },
      orderBy: { updatedAt: 'desc' },
      include: {
        user1: { select: { id: true, firstName: true, lastName: true, profilePhoto: true, city: true } },
        user2: { select: { id: true, firstName: true, lastName: true, profilePhoto: true, city: true } },
        request1: { select: { skillOffered: true, skillNeeded: true, description: true } },
        request2: { select: { skillOffered: true, skillNeeded: true, description: true } },
        conversation: { select: { id: true } },
      }
    });
    return success(res, { matches });
  } catch (err) {
    return error(res, 'Failed to fetch matches');
  }
};

// ── UPDATE REQUEST ──
const updateRequest = async (req, res) => {
  try {
    const request = await prisma.barterRequest.findUnique({ where: { id: req.params.id } });
    if (!request) return notFound(res);
    if (request.userId !== req.user.id) return forbidden(res);

    const updated = await prisma.barterRequest.update({
      where: { id: req.params.id },
      data: req.body,
    });
    return success(res, { request: updated });
  } catch (err) {
    return error(res, 'Failed to update request');
  }
};

// ── CANCEL REQUEST ──
const deleteRequest = async (req, res) => {
  try {
    const request = await prisma.barterRequest.findUnique({ where: { id: req.params.id } });
    if (!request) return notFound(res);
    if (request.userId !== req.user.id) return forbidden(res);

    await prisma.barterRequest.update({
      where: { id: req.params.id },
      data: { status: 'CANCELLED' }
    });
    return success(res, {}, 'Request cancelled');
  } catch (err) {
    return error(res, 'Failed to cancel request');
  }
};

module.exports = {
  createRequest, getRequests, getRequest, getMyRequests,
  sendMatchRequest, respondToMatch, completeExchange, getMyMatches,
  updateRequest, deleteRequest
}; this is src/controllers/barter.controller.js,


// src/controllers/message.controller.js — FIXED VERSION
const prisma = require('../config/db');
const { success, created, error, notFound, forbidden, badRequest } = require('../utils/response');

// ── GET MY CONVERSATIONS ──
const getConversations = async (req, res) => {
  try {
    const conversations = await prisma.conversation.findMany({
      where: {
        OR: [{ user1Id: req.user.id }, { user2Id: req.user.id }]
      },
      orderBy: { lastMessageAt: 'desc' },
      include: {
        user1: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } },
        user2: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } },
        order: { select: { id: true, status: true, service: { select: { title: true } } } },
        match: { select: { id: true, status: true } },
        messages: {
          orderBy: { createdAt: 'desc' }, take: 1,
          select: { messageText: true, createdAt: true, senderId: true, readAt: true }
        },
      }
    });

    // Add unread count to each conversation
    const conversationsWithUnread = await Promise.all(
      conversations.map(async (conv) => {
        const unread = await prisma.message.count({
          where: {
            conversationId: conv.id,
            senderId: { not: req.user.id },
            readAt: null,
          }
        });
        return { ...conv, unreadCount: unread };
      })
    );

    const totalUnread = conversationsWithUnread.reduce((s, c) => s + c.unreadCount, 0);

    return success(res, { conversations: conversationsWithUnread, totalUnread });
  } catch (err) {
    return error(res, 'Failed to fetch conversations');
  }
};

// ── GET OR CREATE DIRECT CONVERSATION ──
// FIXED: only allow if they have an ACCEPTED barter match OR an order together
const getOrCreateConversation = async (req, res) => {
  try {
    const { userId } = req.params;

    if (userId === req.user.id) {
      return badRequest(res, 'Cannot start a conversation with yourself');
    }

    // Check for existing conversation (any type)
    const existing = await prisma.conversation.findFirst({
      where: {
        OR: [
          { user1Id: req.user.id, user2Id: userId },
          { user1Id: userId, user2Id: req.user.id },
        ],
      },
      include: { match: true, order: true }
    });

    if (existing) {
      return success(res, { conversation: existing });
    }

    // Check if they have an accepted match
    const acceptedMatch = await prisma.barterMatch.findFirst({
      where: {
        OR: [
          { user1Id: req.user.id, user2Id: userId },
          { user1Id: userId, user2Id: req.user.id },
        ],
        status: 'ACCEPTED',
      }
    });

    // Check if they have an order together
    const order = await prisma.order.findFirst({
      where: {
        OR: [
          { buyerId: req.user.id, sellerId: userId },
          { buyerId: userId, sellerId: req.user.id },
        ],
        status: { not: 'CANCELLED' }
      }
    });

    if (!acceptedMatch && !order) {
      return forbidden(res, 'You can only message someone after a match is accepted or an order is placed');
    }

    const conversation = await prisma.conversation.create({
      data: {
        user1Id: req.user.id,
        user2Id: userId,
        matchId: acceptedMatch?.id || null,
        orderId: order?.id || null,
        lastMessageAt: new Date()
      }
    });

    return created(res, { conversation });
  } catch (err) {
    return error(res, 'Failed to get/create conversation');
  }
};

// ── GET MESSAGES ──
const getMessages = async (req, res) => {
  try {
    const { page = 1, limit = 50 } = req.query;
    const skip = (parseInt(page) - 1) * parseInt(limit);

    const conversation = await prisma.conversation.findUnique({
      where: { id: req.params.conversationId }
    });

    if (!conversation) return notFound(res, 'Conversation not found');
    if (conversation.user1Id !== req.user.id && conversation.user2Id !== req.user.id) {
      return forbidden(res, 'Access denied');
    }

    const [messages, total] = await Promise.all([
      prisma.message.findMany({
        where: { conversationId: req.params.conversationId },
        orderBy: { createdAt: 'asc' },
        skip, take: parseInt(limit),
        include: {
          sender: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
        }
      }),
      prisma.message.count({ where: { conversationId: req.params.conversationId } }),
    ]);

    // Mark messages from other user as read (non-blocking)
    prisma.message.updateMany({
      where: {
        conversationId: req.params.conversationId,
        senderId: { not: req.user.id },
        readAt: null,
      },
      data: { readAt: new Date() }
    }).catch(() => {});

    return success(res, { messages, total, page: parseInt(page) });
  } catch (err) {
    return error(res, 'Failed to fetch messages');
  }
};

// ── SEND MESSAGE (REST fallback — socket.io is primary) ──
const sendMessage = async (req, res) => {
  try {
    const { messageText, attachments } = req.body;

    const conversation = await prisma.conversation.findUnique({
      where: { id: req.params.conversationId }
    });

    if (!conversation) return notFound(res, 'Conversation not found');
    if (conversation.user1Id !== req.user.id && conversation.user2Id !== req.user.id) {
      return forbidden(res, 'Access denied');
    }
    if (!messageText?.trim()) return badRequest(res, 'Message cannot be empty');

    const [message] = await prisma.$transaction([
      prisma.message.create({
        data: {
          conversationId: conversation.id,
          senderId: req.user.id,
          messageText: messageText.trim(),
          attachments: attachments || [],
        },
        include: {
          sender: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
        }
      }),
      prisma.conversation.update({
        where: { id: conversation.id },
        data: { lastMessageAt: new Date() }
      }),
    ]);

    const recipientId = conversation.user1Id === req.user.id
      ? conversation.user2Id
      : conversation.user1Id;

    // Create DB notification
    await prisma.notification.create({
      data: {
        userId: recipientId,
        type: 'NEW_MESSAGE',
        title: `New message from ${req.user.firstName}`,
        message: messageText.slice(0, 80),
        linkUrl: `/dashboard.html#inbox`,
      }
    });

    // Emit real-time via socket
    if (req.app.get('io')) {
      req.app.get('io').to(`user:${recipientId}`).emit('notification:new', {
        type: 'NEW_MESSAGE',
        title: `${req.user.firstName}`,
        message: messageText.slice(0, 60),
        conversationId: conversation.id,
      });

      req.app.get('io').to(`conv:${conversation.id}`).emit('message:new', message);
    }

    return created(res, { message });
  } catch (err) {
    return error(res, 'Failed to send message');
  }
};

// ── MARK MESSAGES READ ──
const markRead = async (req, res) => {
  try {
    const { conversationId } = req.params;
    await prisma.message.updateMany({
      where: {
        conversationId,
        senderId: { not: req.user.id },
        readAt: null,
      },
      data: { readAt: new Date() }
    });
    return success(res, {}, 'Messages marked as read');
  } catch (err) {
    return error(res, 'Failed to mark messages as read');
  }
};

module.exports = { getConversations, getOrCreateConversation, getMessages, sendMessage, markRead }; this is src/controllers/message.controller.js,

// src/routes/index.js — FIXED with file upload routes
const express  = require('express');
const router   = express.Router();
const { body } = require('express-validator');
const validate = require('../middleware/validate');
const { authenticate, optionalAuth, requireAdmin } = require('../middleware/auth');

const authCtrl    = require('../controllers/auth.controller');
const userCtrl    = require('../controllers/user.controller');
const barterCtrl  = require('../controllers/barter.controller');
const serviceCtrl = require('../controllers/service.controller');
const orderCtrl   = require('../controllers/order.controller');
const msgCtrl     = require('../controllers/message.controller');

// ── AUTH ──────────────────────────────────────────────
const authRouter = express.Router();

authRouter.post('/register',
  [
    body('firstName').trim().notEmpty().withMessage('First name is required'),
    body('lastName').trim().notEmpty().withMessage('Last name is required'),
    body('email').isEmail().normalizeEmail().withMessage('Valid email required'),
    body('password').isLength({ min: 8 }).withMessage('Password must be at least 8 characters'),
    body('phone').optional().trim(),
  ],
  validate, authCtrl.register
);
authRouter.post('/login',
  [
    body('email').isEmail().normalizeEmail(),
    body('password').notEmpty(),
  ],
  validate, authCtrl.login
);
authRouter.post('/refresh',    body('refreshToken').notEmpty(), validate, authCtrl.refresh);
authRouter.post('/logout',     authCtrl.logout);
authRouter.post('/logout-all', authenticate, authCtrl.logoutAll);
authRouter.get('/me',          authenticate, authCtrl.me);
authRouter.post('/forgot-password', body('email').isEmail().normalizeEmail(), validate, authCtrl.forgotPassword);
authRouter.post('/reset-password',
  [body('token').notEmpty(), body('password').isLength({ min: 8 })], validate, authCtrl.resetPassword
);
authRouter.put('/change-password', authenticate,
  [body('currentPassword').notEmpty(), body('newPassword').isLength({ min: 8 })], validate, authCtrl.changePassword
);

// ── USERS ─────────────────────────────────────────────
const userRouter = express.Router();

userRouter.get('/search',                    optionalAuth, userCtrl.searchUsers);
userRouter.get('/me/notifications',          authenticate, userCtrl.getNotifications);
userRouter.put('/me/notifications/all/read', authenticate, userCtrl.markNotificationRead);
userRouter.put('/me/notifications/:id/read', authenticate, userCtrl.markNotificationRead);
userRouter.get('/me/wallet',                 authenticate, userCtrl.getWallet);

userRouter.post('/me/wallet/withdraw', authenticate,
  [
    body('amount').isFloat({ min: 100 }).withMessage('Minimum withdrawal is 100 credits'),
    body('bankName').notEmpty().withMessage('Bank name required'),
    body('accountNumber').notEmpty().withMessage('Account number required'),
    body('ifscCode').notEmpty().withMessage('IFSC code required'),
    body('accountName').notEmpty().withMessage('Account holder name required'),
  ],
  validate, userCtrl.requestWithdrawal
);

// FIXED: Profile photo upload — uses multipart/form-data
userRouter.post('/me/photo', authenticate, userCtrl.uploadProfilePhoto);

userRouter.put('/me', authenticate,
  [
    body('firstName').optional().trim().notEmpty(),
    body('lastName').optional().trim().notEmpty(),
    body('bio').optional().isLength({ max: 1000 }),
  ],
  validate, userCtrl.updateProfile
);

// /:id MUST come AFTER all /me routes
userRouter.get('/:id', optionalAuth, userCtrl.getProfile);

// ── BARTER ────────────────────────────────────────────
const barterRouter = express.Router();

barterRouter.get('/requests',       optionalAuth, barterCtrl.getRequests);
barterRouter.get('/requests/mine',  authenticate, barterCtrl.getMyRequests);
barterRouter.get('/requests/:id',   optionalAuth, barterCtrl.getRequest);

// FIXED: POST uses multipart/form-data for image upload
barterRouter.post('/requests', authenticate, barterCtrl.createRequest);

barterRouter.put('/requests/:id',    authenticate, barterCtrl.updateRequest);
barterRouter.delete('/requests/:id', authenticate, barterCtrl.deleteRequest);

barterRouter.get('/matches',              authenticate, barterCtrl.getMyMatches);
barterRouter.post('/matches',             authenticate,
  body('targetRequestId').notEmpty(), validate, barterCtrl.sendMatchRequest
);
barterRouter.put('/matches/:id/respond',  authenticate,
  body('action').isIn(['accept', 'reject']), validate, barterCtrl.respondToMatch
);
barterRouter.put('/matches/:id/complete', authenticate, barterCtrl.completeExchange);

// ── SERVICES ──────────────────────────────────────────
const serviceRouter = express.Router();

serviceRouter.get('/',     optionalAuth, serviceCtrl.getServices);
serviceRouter.get('/mine', authenticate, serviceCtrl.getMyServices);
serviceRouter.get('/:id',  optionalAuth, serviceCtrl.getService);

// FIXED: POST uses multipart/form-data for image upload
serviceRouter.post('/', authenticate, serviceCtrl.createService);

serviceRouter.post('/:id/images', authenticate, serviceCtrl.uploadServiceImages);
serviceRouter.put('/:id',         authenticate, serviceCtrl.updateService);
serviceRouter.delete('/:id',      authenticate, serviceCtrl.deleteService);
serviceRouter.put('/:id/toggle',  authenticate, serviceCtrl.toggleServiceStatus);

// ── ORDERS ────────────────────────────────────────────
const orderRouter = express.Router();

orderRouter.get('/',                authenticate, orderCtrl.getMyOrders);
orderRouter.get('/:id',             authenticate, orderCtrl.getOrder);
orderRouter.post('/',               authenticate,
  [body('serviceId').notEmpty(), body('packageId').notEmpty()], validate, orderCtrl.placeOrder
);
orderRouter.put('/:id/accept',      authenticate, orderCtrl.acceptOrder);
orderRouter.put('/:id/deliver',     authenticate, orderCtrl.deliverOrder);
orderRouter.put('/:id/revision',    authenticate, orderCtrl.requestRevision);
orderRouter.put('/:id/complete',    authenticate, orderCtrl.completeOrder);
orderRouter.put('/:id/cancel',      authenticate, orderCtrl.cancelOrder);
orderRouter.post('/:id/review',     authenticate,
  [body('rating').isInt({ min: 1, max: 5 })], validate, orderCtrl.leaveReview
);

// ── MESSAGES ──────────────────────────────────────────
const messageRouter = express.Router();

messageRouter.get('/conversations',                              authenticate, msgCtrl.getConversations);
messageRouter.post('/conversations/with/:userId',               authenticate, msgCtrl.getOrCreateConversation);
messageRouter.get('/conversations/:conversationId/messages',    authenticate, msgCtrl.getMessages);
messageRouter.post('/conversations/:conversationId/messages',   authenticate,
  body('messageText').trim().notEmpty().isLength({ max: 5000 }), validate, msgCtrl.sendMessage
);
messageRouter.put('/conversations/:conversationId/read',        authenticate, msgCtrl.markRead);

// ── CREDITS ───────────────────────────────────────────
const creditRouter = express.Router();

creditRouter.post('/create-order', authenticate, async (req, res) => {
  try {
    const { credits } = req.body;
    if (!credits || credits < 1) return res.status(400).json({ success: false, message: 'Invalid credit amount' });

    const amountInPaise = Math.round(credits * 100 * 105);

    // Sandbox mode
    if (!process.env.RAZORPAY_KEY_ID ||
        process.env.RAZORPAY_KEY_ID.includes('test_xx') ||
        process.env.RAZORPAY_KEY_ID === 'rzp_test_sandbox') {
      return res.json({
        success: true,
        data: { order: { id: 'mock_' + Date.now(), amount: amountInPaise }, razorpayKeyId: 'sandbox', sandbox: true }
      });
    }

    const Razorpay = require('razorpay');
    const rz = new Razorpay({ key_id: process.env.RAZORPAY_KEY_ID, key_secret: process.env.RAZORPAY_KEY_SECRET });
    const order = await rz.orders.create({
      amount: amountInPaise,
      currency: 'INR',
      receipt: `cr_${req.user.id}_${Date.now()}`,
      notes: { userId: req.user.id, credits: String(credits) }
    });

    return res.json({ success: true, data: { order, razorpayKeyId: process.env.RAZORPAY_KEY_ID } });
  } catch (err) {
    console.error('Razorpay:', err);
    return res.status(500).json({ success: false, message: 'Payment gateway error' });
  }
});

creditRouter.post('/verify-payment', authenticate, async (req, res) => {
  const prisma = require('../config/db');
  try {
    const { razorpayOrderId, razorpayPaymentId, razorpaySignature, credits, sandbox } = req.body;

    if (!sandbox) {
      const crypto = require('crypto');
      const expected = crypto
        .createHmac('sha256', process.env.RAZORPAY_KEY_SECRET)
        .update(`${razorpayOrderId}|${razorpayPaymentId}`)
        .digest('hex');
      if (expected !== razorpaySignature) return res.status(400).json({ success: false, message: 'Payment verification failed' });
    }

    await prisma.$transaction(async tx => {
      await tx.freelanceWallet.update({
        where: { userId: req.user.id },
        data: { balance: { increment: parseFloat(credits) } }
      });
      await tx.transaction.create({
        data: {
          userId: req.user.id,
          type: 'CREDIT_PURCHASE',
          amount: credits * 105,
          creditsAmount: parseFloat(credits),
          status: 'COMPLETED',
          paymentMethod: 'razorpay',
          gatewayTxnId: razorpayPaymentId || 'sandbox',
          description: `Purchased ${credits} credits`,
        }
      });
      await tx.notification.create({
        data: {
          userId: req.user.id,
          type: 'CREDITS_ADDED',
          title: `✅ ${credits} credits added!`,
          message: `Your wallet has been topped up successfully.`,
          linkUrl: '/dashboard.html#wallet',
        }
      });
    });

    if (req.app.get('io')) {
      req.app.get('io').to(`user:${req.user.id}`).emit('notification:new', {
        type: 'CREDITS_ADDED',
        title: `✅ ${credits} credits added!`,
        message: 'Your wallet has been topped up.',
      });
    }

    return res.json({ success: true, message: 'Credits added successfully' });
  } catch (err) {
    console.error(err);
    return res.status(500).json({ success: false, message: 'Failed to add credits' });
  }
});

// ── SUBSCRIPTIONS ─────────────────────────────────────
const subscriptionRouter = express.Router();

subscriptionRouter.get('/plans', (req, res) => {
  res.json({ success: true, data: { plans: [
    { id: 'free',     name: 'Free',     price: 0,    billingCycle: 'forever', commission: 10, features: ['10 barter matches/month', 'Basic profile', 'Standard support'] },
    { id: 'pro',      name: 'Pro',      price: 499,  billingCycle: 'monthly', commission: 7,  features: ['Unlimited barter matches', 'Priority matching', 'Verified badge', 'Advanced analytics', '1 featured listing/month', 'Priority support'] },
    { id: 'business', name: 'Business', price: 2999, billingCycle: 'monthly', commission: 5,  features: ['Everything in Pro', 'Team accounts (5 members)', 'API access', 'Dedicated account manager', 'Custom invoicing'] },
  ]}});
});

subscriptionRouter.post('/subscribe', authenticate, async (req, res) => {
  const prisma = require('../config/db');
  try {
    const { planId } = req.body;
    if (!['free', 'pro', 'business'].includes(planId)) return res.status(400).json({ success: false, message: 'Invalid plan' });
    await prisma.notification.create({
      data: {
        userId: req.user.id,
        type: 'SUBSCRIPTION',
        title: `${planId.toUpperCase()} plan activated!`,
        message: `Your subscription has been updated.`,
        linkUrl: '/dashboard.html',
      }
    });
    return res.json({ success: true, message: `Subscribed to ${planId} plan` });
  } catch (err) {
    return res.status(500).json({ success: false, message: 'Failed to subscribe' });
  }
});

// ── ADMIN ─────────────────────────────────────────────
const adminRouter = express.Router();
adminRouter.use(authenticate, requireAdmin);

adminRouter.get('/stats', async (req, res) => {
  const prisma = require('../config/db');
  try {
    const [users, services, orders, barters, completed] = await Promise.all([
      prisma.user.count(),
      prisma.service.count({ where: { status: 'ACTIVE' } }),
      prisma.order.count(),
      prisma.barterRequest.count({ where: { status: 'ACTIVE' } }),
      prisma.order.count({ where: { status: 'COMPLETED' } }),
    ]);
    const vol = await prisma.transaction.aggregate({ where: { type: 'SERVICE_EARNING', status: 'COMPLETED' }, _sum: { amount: true } });
    return res.json({ success: true, data: { users, services, orders, completedOrders: completed, barterRequests: barters, totalVolume: vol._sum.amount || 0 } });
  } catch (err) { return res.status(500).json({ success: false }); }
});

adminRouter.get('/users', async (req, res) => {
  const prisma = require('../config/db');
  const { page = 1, limit = 20 } = req.query;
  const skip = (page - 1) * parseInt(limit);
  const [users, total] = await Promise.all([
    prisma.user.findMany({ skip, take: parseInt(limit), orderBy: { createdAt: 'desc' }, select: { id: true, firstName: true, lastName: true, email: true, role: true, isActive: true, createdAt: true, reputationScore: true } }),
    prisma.user.count()
  ]);
  return res.json({ success: true, data: { users, total } });
});

adminRouter.put('/users/:id/ban', async (req, res) => {
  const prisma = require('../config/db');
  await prisma.user.update({ where: { id: req.params.id }, data: { isActive: false } });
  return res.json({ success: true, message: 'User banned' });
});

// ── MOUNT ALL ─────────────────────────────────────────
router.use('/auth',          authRouter);
router.use('/users',         userRouter);
router.use('/barter',        barterRouter);
router.use('/services',      serviceRouter);
router.use('/orders',        orderRouter);
router.use('/messages',      messageRouter);
router.use('/credits',       creditRouter);
router.use('/subscriptions', subscriptionRouter);
router.use('/admin',         adminRouter);

module.exports = router; thsi is src/routes/index.js, 



// src/middleware/auth.js
const { verifyAccessToken } = require('../utils/jwt');
const { unauthorized, forbidden } = require('../utils/response');
const prisma = require('../config/db');

// ── Authenticate JWT ──
const authenticate = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return unauthorized(res, 'No token provided');
    }

    const token = authHeader.split(' ')[1];
    const decoded = verifyAccessToken(token);

    const user = await prisma.user.findUnique({
      where: { id: decoded.userId },
      select: {
        id: true,
        email: true,
        firstName: true,
        lastName: true,
        role: true,
        isActive: true,
        emailVerified: true,
        profilePhoto: true,
        city: true,
        reputationScore: true,
        freelanceWallet: { select: { balance: true } },
      }
    });

    if (!user) return unauthorized(res, 'User not found');
    if (!user.isActive) return forbidden(res, 'Account is deactivated');

    req.user = user;
    next();
  } catch (err) {
    if (err.name === 'TokenExpiredError') return unauthorized(res, 'Token expired');
    if (err.name === 'JsonWebTokenError') return unauthorized(res, 'Invalid token');
    return unauthorized(res, 'Authentication failed');
  }
};

// ── Optional Auth (doesn't fail if no token) ──
const optionalAuth = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    if (authHeader && authHeader.startsWith('Bearer ')) {
      const token = authHeader.split(' ')[1];
      const decoded = verifyAccessToken(token);
      const user = await prisma.user.findUnique({ where: { id: decoded.userId } });
      if (user && user.isActive) req.user = user;
    }
  } catch (_) { /* ignore */ }
  next();
};

// ── Role check ──
const requireRole = (...roles) => (req, res, next) => {
  if (!req.user) return unauthorized(res);
  if (!roles.includes(req.user.role)) return forbidden(res, 'Insufficient permissions');
  next();
};

const requireAdmin = requireRole('ADMIN');
const requireModerator = requireRole('ADMIN', 'MODERATOR');

module.exports = { authenticate, optionalAuth, requireRole, requireAdmin, requireModerator };
this is src/middleware/authjs,


// src/middleware/upload.js
const multer = require('multer');
const path   = require('path');
const fs     = require('fs');

// ── Ensure upload dirs exist ──
const UPLOAD_ROOT = path.join(__dirname, '../../uploads');
['profiles', 'gigs', 'barter'].forEach(d => {
  const p = path.join(UPLOAD_ROOT, d);
  if (!fs.existsSync(p)) fs.mkdirSync(p, { recursive: true });
});

// ── Storage factory ──
const storage = (folder) => multer.diskStorage({
  destination: (req, file, cb) => cb(null, path.join(UPLOAD_ROOT, folder)),
  filename: (req, file, cb) => {
    const ext  = path.extname(file.originalname).toLowerCase();
    const name = `${folder}_${req.user?.id || 'anon'}_${Date.now()}${ext}`;
    cb(null, name);
  },
});

// ── File filter — images only ──
const imageFilter = (req, file, cb) => {
  const allowed = ['.jpg', '.jpeg', '.png', '.gif', '.webp'];
  const ext = path.extname(file.originalname).toLowerCase();
  if (allowed.includes(ext) && file.mimetype.startsWith('image/')) {
    cb(null, true);
  } else {
    cb(new Error('Only image files are allowed (jpg, jpeg, png, gif, webp)'), false);
  }
};

// ── Exportable uploaders ──
const MB = 1024 * 1024;

const uploadProfile = multer({
  storage: storage('profiles'),
  fileFilter: imageFilter,
  limits: { fileSize: 5 * MB },
}).single('profilePhoto');

const uploadGigImages = multer({
  storage: storage('gigs'),
  fileFilter: imageFilter,
  limits: { fileSize: 10 * MB },
}).array('images', 5); // max 5 images per gig

const uploadBarterImage = multer({
  storage: storage('barter'),
  fileFilter: imageFilter,
  limits: { fileSize: 5 * MB },
}).single('image');

// ── Promisified wrappers (for async/await in controllers) ──
const runMiddleware = (req, res, fn) =>
  new Promise((resolve, reject) => {
    fn(req, res, (err) => {
      if (err instanceof multer.MulterError) {
        if (err.code === 'LIMIT_FILE_SIZE') {
          reject(new Error('File too large. Max size: 10MB'));
        } else {
          reject(new Error('Upload error: ' + err.message));
        }
      } else if (err) {
        reject(err);
      } else {
        resolve();
      }
    });
  });

// ── Helper: get public URL from uploaded file path ──
const fileUrl = (req, file) => {
  if (!file) return null;
  const relativePath = file.path.replace(path.join(__dirname, '../../'), '');
  return '/' + relativePath.replace(/\\/g, '/');
};

module.exports = { uploadProfile, uploadGigImages, uploadBarterImage, runMiddleware, fileUrl }; this is src/middleware/upload.js,

// src/middleware/validate.js
const { validationResult } = require('express-validator');
const { badRequest } = require('../utils/response');

const validate = (req, res, next) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return badRequest(res, 'Validation failed', errors.array().map(e => ({
      field: e.path,
      message: e.msg,
    })));
  }
  next();
};

module.exports = validate;
this is src/middleware/validate.js,



// src/utils/email.js
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  host: process.env.EMAIL_HOST || 'smtp.gmail.com',
  port: parseInt(process.env.EMAIL_PORT) || 587,
  secure: false,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS,
  },
});

const emailTemplates = {
  welcome: (firstName) => ({
    subject: 'Welcome to SwiftExchange!',
    html: `
      <div style="font-family:Inter,sans-serif;max-width:560px;margin:0 auto;padding:40px 24px;">
        <div style="background:#6C3FE8;border-radius:12px;padding:8px 14px;display:inline-block;margin-bottom:24px;">
          <span style="color:white;font-weight:700;font-size:15px;">SE</span>
          <span style="color:white;font-weight:600;font-size:15px;margin-left:8px;">SwiftExchange</span>
        </div>
        <h1 style="font-size:28px;font-weight:700;color:#0A0A0F;margin-bottom:12px;">Welcome, ${firstName}!</h1>
        <p style="color:#3D3A50;line-height:1.7;margin-bottom:24px;">
          You're now part of India's first all-in-one skills platform. You can start trading skills, 
          freelancing, and building connections right away.
        </p>
        <a href="${process.env.FRONTEND_URL}" 
          style="background:#6C3FE8;color:white;padding:14px 28px;border-radius:10px;text-decoration:none;font-weight:600;display:inline-block;">
          Go to your dashboard
        </a>
        <p style="color:#6B6880;font-size:13px;margin-top:32px;">SwiftExchange Technologies Pvt. Ltd. · Chennai, India</p>
      </div>
    `
  }),

  verifyEmail: (firstName, verifyUrl) => ({
    subject: 'Verify your SwiftExchange email',
    html: `
      <div style="font-family:Inter,sans-serif;max-width:560px;margin:0 auto;padding:40px 24px;">
        <h2 style="font-size:24px;font-weight:700;color:#0A0A0F;margin-bottom:12px;">Verify your email</h2>
        <p style="color:#3D3A50;line-height:1.7;margin-bottom:24px;">Hi ${firstName}, click the button below to verify your email address. This link expires in 24 hours.</p>
        <a href="${verifyUrl}"
          style="background:#6C3FE8;color:white;padding:14px 28px;border-radius:10px;text-decoration:none;font-weight:600;display:inline-block;">
          Verify email
        </a>
        <p style="color:#6B6880;font-size:13px;margin-top:32px;">If you didn't create an account, ignore this email.</p>
      </div>
    `
  }),

  passwordReset: (firstName, resetUrl) => ({
    subject: 'Reset your SwiftExchange password',
    html: `
      <div style="font-family:Inter,sans-serif;max-width:560px;margin:0 auto;padding:40px 24px;">
        <h2 style="font-size:24px;font-weight:700;color:#0A0A0F;margin-bottom:12px;">Reset your password</h2>
        <p style="color:#3D3A50;line-height:1.7;margin-bottom:24px;">Hi ${firstName}, click the button below to reset your password. This link expires in 1 hour.</p>
        <a href="${resetUrl}"
          style="background:#6C3FE8;color:white;padding:14px 28px;border-radius:10px;text-decoration:none;font-weight:600;display:inline-block;">
          Reset password
        </a>
        <p style="color:#6B6880;font-size:13px;margin-top:32px;">If you didn't request this, ignore this email.</p>
      </div>
    `
  }),

  orderPlaced: (sellerName, orderDetails) => ({
    subject: `New order received — ${orderDetails.serviceTitle}`,
    html: `
      <div style="font-family:Inter,sans-serif;max-width:560px;margin:0 auto;padding:40px 24px;">
        <h2 style="font-size:24px;font-weight:700;color:#0A0A0F;margin-bottom:12px;">New order!</h2>
        <p style="color:#3D3A50;line-height:1.7;margin-bottom:16px;">Hi ${sellerName}, you received a new order for <strong>${orderDetails.serviceTitle}</strong>.</p>
        <div style="background:#F7F6F2;border-radius:10px;padding:20px;margin-bottom:24px;">
          <div style="margin-bottom:8px;"><strong>Package:</strong> ${orderDetails.packageType}</div>
          <div style="margin-bottom:8px;"><strong>Amount:</strong> ${orderDetails.priceCredits} credits (₹${orderDetails.priceCredits * 100})</div>
          <div><strong>Delivery by:</strong> ${new Date(orderDetails.deliveryDate).toLocaleDateString('en-IN')}</div>
        </div>
        <a href="${process.env.FRONTEND_URL}/dashboard"
          style="background:#6C3FE8;color:white;padding:14px 28px;border-radius:10px;text-decoration:none;font-weight:600;display:inline-block;">
          View order in dashboard
        </a>
      </div>
    `
  }),
};

const sendEmail = async (to, templateKey, templateData) => {
  try {
    const template = emailTemplates[templateKey](...templateData);
    await transporter.sendMail({
      from: `SwiftExchange <${process.env.EMAIL_FROM}>`,
      to,
      subject: template.subject,
      html: template.html,
    });
    console.log(`Email sent to ${to} [${templateKey}]`);
  } catch (err) {
    // Don't block the main flow on email failure
    console.error(`Email send failed [${templateKey}]:`, err.message);
  }
};

module.exports = { sendEmail };
this is src/utils/email.js,


// src/utils/jwt.js
const jwt = require('jsonwebtoken');
const { v4: uuidv4 } = require('uuid');
const prisma = require('../config/db');

const generateAccessToken = (userId) => {
  return jwt.sign(
    { userId, type: 'access' },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRES_IN || '15m' }
  );
};

const generateRefreshToken = async (userId) => {
  const token = uuidv4();
  const expiresAt = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // 30 days

  await prisma.refreshToken.create({
    data: { userId, token, expiresAt }
  });

  return token;
};

const verifyAccessToken = (token) => {
  return jwt.verify(token, process.env.JWT_SECRET);
};

const rotateRefreshToken = async (oldToken) => {
  const stored = await prisma.refreshToken.findUnique({ where: { token: oldToken } });

  if (!stored) throw new Error('Invalid refresh token');
  if (new Date() > stored.expiresAt) {
    await prisma.refreshToken.delete({ where: { token: oldToken } });
    throw new Error('Refresh token expired');
  }

  // Delete old, create new
  await prisma.refreshToken.delete({ where: { token: oldToken } });
  const newToken = await generateRefreshToken(stored.userId);
  const accessToken = generateAccessToken(stored.userId);

  return { accessToken, refreshToken: newToken, userId: stored.userId };
};

module.exports = { generateAccessToken, generateRefreshToken, verifyAccessToken, rotateRefreshToken };
this is src/utils/jwt.js,


// src/utils/response.js

const success = (res, data = {}, message = 'Success', statusCode = 200) => {
  return res.status(statusCode).json({
    success: true,
    message,
    data,
    timestamp: new Date().toISOString(),
  });
};

const created = (res, data = {}, message = 'Created successfully') => {
  return success(res, data, message, 201);
};

const error = (res, message = 'Something went wrong', statusCode = 500, errors = null) => {
  const body = {
    success: false,
    message,
    timestamp: new Date().toISOString(),
  };
  if (errors) body.errors = errors;
  return res.status(statusCode).json(body);
};

const notFound = (res, message = 'Resource not found') => error(res, message, 404);
const unauthorized = (res, message = 'Unauthorized') => error(res, message, 401);
const forbidden = (res, message = 'Forbidden') => error(res, message, 403);
const badRequest = (res, message = 'Bad request', errors = null) => error(res, message, 400, errors);

module.exports = { success, created, error, notFound, unauthorized, forbidden, badRequest };
this is src/utils/response.js,


// src/utils/seed.js
require('dotenv').config();
const bcrypt = require('bcryptjs');
const prisma = require('../config/db');

async function seed() {
  console.log('🌱 Seeding database...');

  // Clean existing data (dev only)
  if (process.env.NODE_ENV !== 'production') {
    await prisma.message.deleteMany();
    await prisma.conversation.deleteMany();
    await prisma.notification.deleteMany();
    await prisma.orderDelivery.deleteMany();
    await prisma.order.deleteMany();
    await prisma.review.deleteMany();
    await prisma.servicePackage.deleteMany();
    await prisma.service.deleteMany();
    await prisma.barterMatch.deleteMany();
    await prisma.barterRequest.deleteMany();
    await prisma.withdrawalRequest.deleteMany();
    await prisma.transaction.deleteMany();
    await prisma.freelanceWallet.deleteMany();
    await prisma.refreshToken.deleteMany();
    await prisma.passwordReset.deleteMany();
    await prisma.user.deleteMany();
    console.log('🗑️  Cleared existing data');
  }

  const hash = await bcrypt.hash('password123', 12);

  // Create demo users
  const users = await Promise.all([
    prisma.user.create({
      data: {
        firstName: 'Priya', lastName: 'Kumar',
        email: 'priya@demo.com', passwordHash: hash,
        city: 'Chennai', bio: 'UI/UX Designer with 4 years experience. Love creating clean, minimal interfaces.',
        skillsOffered: ['Logo Design', 'UI/UX Design', 'Brand Identity'],
        skillsNeeded: ['React Development', 'SEO Writing'],
        reputationScore: 92, emailVerified: true,
      }
    }),
    prisma.user.create({
      data: {
        firstName: 'Ravi', lastName: 'Venkat',
        email: 'ravi@demo.com', passwordHash: hash,
        city: 'Bangalore', bio: 'Full-stack React developer. Building products that scale.',
        skillsOffered: ['React Development', 'Node.js', 'PostgreSQL'],
        skillsNeeded: ['Logo Design', 'Video Editing'],
        reputationScore: 88, emailVerified: true,
      }
    }),
    prisma.user.create({
      data: {
        firstName: 'Meera', lastName: 'Sharma',
        email: 'meera@demo.com', passwordHash: hash,
        city: 'Delhi', bio: 'Senior content writer. SEO specialist for SaaS and tech brands.',
        skillsOffered: ['SEO Writing', 'Copywriting', 'Content Strategy'],
        skillsNeeded: ['Social Media Management', 'Graphic Design'],
        reputationScore: 95, emailVerified: true,
      }
    }),
    prisma.user.create({
      data: {
        firstName: 'Kiran', lastName: 'Shetty',
        email: 'kiran@demo.com', passwordHash: hash,
        city: 'Mumbai', bio: 'Video editor specialising in YouTube and reels.',
        skillsOffered: ['Video Editing', 'Motion Graphics'],
        skillsNeeded: ['Copywriting', 'Logo Design'],
        reputationScore: 76, emailVerified: true,
      }
    }),
    // Admin user
    prisma.user.create({
      data: {
        firstName: 'Admin', lastName: 'SwiftExchange',
        email: 'admin@swiftexchange.in', passwordHash: hash,
        city: 'Chennai', role: 'ADMIN',
        reputationScore: 100, emailVerified: true,
      }
    }),
  ]);

  console.log(`✅ Created ${users.length} users`);

  // Create wallets
  await Promise.all(users.map(u => prisma.freelanceWallet.create({
    data: { userId: u.id, balance: Math.floor(Math.random() * 500) + 50 }
  })));

  // Create services for Priya
  const priyaService = await prisma.service.create({
    data: {
      sellerId: users[0].id,
      title: 'I will design a modern professional logo with unlimited revisions',
      category: 'Design & Creative',
      subcategory: 'Logo Design',
      description: 'Professional logo design for your brand. Clean, modern, and memorable. Every logo comes with vector files, multiple colour variations, and brand guidelines document. I specialise in tech startups, SaaS products, and professional services.',
      tags: ['logo', 'branding', 'design', 'identity'],
      ratingAvg: 4.9, reviewCount: 142, orderCount: 142,
      packages: {
        create: [
          { packageType: 'basic', priceCredits: 15, description: '1 logo concept, PNG/JPG files', deliveryDays: 2, revisions: 3, features: ['1 concept', '3 revisions', 'PNG & JPG', '2-day delivery'] },
          { packageType: 'standard', priceCredits: 30, description: '3 concepts, vector files included', deliveryDays: 3, revisions: 5, features: ['3 concepts', '5 revisions', 'Vector files', 'Brand guidelines', '3-day delivery'] },
          { packageType: 'premium', priceCredits: 50, description: 'Full brand identity package', deliveryDays: 5, revisions: 999, features: ['5 concepts', 'Unlimited revisions', 'Full brand kit', 'Social media kit', '5-day delivery'] },
        ]
      }
    }
  });

  // Create service for Ravi
  const raviService = await prisma.service.create({
    data: {
      sellerId: users[1].id,
      title: 'I will build a full-stack React web application with clean code',
      category: 'Development',
      subcategory: 'Web Development',
      description: 'Senior React developer available for web app development. I build scalable, well-documented React apps with Node.js backend and PostgreSQL database.',
      tags: ['react', 'nodejs', 'javascript', 'fullstack'],
      ratingAvg: 4.8, reviewCount: 88, orderCount: 88,
      packages: {
        create: [
          { packageType: 'basic', priceCredits: 50, description: 'Landing page or simple React component', deliveryDays: 5, revisions: 2, features: ['1 page', '2 revisions', 'Responsive', 'Source code'] },
          { packageType: 'standard', priceCredits: 150, description: 'Multi-page React app with API', deliveryDays: 14, revisions: 3, features: ['5 pages', 'REST API', 'Auth system', 'Deployment help'] },
          { packageType: 'premium', priceCredits: 350, description: 'Full SaaS application', deliveryDays: 30, revisions: 5, features: ['Full app', 'Payments', 'Admin panel', 'Deployment', '30-day support'] },
        ]
      }
    }
  });

  // Create service for Meera
  await prisma.service.create({
    data: {
      sellerId: users[2].id,
      title: 'I will write SEO-optimised blog posts and articles that rank on Google',
      category: 'Writing & Content',
      description: '5+ years writing for tech, finance and lifestyle brands. Every article includes keyword research, meta description and internal linking strategy.',
      tags: ['seo', 'writing', 'blog', 'content'],
      ratingAvg: 5.0, reviewCount: 203, orderCount: 203,
      packages: {
        create: [
          { packageType: 'basic', priceCredits: 12, description: '800-word SEO blog post', deliveryDays: 2, revisions: 2, features: ['800 words', 'Keyword research', 'Meta description', '2 revisions'] },
          { packageType: 'standard', priceCredits: 25, description: '1,500-word in-depth article', deliveryDays: 3, revisions: 3, features: ['1,500 words', 'Keyword research', 'Internal links', 'Featured image brief'] },
          { packageType: 'premium', priceCredits: 60, description: '5-article content package', deliveryDays: 10, revisions: 5, features: ['5 articles', 'Content calendar', 'SEO strategy', 'Unlimited revisions'] },
        ]
      }
    }
  });

  console.log('✅ Created services');

  // Create barter requests
  await Promise.all([
    prisma.barterRequest.create({
      data: {
        userId: users[0].id,
        skillOffered: 'Logo Design', skillNeeded: 'React Development',
        offerCategory: 'Design & Creative', needCategory: 'Development',
        description: 'Need a React landing page built. Will design a professional logo in return.',
        timeline: '1 week', city: 'Chennai', isRemote: true,
      }
    }),
    prisma.barterRequest.create({
      data: {
        userId: users[1].id,
        skillOffered: 'React Development', skillNeeded: 'Logo Design',
        offerCategory: 'Development', needCategory: 'Design & Creative',
        description: 'Building a SaaS product and need a clean logo. Will build a React app in return.',
        timeline: '1 week', city: 'Bangalore', isRemote: true,
      }
    }),
    prisma.barterRequest.create({
      data: {
        userId: users[2].id,
        skillOffered: 'SEO Content', skillNeeded: 'UI/UX Design',
        offerCategory: 'Writing & Content', needCategory: 'Design & Creative',
        description: 'Need 5 Figma screens designed for my app. Will write 5 SEO articles in return.',
        timeline: '2 weeks', city: 'Delhi', isRemote: true,
      }
    }),
    prisma.barterRequest.create({
      data: {
        userId: users[3].id,
        skillOffered: 'Video Editing', skillNeeded: 'Copywriting',
        offerCategory: 'Video & Animation', needCategory: 'Writing & Content',
        description: 'Need landing page copy written. Will edit 3 YouTube videos in return.',
        timeline: '1 week', city: 'Mumbai', isRemote: true,
      }
    }),
  ]);

  console.log('✅ Created barter requests');
  console.log('\n🎉 Seed complete!');
  console.log('\n📧 Demo login credentials:');
  console.log('   Email: priya@demo.com  | Password: password123');
  console.log('   Email: ravi@demo.com   | Password: password123');
  console.log('   Email: admin@swiftexchange.in | Password: password123');
}

seed()
  .catch(e => { console.error('❌ Seed failed:', e); process.exit(1); })
  .finally(() => prisma.$disconnect());
this is src/utils/seed.js,


// src/config/db.js
const { PrismaClient } = require('@prisma/client');

const prisma = new PrismaClient({
  log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
});

// Graceful shutdown
process.on('beforeExit', async () => {
  await prisma.$disconnect();
});

module.exports = prisma;
this is src/db.js, 


// src/socket.js — FIXED VERSION with proper real-time notifications
const { verifyAccessToken } = require('./utils/jwt');
const prisma = require('./config/db');

const setupSocket = (io) => {
  // Authenticate socket connections
  io.use(async (socket, next) => {
    try {
      const token =
        socket.handshake.auth.token ||
        socket.handshake.headers.authorization?.split(' ')[1];

      if (!token) return next(new Error('Authentication required'));

      const decoded = verifyAccessToken(token);
      const user = await prisma.user.findUnique({
        where: { id: decoded.userId },
        select: { id: true, firstName: true, lastName: true, profilePhoto: true, isActive: true }
      });

      if (!user || !user.isActive) return next(new Error('User not found or inactive'));
      socket.user = user;
      next();
    } catch (err) {
      next(new Error('Invalid token'));
    }
  });

  // Track online users: userId -> Set<socketId>
  const onlineUsers = new Map();

  io.on('connection', (socket) => {
    const userId = socket.user.id;

    // Track multiple sockets per user (tabs)
    if (!onlineUsers.has(userId)) {
      onlineUsers.set(userId, new Set());
    }
    onlineUsers.get(userId).add(socket.id);

    // Join personal room for notifications
    socket.join(`user:${userId}`);

    console.log(`✅ Connected: ${socket.user.firstName} (${userId}) | ${socket.id}`);

    // Broadcast online status to all
    socket.broadcast.emit('user:online', { userId, firstName: socket.user.firstName });

    // Send unread notification count on connect
    prisma.notification.count({
      where: { userId, isRead: false }
    }).then(count => {
      socket.emit('notification:count', { count });
    }).catch(() => {});

    // ── JOIN CONVERSATION ROOM ──
    socket.on('conversation:join', async ({ conversationId }) => {
      try {
        const conv = await prisma.conversation.findUnique({
          where: { id: conversationId },
          select: { user1Id: true, user2Id: true }
        });

        if (!conv) return socket.emit('error', { message: 'Conversation not found' });
        if (conv.user1Id !== userId && conv.user2Id !== userId) {
          return socket.emit('error', { message: 'Access denied' });
        }

        socket.join(`conv:${conversationId}`);
        socket.emit('conversation:joined', { conversationId });
      } catch (err) {
        socket.emit('error', { message: 'Failed to join conversation' });
      }
    });

    // ── LEAVE CONVERSATION ROOM ──
    socket.on('conversation:leave', ({ conversationId }) => {
      socket.leave(`conv:${conversationId}`);
    });

    // ── SEND MESSAGE VIA SOCKET ──
    socket.on('message:send', async ({ conversationId, messageText, attachments }) => {
      try {
        if (!messageText?.trim()) return;

        const conv = await prisma.conversation.findUnique({
          where: { id: conversationId },
          select: { user1Id: true, user2Id: true }
        });

        if (!conv || (conv.user1Id !== userId && conv.user2Id !== userId)) {
          return socket.emit('error', { message: 'Access denied' });
        }

        // Save message to DB
        const [message] = await prisma.$transaction([
          prisma.message.create({
            data: {
              conversationId,
              senderId: userId,
              messageText: messageText.trim(),
              attachments: attachments || [],
            },
            include: {
              sender: { select: { id: true, firstName: true, lastName: true, profilePhoto: true } }
            }
          }),
          prisma.conversation.update({
            where: { id: conversationId },
            data: { lastMessageAt: new Date() }
          }),
        ]);

        // Broadcast to everyone in the conversation room
        io.to(`conv:${conversationId}`).emit('message:new', message);

        // Notify recipient with real-time banner
        const recipientId = conv.user1Id === userId ? conv.user2Id : conv.user1Id;

        // Save DB notification
        await prisma.notification.create({
          data: {
            userId: recipientId,
            type: 'NEW_MESSAGE',
            title: socket.user.firstName,
            message: messageText.slice(0, 80),
            linkUrl: `/dashboard.html#inbox`,
          }
        });

        // Emit notification banner to recipient's personal room
        io.to(`user:${recipientId}`).emit('notification:new', {
          type: 'NEW_MESSAGE',
          title: `💬 ${socket.user.firstName}`,
          message: messageText.slice(0, 60),
          conversationId,
          linkUrl: `/dashboard.html#inbox`,
          timestamp: new Date().toISOString(),
        });

        // Update unread count for recipient
        const unreadCount = await prisma.notification.count({
          where: { userId: recipientId, isRead: false }
        });
        io.to(`user:${recipientId}`).emit('notification:count', { count: unreadCount });

      } catch (err) {
        console.error('Socket message:send error:', err);
        socket.emit('error', { message: 'Failed to send message' });
      }
    });

    // ── TYPING INDICATORS ──
    socket.on('message:typing', ({ conversationId }) => {
      socket.to(`conv:${conversationId}`).emit('message:typing', {
        userId,
        firstName: socket.user.firstName,
        conversationId,
      });
    });

    socket.on('message:stop-typing', ({ conversationId }) => {
      socket.to(`conv:${conversationId}`).emit('message:stop-typing', {
        userId,
        conversationId
      });
    });

    // ── READ RECEIPT ──
    socket.on('message:read', async ({ conversationId }) => {
      try {
        await prisma.message.updateMany({
          where: {
            conversationId,
            senderId: { not: userId },
            readAt: null,
          },
          data: { readAt: new Date() }
        });

        socket.to(`conv:${conversationId}`).emit('message:read', {
          conversationId,
          readBy: userId,
          readAt: new Date().toISOString(),
        });
      } catch (err) { /* silent */ }
    });

    // ── DISCONNECT ──
    socket.on('disconnect', () => {
      const userSockets = onlineUsers.get(userId);
      if (userSockets) {
        userSockets.delete(socket.id);
        if (userSockets.size === 0) {
          onlineUsers.delete(userId);
          socket.broadcast.emit('user:offline', { userId });
        }
      }
      console.log(`❌ Disconnected: ${socket.user.firstName} (${socket.id})`);
    });
  });

  // Helper: send notification to a specific user from anywhere in the app
  const notifyUser = (userId, event, data) => {
    io.to(`user:${userId}`).emit(event, data);
  };

  // Expose io on the app for use in controllers
  return { notifyUser, onlineUsers };
};

module.exports = setupSocket; this is src/socket.js


generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String    @id @default(uuid())
  email           String    @unique
  phone           String?   @unique
  passwordHash    String
  firstName       String
  lastName        String
  profilePhoto    String?
  bio             String?
  city            String?
  country         String    @default("India")
  languages       String[]  @default(["English"])
  skillsOffered   String[]  @default([])
  skillsNeeded    String[]  @default([])
  reputationScore Int       @default(0)
  emailVerified   Boolean   @default(false)
  phoneVerified   Boolean   @default(false)
  kycVerified     Boolean   @default(false)
  role            UserRole  @default(USER)
  isActive        Boolean   @default(true)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  lastLoginAt     DateTime?

  freelanceWallet  FreelanceWallet?
  barterRequests   BarterRequest[]
  barterMatchesA   BarterMatch[]    @relation("BarterUser1")
  barterMatchesB   BarterMatch[]    @relation("BarterUser2")
  servicesAsSeller Service[]        @relation("SellerServices")
  ordersAsBuyer    Order[]          @relation("BuyerOrders")
  ordersAsSeller   Order[]          @relation("SellerOrders")
  reviewsGiven     Review[]         @relation("ReviewerUser")
  reviewsReceived  Review[]         @relation("RevieweeUser")
  conversationsA   Conversation[]   @relation("ConvUser1")
  conversationsB   Conversation[]   @relation("ConvUser2")
  messagesSent     Message[]
  notifications    Notification[]
  transactions     Transaction[]
  refreshTokens    RefreshToken[]
  passwordResets   PasswordReset[]
}

enum UserRole {
  USER
  ADMIN
  MODERATOR
}

model FreelanceWallet {
  id             String   @id @default(uuid())
  userId         String   @unique
  user           User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  balance        Float    @default(0)
  totalEarned    Float    @default(0)
  totalSpent     Float    @default(0)
  totalWithdrawn Float    @default(0)
  updatedAt      DateTime @updatedAt

  withdrawalRequests WithdrawalRequest[]
}

model WithdrawalRequest {
  id            String           @id @default(uuid())
  walletId      String
  wallet        FreelanceWallet  @relation(fields: [walletId], references: [id])
  amount        Float
  bankName      String
  accountNumber String
  ifscCode      String
  accountName   String
  status        WithdrawalStatus @default(PENDING)
  processedAt   DateTime?
  createdAt     DateTime         @default(now())
}

enum WithdrawalStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
}

model Transaction {
  id            String          @id @default(uuid())
  userId        String
  user          User            @relation(fields: [userId], references: [id])
  type          TransactionType
  amount        Float
  currency      String          @default("INR")
  creditsAmount Float?
  status        TxnStatus       @default(PENDING)
  paymentMethod String?
  gatewayTxnId  String?
  description   String?
  createdAt     DateTime        @default(now())
  updatedAt     DateTime        @updatedAt
}

enum TransactionType {
  CREDIT_PURCHASE
  CREDIT_WITHDRAWAL
  SERVICE_PAYMENT
  SERVICE_EARNING
  COMMISSION
  REFUND
}

enum TxnStatus {
  PENDING
  COMPLETED
  FAILED
  REFUNDED
}

model BarterRequest {
  id            String       @id @default(uuid())
  userId        String
  user          User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  skillOffered  String
  skillNeeded   String
  offerCategory String?
  needCategory  String?
  description   String?
  timeline      String       @default("Flexible")
  city          String?
  isRemote      Boolean      @default(true)
  status        BarterStatus @default(ACTIVE)
  viewCount     Int          @default(0)
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  matchesAsReq1 BarterMatch[] @relation("BarterReq1")
  matchesAsReq2 BarterMatch[] @relation("BarterReq2")
}

enum BarterStatus {
  ACTIVE
  MATCHED
  IN_PROGRESS
  COMPLETED
  CANCELLED
}

model BarterMatch {
  id               String      @id @default(uuid())
  request1Id       String
  request2Id       String
  user1Id          String
  user2Id          String
  request1         BarterRequest @relation("BarterReq1", fields: [request1Id], references: [id])
  request2         BarterRequest @relation("BarterReq2", fields: [request2Id], references: [id])
  user1            User          @relation("BarterUser1", fields: [user1Id], references: [id])
  user2            User          @relation("BarterUser2", fields: [user2Id], references: [id])
  status           MatchStatus  @default(PENDING)
  confirmedByUser1 Boolean      @default(false)
  confirmedByUser2 Boolean      @default(false)
  completedAt      DateTime?
  createdAt        DateTime     @default(now())
  updatedAt        DateTime     @updatedAt

  reviews      Review[]
  conversation Conversation?
}

enum MatchStatus {
  PENDING
  ACCEPTED
  IN_PROGRESS
  COMPLETED
  CANCELLED
  REJECTED
}

model Service {
  id          String        @id @default(uuid())
  sellerId    String
  seller      User          @relation("SellerServices", fields: [sellerId], references: [id], onDelete: Cascade)
  title       String
  category    String
  subcategory String?
  description String
  images      String[]      @default([])
  tags        String[]      @default([])
  status      ServiceStatus @default(ACTIVE)
  viewCount   Int           @default(0)
  orderCount  Int           @default(0)
  ratingAvg   Float         @default(0)
  reviewCount Int           @default(0)
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt

  packages ServicePackage[]
  orders   Order[]
  reviews  Review[]
}

enum ServiceStatus {
  ACTIVE
  PAUSED
  DELETED
  PENDING_REVIEW
}

model ServicePackage {
  id           String   @id @default(uuid())
  serviceId    String
  service      Service  @relation(fields: [serviceId], references: [id], onDelete: Cascade)
  packageType  String
  priceCredits Float
  description  String
  deliveryDays Int
  revisions    Int      @default(2)
  features     String[] @default([])

  orders Order[]
}

model Order {
  id           String      @id @default(uuid())
  serviceId    String
  packageId    String
  buyerId      String
  sellerId     String
  service      Service        @relation(fields: [serviceId], references: [id])
  package      ServicePackage @relation(fields: [packageId], references: [id])
  buyer        User           @relation("BuyerOrders", fields: [buyerId], references: [id])
  seller       User           @relation("SellerOrders", fields: [sellerId], references: [id])
  priceCredits Float
  requirements Json?
  status       OrderStatus @default(PENDING)
  deliveryDate DateTime?
  completedAt  DateTime?
  cancelledAt  DateTime?
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt

  deliveries   OrderDelivery[]
  review       Review?
  conversation Conversation?
}

enum OrderStatus {
  PENDING
  ACCEPTED
  IN_PROGRESS
  DELIVERED
  REVISION_REQUESTED
  COMPLETED
  CANCELLED
  DISPUTED
}

model OrderDelivery {
  id             String   @id @default(uuid())
  orderId        String
  order          Order    @relation(fields: [orderId], references: [id])
  files          String[] @default([])
  message        String?
  revisionNumber Int      @default(0)
  createdAt      DateTime @default(now())
}

// ── REVIEWS — fixed: no multi-relation on same field ──
model Review {
  id             String   @id @default(uuid())
  reviewerId     String
  revieweeId     String
  reviewer       User     @relation("ReviewerUser", fields: [reviewerId], references: [id])
  reviewee       User     @relation("RevieweeUser", fields: [revieweeId], references: [id])
  type           String   // "service" | "barter"
  serviceId      String?
  orderId        String?  @unique
  barterMatchId  String?
  rating         Int
  reviewText     String?
  sellerResponse String?
  helpfulCount   Int      @default(0)
  createdAt      DateTime @default(now())

  service     Service?     @relation(fields: [serviceId], references: [id])
  order       Order?       @relation(fields: [orderId], references: [id])
  barterMatch BarterMatch? @relation(fields: [barterMatchId], references: [id])
}

model Conversation {
  id            String    @id @default(uuid())
  user1Id       String
  user2Id       String
  orderId       String?   @unique
  matchId       String?   @unique
  user1         User      @relation("ConvUser1", fields: [user1Id], references: [id])
  user2         User      @relation("ConvUser2", fields: [user2Id], references: [id])
  order         Order?    @relation(fields: [orderId], references: [id])
  match         BarterMatch? @relation(fields: [matchId], references: [id])
  lastMessageAt DateTime?
  createdAt     DateTime  @default(now())

  messages Message[]
}

model Message {
  id             String       @id @default(uuid())
  conversationId String
  senderId       String
  conversation   Conversation @relation(fields: [conversationId], references: [id])
  sender         User         @relation(fields: [senderId], references: [id])
  messageText    String
  attachments    String[]     @default([])
  readAt         DateTime?
  createdAt      DateTime     @default(now())
}

model Notification {
  id        String   @id @default(uuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  type      String
  title     String
  message   String
  linkUrl   String?
  isRead    Boolean  @default(false)
  createdAt DateTime @default(now())
}

model RefreshToken {
  id        String   @id @default(uuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  token     String   @unique
  expiresAt DateTime
  createdAt DateTime @default(now())
}

model PasswordReset {
  id        String   @id @default(uuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  token     String   @unique
  expiresAt DateTime
  used      Boolean  @default(false)
  createdAt DateTime @default(now())
}
this is prisma/schema.prisma, 

# Copy this file to .env and fill in your values

# DATABASE — get free PostgreSQL at https://neon.tech
DATABASE_URL="postgresql://neondb_owner:npg_DcuvYwf4O8Hx@ep-small-wind-aprlzzi0.c-7.us-east-1.aws.neon.tech/neondb?sslmode=require"

# JWT — any long random strings
JWT_SECRET=mysecretkey12345abcdef678900
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=myrefreshkey98765zyxwvu54321
JWT_REFRESH_EXPIRES_IN=30d

# Server
PORT=5000
NODE_ENV=development
BCRYPT_ROUNDS=12

# Razorpay — optional, get from razorpay.com/dashboard
# Leave as-is for sandbox mode (credits added instantly for testing)
RAZORPAY_KEY_ID=rzp_test_sandbox
RAZORPAY_KEY_SECRET=sandbox

# Email — optional, for password reset emails
EMAIL_FROM=noreply@swiftexchange.in
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_app_password
 this is .env.example, 
 
 
 {
  "name": "swiftexchange",
  "version": "1.0.0",
  "description": "SwiftExchange — Exchange Skills. Build Wealth.",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "setup": "npm install && npx prisma generate && npx prisma db push && node src/utils/seed.js",
    "db:generate": "npx prisma generate",
    "db:push": "npx prisma db push",
    "db:migrate": "npx prisma migrate dev --name init",
    "db:seed": "node src/utils/seed.js",
    "db:studio": "npx prisma studio",
    "db:reset": "npx prisma db push --force-reset && node src/utils/seed.js"
  },
  "dependencies": {
    "@prisma/client": "^5.10.0",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.1",
    "express": "^4.18.2",
    "express-rate-limit": "^7.2.0",
    "express-validator": "^7.0.1",
    "helmet": "^7.1.0",
    "jsonwebtoken": "^9.0.2",
    "morgan": "^1.10.0",
    "multer": "^1.4.5-lts.1",
    "nodemailer": "^6.9.10",
    "socket.io": "^4.7.4",
    "uuid": "^9.0.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.0",
    "prisma": "^5.10.0"
  }
}
 this is package.json.





 
 
 
 
 
 
 
 
 
 
 
 
