/* ==========================================================================
   ZestMart — Interactive Quick-Commerce Logic & Behavioral Triggers
   ========================================================================== */

const FREE_DELIVERY_THRESHOLD = 199;

const CATEGORIES = [
  { id: 'all', name: 'All Items', icon: '✨' },
  { id: 'flash', name: 'Flash Steals', icon: '⚡' },
  { id: 'fruits', name: 'Fruits & Veg', icon: '🥑' },
  { id: 'dairy', name: 'Dairy & Bread', icon: '🥛' },
  { id: 'snacks', name: 'Munchies', icon: '🍿' },
  { id: 'drinks', name: 'Cold Drinks', icon: '🥤' },
  { id: 'instant', name: 'Instant Food', icon: '🍜' },
  { id: 'sweet', name: 'Sweet Tooth', icon: '🍫' }
];

const PRODUCTS = [
  {
    id: 1,
    name: 'Hass Avocado (Imported, Ready to Eat)',
    weight: '1 pc (180g - 220g)',
    price: 89,
    mrp: 149,
    category: 'fruits',
    emoji: '🥑',
    flash: true,
    stockLeft: 3,
    stockPercent: 18,
    social: '🔥 184 bought in last hour',
    eta: '8 MINS'
  },
  {
    id: 2,
    name: 'Farm Fresh Alphonso Mango Box',
    weight: '6 pcs (1.2 kg)',
    price: 349,
    mrp: 499,
    category: 'fruits',
    emoji: '🥭',
    flash: true,
    stockLeft: 4,
    stockPercent: 24,
    social: '⭐ #1 Bestseller today',
    eta: '8 MINS'
  },
  {
    id: 3,
    name: 'Amul Taaza Homogenised Toned Milk',
    weight: '1 L Tetra Pack',
    price: 72,
    mrp: 75,
    category: 'dairy',
    emoji: '🥛',
    flash: false,
    social: '⚡ Ordered 420+ times nearby',
    eta: '7 MINS'
  },
  {
    id: 4,
    name: 'Artisanal Sourdough Multigrain Loaf',
    weight: '400 g',
    price: 95,
    mrp: 130,
    category: 'dairy',
    emoji: '🍞',
    flash: true,
    stockLeft: 2,
    stockPercent: 12,
    social: '🔥 Freshly baked batch',
    eta: '8 MINS'
  },
  {
    id: 5,
    name: 'Kettle Cooked Sea Salt & Truffle Chips',
    weight: '115 g',
    price: 65,
    mrp: 99,
    category: 'snacks',
    emoji: '🥔',
    flash: true,
    stockLeft: 5,
    stockPercent: 30,
    social: '🔥 Trending in your area',
    eta: '8 MINS'
  },
  {
    id: 6,
    name: 'Organic Strawberry Punnet (Mahabaleshwar)',
    weight: '200 g',
    price: 79,
    mrp: 120,
    category: 'fruits',
    emoji: '🍓',
    flash: false,
    social: '✨ Handpicked morning harvest',
    eta: '8 MINS'
  },
  {
    id: 7,
    name: 'Cold Brew Hazelnut Iced Coffee Can',
    weight: '250 ml',
    price: 85,
    mrp: 110,
    category: 'drinks',
    emoji: '🧋',
    flash: false,
    social: '⚡ Instant energy favorite',
    eta: '7 MINS'
  },
  {
    id: 8,
    name: 'Korean Spicy Kimchi Ramen Bowl',
    weight: '140 g',
    price: 99,
    mrp: 135,
    category: 'instant',
    emoji: '🍜',
    flash: false,
    social: '🔥 96 bought in last 2 hrs',
    eta: '8 MINS'
  },
  {
    id: 9,
    name: 'Belgian 70% Dark Chocolate Bar',
    weight: '100 g',
    price: 145,
    mrp: 199,
    category: 'sweet',
    emoji: '🍫',
    flash: false,
    social: '💜 Repeat order favorite',
    eta: '8 MINS'
  },
  {
    id: 10,
    name: 'Greek Yogurt — Honey & Fig',
    weight: '120 g',
    price: 48,
    mrp: 60,
    category: 'dairy',
    emoji: '🍨',
    flash: false,
    social: '✨ High protein snack',
    eta: '7 MINS'
  },
  {
    id: 11,
    name: 'Sparkling Valencia Orange Juice',
    weight: '330 ml',
    price: 55,
    mrp: 75,
    category: 'drinks',
    emoji: '🍊',
    flash: false,
    social: '❄️ Chilled delivery guaranteed',
    eta: '8 MINS'
  },
  {
    id: 12,
    name: 'Peri-Peri Roasted Makhana (Fox Nuts)',
    weight: '90 g',
    price: 110,
    mrp: 150,
    category: 'snacks',
    emoji: '🍿',
    flash: false,
    social: '⭐ 4.9★ Rated healthy crunch',
    eta: '8 MINS'
  }
];

