<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>New Tab</title>
  <style>
    :* { box-sizing: border-box; }
    :root {
      color-scheme: dark;
      --bg: #202124;
      --panel: #292a2d;
      --tab: #35363a;
      --tab-active: #202124;
      --text: #e8eaed;
      --muted: #9aa0a6;
      --border: #4a4b50;
      --primary: #8ab4f8;
    }
    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font: 14px Arial, sans-serif;
    }
    .tabs-bar {
      height: 42px;
      display: flex;
      align-items: flex-end;
      background: #171717;
      overflow-x: auto;
      padding: 6px 8px 0;
    }
    .tab {
      min-width: 140px;
      max-width: 220px;
      height: 36px;
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 0 8px 0 12px;
      background: var(--tab);
      border-radius: 9px 9px 0 0;
      cursor: pointer;
      user-select: none;
    }
    .tab.active { background: var(--tab-active); }
    .tab-title {
      flex: 1;
      overflow: hidden;
      white-space: nowrap;
      text-overflow: ellipsis;
    }
    .tab-close {
      width: 24px;
      height: 24px;
      border: 0;
      border-radius: 50%;
      background: transparent;
      color: var(--muted);
      cursor: pointer;
      font-size: 18px;
      line-height: 20px;
    }
    .tab-close:hover { background: #555; color: white; }
    .new-tab {
      flex: 0 0 34px;
      width: 34px;
      height: 34px;
      margin: 1px 0 1px 6px;
      border: 0;
      border-radius: 50%;
      background: transparent;
      color: var(--text);
      font-size: 22px;
      cursor: pointer;
    }
    .new-tab:hover { background: #303134; }
    main {
      min-height: calc(100vh - 42px);
      display: grid;
      place-items: center;
      padding-bottom: 12vh;
    }
    .search-page {
      width: min(584px, calc(100% - 32px));
      text-align: center;
    }
    .logo {
      margin: 0 0 28px;
      font-size: 76px;
      line-height: 1;
      letter-spacing: -6px;
      font-weight: 500;
    }
    .logo span:nth-child(1), .logo span:nth-child(4) { color: #4285f4; }
    .logo span:nth-child(2), .logo span:nth-child(6) { color: #ea4335; }
    .logo span:nth-child(3) { color: #fbbc05; }
    .logo span:nth-child(5) { color: #34a853; }
    .search-box {
      display: flex;
      align-items: center;
      width: 100%;
      height: 46px;
      border: 1px solid #5f6368;
      border-radius: 24px;
      background: var(--panel);
    }
    .search-box:focus-within {
      border-color: transparent;
      box-shadow: 0 1px 6px rgba(0,0,0,.35);
    }
    .search-icon {
      padding-left: 16px;
      color: var(--muted);
      font-size: 18px;
    }
    input {
      flex: 1;
      height: 100%;
      border: 0;
      outline: 0;
      background: transparent;
      color: var(--text);
      font-size: 16px;
      padding: 0 14px;
    }
    .actions {
      margin-top: 28px;
      display: flex;
      justify-content: center;
      gap: 12px;
    }
    button.action {
      height: 36px;
      border: 1px solid transparent;
      border-radius: 4px;
      padding: 0 16px;
      background: #303134;
      color: var(--text);
      cursor: pointer;
    }
    button.action:hover { border-color: #5f6368; }
  </style>
</head>
<body>
  <nav class="tabs-bar" id="tabsBar" aria-label="Tabs">
    <button class="new-tab" id="newTab" title="New tab" aria-label="New tab">+</button>
  </nav>

  <main>
    <div class="search-page">
      <h1 class="logo" aria-label="Search">
        <span>G</span><span>o</span><span>o</span><span>g</span><span>l</span><span>e</span>
      </h1>
      <form id="searchForm">
        <div class="search-box">
          <span class="search-icon">⌕</span>
          <input id="searchInput" type="text" autocomplete="off" aria-label="Search" />
        </div>
        <div class="actions">
          <button class="action" type="submit">Google Search</button>
          <button class="action" id="lucky" type="button">I'm Feeling Lucky</button>
        </div>
      </form>
    </div>
  </main>

  <script>
    const tabsBar = document.getElementById("tabsBar");
    const newTabButton = document.getElementById("newTab");
    const searchForm = document.getElementById("searchForm");
    const searchInput = document.getElementById("searchInput");

    let tabs = [{ id: crypto.randomUUID(), title: "New Tab" }];
    let activeId = tabs[0].id;

    function renderTabs() {
      tabsBar.querySelectorAll(".tab").forEach(tab => tab.remove());

      tabs.forEach(tab => {
        const element = document.createElement("div");
        element.className = "tab" + (tab.id === activeId ? " active" : "");
        element.dataset.id = tab.id;

        const title = document.createElement("span");
        title.className = "tab-title";
        title.textContent = tab.title;

        const close = document.createElement("button");
        close.className = "tab-close";
        close.textContent = "×";
        close.title = "Close tab";
        close.setAttribute("aria-label", "Close tab");

        close.addEventListener("click", event => {
          event.stopPropagation();
          closeTab(tab.id);
        });

        element.addEventListener("click", () => {
          activeId = tab.id;
          renderTabs();
        });

        element.append(title, close);
        tabsBar.insertBefore(element, newTabButton);
      });

      document.title = tabs.find(tab => tab.id === activeId)?.title || "New Tab";
    }

    function closeTab(id) {
      if (tabs.length === 1) {
        tabs = [{ id: crypto.randomUUID(), title: "New Tab" }];
        activeId = tabs[0].id;
      } else {
        const index = tabs.findIndex(tab => tab.id === id);
        tabs = tabs.filter(tab => tab.id !== id);
        if (activeId === id) {
          activeId = tabs[Math.max(0, index - 1)].id;
        }
      }
      renderTabs();
    }

    function addTab() {
      const tab = { id: crypto.randomUUID(), title: "New Tab" };
      tabs.push(tab);
      activeId = tab.id;
      renderTabs();
      searchInput.value = "";
      searchInput.focus();
    }

    newTabButton.addEventListener("click", addTab);

    searchForm.addEventListener("submit", event => {
      event.preventDefault();
      searchGoogle(false);
    });

    document.getElementById("lucky").addEventListener("click", () => searchGoogle(true));

    function searchGoogle(lucky) {
      const query = searchInput.value.trim();
      if (!query) return;

      const tab = tabs.find(item => item.id === activeId);
      tab.title = query.length > 24 ? query.slice(0, 24) + "…" : query;
      renderTabs();

      const url = lucky
        ? "https://www.google.com/search?btnI=1&q=" + encodeURIComponent(query)
        : "https://www.google.com/search?q=" + encodeURIComponent(query);

      window.location.href = url;
    }

    renderTabs();
  </script>
</body>
</html>
