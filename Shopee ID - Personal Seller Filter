// ==UserScript==
// @name         Shopee ID - Personal Seller Filter
// @namespace    local.shopee.seller.filter
// @version      1.0.0
// @description  Mark or hide sellers with private notes, using Shopee shop IDs.
// @match        https://shopee.co.id/*
// @match        https://www.shopee.co.id/*
// @run-at       document-idle
// @noframes
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        GM_addValueChangeListener
// @grant        GM_addStyle
// ==/UserScript==

(() => {
  'use strict';
  const KEY = 'sellerFilter.entries.v1';
  const MODE = 'sellerFilter.mode.v1';
  const CARD = '.shopee-search-item-result__item';
  const modes = ['mark', 'hide', 'off'];
  let entries = GM_getValue(KEY, {});
  let mode = GM_getValue(MODE, 'mark');
  if (!entries || typeof entries !== 'object' || Array.isArray(entries)) entries = {};
  if (!modes.includes(mode)) mode = 'mark';
  let editing = null, timer = null, lastURL = location.href;

  // Shopee product URLs contain the shop ID before the item ID.
  function shopID(raw, allowShop = false) {
    try {
      const u = new URL(raw, location.href);
      if (!['shopee.co.id', 'www.shopee.co.id'].includes(u.hostname)) return null;
      const p = u.pathname;
      return p.match(/-i\.(\d+)\.\d+\/?$/)?.[1]
        || p.match(/^\/product\/(\d+)\/\d+\/?$/)?.[1]
        || (allowShop ? p.match(/^\/shop\/(\d+)\/?$/)?.[1] : null)
        || null;
    } catch { return null; }
  }
  function cardID(card) {
    for (const a of card.querySelectorAll('a[href]')) {
      const id = shopID(a.getAttribute('href'));
      if (id) return id;
    }
    // Secondary source: Produk Serupa link.
    for (const a of card.querySelectorAll('a[href*="find_similar_products"]')) {
      try {
        const u = new URL(a.getAttribute('href'), location.href);
        const id = u.searchParams.get('shopid');
        if (['shopee.co.id', 'www.shopee.co.id'].includes(u.hostname) &&
            u.pathname === '/find_similar_products' && /^\d+$/.test(id || '')) return id;
      } catch { /* Ignore invalid links. */ }
    }
    return null;
  }
  function el(tag, className, text) {
    const node = document.createElement(tag);
    if (className) node.className = className;
    if (text !== undefined) node.textContent = text;
    return node;
  }
  function setText(node, text) {
    if (node.textContent !== text) node.textContent = text;
  }
  function button(text, action, cls = '') {
    const b = el('button', cls, text);
    b.type = 'button';
    b.addEventListener('click', e => {
      e.preventDefault();
      e.stopPropagation();
      action(e);
    });
    return b;
  }
  function field(label, input) {
    const wrapper = el('label', 'sf-field');
    wrapper.append(el('span', '', label), input);
    return wrapper;
  }
  function getEntry(id) {
    return Object.prototype.hasOwnProperty.call(entries, id) ? entries[id] : null;
  }
  function commit() {
    GM_setValue(KEY, entries);
    refreshList();
    scan();
  }

  // Interface styling
  GM_addStyle(`
    .sf-card {
      position:relative !important;
    }
    .sf-marked {
      outline:2px solid #b42318 !important;
      outline-offset:-2px;
      border-radius:6px;
    }

    /* Dim flagged products without dimming the flag or notes */
    .sf-marked > :not(.sf-card-control) {
      opacity:0.4 !important;
      transition:opacity 0.15s ease;
    }
    .sf-hidden {
      display:none !important;
    }
    .sf-card-control {
      position:absolute;
      top:5px;
      right:5px;
      z-index:12;
      max-width:calc(100% - 10px);
      font:12px/1.35 Arial,sans-serif;
      text-align:right;
    }
    .sf-card-control button, #sf-root button {
      cursor:pointer;
      border:1px solid #cbd5e1;
      border-radius:5px;
      padding:5px 8px;
      background:#fff;
      color:#253044;
      font:inherit;
    }
    .sf-card-control button {
      box-shadow:0 1px 4px #0003;
    }
    .sf-marked .sf-card-control button {
      background:#b42318;
      color:white;
      border-color:#b42318;
    }
    .sf-note {
      display:block;
      background:#fff1f0;
      color:#8f1d17;
      border:1px solid #f0b4ae;
      border-radius:5px;
      text-align:left;
      margin-top:3px;
      padding:5px;
      max-width:220px;
      box-sizing:border-box;
      white-space:pre-wrap;
      overflow-wrap:anywhere;
      overflow:visible;
    }
    .sf-note[hidden], #sf-root [hidden] {
      display:none !important;
    }
    #sf-root {
      position:fixed;
      bottom:16px;
      right:16px;
      width:min(365px,calc(100vw - 32px));
      z-index:2147483646;
      background:#fff;
      color:#172033;
      border:1px solid #d5dce5;
      border-radius:9px;
      box-shadow:0 4px 22px #0003;
      padding:10px;
      font:13px/1.4 Arial,sans-serif;
      text-align:left;
      box-sizing:border-box;
    }
    #sf-root * {
      box-sizing:border-box;
    }
    #sf-root button:hover {
      background:#f0f3f7;
    }
    #sf-root .sf-bar {
      display:flex;
      align-items:center;
      gap:6px;
      flex-wrap:wrap;
    }
    #sf-root .sf-heading {
      font-weight:bold;
      flex:1;
    }
    #sf-root select, #sf-root input, #sf-root textarea {
      font:inherit;
      color:#172033;
      border:1px solid #b9c3d0;
      border-radius:5px;
      padding:6px;
      background:white;
    }
    #sf-root input, #sf-root textarea {
      display:block;
      width:100%;
    }
    #sf-root textarea {
      resize:vertical;
      min-height:64px;
    }
    #sf-root .sf-field {
      display:block;
      margin:7px 0;
    }
    #sf-root .sf-field span {
      display:block;
      margin-bottom:3px;
      font-weight:600;
    }
    #sf-root .sf-details {
      margin-top:8px;
      border-top:1px solid #e2e8f0;
      padding-top:8px;
      max-height:65vh;
      overflow:auto;
    }
    #sf-root .sf-status {
      color:#596577;
      font-size:12px;
      margin-top:6px;
    }
    #sf-root .sf-entry {
      border-top:1px solid #e2e8f0;
      padding:8px 0;
      overflow-wrap:anywhere;
    }
    #sf-root .sf-entry p {
      white-space:pre-wrap;
      margin:4px 0;
    }
    #sf-root .sf-danger {
      color:#b42318;
    }
    #sf-root a {
      color:#24599a;
      text-decoration:underline;
    }
  `);

  // Main control panel
  const root = el('aside');
  root.id = 'sf-root';
  root.setAttribute('aria-label', 'Personal seller filter');

  const bar = el('div', 'sf-bar');
  const heading = el('span', 'sf-heading', 'Seller Filter');
  const select = el('select');
  select.setAttribute('aria-label', 'Seller filter mode');

  for (const m of modes) {
    const option = el('option', '', m[0].toUpperCase() + m.slice(1));
    option.value = m;
    select.append(option);
  }

  select.value = mode;
  select.addEventListener('change', () => {
    mode = select.value;
    GM_setValue(MODE, mode);
    scan();
  });

  const toggle = button('Manage', () => {
    details.hidden = !details.hidden;
    setText(toggle, details.hidden ? 'Manage' : 'Close');
  });

  bar.append(heading, select, toggle);

  const status = el('div', 'sf-status');
  status.setAttribute('aria-live','polite');

  const current = button('Flag this seller', () => {
    const id = shopID(location.href, true);
    if (id) openEditor(id);
  });
  current.hidden = true;

  // Seller management panel
  const details = el('div', 'sf-details');
  details.hidden = true;

  const add = button('+ Add seller by ID / URL', () => openEditor(null));
  const editor = el('div');
  editor.hidden = true;

  const idInput = el('input');
  idInput.placeholder = 'Shop ID or product URL';

  const nameInput = el('input');
  nameInput.placeholder = 'Optional seller name';
  nameInput.maxLength = 150;

  const noteInput = el('textarea');
  noteInput.placeholder = 'e.g. Sells bubble wrap separately';
  noteInput.rows = 3;
  noteInput.maxLength = 3000;

  const error = el('div', 'sf-danger');
  error.setAttribute('role','alert');

  const editorBar = el('div','sf-bar');

  editorBar.append(
    button('Save seller', () => {
      const raw = idInput.value.trim();
      const id = /^\d+$/.test(raw) ? raw : shopID(raw, true);

      if (!id) {
        setText(error, 'Enter a numeric shop ID or a Shopee product/shop-ID URL.');
        return;
      }

      if (editing !== id && getEntry(id) &&
          !confirm('This seller already exists. Replace its saved note?')) {
        return;
      }

      entries = GM_getValue(KEY, {}) || {};
      entries[id] = {
        name: nameInput.value.trim(),
        note: noteInput.value.trim(),
        updated: new Date().toISOString()
      };

      editor.hidden = true;
      editing = null;
      commit();
    }),

    button('Cancel', () => {
      editor.hidden = true;
      editing = null;
    })
  );

  editor.append(
    field('Seller ID / URL', idInput),
    field('Seller name (optional)', nameInput),
    field('Private reason / notes', noteInput),
    error,
    editorBar
  );

  const list = el('div');

  // Import and export
  const backupBar = el('div', 'sf-bar');
  backupBar.style.marginTop = '8px';

  const fileInput = el('input');
  fileInput.type = 'file';
  fileInput.accept = '.json,application/json';
  fileInput.hidden = true;

  backupBar.append(
    button('Export JSON', () => {
      const blob = new Blob(
        [JSON.stringify({version:1, sellers:entries}, null, 2)],
        {type:'application/json'}
      );

      const url = URL.createObjectURL(blob);
      const a = el('a');
      a.href = url;
      a.download = 'shopee-seller-filter.json';

      document.body.append(a);
      a.click();
      a.remove();

      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }),

    button('Import JSON', () => fileInput.click()),

    fileInput
  );

  fileInput.addEventListener('change', async () => {
    const file = fileInput.files?.[0];
    if (!file) return;

    try {
      if (file.size > 5_000_000) {
        throw new Error('Backup is too large.');
      }

      const data = JSON.parse(await file.text());

      if (data.version !== 1 ||
          !data.sellers ||
          typeof data.sellers !== 'object' ||
          Array.isArray(data.sellers)) {
        throw new Error('Invalid backup format.');
      }

      const incoming = {};

      for (const [id, item] of Object.entries(data.sellers)) {
        if (!/^\d+$/.test(id) ||
            !item ||
            typeof item.name !== 'string' ||
            typeof item.note !== 'string') {
          throw new Error('Invalid seller entry.');
        }

        incoming[id] = {
          name: item.name.slice(0,150),
          note: item.note.slice(0,3000),
          updated: typeof item.updated === 'string' ? item.updated : ''
        };
      }

      if (confirm(`Merge ${Object.keys(incoming).length} sellers? Existing entries with matching IDs will be replaced.`)) {
        entries = {
          ...(GM_getValue(KEY,{}) || {}),
          ...incoming
        };
        commit();
      }

    } catch (e) {
      alert('Import failed: ' + e.message);
    } finally {
      fileInput.value = '';
    }
  });

  details.append(add, editor, list, backupBar);
  root.append(bar, status, current, details);
  document.body.append(root);

  // Open seller editor
  function openEditor(id) {
    editing = id;
    const entry = id ? getEntry(id) : null;

    idInput.value = id || '';
    idInput.readOnly = Boolean(id);
    nameInput.value = entry?.name || '';
    noteInput.value = entry?.note || '';

    setText(error, '');
    details.hidden = false;
    setText(toggle,'Close');
    editor.hidden = false;

    (id ? noteInput : idInput).focus();
  }

  // Refresh saved seller list
  function refreshList() {
    list.replaceChildren();

    const ids = Object.keys(entries).filter(id => /^\d+$/.test(id));

    if (!ids.length) {
      list.append(el('p','sf-status','No flagged sellers yet.'));
      return;
    }

    const ordered = ids.sort((a,b) =>
      (entries[b].updated || '').localeCompare(entries[a].updated || '')
    );

    for (const id of ordered) {
      const entry = entries[id];
      const item = el('div','sf-entry');
      const name = el('strong','',entry.name || `Shop ${id}`);

      const link = el('a','',`Shop ID: ${id}`);
      link.href = `https://shopee.co.id/shop/${id}`;
      link.target = '_blank';
      link.rel = 'noopener noreferrer';

      const actions = el('div','sf-bar');

      actions.append(
        button('Edit', () => openEditor(id)),

        button('Remove', () => {
          if (!confirm(`Remove ${entry.name || `shop ${id}`} from your list?`)) {
            return;
          }

          entries = GM_getValue(KEY,{}) || {};
          delete entries[id];

          if (editing === id) {
            editing = null;
            editor.hidden = true;
          }

          commit();
        }, 'sf-danger')
      );

      item.append(
        name,
        el('br'),
        link,
        el('p','',entry.note || 'No note'),
        actions
      );

      list.append(item);
    }
  }

  // Add flag button and note to each product
  function addControl(card, id) {
    let ctl = card.querySelector(':scope > .sf-card-control');

    if (!ctl) {
      ctl = el('div','sf-card-control');

      const flag = button('Flag seller', () => {
        if (ctl.dataset.shopId) {
          openEditor(ctl.dataset.shopId);
        }
      });

      const note = el('span','sf-note');
      note.hidden = true;

      ctl.append(flag,note);
      card.append(ctl);

      // Prevent clicking the control from opening the product.
      ctl.addEventListener('click', e => e.stopPropagation());
    }

    ctl.dataset.shopId = id;

    const entry = getEntry(id);
    const flag = ctl.firstElementChild;
    const note = ctl.lastElementChild;

    setText(flag, entry ? 'Edit flag' : 'Flag seller');

    const noteText = entry
      ? [entry.name || 'Flagged seller', entry.note].filter(Boolean).join(' — ')
      : '';

    setText(note,noteText);
    note.title = noteText;
    note.hidden = !(entry && mode === 'mark');
  }

  // Scan the page and apply seller preferences
  function scan() {
    if (!root.isConnected && document.body) {
      document.body.append(root);
    }

    let total = 0;
    let flagged = 0;

    for (const card of document.querySelectorAll(CARD)) {
      const id = cardID(card);
      const entry = id ? getEntry(id) : null;

      card.classList.toggle('sf-card', Boolean(id));
      card.classList.toggle('sf-marked', Boolean(entry && mode === 'mark'));
      card.classList.toggle('sf-hidden', Boolean(entry && mode === 'hide'));

      if (!id) {
        card.querySelector(':scope > .sf-card-control')?.remove();
        continue;
      }

      total++;
      if (entry) flagged++;

      addControl(card,id);
    }

    const id = shopID(location.href,true);
    const entry = id ? getEntry(id) : null;

    current.hidden = !id;
    setText(current, entry ? 'Edit this seller’s flag' : 'Flag this seller');

    const summary =
      `${Object.keys(entries).length} saved seller(s) · ` +
      `${total} detected card(s) · ` +
      `${flagged} ${mode === 'hide' ? 'hidden' : mode === 'mark' ? 'marked' : 'matched'}`;

    setText(
      status,
      summary + (
        id && entry && mode !== 'off'
          ? `\nThis seller: ${entry.note || entry.name || 'Flagged'}`
          : ''
      )
    );

    status.style.whiteSpace = 'pre-wrap';
  }

  // Handle dynamically loaded content
  function schedule() {
    if (timer !== null) return;

    timer = setTimeout(() => {
      timer = null;
      scan();
    }, 100);
  }

  new MutationObserver(schedule).observe(
    document.documentElement,
    {
      childList: true,
      subtree: true,
      attributes: true,
      attributeFilter: ['href']
    }
  );

  window.addEventListener('popstate', schedule);

  setInterval(() => {
    if (location.href !== lastURL) {
      lastURL = location.href;
      schedule();
    }
  }, 800);

  // Synchronise changes across browser tabs
  GM_addValueChangeListener(KEY, (_k,_old,value,remote) => {
    if (remote) {
      entries = value || {};
      refreshList();
      scan();
    }
  });

  GM_addValueChangeListener(MODE, (_k,_old,value,remote) => {
    if (remote && modes.includes(value)) {
      mode = value;
      select.value = mode;
      scan();
    }
  });

  // Initialise
  refreshList();
  scan();
})();