const SEARCH_PLACEHOLDERS = [
  'Search "Hass Avocado"...',
  'Search "Amul Milk"...',
  'Search "Korean Ramen"...',
  'Search "Dark Chocolate"...',
  'Search "Cold Brew Coffee"...'
];

// Application State
let cart = { 3: 1 }; // Pre-seeded with 1 item to trigger Endowment Effect
let activeCategory = 'all';
let searchQuery = '';
let countdownSeconds = 14 * 60 + 59;
let placeholderIndex = 0;
let toastTimeout = null;

// DOM References
const categoryStripEl = document.getElementById('categoryStrip');
const flashGridEl = document.getElementById('flashGrid');
const productGridEl = document.getElementById('productGrid');
const flashSectionEl = document.getElementById('flashSection');
const catalogTitleEl = document.getElementById('catalogTitle');
const searchInputEl = document.getElementById('searchInput');
const searchClearEl = document.getElementById('searchClear');

const headerCartCountEl = document.getElementById('headerCartCount');
const headerCartTotalEl = document.getElementById('headerCartTotal');
const headerSavingsPillEl = document.getElementById('headerSavingsPill');

const drawerBackdropEl = document.getElementById('drawerBackdrop');
const cartDrawerEl = document.getElementById('cartDrawer');
const goalTextEl = document.getElementById('goalText');
const goalFillEl = document.getElementById('goalFill');
const cartItemsContainerEl = document.getElementById('cartItemsContainer');
const upsellListEl = document.getElementById('upsellList');
const billCardEl = document.getElementById('billCard');
const drawerFooterEl = document.getElementById('drawerFooter');
const payBtnTotalEl = document.getElementById('payBtnTotal');

const prototypeModalEl = document.getElementById('prototypeModal');
const modalSummaryEl = document.getElementById('modalSummary');
const toastEl = document.getElementById('toast');

/* ==========================================================================
   1. Initialization
   ========================================================================== */
function init() {
  renderCategories();
  renderAllProducts();
  updateCartUI();
  startFlashTimer();
  startSearchPlaceholderCycle();
  bindEvents();
}

/* ==========================================================================
   2. Category & Product Rendering
   ========================================================================== */
function renderCategories() {
  if (!categoryStripEl) return;
  categoryStripEl.innerHTML = CATEGORIES.map(cat => `
    <button class="cat-pill ${activeCategory === cat.id ? 'active' : ''}" data-cat="${cat.id}">
      <span class="cat-icon">${cat.icon}</span>
      <span class="cat-name">${cat.name}</span>
    </button>
  `).join('');
}

function createProductCardHTML(product) {
  const qty = cart[product.id] || 0;
  const discountPct = Math.round(((product.mrp - product.price) / product.mrp) * 100);
  const savings = product.mrp - product.price;

  const stockHTML = product.stockLeft
    ? `
      <div class="stock-meter">
        <div class="stock-text">Only ${product.stockLeft} left at this price!</div>
        <div class="stock-track">
          <div class="stock-fill" style="width: ${product.stockPercent}%"></div>
        </div>
      </div>
    `
    : '';

  const actionHTML = qty === 0
    ? `<button class="add-btn" onclick="updateQty(${product.id}, 1)">ADD</button>`
    : `
      <div class="stepper">
        <button onclick="updateQty(${product.id}, -1)" aria-label="Decrease quantity">−</button>
        <span>${qty}</span>
        <button onclick="updateQty(${product.id}, 1)" aria-label="Increase quantity">+</button>
      </div>
    `;

  return `
    <article class="product-card">
      ${discountPct > 0 ? `<div class="discount-ribbon ${product.flash ? 'hot' : ''}">${discountPct}% OFF</div>` : ''}
      <div class="product-visual">
        <span>${product.emoji}</span>
        <div class="eta-tag">⚡ ${product.eta}</div>
      </div>
      <div class="social-proof">${product.social}</div>
      <h3 class="product-name">${product.name}</h3>
      <div class="product-weight">${product.weight}</div>
      ${stockHTML}
      <div class="product-footer">
        <div class="price-block">
          <span class="price-current">₹${product.price}</span>
          <div>
            <span class="price-mrp">₹${product.mrp}</span>
            <span class="save-tag">Save ₹${savings}</span>
          </div>
        </div>
        ${actionHTML}
      </div>
    </article>
  `;
}

