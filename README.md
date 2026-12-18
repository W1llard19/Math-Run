Welcome to W1llard's games
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PlayHub - Unblocked Games</title>
  <style>
    :root {
      --bg: #090b10;
      --panel: #11151d;
      --panel-2: #171c26;
      --text: #f7f8fb;
      --muted: #98a0af;
      --accent: #8a5cff;
      --border: rgba(255, 255, 255, 0.08);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
      color: var(--text);
      background: radial-gradient(circle at 82% -10%, rgba(138, 92, 255, 0.12), transparent 28rem), var(--bg);
    }

    button, input { font: inherit; }
    button { cursor: pointer; }

    .shell {
      display: grid;
      grid-template-columns: 230px minmax(0, 1fr);
      min-height: 100vh;
    }

    .sidebar {
      position: sticky;
      top: 0;
      height: 100vh;
      padding: 22px 16px;
      border-right: 1px solid var(--border);
      background: rgba(9, 11, 16, 0.92);
      backdrop-filter: blur(18px);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      height: 44px;
      padding: 0 10px;
      font-weight: 800;
    }

    .brand-mark {
      width: 28px;
      height: 28px;
      display: grid;
      place-items: center;
      border-radius: 8px;
      background: var(--accent);
      box-shadow: 0 8px 25px rgba(138, 92, 255, 0.35);
    }

    .brand-mark::before {
      content: "";
      width: 10px;
      height: 10px;
      border: 2px solid white;
      border-left-color: transparent;
      border-radius: 50%;
      transform: rotate(-35deg);
    }

    .nav-label {
      margin: 24px 10px 8px;
      color: #747b89;
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1.2px;
    }

    .nav { display: grid; gap: 5px; }

    .nav button {
      width: 100%;
      height: 42px;
      display: flex;
      align-items: center;
      gap: 11px;
      border: 0;
      border-radius: 9px;
      padding: 0 12px;
      color: var(--muted);
      background: transparent;
      text-align: left;
      transition: 0.18s ease;
    }

    .nav button:hover, .nav button.active {
      color: white;
      background: var(--panel-2);
    }

    .nav button.active { box-shadow: inset 3px 0 var(--accent); }
    .nav-icon { width: 17px; text-align: center; }

    main {
      min-width: 0;
      padding: 18px 28px 48px;
    }

    .topbar {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 24px;
    }

    .search-wrap { flex: 1; max-width: 520px; }

    #search {
      width: 100%;
      height: 44px;
      border: 1px solid var(--border);
      border-radius: 10px;
      outline: none;
      padding: 0 14px;
      color: white;
      background: var(--panel);
    }

    #search:focus {
      border-color: rgba(138, 92, 255, 0.65);
      box-shadow: 0 0 0 3px rgba(138, 92, 255, 0.1);
    }

    .icon-button {
      width: 44px;
      height: 44px;
      display: grid;
      place-items: center;
      border: 1px solid var(--border);
      border-radius: 10px;
      color: white;
      background: var(--panel);
      font-size: 17px;
    }

    .hero {
      min-height: 196px;
      display: flex;
      align-items: flex-end;
      position: relative;
      overflow: hidden;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 26px;
      margin-bottom: 28px;
      background:
        linear-gradient(90deg, rgba(11, 13, 19, 0.94) 8%, rgba(11, 13, 19, 0.35) 62%, transparent),
        linear-gradient(135deg, #25184a 0%, #4b285f 55%, #b55b72 100%);
    }

    .hero-content { position: relative; z-index: 1; max-width: 440px; }
    .eyebrow { color: #b89cff; font-size: 12px; font-weight: 800; text-transform: uppercase; letter-spacing: 1.4px; }

    .hero h1 {
      margin: 7px 0 6px;
      font-size: clamp(28px, 4vw, 44px);
      line-height: 1;
      letter-spacing: -2px;
    }

    .hero p { margin: 0 0 16px; color: #c7cad3; font-size: 14px; }

    .primary {
      border: 0;
      border-radius: 8px;
      padding: 10px 15px;
      color: white;
      background: var(--accent);
      font-weight: 800;
      box-shadow: 0 8px 22px rgba(138, 92, 255, 0.28);
    }

    .section-heading {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      margin: 0 0 12px;
    }

    .section-heading h2 { margin: 0; font-size: 18px; }
    .section-heading span { color: var(--muted); font-size: 12px; }

    .game-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(214px, 1fr));
      gap: 14px;
      margin-bottom: 32px;
    }

    .game-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      background: var(--panel);
      transition: 0.18s ease;
    }

    .game-card:hover {
      transform: translateY(-3px);
      border-color: rgba(138, 92, 255, 0.5);
    }

    .game-art {
      height: 118px;
      display: grid;
      place-items: center;
      background: var(--art-bg);
    }

    .game-symbol {
      width: 64px;
      height: 64px;
      display: grid;
      place-items: center;
      border: 5px solid rgba(255, 255, 255, 0.18);
      border-radius: 18px;
      color: white;
      background: rgba(7, 9, 14, 0.24);
      font-size: 34px;
      font-weight: 900;
      transform: rotate(-3deg);
    }

    .game-info {
      height: 74px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px;
    }

    .game-name strong, .game-name small { display: block; }
    .game-name strong { max-width: 150px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 14px; }
    .game-name small { margin-top: 4px; color: var(--muted); font-size: 11px; }

    .play-button {
      width: 34px;
      height: 34px;
      display: grid;
      place-items: center;
      border: 0;
      border-radius: 50%;
      color: white;
      background: var(--accent);
    }

    .play-button span { margin-left: 2px; }

    .empty {
      display: none;
      padding: 40px;
      border: 1px dashed var(--border);
      border-radius: 12px;
      color: var(--muted);
      text-align: center;
    }

    .modal {
      display: none;
      position: fixed;
      z-index: 20;
      inset: 0;
      place-items: center;
      padding: 20px;
      background: rgba(4, 5, 8, 0.82);
      backdrop-filter: blur(8px);
    }

    .modal.open { display: grid; }

    .game-window {
      width: min(720px, 96vw);
      height: min(520px, 88vh);
      display: grid;
      grid-template-rows: 52px 1fr;
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      background: #0d1016;
    }

    .game-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 12px 0 16px;
      border-bottom: 1px solid var(--border);
      background: var(--panel);
    }

    .game-actions {
      display: flex;
      gap: 6px;
    }

    .close-button,
    .fullscreen-button {
      width: 34px;
      height: 34px;
      border: 0;
      border-radius: 8px;
      color: var(--muted);
      background: transparent;
      font-size: 20px;
    }

    .fullscreen-button { font-size: 16px; }

    .game-window:fullscreen {
      width: 100vw;
      height: 100vh;
      max-width: none;
      max-height: none;
      border: 0;
      border-radius: 0;
    }

    .game-stage {
      display: grid;
      place-items: center;
      text-align: center;
      color: var(--text);
      background: #10141c;
    }

    .game-stage p { max-width: 440px; color: var(--muted); line-height: 1.6; }
    .game-stage iframe {
      width: 100%;
      height: 100%;
      border: 0;
      background: #000;
    }

    @media (max-width: 820px) {
      .shell { grid-template-columns: 76px minmax(0, 1fr); }
      .sidebar { padding: 18px 10px; }
      .brand { justify-content: center; padding: 0; }
      .brand span, .nav-label, .nav button span:last-child { display: none; }
      .nav button { justify-content: center; padding: 0; }
      main { padding: 14px 16px 40px; }
    }

    @media (max-width: 560px) {
      .shell { display: block; }
      .sidebar {
        width: 100%;
        height: 64px;
        display: flex;
        align-items: center;
        position: sticky;
        z-index: 10;
        border-right: 0;
        border-bottom: 1px solid var(--border);
        padding: 8px 12px;
      }
      .brand { min-width: 42px; }
      .nav { display: flex; margin-left: auto; }
      .nav-label { display: none; }
      .nav button { width: 42px; }
      .game-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
      .game-art { height: 100px; }
    }
  </style>