function renderAllProducts() {
  // Flash Steals Section
  const flashProducts = PRODUCTS.filter(p => p.flash);
  if (flashGridEl) {
    flashGridEl.innerHTML = flashProducts.map(createProductCardHTML).join('');
  }

  // Hide flash section when searching or filtering specific non-flash category
  if (flashSectionEl) {
    const showFlash = activeCategory === 'all' && searchQuery.trim() === '';
    flashSectionEl.style.display = showFlash ? 'block' : 'none';
  }

  // Filtered Main Catalog
  let filtered = PRODUCTS.filter(p => {
    const matchesCat =
      activeCategory === 'all' ||
      (activeCategory === 'flash' && p.flash) ||
      p.category === activeCategory;
    const matchesSearch =
      p.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
      p.category.toLowerCase().includes(searchQuery.toLowerCase());
    return matchesCat && matchesSearch;
  });

  if (catalogTitleEl) {
    const activeCatObj = CATEGORIES.find(c => c.id === activeCategory);
    if (searchQuery.trim() !== '') {
      catalogTitleEl.textContent = `Search Results for "${searchQuery}" (${filtered.length})`;
    } else if (activeCategory === 'all') {
      catalogTitleEl.textContent = 'Fresh Picks & Daily Essentials';
    } else {
      catalogTitleEl.textContent = `${activeCatObj ? activeCatObj.name : 'Products'} (${filtered.length})`;
    }
  }

  if (productGridEl) {
    if (filtered.length === 0) {
      productGridEl.innerHTML = `
        <div style="grid-column: 1 / -1; text-align: center; padding: 48px 20px; background: #fff; border-radius: 16px;">
          <div style="font-size: 44px; margin-bottom: 10px;">🔍</div>
          <h3 style="font-size: 18px; font-weight: 800; margin-bottom: 6px;">No matching items found</h3>
          <p style="font-size: 13.5px; color: #5a606d; margin-bottom: 16px;">Try searching for milk, avocado, chips, or reset filters.</p>
          <button onclick="resetFilters()" style="background: #0c831f; color: #fff; padding: 10px 20px; border-radius: 999px; font-weight: 700;">Show All Products</button>
        </div>
      `;
    } else {
      productGridEl.innerHTML = filtered.map(createProductCardHTML).join('');
    }
  }
}

/* ==========================================================================
   3. Cart Management & Gamified Psychology Updates
   ========================================================================== */
function updateQty(productId, delta) {
  const product = PRODUCTS.find(p => p.id === productId);
  if (!product) return;

  const currentQty = cart[productId] || 0;
  const nextQty = currentQty + delta;

  if (nextQty <= 0) {
    delete cart[productId];
    showToast(`Removed ${product.name}`);
  } else {
    cart[productId] = nextQty;
    if (delta > 0) {
      showToast(`${product.emoji} Added to basket • ₹${product.mrp - product.price} saved!`);
    }
  }

  renderAllProducts();
  updateCartUI();
}

function getCartTotals() {
  let itemCount = 0;
  let itemTotal = 0;
  let mrpTotal = 0;

  for (const [idStr, qty] of Object.entries(cart)) {
    const product = PRODUCTS.find(p => p.id === Number(idStr));
    if (product && qty > 0) {
      itemCount += qty;
      itemTotal += product.price * qty;
      mrpTotal += product.mrp * qty;
    }
  }

  const totalSavings = mrpTotal - itemTotal;
  const deliveryFee = itemTotal === 0 || itemTotal >= FREE_DELIVERY_THRESHOLD ? 0 : 25;
  const handlingFee = itemTotal > 0 ? 4 : 0;
  const grandTotal = itemTotal + deliveryFee + handlingFee;

  return {
    itemCount,
    itemTotal,
    mrpTotal,
    totalSavings,
    deliveryFee,
    handlingFee,
    grandTotal
  };
}

function updateCartUI() {
  const totals = getCartTotals();

  // Header Cart Button
  if (headerCartCountEl) {
    headerCartCountEl.textContent = totals.itemCount === 0
      ? 'Empty Cart'
      : `${totals.itemCount} ${totals.itemCount === 1 ? 'Item' : 'Items'}`;
  }
  if (headerCartTotalEl) {
    headerCartTotalEl.textContent = totals.itemCount === 0 ? '₹0' : `₹${totals.grandTotal}`;
  }

  // Header Total Savings Pill
  if (headerSavingsPillEl) {
    if (totals.totalSavings > 0) {
      headerSavingsPillEl.innerHTML = `🎉 Saving <strong>₹${totals.totalSavings}</strong>`;
      headerSavingsPillEl.style.transform = 'scale(1.05)';
      setTimeout(() => (headerSavingsPillEl.style.transform = 'scale(1)'), 220);
    } else {
      headerSavingsPillEl.innerHTML = `⚡ 8-Min Delivery`;
    }
  }

  // Gamified Free Delivery Progress Bar
  if (goalTextEl && goalFillEl) {
    if (totals.itemTotal >= FREE_DELIVERY_THRESHOLD) {
      goalTextEl.innerHTML = `🥳 Yay! You unlocked <span>FREE Express Delivery</span> (Saved ₹25)`;
      goalFillEl.style.width = '100%';
    } else {
      const remaining = FREE_DELIVERY_THRESHOLD - totals.itemTotal;
      const pct = Math.min(100, Math.round((totals.itemTotal / FREE_DELIVERY_THRESHOLD) * 100));
      goalTextEl.innerHTML = `Add items worth <span>₹${remaining}</span> more for <span>FREE Delivery</span>`;
      goalFillEl.style.width = `${pct}%`;
    }
  }

  // Cart Items List
  if (cartItemsContainerEl) {
    const entries = Object.entries(cart);
    if (entries.length === 0) {
      cartItemsContainerEl.innerHTML = `
        <div style="text-align: center; padding: 36px 16px;">
          <div style="font-size: 48px; margin-bottom: 10px;">🛒</div>
          <h4 style="font-size: 16px; font-weight: 800; margin-bottom: 4px;">Your basket is feeling lonely</h4>
          <p style="font-size: 13px; color: #5a606d; margin-bottom: 16px;">Add fresh groceries and get them delivered in 8 minutes.</p>
          <button onclick="closeCartDrawer()" style="background: #0c831f; color: #fff; padding: 10px 20px; border-radius: 10px; font-weight: 700;">Start Shopping</button>
        </div>
      `;
    } else {
      cartItemsContainerEl.innerHTML = entries.map(([idStr, qty]) => {
        const p = PRODUCTS.find(item => item.id === Number(idStr));
        if (!p) return '';
        return `
          <div class="cart-item-row">
            <div class="cart-item-emoji">${p.emoji}</div>
            <div class="cart-item-info">
              <div class="cart-item-name">${p.name}</div>
              <div class="cart-item-meta">${p.weight} • ₹${p.price} each</div>
            </div>
            <div class="stepper">
              <button onclick="updateQty(${p.id}, -1)">−</button>
              <span>${qty}</span>
              <button onclick="updateQty(${p.id}, 1)">+</button>
            </div>
          </div>
        `;
      }).join('');
    }
  }

  // Impulse Upsell Suggestions (Items not yet in cart)
  if (upsellListEl) {
    const suggestions = PRODUCTS.filter(p => !cart[p.id]).slice(0, 4);
    upsellListEl.innerHTML = suggestions.map(p => `
      <div class="upsell-chip">
        <div class="upsell-chip-top">
          <span style="font-size: 24px;">${p.emoji}</span>
          <button class="upsell-add" onclick="updateQty(${p.id}, 1)">+ ₹${p.price}</button>
        </div>
        <div style="font-size: 11.5px; font-weight: 700; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">${p.name}</div>
        <div style="font-size: 10.5px; color: #8b92a0;">${p.weight}</div>
      </div>
    `).join('');
  }

  // Bill Breakdown & Footer Visibility
  if (billCardEl && drawerFooterEl) {
    if (totals.itemCount === 0) {
      billCardEl.style.display = 'none';
      drawerFooterEl.style.display = 'none';
    } else {
      billCardEl.style.display = 'block';
      drawerFooterEl.style.display = 'block';
      billCardEl.innerHTML = `
        <div style="font-size: 13.5px; font-weight: 800; margin-bottom: 10px;">Bill Details</div>
        <div class="bill-row">
          <span>Items Total (MRP ₹${totals.mrpTotal})</span>
          <span>₹${totals.itemTotal}</span>
        </div>
        <div class="bill-row">
          <span>Delivery Charge</span>
          <span>${totals.deliveryFee === 0 ? '<strong style="color:#0c831f;">FREE</strong>' : `₹${totals.deliveryFee}`}</span>
        </div>
        <div class="bill-row">
          <span>Handling Charge</span>
          <span>₹${totals.handlingFee}</span>
        </div>
        <div class="bill-row total">
          <span>Grand Total</span>
          <span>₹${totals.grandTotal}</span>
        </div>
        ${totals.totalSavings > 0 ? `<div class="savings-banner">🎉 You are saving ₹${totals.totalSavings + (totals.deliveryFee === 0 ? 25 : 0)} on this order!</div>` : ''}
      `;
      if (payBtnTotalEl) {
        payBtnTotalEl.textContent = `₹${totals.grandTotal}`;
      }
    }
  }
}

/* ==========================================================================
   4. Drawer, Modal & Prototype Payment Handler
   ========================================================================== */
function openCartDrawer() {
  drawerBackdropEl?.classList.add('open');
  cartDrawerEl?.classList.add('open');
}

function closeCartDrawer() {
  drawerBackdropEl?.classList.remove('open');
  cartDrawerEl?.classList.remove('open');
}

function handlePaymentClick() {
  const totals = getCartTotals();
  closeCartDrawer();

  if (modalSummaryEl) {
    modalSummaryEl.innerHTML = `
      Simulated Order: <strong>${totals.itemCount} ${totals.itemCount === 1 ? 'Item' : 'Items'}</strong> • Payable: <strong>₹${totals.grandTotal}</strong><br>
      <span style="color:#0c831f; font-size:12px;">Total Savings Applied: ₹${totals.totalSavings}</span>
    `;
  }
  prototypeModalEl?.classList.add('open');
}

function closePrototypeModal() {
  prototypeModalEl?.classList.remove('open');
}

/* ==========================================================================
   5. Timers, Search Cycle & Toast Feedback
   ========================================================================== */
function startFlashTimer() {
  const timerEl = document.getElementById('flashTimer');
  if (!timerEl) return;

  setInterval(() => {
    if (countdownSeconds <= 0) countdownSeconds = 15 * 60;
    countdownSeconds--;
    const mins = String(Math.floor(countdownSeconds / 60)).padStart(2, '0');
    const secs = String(countdownSeconds % 60).padStart(2, '0');
    timerEl.textContent = `${mins}:${secs}`;
  }, 1000);
}