</head>
<body>
  <div class="shell">
    <aside class="sidebar">
      <div class="brand"><div class="brand-mark"></div><span>PlayHub</span></div>
      <div class="nav-label">Browse</div>
      <nav class="nav" aria-label="Game categories">
        <button class="active" data-filter="all"><span class="nav-icon">⌂</span><span>Home</span></button>
        <button data-filter="trending"><span class="nav-icon">↗</span><span>Trending</span></button>
        <button data-filter="arcade"><span class="nav-icon">◆</span><span>Arcade</span></button>
        <button data-filter="puzzle"><span class="nav-icon">▦</span><span>Puzzle</span></button>
        <button data-filter="action"><span class="nav-icon">⚡</span><span>Action</span></button>
        <button data-filter="fnf"><span class="nav-icon">♫</span><span>FNF</span></button>
      </nav>
    </aside>

    <main>
      <header class="topbar">
        <div class="search-wrap">
          <input id="search" type="search" placeholder="Search games..." aria-label="Search games">
        </div>
        <button class="icon-button" id="themeButton" aria-label="Toggle theme">☾</button>
      </header>

      <section class="hero">
        <div class="hero-content">
          <div class="eyebrow">Featured this week</div>
          <h1>Neon Drift</h1>
          <p>Race through a glowing night city.</p>
          <button class="primary" data-play="Neon Drift">Play now</button>
        </div>
      </section>

      <section>
        <div class="section-heading">
          <h2 id="sectionTitle">Popular games</h2>
          <span id="gameCount">19 games</span>
        </div>
        <div class="game-grid" id="gameGrid"></div>
        <div class="empty" id="empty">No games found.</div>
      </section>
    </main>
  </div>

  <div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="game-window">
      <header class="game-header">
        <strong id="modalTitle">Game</strong>
        <div class="game-actions">
          <button class="fullscreen-button" id="fullscreenButton" aria-label="Enter fullscreen" title="Fullscreen">⛶</button>
          <button class="close-button" id="closeModal" aria-label="Close">×</button>
        </div>
      </header>
      <div class="game-stage" id="gameStage"></div>
    </div>
  </div>

  <script>
    const games = [
      { name: "Neon Drift", category: "action", symbol: "N", color: "linear-gradient(135deg, #fb6c62, #873bd1)" },
      { name: "Block Puzzle", category: "puzzle", symbol: "▦", color: "linear-gradient(135deg, #18bca5, #3f71d2)" },
      { name: "Sky Hopper", category: "arcade", symbol: "↑", color: "linear-gradient(135deg, #50b7ef, #4856b8)" },
      { name: "Galaxy Dash", category: "action", symbol: "G", color: "linear-gradient(135deg, #8f6ef9, #252c67)" },
      { name: "Brick Breaker", category: "arcade", symbol: "▰", color: "linear-gradient(135deg, #f39c4a, #d14d67)" },
      { name: "Hexa Sort", category: "puzzle", symbol: "⬡", color: "linear-gradient(135deg, #7ecf62, #168d83)" },
      { name: "Shadow Runner", category: "trending", symbol: "S", color: "linear-gradient(135deg, #626873, #16181d)" },
      { name: "Word Stack", category: "puzzle", symbol: "W", color: "linear-gradient(135deg, #f1cf56, #de7d36)" },
      { name: "Cube Arena", category: "action", symbol: "C", color: "linear-gradient(135deg, #ec5d84, #6e4bc4)" },
      { name: "Snake Grid", category: "arcade", symbol: "S", color: "linear-gradient(135deg, #55ca73, #1b7b66)" },
      { name: "Rocket League", category: "trending", symbol: "R", color: "linear-gradient(135deg, #4fc0dc, #3154a6)" },
      { name: "Color Merge", category: "puzzle", symbol: "C", color: "linear-gradient(135deg, #c84ec4, #5e4fce)" },
      { name: "DDTO+", category: "fnf", symbol: "D", color: "linear-gradient(135deg, #f3a0c6, #6841a8)", source: "ddto-plus.html" },
      { name: "Doki Doki Literature Club!", category: "trending", symbol: "D", color: "linear-gradient(135deg, #f4a4bd, #7d334f)", source: "cldokidokiliteratureclub.html" },
      { name: "GTA III", category: "action", symbol: "G", color: "linear-gradient(135deg, #8aa66b, #2f3a28)", source: "clgta3.html" },
      { name: "Fears to Fathom: Home Alone", category: "trending", symbol: "F", color: "linear-gradient(135deg, #4f5b66, #171b20)", source: "clfearstofathomhomealone.html" },
      { name: "Friday Night Funkin'", category: "fnf", symbol: "F", color: "linear-gradient(135deg, #57c7db, #8247ba)", source: "clfridaynightfunkin.html" },
      { name: "FNF: Miku", category: "fnf", symbol: "M", color: "linear-gradient(135deg, #62d7d1, #4d70bd)", source: "clfnfmiku.html" },
      { name: "osu!", category: "arcade", symbol: "O", color: "linear-gradient(135deg, #ff8fc7, #a94ccf)", source: "closu.html" }
    ];

    const grid = document.getElementById("gameGrid");
    const count = document.getElementById("gameCount");
    const empty = document.getElementById("empty");
    const search = document.getElementById("search");
    const sectionTitle = document.getElementById("sectionTitle");
    let activeFilter = "all";

    function render() {
      const query = search.value.trim().toLowerCase();
      const filtered = games.filter(game =>
        (activeFilter === "all" || game.category === activeFilter) &&
        game.name.toLowerCase().includes(query)
      );

      grid.innerHTML = filtered.map(game => `
        <article class="game-card">
          <div class="game-art" style="--art-bg:${game.color}">
            <div class="game-symbol">${game.symbol}</div>
          </div>
          <div class="game-info">
            <div class="game-name">
              <strong>${game.name}</strong>
              <small>${game.category[0].toUpperCase() + game.category.slice(1)}</small>
            </div>
            <button class="play-button" data-play="${game.name}" aria-label="Play ${game.name}">
              <span>▶</span>
            </button>
          </div>
        </article>
      `).join("");

      count.textContent = `${filtered.length} ${filtered.length === 1 ? "game" : "games"}`;
      empty.style.display = filtered.length ? "none" : "block";
      grid.style.display = filtered.length ? "grid" : "none";
    }

    document.querySelectorAll("[data-filter]").forEach(button => {
      button.addEventListener("click", () => {
        document.querySelectorAll("[data-filter]").forEach(item => item.classList.remove("active"));
        button.classList.add("active");
        activeFilter = button.dataset.filter;
        sectionTitle.textContent = activeFilter === "all"
          ? "Popular games"
          : activeFilter[0].toUpperCase() + activeFilter.slice(1) + " games";
        render();
      });
    });

    search.addEventListener("input", render);
    render();

    document.getElementById("themeButton").addEventListener("click", () => {
      document.body.classList.toggle("light");
      if (document.body.classList.contains("light")) {
        document.documentElement.style.setProperty("--bg", "#eef0f5");
        document.documentElement.style.setProperty("--panel", "#ffffff");
        document.documentElement.style.setProperty("--panel-2", "#e5e7ed");
        document.documentElement.style.setProperty("--text", "#171922");
        document.documentElement.style.setProperty("--muted", "#686e7a");
        document.documentElement.style.setProperty("--border", "rgba(20, 22, 30, 0.09)");
      } else {
        ["--bg", "--panel", "--panel-2", "--text", "--muted", "--border"].forEach(
          property => document.documentElement.style.removeProperty(property)
        );
      }
    });

    const modal = document.getElementById("modal");
    const modalTitle = document.getElementById("modalTitle");
    const gameStage = document.getElementById("gameStage");
    const gameWindow = modal.querySelector(".game-window");
    const fullscreenButton = document.getElementById("fullscreenButton");

    function openGame(name) {
      modalTitle.textContent = name;
      const game = games.find(item => item.name === name);
      if (game && game.source) {
        gameStage.innerHTML = `<iframe src="${game.source}" title="${name}" allow="fullscreen" allowfullscreen></iframe>`;
      } else {
        gameStage.innerHTML = `
          <div>
            <div style="font-size:54px">🎮</div>
            <strong>${name} is ready</strong>
            <p>This is a demo game launcher. Add your own game files or iframe source to this page when you're ready.</p>
          </div>
        `;
      }
      modal.classList.add("open");
    }

    document.addEventListener("click", event => {
      const button = event.target.closest("[data-play]");
      if (button) openGame(button.dataset.play);
    });

    function closeGame() {
      modal.classList.remove("open");
      if (document.fullscreenElement === gameWindow) {
        document.exitFullscreen().catch(() => {});
      }
      gameStage.replaceChildren();
    }

    document.getElementById("closeModal").addEventListener("click", closeGame);
    fullscreenButton.addEventListener("click", async () => {
      try {
        if (!document.fullscreenElement) {
          await gameWindow.requestFullscreen();
        } else {
          await document.exitFullscreen();
        }
      } catch (error) {
        console.error("Fullscreen is unavailable:", error);
      }
    });
    document.addEventListener("fullscreenchange", () => {
      const isFullscreen = document.fullscreenElement === gameWindow;
      fullscreenButton.textContent = isFullscreen ? "×" : "⛶";
      fullscreenButton.setAttribute("aria-label", isFullscreen ? "Exit fullscreen" : "Enter fullscreen");
      fullscreenButton.title = isFullscreen ? "Exit fullscreen" : "Fullscreen";
    });
    modal.addEventListener("click", event => {
      if (event.target === modal) closeGame();
    });
    document.addEventListener("keydown", event => {
      if (event.key === "Escape" && modal.classList.contains("open")) closeGame();
    });
  </script>
</body>
</html>