function startSearchPlaceholderCycle() {
  if (!searchInputEl) return;
  setInterval(() => {
    if (document.activeElement !== searchInputEl && !searchInputEl.value) {
      placeholderIndex = (placeholderIndex + 1) % SEARCH_PLACEHOLDERS.length;
      searchInputEl.setAttribute('placeholder', SEARCH_PLACEHOLDERS[placeholderIndex]);
    }
  }, 2600);
}

function showToast(message) {
  if (!toastEl) return;
  toastEl.textContent = message;
  toastEl.classList.add('show');
  clearTimeout(toastTimeout);
  toastTimeout = setTimeout(() => {
    toastEl.classList.remove('show');
  }, 2100);
}

function filterByCategory(catId) {
  activeCategory = catId;
  renderCategories();
  renderAllProducts();
}

function resetFilters() {
  activeCategory = 'all';
  searchQuery = '';
  if (searchInputEl) searchInputEl.value = '';
  searchClearEl?.classList.remove('visible');
  renderCategories();
  renderAllProducts();
}

function bindEvents() {
  categoryStripEl?.addEventListener('click', (e) => {
    const btn = e.target.closest('.cat-pill');
    if (!btn) return;
    filterByCategory(btn.dataset.cat);
  });

  searchInputEl?.addEventListener('input', (e) => {
    searchQuery = e.target.value;
    if (searchClearEl) {
      searchClearEl.classList.toggle('visible', searchQuery.trim().length > 0);
    }
    renderAllProducts();
  });

  searchClearEl?.addEventListener('click', () => {
    searchQuery = '';
    if (searchInputEl) searchInputEl.value = '';
    searchClearEl.classList.remove('visible');
    renderAllProducts();
  });

  drawerBackdropEl?.addEventListener('click', closeCartDrawer)
/* ==========================================================================
   ZestMart — Quick-Commerce Design System & Behavioral Psychology Styles
   ========================================================================== */

:root {
  /* Core Palette: Freshness (Emerald), Urgency (Amber), & Trust */
  --primary: #0c831f;
  --primary-dark: #086316;
  --primary-light: #e8f5e9;
  --primary-glow: rgba(12, 131, 31, 0.22);

  --accent-amber: #ff6b00;
  --accent-amber-bg: #fff3e6;
  --accent-gold: #f8cb46;
  --accent-gold-dark: #d9a81e;

  --surface-bg: #f6f8fa;
  --surface-card: #ffffff;
  --surface-glass: rgba(255, 255, 255, 0.88);

  --text-main: #181a1f;
  --text-secondary: #5a606d;
  --text-muted: #8b92a0;

  --border-subtle: #ebedf2;
  --border-focus: #0c831f;

  --shadow-sm: 0 2px 8px rgba(16, 24, 40, 0.04);
  --shadow-md: 0 8px 24px rgba(16, 24, 40, 0.08);
  --shadow-lg: 0 18px 40px rgba(16, 24, 40, 0.14);

  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --radius-pill: 999px;

  --transition-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --transition-smooth: cubic-bezier(0.25, 0.8, 0.25, 1);
}

/* Reset & Base Typography */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
}

body {
  font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: var(--surface-bg);
  color: var(--text-main);
  line-height: 1.45;
  overflow-x: hidden;
  padding-bottom: 84px;
}

button {
  font-family: inherit;
  border: none;
  background: none;
  cursor: pointer;
}

input {
  font-family: inherit;
  border: none;
  outline: none;
}

/* ==========================================================================
   1. Glassmorphic Sticky Header & Delivery Speed Anchor
   ========================================================================== */
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--surface-glass);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border-subtle);
  padding: 12px 24px;
}

.header-inner {
  max-width: 1320px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.brand-group {
  display: flex;
  align-items: center;
  gap: 18px;
  flex-shrink: 0;
}

.logo {
  font-size: 26px;
  font-weight: 800;
  letter-spacing: -0.8px;
  display: flex;
  align-items: center;
  gap: 4px;
  color: var(--text-main);
}

.logo span {
  color: var(--primary);
}

.logo-bolt {
  background: linear-gradient(135deg, var(--accent-gold), var(--accent-amber));
  color: #181a1f;
  font-size: 14px;
  padding: 2px 6px;
  border-radius: 6px;
  margin-left: 2px;
}

.delivery-badge {
  display: flex;
  flex-direction: column;
  padding-left: 18px;
  border-left: 1px solid var(--border-subtle);
}

.delivery-time {
  font-size: 16px;
  font-weight: 800;
  color: var(--text-main);
  display: flex;
  align-items: center;
  gap: 6px;
}

.pulse-dot {
  width: 8px;
  height: 8px;
  background: var(--primary);
  border-radius: 50%;
  box-shadow: 0 0 0 0 var(--primary-glow);
  animation: pulseRing 1.8s infinite;
}

@keyframes pulseRing {
  0% { box-shadow: 0 0 0 0 rgba(12, 131, 31, 0.5); }
  70% { box-shadow: 0 0 0 8px rgba(12, 131, 31, 0); }
  100% { box-shadow: 0 0 0 0 rgba(12, 131, 31, 0); }
}

.delivery-location {
  font-size: 12px;
  color: var(--text-secondary);
  font-weight: 500;
  max-width: 210px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Search Bar */
.search-wrapper {
  flex: 1;
  max-width: 560px;
  position: relative;
}

.search-box {
  display: flex;
  align-items: center;
  background: #f1f3f6;
  border: 1.5px solid transparent;
  border-radius: var(--radius-md);
  padding: 10px 16px;
  gap: 10px;
  transition: all 0.25s var(--transition-smooth);
}

.search-box:focus-within {
  background: #ffffff;
  border-color: var(--primary);
  box-shadow: 0 0 0 4px var(--primary-glow);
}

.search-box input {
  width: 100%;
  background: transparent;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-main);
}

.search-clear {
  font-size: 12px;
  color: var(--text-muted);
  display: none;
  padding: 2px 6px;
}

.search-clear.visible {
  display: block;
}

/* Header Actions & Cart Button */
.header-actions {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-shrink: 0;
}

.savings-pill {
  background: var(--primary-light);
  color: var(--primary-dark);
  font-size: 12px;
  font-weight: 700;
  padding: 7px 12px;
  border-radius: var(--radius-pill);
  display: flex;
  align-items: center;
  gap: 5px;
  border: 1px solid rgba(12, 131, 31, 0.15);
  transition: transform 0.3s var(--transition-spring);
}

.cart-btn {
  background: var(--primary);
  color: #ffffff;
  padding: 10px 18px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 700;
  box-shadow: 0 6px 16px var(--primary-glow);
  transition: transform 0.2s var(--transition-spring), background 0.2s;
}

.cart-btn:hover {
  background: var(--primary-dark);
  transform: translateY(-1px);
}

.cart-btn:active {
  transform: scale(0.96);
}

.cart-btn-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  line-height: 1.15;
}

.cart-btn-count {
  font-size: 11px;
  opacity: 0.9;
  font-weight: 600;
}

.cart-btn-total {
  font-size: 14px;
  font-weight: 800;
}

/* ==========================================================================
   2. Main Container & Hero Psychological Banners
   ========================================================================== */
.container {
  max-width: 1320px;
  margin: 0 auto;
  padding: 20px 24px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.55fr 1fr;
  gap: 18px;
  margin-bottom: 26px;
}

.hero-card {
  border-radius: var(--radius-lg);
  padding: 26px 28px;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 196px;
  box-shadow: var(--shadow-sm);
  transition: transform 0.3s var(--transition-smooth);
}

.hero-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.hero-primary {
  background: linear-gradient(125deg, #095c16 0%, #0c831f 55%, #19a830 100%);
  color: #ffffff;
}

.hero-secondary {
  background: linear-gradient(135deg, #fff5e4 0%, #ffe3b8 100%);
  color: var(--text-main);
  border: 1px solid rgba(255, 107, 0, 0.18);
}

.hero-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.7px;
  padding: 5px 11px;
  border-radius: var(--radius-pill);
  width: fit-content;
  margin-bottom: 10px;
}

.hero-primary .hero-tag {
  background: rgba(255, 255, 255, 0.18);
  color: #fff;
}

.hero-secondary .hero-tag {
  background: var(--accent-amber);
  color: #fff;
}

.hero-title {
  font-size: 26px;
  font-weight: 800;
  line-height: 1.18;
  letter-spacing: -0.5px;
  max-width: 72%;
  margin-bottom: 8px;
}

.hero-sub {
  font-size: 13.5px;
  opacity: 0.9;
  max-width: 70%;
  margin-bottom: 16px;
}

.hero-cta {
  width: fit-content;
  padding: 9px 18px;
  border-radius: var(--radius-pill);
  font-size: 13px;
  font-weight: 700;
  transition: transform 0.2s var(--transition-spring);
}

.hero-primary .hero-cta {
  background: #ffffff;
  color: var(--primary-dark);
}

.hero-secondary .hero-cta {
  background: var(--text-main);
  color: #ffffff;
}

.hero-cta:hover {
  transform: scale(1.04);
}

.hero-visual {
  position: absolute;
  right: 22px;
  bottom: 14px;
  font-size: 86px;
  line-height: 1;
  filter: drop-shadow(0 12px 18px rgba(0, 0, 0, 0.18));
  user-select: none;
  pointer-events: none;
}

/* ==========================================================================
   3. Category Strip (Visual Anchors)
   ========================================================================== */
.category-strip {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  padding-bottom: 8px;
  margin-bottom: 24px;
  scrollbar-width: none;
}

.category-strip::-webkit-scrollbar {
  display: none;
}

.cat-pill {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 7px;
  min-width: 96px;
  padding: 12px 10px;
  background: var(--surface-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: var(--radius-md);
  transition: all 0.22s var(--transition-smooth);
  flex-shrink: 0;
}

.cat-pill:hover {
  border-color: rgba(12, 131, 31, 0.4);
  transform: translateY(-2px);
}

.cat-pill.active {
  background: var(--primary-light);
  border-color: var(--primary);
  box-shadow: 0 4px 12px var(--primary-glow);
}

.cat-icon {
  font-size: 28px;
  line-height: 1;
}

.cat-name {
  font-size: 12px;
  font-weight: 700;
  color: var(--text-main);
  text-align: center;
}

/* ==========================================================================
   4. Flash Steals (Urgency & Scarcity Carousel)
   ========================================================================== */
.flash-section {
  background: linear-gradient(180deg, #fff8f1 0%, #ffffff 100%);
  border: 1.5px solid #ffe2c6;
  border-radius: var(--radius-lg);
  padding: 20px;
  margin-bottom: 28px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 16px;
}

.section-title-group {
  display: flex;
  align-items: center;
  gap: 12px;
}

.section-title {
  font-size: 20px;
  font-weight: 800;
  letter-spacing: -0.4px;
}

.countdown-box {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--accent-amber);
  color: #ffffff;
  font-size: 12px;
  font-weight: 800;
  padding: 5px 11px;
  border-radius: var(--radius-sm);
  font-variant-numeric: tabular-nums;
}

/* ==========================================================================
   5. Product Grid & High-Conversion Product Card
   ========================================================================== */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
  gap: 16px;
}

.product-card {
  background: var(--surface-card);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 14px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  transition: transform 0.25s var(--transition-smooth), box-shadow 0.25s, border-color 0.25s;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
  border-color: rgba(12, 131, 31, 0.35);
}

/* Discount Ribbon */
.discount-ribbon {
  position: absolute;
  top: 0;
  left: 12px;
  background: #2563eb;
  color: #ffffff;
  font-size: 10px;
  font-weight: 800;
  padding: 4px 7px 6px;
  border-bottom-left-radius: 6px;
  border-bottom-right-radius: 6px;
  letter-spacing: 0.3px;
  z-index: 2;
}

.discount-ribbon.hot {
  background: var(--accent-amber);
}

/* Product Visual Area */
.product-visual {
  height: 118px;
  background: #f8fafc;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 58px;
  margin-bottom: 10px;
  position: relative;
  transition: transform 0.3s var(--transition-spring);
}

.product-card:hover .product-visual {
  transform: scale(1.04);
}

.eta-tag {
  position: absolute;
  bottom: 6px;
  left: 6px;
  background: rgba(255, 255, 255, 0.92);
  font-size: 10px;
  font-weight: 800;
  color: var(--text-main);
  padding: 2px 6px;
  border-radius: 5px;
  display: flex;
  align-items: center;
  gap: 3px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.06);
}

/* Social Proof & Scarcity Micro-Signals */
.social-proof {
  font-size: 11px;
  font-weight: 600;
  color: var(--accent-amber);
  margin-bottom: 4px;
  display: flex;
  align-items: center;
  gap: 4px;
}

.product-name {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-main);
  line-height: 1.3;
  margin-bottom: 4px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 36px;
}

.product-weight {
  font-size: 12px;
  color: var(--text-muted);
  font-weight: 500;
  margin-bottom: 10px;
}

/* Scarcity Bar */
.stock-meter {
  margin-bottom: 10px;
}

.stock-text {
  font-size: 10.5px;
  font-weight: 700;
  color: #d9381e;
  margin-bottom: 3px;
}

.stock-track {
  width: 100%;
  height: 4px;
  background: #fee2e2;
  border-radius: 99px;
  overflow: hidden;
}

.stock-fill {
  height: 100%;
  background: linear-gradient(90deg, #ff6b00, #dc2626);
  border-radius: 99px;
}

/* Price & Interactive ADD Stepper */
.product-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-top: auto;
}

.price-block {
  display: flex;
  flex-direction: column;
}

.price-current {
  font-size: 15px;
  font-weight: 800;
  color: var(--text-main);
}

.price-mrp {
  font-size: 11.5px;
  color: var(--text-muted);
  text-decoration: line-through;
}

.save-tag {
  font-size: 10px;
  font-weight: 700;
  color: var(--primary);
}

.add-btn {
  min-width: 82px;
  height: 36px;
  background: #f4fbf5;
  color: var(--primary);
  border: 1.5px solid var(--primary);
  border-radius: 9px;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.3px;
  transition: all 0.2s var(--transition-spring);
}

.add-btn:hover {
  background: var(--primary);
  color: #ffffff;
}

.add-btn:active {
  transform: scale(0.92);
}

.stepper {
  min-width: 82px;
  height: 36px;
  background: var(--primary);
  color: #ffffff;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 6px;
  font-weight: 800;
  font-size: 14px;
  box-shadow: 0 4px 10px var(--primary-glow);
  animation: popIn 0.22s var(--transition-spring);
}

@keyframes popIn {
  0% { transform: scale(0.85); }
  100% { transform: scale(1); }
}

.stepper button {
  color: #ffffff;
  font-size: 17px;
  font-weight: 800;
  width: 24px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
}

.stepper button:hover {
  background: rgba(255, 255, 255, 0.18);
}

/* ==========================================================================
   6. Slide-Over Cart Drawer & Gamified Free-Delivery Bar
   ========================================================================== */
.drawer-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.52);
  backdrop-filter: blur(4px);
  z-index: 200;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.28s ease;
}

.drawer-backdrop.open {
  opacity: 1;
  pointer-events: auto;
}

.cart-drawer {
  position: fixed;
  top: 0;
  right: 0;
  width: 100%;
  max-width: 420px;
  height: 100dvh;
  background: var(--surface-bg);
  z-index: 210;
  display: flex;
  flex-direction: column;
  transform: translateX(100%);
  transition: transform 0.34s cubic-bezier(0.22, 1, 0.36, 1);
  box-shadow: -12px 0 40px rgba(0, 0, 0, 0.18);
}

.cart-drawer.open {
  transform: translateX(0);
}

.drawer-header {
  background: #ffffff;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.drawer-title {
  font-size: 18px;
  font-weight: 800;
}

.close-drawer {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: #f1f3f6;
  font-size: 16px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Gamified Free Delivery Banner */
.delivery-goal-card {
  background: #ffffff;
  margin: 12px 16px 0;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-subtle);
}

.goal-text {
  font-size: 12.5px;
  font-weight: 700;
  margin-bottom: 8px;
  color: var(--text-main);
}

.goal-text span {
  color: var(--primary);
}

.goal-track {
  height: 7px;
  background: #e5e7eb;
  border-radius: 99px;
  overflow: hidden;
}

.goal-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary), #22c55e);
  border-radius: 99px;
  transition: width 0.35s var(--transition-smooth);
}

.drawer-body {
  flex: 1;
  overflow-y: auto;
  padding: 14px 16px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.cart-items-card,
.bill-card,
.upsell-card {
  background: #ffffff;
  border-radius: var(--radius-md);
  padding: 14px;
  border: 1px solid var(--border-subtle);
}

.cart-item-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid var(--border-subtle);
}

.cart-item-row:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.cart-item-row:first-child {
  padding-top: 0;
}

.cart-item-emoji {
  width: 46px;
  height: 46px;
  background: #f8fafc;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
  flex-shrink: 0;
}

.cart-item-info {
  flex: 1;
}

.cart-item-name {
  font-size: 13px;
  font-weight: 700;
}

.cart-item-meta {
  font-size: 11.5px;
  color: var(--text-muted);
}

/* Impulse Upsell Strip */
.upsell-title {
  font-size: 12.5px;
  font-weight: 800;
  margin-bottom: 10px;
  color: var(--text-secondary);
}

.upsell-list {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  scrollbar-width: none;
}

.upsell-chip {
  min-width: 135px;
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  padding: 8px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  background: #fafafa;
}

.upsell-chip-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.upsell-add {
  font-size: 11px;
  font-weight: 800;
  color: var(--primary);
  background: var(--primary-light);
  padding: 3px 8px;
  border-radius: 6px;
}

/* Bill Details */
.bill-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-secondary);
  margin-bottom: 8px;
}

.bill-row.total {
  border-top: 1px dashed var(--border-subtle);
  padding-top: 10px;
  margin-top: 6px;
  margin-bottom: 0;
  font-size: 15px;
  font-weight: 800;
  color: var(--text-main);
}

.savings-banner {
  background: var(--primary-light);
  color: var(--primary-dark);
  font-size: 12px;
  font-weight: 700;
  padding: 8px 12px;
  border-radius: 9px;
  margin-top: 10px;
  text-align: center;
}

/* Drawer Footer CTA */
.drawer-footer {
  background: #ffffff;
  padding: 14px 16px;
  border-top: 1px solid var(--border-subtle);
}

.pay-btn {
  width: 100%;
  background: var(--primary);
  color: #ffffff;
  padding: 14px 18px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 15px;
  font-weight: 800;
  box-shadow: 0 8px 20px var(--primary-glow);
  transition: background 0.2s, transform 0.2s;
}

.pay-btn:hover {
  background: var(--primary-dark);
}

.pay-btn:active {
  transform: scale(0.98);
}

/* ==========================================================================
   7. Prototype Payment Notice Modal
   ========================================================================== */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.65);
  backdrop-filter: blur(6px);
  z-index: 300;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.25s ease;
}

.modal-overlay.open {
  opacity: 1;
  pointer-events: auto;
}

.modal-card {
  background: #ffffff;
  max-width: 410px;
  width: 100%;
  border-radius: 24px;
  padding: 28px 24px;
  text-align: center;
  box-shadow: var(--shadow-lg);
  transform: scale(0.9) translateY(14px);
  transition: transform 0.32s var(--transition-spring);
}

.modal-overlay.open .modal-card {
  transform: scale(1) translateY(0);
}

.modal-badge {
  width: 64px;
  height: 64px;
  border-radius: 20px;
  background: var(--accent-amber-bg);
  color: var(-