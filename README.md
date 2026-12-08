<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EcoHelper — Guia Inteligente de Reciclagem e Reaproveitamento Escolar</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <!-- Chart.js via CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

  <style>
    /* ==========================================================================
       ECOHELPER — ESTILOS EMBUTIDOS (OTIMIZADO PARA ONECOMPILER & GITHUB PAGES)
       ========================================================================== */
    :root {
      --green-primary: #1b7a43;
      --green-dark: #135930;
      --green-soft: #ecfdf5;
      --green-border: #a7f3d0;

      --bg-light: #f8fafc;
      --surface: #ffffff;
      --text-main: #0f172a;
      --text-muted: #475569;
      --border-light: #e2e8f0;

      --dark-bg: #0f172a;
      --dark-surface: #1e293b;
      --dark-border: #334155;

      --amber: #f59e0b;
      --amber-soft: #fef3c7;
      --red: #dc2626;
      --red-soft: #fee2e2;
      --blue: #2563eb;
      --orange: #ea580c;

      --radius-sm: 8px;
      --radius-md: 14px;
      --radius-lg: 20px;
      --shadow-sm: 0 2px 8px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 10px 28px rgba(15, 23, 42, 0.09);
      --transition: 0.2s ease;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 80px;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: var(--bg-light);
      color: var(--text-main);
      line-height: 1.6;
      overflow-x: hidden;
    }

    h1, h2, h3, h4 {
      font-family: 'Plus Jakarta Sans', 'Segoe UI', sans-serif;
      line-height: 1.25;
      color: var(--text-main);
    }

    .container {
      width: 100%;
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    .hidden {
      display: none !important;
    }

    /* Botões */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.78rem 1.35rem;
      border-radius: var(--radius-sm);
      font-weight: 600;
      font-size: 0.94rem;
      text-decoration: none;
      border: 2px solid transparent;
      cursor: pointer;
      transition: all var(--transition);
    }

    .btn-lg {
      padding: 0.9rem 1.7rem;
      font-size: 1rem;
    }

    .btn-sm {
      padding: 0.5rem 0.95rem;
      font-size: 0.84rem;
    }

    .btn-primary {
      background-color: var(--green-primary);
      color: #ffffff;
    }

    .btn-primary:hover {
      background-color: var(--green-dark);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background-color: var(--surface);
      color: var(--green-dark);
      border-color: var(--green-border);
    }

    .btn-secondary:hover {
      background-color: var(--green-soft);
      border-color: var(--green-primary);
    }

    /* ================= NAVBAR FIXA ================= */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 68px;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-light);
      z-index: 1000;
    }

    .nav-container {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      text-decoration: none;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-weight: 800;
      font-size: 1.3rem;
      color: var(--green-dark);
    }

    .nav-menu {
      display: flex;
      align-items: center;
      gap: 1.15rem;
    }

    .nav-link {
      text-decoration: none;
      color: var(--text-muted);
      font-weight: 600;
      font-size: 0.88rem;
      transition: color var(--transition);
    }

    .nav-link:hover {
      color: var(--green-primary);
    }

    .nav-cta {
      background-color: var(--green-soft);
      color: var(--green-dark);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      border: 1px solid var(--green-border);
    }

    .nav-cta:hover {
      background-color: var(--green-primary);
      color: #ffffff;
    }

    .nav-toggle {
      display: none;
      flex-direction: column;
      gap: 5px;
      background: transparent;
      border: none;
      cursor: pointer;
    }

    .nav-toggle span {
      width: 24px;
      height: 2.5px;
      background: var(--text-main);
      border-radius: 2px;
    }

    /* ================= HERO SECTION ================= */
    .hero {
      padding: 6.5rem 0 4rem;
      background: radial-gradient(circle at top right, #dcfce7 0%, var(--bg-light) 60%);
      border-bottom: 1px solid var(--border-light);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2.5rem;
      align-items: center;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: var(--green-soft);
      color: var(--green-dark);
      border: 1px solid var(--green-border);
      padding: 0.38rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
      margin-bottom: 1rem;
    }

    .badge-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--green-primary);
    }

    .hero h1 {
      font-size: clamp(1.85rem, 3.2vw, 2.75rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 1rem;
    }

    .hero-subtitle {
      font-size: 1.02rem;
      color: var(--text-muted);
      margin-bottom: 1.5rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
      margin-bottom: 2rem;
    }

    .hero-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1rem;
      padding-top: 1.25rem;
      border-top: 1px solid var(--border-light);
    }

    .hero-stat-item strong {
      display: block;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.45rem;
      color: var(--green-primary);
    }

    .hero-stat-item span {
      font-size: 0.8rem;
      color: var(--text-muted);
      display: block;
    }

    .visual-card {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 1.25rem;
      box-shadow: var(--shadow-md);
    }

    .vc-header, .vc-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .vc-pill {
      background: var(--green-soft);
      color: var(--green-dark);
      font-size: 0.76rem;
      font-weight: 700;
      padding: 0.28rem 0.68rem;
      border-radius: 999px;
    }

    .vc-tag {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    .hero-illustration {
      width: 100%;
      max-height: 175px;
      display: block;
      margin: 0.9rem 0;
    }

    .vc-footer strong {
      display: block;
      font-size: 0.92rem;
    }

    .vc-footer p {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .vc-badge-amber {
      background: var(--amber-soft);
      color: #92400e;
      font-size: 0.74rem;
      font-weight: 700;
      padding: 0.28rem 0.6rem;
      border-radius: 6px;
      white-space: nowrap;
    }

    /* ================= SEÇÕES GERAIS ================= */
    .section {
      padding: 4rem 0;
    }

    .section-alt {
      background: #f1f5f9;
    }

    .section-dark {
      background: var(--dark-bg);
      color: #f8fafc;
    }

    .section-header {
      text-align: center;
      max-width: 720px;
      margin: 0 auto 2.5rem;
    }

    .section-header-dark h2 {
      color: #ffffff;
    }

    .section-header-dark p {
      color: #cbd5e1;
    }

    .section-eyebrow {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--green-primary);
      margin-bottom: 0.45rem;
    }

    .eyebrow-amber {
      color: var(--amber);
    }

    .section-header h2 {
      font-size: clamp(1.6rem, 2.6vw, 2.15rem);
      margin-bottom: 0.65rem;
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* ================= 2. GUIA MASTER-DETAIL ================= */
    .search-controls {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1.2rem;
      margin-bottom: 1.5rem;
      box-shadow: var(--shadow-sm);
    }

    .search-input-wrapper {
      position: relative;
      margin-bottom: 0.95rem;
    }

    .search-icon {
      position: absolute;
      left: 0.95rem;
      top: 50%;
      transform: translateY(-50%);
      width: 19px;
      height: 19px;
      color: var(--text-muted);
      pointer-events: none;
    }

    #materialSearchInput {
      width: 100%;
      padding: 0.8rem 1rem 0.8rem 2.75rem;
      border: 1.5px solid var(--border-light);
      border-radius: var(--radius-sm);
      font-size: 0.95rem;
      font-family: inherit;
      background: #ffffff;
      color: var(--text-main);
    }

    #materialSearchInput:focus {
      outline: none;
      border-color: var(--green-primary);
    }

    .category-filters {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .filter-btn {
      background: var(--bg-light);
      border: 1px solid var(--border-light);
      color: var(--text-muted);
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      font-size: 0.83rem;
      font-weight: 600;
      cursor: pointer;
      transition: all var(--transition);
    }

    .filter-btn:hover {
      border-color: var(--green-primary);
      color: var(--green-dark);
    }

    .filter-btn.active {
      background: var(--green-primary);
      border-color: var(--green-primary);
      color: #ffffff;
    }

    .master-detail-grid {
      display: grid;
      grid-template-columns: 350px 1fr;
      gap: 1.4rem;
      align-items: start;
    }

    .material-list-panel,
    .material-detail-panel {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      box-shadow: var(--shadow-sm);
    }

    .panel-topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.85rem 1.1rem;
      border-bottom: 1px solid var(--border-light);
      font-size: 0.8rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .material-list {
      display: flex;
      flex-direction: column;
      max-height: 580px;
      overflow-y: auto;
    }

    .material-item {
      display: flex;
      align-items: center;
      gap: 0.85rem;
      padding: 0.9rem 1.1rem;
      border: none;
      border-bottom: 1px solid var(--border-light);
      background: transparent;
      text-align: left;
      cursor: pointer;
      width: 100%;
      transition: background var(--transition);
    }

    .material-item:last-child {
      border-bottom: none;
    }

    .material-item:hover {
      background: var(--bg-light);
    }

    .material-item.active {
      background: var(--green-soft);
      border-left: 4px solid var(--green-primary);
    }

    .material-thumb {
      width: 48px;
      height: 48px;
      flex-shrink: 0;
      border-radius: 10px;
      background: #f1f5f9;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 5px;
    }

    .material-thumb svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .material-item-info strong {
      display: block;
      font-size: 0.93rem;
      color: var(--text-main);
      margin-bottom: 0.15rem;
    }

    .material-item-info span {
      font-size: 0.77rem;
      color: var(--text-muted);
      display: block;
    }

    /* Painel Detail */
    .material-detail-panel {
      padding: 1.6rem;
    }

    .detail-header {
      display: flex;
      gap: 1.35rem;
      align-items: center;
      padding-bottom: 1.25rem;
      border-bottom: 1px solid var(--border-light);
      margin-bottom: 1.25rem;
    }

    .detail-svg-box {
      width: 104px;
      height: 104px;
      flex-shrink: 0;
      border-radius: 16px;
      background: var(--bg-light);
      border: 1px solid var(--border-light);
      padding: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .detail-svg-box svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .detail-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-bottom: 0.5rem;
    }

    .bin-pill {
      padding: 0.28rem 0.72rem;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 700;
      color: #ffffff;
    }

    .alert-pill {
      background: var(--red-soft);
      color: var(--red);
      padding: 0.28rem 0.72rem;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 700;
    }

    .detail-title h3 {
      font-size: 1.38rem;
      margin-bottom: 0.3rem;
    }

    .detail-title p {
      color: var(--text-muted);
      font-size: 0.93rem;
    }

    .detail-blocks {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }

    .detail-block {
      background: var(--bg-light);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-sm);
      padding: 1.05rem;
    }

    .detail-block-full {
      grid-column: 1 / -1;
      background: var(--green-soft);
      border-color: var(--green-border);
    }

    .detail-block h4 {
      font-size: 0.9rem;
      margin-bottom: 0.4rem;
      color: var(--green-dark);
    }

    .detail-block p,
    .detail-block li {
      font-size: 0.89rem;
      color: var(--text-main);
    }

    .detail-block ul {
      padding-left: 1.2rem;
    }

    /* ================= 3. LIXEIRAS CONAMA 275 ================= */
    .bins-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.1rem;
    }

    .bin-card {
      background: var(--surface);
      border-radius: var(--radius-md);
      padding: 1.25rem;
      border: 1px solid var(--border-light);
      border-top-width: 6px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .bin-card-wide {
      grid-column: 1 / -1;
    }

    .bin-header {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      margin-bottom: 0.6rem;
    }

    .bin-swatch {
      width: 15px;
      height: 15px;
      border-radius: 4px;
      flex-shrink: 0;
    }

    .bin-card h3 {
      font-size: 1.02rem;
    }

    .bin-card p {
      font-size: 0.88rem;
      color: var(--text-muted);
      margin-bottom: 0.8rem;
    }

    .bin-rule {
      font-size: 0.79rem;
      font-weight: 700;
      color: var(--text-main);
      background: var(--bg-light);
      padding: 0.38rem 0.6rem;
      border-radius: 6px;
    }

    .bin-blue { border-top-color: #2563eb; }
    .bin-blue .bin-swatch { background: #2563eb; }

    .bin-red { border-top-color: #dc2626; }
    .bin-red .bin-swatch { background: #dc2626; }

    .bin-green { border-top-color: #16a34a; }
    .bin-green .bin-swatch { background: #16a34a; }

    .bin-yellow { border-top-color: #eab308; }
    .bin-yellow .bin-swatch { background: #eab308; }

    .bin-brown { border-top-color: #78350f; }
    .bin-brown .bin-swatch { background: #78350f; }

    .bin-gray { border-top-color: #64748b; }
    .bin-gray .bin-swatch { background: #64748b; }

    .bin-orange { border-top-color: #ea580c; }
    .bin-orange .bin-swatch { background: #ea580c; }

    /* ================= 4. PESQUISA DE CAMPO ================= */
    .charts-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.4rem;
      margin-bottom: 2.25rem;
    }

    .chart-card {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1.35rem;
      box-shadow: var(--shadow-sm);
    }

    .indicator-badge {
      display: inline-block;
      background: var(--green-soft);
      color: var(--green-dark);
      font-size: 0.74rem;
      font-weight: 700;
      padding: 0.22rem 0.58rem;
      border-radius: 6px;
      margin-bottom: 0.35rem;
    }

    .chart-card-header h3 {
      font-size: 1.05rem;
      margin-bottom: 0.15rem;
    }

    .chart-card-header p {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 0.95rem;
    }

    .chart-wrapper {
      position: relative;
      width: 100%;
      height: 230px;
    }

    .indicators-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(295px, 1fr));
      gap: 1.1rem;
    }

    .indicator-card {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1.2rem;
      box-shadow: var(--shadow-sm);
    }

    .highlight-card {
      background: linear-gradient(145deg, var(--green-soft), #ffffff);
      border-color: var(--green-border);
    }

    .ind-top {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      margin-bottom: 0.85rem;
    }

    .ind-num {
      background: var(--green-primary);
      color: #ffffff;
      font-size: 0.76rem;
      font-weight: 800;
      padding: 0.22rem 0.52rem;
      border-radius: 6px;
    }

    .ind-top h4 {
      font-size: 0.94rem;
    }

    .ind-big-stat {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 2.2rem;
      font-weight: 800;
      color: var(--green-primary);
      line-height: 1;
      margin-bottom: 0.4rem;
    }

    .ind-desc {
      font-size: 0.86rem;
      color: var(--text-muted);
      margin-bottom: 0.8rem;
    }

    .progress-group {
      margin-bottom: 0.6rem;
    }

    .progress-group:last-child {
      margin-bottom: 0;
    }

    .progress-label {
      display: flex;
      justify-content: space-between;
      font-size: 0.81rem;
      margin-bottom: 0.22rem;
      color: var(--text-main);
    }

    .progress-track {
      width: 100%;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      border-radius: 999px;
    }

    .fill-green { background: var(--green-primary); }
    .fill-blue { background: var(--blue); }
    .fill-amber { background: var(--amber); }
    .fill-red { background: var(--red); }
    .fill-gray { background: #64748b; }

    /* ================= 5. OFICINA DE PLÁSTICOS ================= */
    .workshop-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.4rem;
    }

    .workshop-card {
      background: var(--dark-surface);
      border: 1px solid var(--dark-border);
      border-radius: var(--radius-md);
      padding: 1.65rem;
      transition: transform var(--transition);
    }

    .workshop-card:hover {
      transform: translateY(-3px);
    }

    .workshop-card-featured {
      border-color: var(--amber);
      background: linear-gradient(180deg, #1e293b 0%, #172033 100%);
    }

    .workshop-icon-box {
      width: 60px;
      height: 60px;
      margin-bottom: 1rem;
    }

    .workshop-icon-box svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .workshop-step {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--amber);
      margin-bottom: 0.35rem;
    }

    .workshop-card h3 {
      color: #ffffff;
      font-size: 1.2rem;
      margin-bottom: 0.7rem;
    }

    .workshop-card p {
      color: #cbd5e1;
      font-size: 0.9rem;
      margin-bottom: 1.15rem;
    }

    .workshop-tags {
      list-style: none;
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
    }

    .workshop-tags li {
      background: rgba(255, 255, 255, 0.08);
      color: #e2e8f0;
      font-size: 0.76rem;
      font-weight: 600;
      padding: 0.28rem 0.62rem;
      border-radius: 6px;
    }

    /* ================= 6. JOGOS EDUCATIVOS ================= */
    .games-tabs {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-bottom: 1.75rem;
    }

    .game-tab-btn {
      background: var(--surface);
      border: 2px solid var(--border-light);
      color: var(--text-muted);
      padding: 0.75rem 1.25rem;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.92rem;
      cursor: pointer;
      transition: all var(--transition);
    }

    .game-tab-btn.active {
      background: var(--green-primary);
      border-color: var(--green-primary);
      color: #ffffff;
    }

    .game-panel {
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 1.85rem;
      box-shadow: var(--shadow-md);
    }

    .quiz-intro-box,
    .quiz-result-box {
      text-align: center;
      max-width: 620px;
      margin: 0 auto;
      padding: 0.75rem 0;
    }

    .quiz-badge {
      display: inline-block;
      background: var(--amber-soft);
      color: #92400e;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 0.32rem 0.8rem;
      border-radius: 999px;
      margin-bottom: 0.8rem;
    }

    .quiz-intro-box h3,
    .quiz-result-box h3 {
      font-size: 1.65rem;
      margin-bottom: 0.7rem;
    }

    .quiz-intro-box p {
      color: var(--text-muted);
      margin-bottom: 1.3rem;
      font-size: 0.95rem;
    }

    .scoring-legend {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.6rem;
      background: var(--bg-light);
      padding: 0.8rem;
      border-radius: var(--radius-sm);
      margin-bottom: 1.5rem;
      font-size: 0.81rem;
    }

    .quiz-hud {
      display: grid;
      grid-template-columns: auto 1fr auto;
      gap: 1.25rem;
      align-items: center;
      background: var(--bg-light);
      padding: 0.9rem 1.15rem;
      border-radius: var(--radius-md);
      margin-bottom: 1.5rem;
    }

    .hud-label {
      display: block;
      font-size: 0.74rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .hud-item strong {
      font-size: 1.1rem;
      color: var(--green-dark);
    }

    .timer-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.84rem;
      margin-bottom: 0.32rem;
    }

    .timer-bar-track {
      height: 10px;
      background: #cbd5e1;
      border-radius: 999px;
      overflow: hidden;
    }

    .timer-bar-fill {
      height: 100%;
      width: 100%;
      background: var(--green-primary);
      transition: width 0.15s linear, background-color 0.2s ease;
    }

    .timer-bar-fill.warning { background: var(--amber); }
    .timer-bar-fill.danger { background: var(--red); }

    .quiz-question-card {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 1.75rem;
      align-items: center;
    }

    .quiz-visual-column {
      text-align: center;
      background: var(--bg-light);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 1.15rem;
    }

    .quiz-svg-frame {
      width: 130px;
      height: 130px;
      margin: 0 auto 0.65rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .quiz-svg-frame svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .quiz-material-label {
      display: inline-block;
      font-weight: 700;
      font-size: 0.93rem;
      color: var(--green-dark);
    }

    .quiz-type-tag {
      display: inline-block;
      background: var(--green-soft);
      color: var(--green-dark);
      font-size: 0.76rem;
      font-weight: 700;
      padding: 0.24rem 0.62rem;
      border-radius: 6px;
      margin-bottom: 0.55rem;
    }

    .quiz-question-title {
      font-size: 1.2rem;
      margin-bottom: 1.05rem;
    }

    .quiz-options {
      display: grid;
      gap: 0.65rem;
    }

    .quiz-option-btn {
      width: 100%;
      text-align: left;
      padding: 0.85rem 1.05rem;
      background: var(--bg-light);
      border: 2px solid var(--border-light);
      border-radius: var(--radius-sm);
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
      transition: all var(--transition);
    }

    .quiz-option-btn:hover:not(:disabled) {
      border-color: var(--green-primary);
      background: var(--green-soft);
    }

    .quiz-option-btn:disabled {
      cursor: default;
    }

    .quiz-option-btn.correct {
      background: #dcfce7;
      border-color: #16a34a;
      color: #14532d;
    }

    .quiz-option-btn.wrong {
      background: var(--red-soft);
      border-color: var(--red);
      color: #7f1d1d;
    }

    .quiz-feedback {
      margin-top: 1.15rem;
      padding: 0.95rem 1.15rem;
      border-radius: var(--radius-sm);
      background: #f1f5f9;
      border-left: 4px solid var(--green-primary);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.9rem;
    }

    .quiz-feedback.feedback-error {
      border-left-color: var(--red);
      background: #fef2f2;
    }

    .quiz-feedback p {
      font-size: 0.9rem;
      flex: 1;
    }

    .final-score-circle {
      width: 132px;
      height: 132px;
      border-radius: 50%;
      background: var(--green-soft);
      border: 4px solid var(--green-primary);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin: 1.1rem auto;
    }

    .final-score-circle strong {
      font-size: 1.9rem;
      color: var(--green-dark);
      line-height: 1;
    }

    .final-score-circle span {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .result-stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.8rem;
      margin: 1.3rem 0;
    }

    .res-stat {
      background: var(--bg-light);
      padding: 0.8rem;
      border-radius: var(--radius-sm);
    }

    .res-stat strong {
      display: block;
      font-size: 1.3rem;
    }

    .res-stat span {
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .res-hit strong { color: #16a34a; }
    .res-miss strong { color: var(--red); }
    .res-timeout strong { color: var(--amber); }
    .res-pct strong { color: var(--blue); }

    .result-message {
      font-weight: 600;
      color: var(--text-main);
      margin-bottom: 1.3rem;
    }

    /* Jogo da Memória */
    .memory-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1.35rem;
    }

    .memory-controls {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .memory-stat {
      background: var(--bg-light);
      padding: 0.42rem 0.8rem;
      border-radius: 8px;
      font-size: 0.86rem;
    }

    .memory-win-banner {
      background: var(--green-soft);
      border: 1px solid var(--green-border);
      color: var(--green-dark);
      padding: 0.85rem 1.1rem;
      border-radius: var(--radius-sm);
      margin-bottom: 1.15rem;
      font-weight: 600;
      text-align: center;
    }

    .memory-board {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.85rem;
    }

    .memory-card {
      min-height: 115px;
      perspective: 900px;
      cursor: pointer;
      background: transparent;
      border: none;
    }

    .memory-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 115px;
      transition: transform 0.45s ease;
      transform-style: preserve-3d;
    }

    .memory-card.flipped .memory-card-inner,
    .memory-card.matched .memory-card-inner {
      transform: rotateY(180deg);
    }

    .memory-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      border-radius: var(--radius-md);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 0.75rem;
      text-align: center;
      border: 2px solid var(--border-light);
    }

    .memory-front {
      background: linear-gradient(135deg, var(--green-primary), var(--green-dark));
      color: #ffffff;
      font-weight: 800;
      font-size: 1.3rem;
    }

    .memory-front span {
      font-size: 0.7rem;
      font-weight: 600;
      opacity: 0.85;
      margin-top: 0.2rem;
    }

    .memory-back {
      background: var(--bg-light);
      color: var(--text-main);
      transform: rotateY(180deg);
      font-size: 0.84rem;
      font-weight: 700;
    }

    .memory-back .card-role {
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--green-primary);
      margin-bottom: 0.25rem;
    }

    .memory-card.matched .memory-back {
      background: var(--green-soft);
      border-color: var(--green-primary);
      color: var(--green-dark);
    }

    /* ================= FOOTER ================= */
    .footer {
      background: var(--dark-bg);
      color: #cbd5e1;
      padding: 3rem 0 1.4rem;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1.5fr 1fr;
      gap: 2rem;
      padding-bottom: 1.75rem;
      border-bottom: 1px solid var(--dark-border);
    }

    .footer-brand .brand-name { color: #ffffff; }

    .footer-desc {
      margin-top: 0.75rem;
      max-width: 48ch;
      font-size: 0.88rem;
    }

    .footer-links {
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
    }

    .footer-links h4 {
      color: #ffffff;
      margin-bottom: 0.3rem;
    }

    .footer-links a {
      color: #94a3b8;
      text-decoration: none;
      font-size: 0.88rem;
    }

    .footer-links a:hover { color: #ffffff; }

    .footer-bottom {
      padding-top: 1.25rem;
      text-align: center;
      font-size: 0.8rem;
      color: #94a3b8;
    }

    /* ================= RESPONSIVIDADE ================= */
    @media (max-width: 920px) {
      .hero-grid,
      .master-detail-grid,
      .charts-grid,
      .workshop-grid,
      .quiz-question-card {
        grid-template-columns: 1fr;
      }

      .material-list {
        max-height: 280px;
      }

      .memory-board {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    @media (max-width: 720px) {
      .nav-toggle {
        display: flex;
      }

      .nav-menu {
        position: absolute;
        top: 68px;
        left: 0;
        right: 0;
        background: var(--surface);
        flex-direction: column;
        padding: 1.15rem;
        border-bottom: 1px solid var(--border-light);
        display: none;
      }

      .nav-menu.open {
        display: flex;
      }

      .detail-header {
        flex-direction: column;
        text-align: center;
      }

      .detail-blocks,
      .result-stats-grid,
      .footer-grid {
        grid-template-columns: 1fr;
      }

      .memory-board {
        grid-template-columns: repeat(2, 1fr);
      }
    }
  </style>
</head>
<body>
  <!-- ================= NAVBAR FIXA ================= -->
  <header class="navbar" id="topo">
    <div class="container nav-container">
      <a href="#topo" class="brand" aria-label="EcoHelper Início">
        <span aria-hidden="true">♻️</span>
        <span class="brand-name">EcoHelper</span>
      </a>

      <button class="nav-toggle" id="navToggle" aria-label="Abrir menu de navegação" aria-expanded="false">
        <span></span>
        <span></span>
        <span></span>
      </button>

      <nav class="nav-menu" id="navMenu" aria-label="Navegação Principal">
        <a href="#guia-materiais" class="nav-link">Guia de Materiais</a>
        <a href="#cores-lixeiras" class="nav-link">Cores das Lixeiras</a>
        <a href="#pesquisa-campo" class="nav-link">Pesquisa de Campo</a>
        <a href="#oficina-plasticos" class="nav-link">Oficina de Plásticos</a>
        <a href="#jogos-educativos" class="nav-link nav-cta">Jogos Educativos</a>
      </nav>
    </div>
  </header>

  <main>
    <!-- ================= HERO SECTION ================= -->
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-content">
          <div class="hero-badge">
            <span class="badge-dot"></span>
            Sustentabilidade &amp; Educação Técnica Escolar
          </div>
          <h1>Transformando resíduos escolares e sobras de oficina em novos recursos</h1>
          <p class="hero-subtitle">
            O <strong>EcoHelper</strong> nasceu de uma pesquisa de campo real nas aulas práticas e na oficina de plásticos da escola. Consulte rapidamente como preparar, separar e reaproveitar cada material.
          </p>
          <div class="hero-actions">
            <a href="#guia-materiais" class="btn btn-primary">Consultar Guia de Materiais</a>
            <a href="#pesquisa-campo" class="btn btn-secondary">Explorar Dados da Pesquisa</a>
          </div>

          <div class="hero-stats">
            <div class="hero-stat-item">
              <strong>100%</strong>
              <span>Acreditam no potencial de reaproveitamento</span>
            </div>
            <div class="hero-stat-item">
              <strong>75%</strong>
              <span>Apontam fios e cabos como maior desafio</span>
            </div>
            <div class="hero-stat-item">
              <strong>0%</strong>
              <span>Rejeição ao guia digital na escola</span>
            </div>
          </div>
        </div>

        <div class="hero-visual" aria-hidden="true">
          <div class="visual-card">
            <div class="vc-header">
              <span class="vc-pill">Economia Circular Escolar</span>
              <span class="vc-tag">CONAMA 275</span>
            </div>
            <svg viewBox="0 0 280 160" class="hero-illustration" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect x="8" y="10" width="264" height="140" rx="16" fill="#ECFDF5"/>
              <circle cx="80" cy="80" r="40" fill="#1B7A43" fill-opacity="0.14"/>
              <path d="M80 48L95 72H65L80 48Z" fill="#1B7A43"/>
              <path d="M55 92L76 80L68 105L55 92Z" fill="#135930"/>
              <path d="M105 92L92 105L84 80L105 92Z" fill="#F59E0B"/>
              <rect x="140" y="40" width="110" height="22" rx="6" fill="#FFFFFF" stroke="#A7F3D0" stroke-width="1.5"/>
              <circle cx="153" cy="51" r="5" fill="#DC2626"/>
              <rect x="165" y="48" width="70" height="6" rx="3" fill="#CBD5E1"/>
              <rect x="140" y="70" width="110" height="22" rx="6" fill="#FFFFFF" stroke="#A7F3D0" stroke-width="1.5"/>
              <circle cx="153" cy="81" r="5" fill="#2563EB"/>
              <rect x="165" y="78" width="60" height="6" rx="3" fill="#CBD5E1"/>
              <rect x="140" y="100" width="110" height="22" rx="6" fill="#FFFFFF" stroke="#A7F3D0" stroke-width="1.5"/>
              <circle cx="153" cy="111" r="5" fill="#F59E0B"/>
              <rect x="165" y="108" width="74" height="6" rx="3" fill="#CBD5E1"/>
            </svg>
            <div class="vc-footer">
              <div>
                <strong>Fluxo Inteligente de Oficina</strong>
                <p>Moagem, extrusão, injeção e compósitos</p>
              </div>
              <span class="vc-badge-amber">UX Validada</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= 2. GUIA DE MATERIAIS (MASTER-DETAIL) ================= -->
    <section class="section" id="guia-materiais">
      <div class="container">
        <div class="section-header">
          <span class="section-eyebrow">Consulta Rápida &amp; Interativa</span>
          <h2>Guia Inteligente de Materiais</h2>
          <p>
            Projetado conforme a preferência dos estudantes: <strong>50% preferem busca por nome</strong>, <strong>37,5% filtro por categoria</strong> e <strong>12,5% identificação visual por imagem</strong>.
          </p>
        </div>

        <div class="search-controls">
          <div class="search-input-wrapper">
            <svg class="search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="11" cy="11" r="8"></circle>
              <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
            </svg>
            <input
              type="search"
              id="materialSearchInput"
              placeholder="Buscar material por nome ou palavra-chave (ex: PET, cobre, graxa, papelão, retalho)..."
              aria-label="Buscar material por nome ou palavra-chave"
            />
          </div>

          <div class="category-filters" id="categoryFilters" role="tablist">
            <button class="filter-btn active" data-category="todos">Todos</button>
            <button class="filter-btn" data-category="plasticos">Plásticos &amp; Polímeros</button>
            <button class="filter-btn" data-category="papel">Papel &amp; Papelão</button>
            <button class="filter-btn" data-category="eletronicos">Fios &amp; Eletrônicos</button>
            <button class="filter-btn" data-category="metais">Metais</button>
            <button class="filter-btn" data-category="vidros">Vidros</button>
            <button class="filter-btn" data-category="texteis-contaminados">Têxteis &amp; Contaminados</button>
          </div>
        </div>

        <div class="master-detail-grid">
          <div class="material-list-panel">
            <div class="panel-topbar">
              <span id="materialCountText">Exibindo 7 de 7 grupos</span>
              <span>Clique para detalhes</span>
            </div>
            <div class="material-list" id="materialList" role="listbox"></div>
          </div>

          <article class="material-detail-panel" id="materialDetailPanel" aria-live="polite"></article>
        </div>
      </div>
    </section>

    <!-- ================= 3. CORES DAS LIXEIRAS (CONAMA 275) ================= -->
    <section class="section section-alt" id="cores-lixeiras">
      <div class="container">
        <div class="section-header">
          <span class="section-eyebrow">Padronização Nacional</span>
          <h2>Guia Visual das Lixeiras — Resolução CONAMA nº 275</h2>
          <p>Identifique rapidamente a cor correta para cada resíduo gerado nas salas de aula, laboratórios e oficinas escolares.</p>
        </div>

        <div class="bins-grid">
          <div class="bin-card bin-blue">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Azul — Papel e Papelão</h3></div>
              <p>Jornais, revistas, caixas desmontadas, folhas de rascunho, moldes de papel e embalagens secas.</p>
            </div>
            <span class="bin-rule">Regra: Manter sempre limpo e seco.</span>
          </div>

          <div class="bin-card bin-red">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Vermelho — Plástico</h3></div>
              <p>Garrafas PET, potes, tampas, sacolas, embalagens limpas e sobras plásticas sem contaminação química.</p>
            </div>
            <span class="bin-rule">Regra: Esvaziar, enxaguar e amassar.</span>
          </div>

          <div class="bin-card bin-green">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Verde — Vidro</h3></div>
              <p>Garrafas, potes de conserva e frascos (exceto espelhos, cerâmicas, porcelanas e lâmpadas).</p>
            </div>
            <span class="bin-rule">Regra: Embalar cacos em papelão grosso.</span>
          </div>

          <div class="bin-card bin-yellow">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Amarelo — Metal</h3></div>
              <p>Latas de alumínio, latas de aço, tampas metálicas, arames, parafusos e ferragens limpas.</p>
            </div>
            <span class="bin-rule">Regra: Remover resíduos internos e graxa pesada.</span>
          </div>

          <div class="bin-card bin-brown">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Marrom — Orgânico</h3></div>
              <p>Restos de alimentos, cascas de frutas, borra de café, guardanapos sujos apenas de comida e podas.</p>
            </div>
            <span class="bin-rule">Destino: Compostagem e adubação escolar.</span>
          </div>

          <div class="bin-card bin-gray">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Cinza — Rejeitos</h3></div>
              <p>Papéis engordurados, esponjas usadas, fitas adesivas, etiquetas plásticas e materiais sem reciclabilidade.</p>
            </div>
            <span class="bin-rule">Regra: Último recurso quando não há reaproveitamento.</span>
          </div>

          <div class="bin-card bin-orange bin-card-wide">
            <div>
              <div class="bin-header"><span class="bin-swatch"></span><h3>Laranja — Perigosos e Especiais</h3></div>
              <p>Pilhas, baterias, tintas, solventes, estopas contaminadas com graxa/óleo e componentes eletrônicos específicos (fios, cabos e placas).</p>
            </div>
            <span class="bin-rule">Atenção: Nunca misturar ao lixo comum ou reciclável convencional.</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= 4. PESQUISA DE CAMPO (10 INDICADORES) ================= -->
    <section class="section" id="pesquisa-campo">
      <div class="container">
        <div class="section-header">
          <span class="section-eyebrow">Diagnóstico Escolar Real</span>
          <h2>Pesquisa de Campo: 10 Indicadores Levantados</h2>
          <p>Dados coletados anonimamente com <strong>8 estudantes participantes</strong> das aulas práticas e oficinas.</p>
        </div>

        <div class="charts-grid">
          <div class="chart-card">
            <div class="chart-card-header">
              <span class="indicator-badge">Indicador 01</span>
              <h3>Materiais que mais sobram nas aulas práticas</h3>
              <p>Questão de múltipla escolha (n = 8 estudantes)</p>
            </div>
            <div class="chart-wrapper"><canvas id="chartSobras"></canvas></div>
          </div>

          <div class="chart-card">
            <div class="chart-card-header">
              <span class="indicator-badge">Indicador 02</span>
              <h3>Destino atual dado às sobras na escola</h3>
              <p>O que acontece após o término das atividades</p>
            </div>
            <div class="chart-wrapper"><canvas id="chartDestino"></canvas></div>
          </div>

          <div class="chart-card">
            <div class="chart-card-header">
              <span class="indicator-badge">Indicador 06</span>
              <h3>Maior dificuldade de destinação</h3>
              <p>Fios e cabos lideram a insegurança de descarte</p>
            </div>
            <div class="chart-wrapper"><canvas id="chartDificuldade"></canvas></div>
          </div>

          <div class="chart-card">
            <div class="chart-card-header">
              <span class="indicator-badge">Indicador 09</span>
              <h3>Preferência de navegação no site (UX)</h3>
              <p>Base estrutural da interface Master-Detail</p>
            </div>
            <div class="chart-wrapper"><canvas id="chartNavegacao"></canvas></div>
          </div>
        </div>

        <div class="indicators-grid">
          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">01</span><h4>Materiais que mais sobram nas aulas</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Plástico e embalagens (7 resp.)</span><strong>87,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 87.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Papel e papelão (2 resp.)</span><strong>25,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-blue" style="width: 25%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Não sei informar (1 resp.)</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-gray" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">02</span><h4>Destino atual das sobras</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Guardados p/ outras atividades</span><strong>75,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 75%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Reaproveitados na própria aula</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-amber" style="width: 12.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Separados para reciclagem</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-blue" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card highlight-card">
            <div class="ind-top"><span class="ind-num">03</span><h4>Potencial de reaproveitamento</h4></div>
            <p class="ind-big-stat">100%</p>
            <p class="ind-desc">Concordam unanimemente que muitos materiais descartados na escola poderiam ser reutilizados.</p>
            <div class="progress-track"><div class="progress-fill fill-green" style="width: 100%"></div></div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">04</span><h4>Conhecimento dos pontos de coleta</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Conhecem alguns locais</span><strong>75,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-amber" style="width: 75%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Conhecem todos os locais</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 12.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Não conhecem nenhum</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-red" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">05</span><h4>Capacidade de separação básica</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Sabem separar recicláveis de comum</span><strong>87,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 87.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Ainda têm dúvidas na separação</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-amber" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">06</span><h4>Maior dificuldade de destinação</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Fios e cabos (maior gargalo)</span><strong>75,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-red" style="width: 75%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Dizem saber separar todos</span><strong>25,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 25%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">07</span><h4>Histórico pessoal de reutilização</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Já reutilizaram 1 ou 2 vezes</span><strong>50,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-blue" style="width: 50%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Reutilizaram várias vezes</span><strong>37,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 37.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Não se lembram</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-gray" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">08</span><h4>Adesão ao site de consulta</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Usariam ao ter dúvidas</span><strong>62,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 62.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Responderam "Talvez"</span><strong>37,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-amber" style="width: 37.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Rejeição ("Não usariam")</span><strong>0,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-red" style="width: 0%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">09</span><h4>Preferência de navegação (UX)</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Pesquisar pelo nome do material</span><strong>50,0%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-green" style="width: 50%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Consultar por categorias</span><strong>37,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-blue" style="width: 37.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Visualizando imagens</span><strong>12,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-amber" style="width: 12.5%"></div></div>
            </div>
          </div>

          <div class="indicator-card">
            <div class="ind-top"><span class="ind-num">10</span><h4>Barreira do desconhecimento</h4></div>
            <div class="progress-group">
              <div class="progress-label"><span>Deixaram de reaproveitar por não saber como</span><strong>62,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-red" style="width: 62.5%"></div></div>
            </div>
            <div class="progress-group">
              <div class="progress-label"><span>Não se lembram</span><strong>37,5%</strong></div>
              <div class="progress-track"><div class="progress-fill fill-gray" style="width: 37.5%"></div></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= 5. OFICINA DE PLÁSTICOS (SEÇÃO ESCURA) ================= -->
    <section class="section section-dark" id="oficina-plasticos">
      <div class="container">
        <div class="section-header section-header-dark">
          <span class="section-eyebrow eyebrow-amber">Estudo de Caso Técnico</span>
          <h2>Na Prática: Reaproveitamento Industrial de Plásticos</h2>
          <p>
            Como os polímeros representam <strong>87,5% das sobras</strong> nas atividades práticas, a oficina de plásticos da escola aplica processos reais de manufatura circular para reintegrar resíduos limpos à produção.
          </p>
        </div>

        <div class="workshop-grid">
          <article class="workshop-card">
            <div class="workshop-icon-box">
              <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="10" y="10" width="44" height="44" rx="12" fill="#1B7A43" fill-opacity="0.25"/>
                <path d="M22 20H42L38 32H26L22 20Z" stroke="#34D399" stroke-width="2.5" stroke-linejoin="round"/>
                <path d="M26 32V42L32 46L38 42V32" stroke="#F59E0B" stroke-width="2.5" stroke-linejoin="round"/>
                <circle cx="32" cy="26" r="2" fill="#34D399"/>
              </svg>
            </div>
            <span class="workshop-step">Ciclo 01 • Granulação &amp; Moldagem</span>
            <h3>Moagem e Injeção</h3>
            <p>
              Sobras de moldes plásticos, rebarbas e canais de alimentação (galhos) limpos são triturados em moinho, reaquecidos e retornam à <strong>máquina injetora</strong>, permitindo também pigmentar os polímeros para fabricar novas peças técnicas.
            </p>
            <ul class="workshop-tags">
              <li>Zero desperdício de galhos</li>
              <li>Pigmentação controlada</li>
            </ul>
          </article>

          <article class="workshop-card">
            <div class="workshop-icon-box">
              <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="10" y="10" width="44" height="44" rx="12" fill="#F59E0B" fill-opacity="0.2"/>
                <rect x="16" y="26" width="24" height="12" rx="3" stroke="#F59E0B" stroke-width="2.5"/>
                <path d="M40 29H50V35H40" stroke="#34D399" stroke-width="2.5"/>
                <path d="M21 26V38M27 26V38M33 26V38" stroke="#F59E0B" stroke-width="2"/>
              </svg>
            </div>
            <span class="workshop-step">Ciclo 02 • Fluxo Ininterrupto</span>
            <h3>Extrusora Contínua</h3>
            <p>
              Processo contínuo em que o material triturado alimenta a máquina sem interrupção através de uma rosca aquecida para produzir <strong>novos perfis, tubos ou filamentos</strong> para impressão 3D e prototipagem.
            </p>
            <ul class="workshop-tags">
              <li>Produção contínua</li>
              <li>Perfis, tubos e filamentos</li>
            </ul>
          </article>

          <article class="workshop-card workshop-card-featured">
            <div class="workshop-icon-box">
              <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect x="10" y="10" width="44" height="44" rx="12" fill="#34D399" fill-opacity="0.2"/>
                <rect x="16" y="18" width="32" height="10" rx="2" fill="#34D399" fill-opacity="0.35" stroke="#34D399" stroke-width="2"/>
                <rect x="16" y="34" width="32" height="12" rx="2" fill="#F59E0B" fill-opacity="0.35" stroke="#F59E0B" stroke-width="2"/>
                <circle cx="24" cy="40" r="1.5" fill="#F8FAFC"/>
                <circle cx="32" cy="39" r="1.5" fill="#F8FAFC"/>
                <circle cx="40" cy="41" r="1.5" fill="#F8FAFC"/>
              </svg>
            </div>
            <span class="workshop-step">Inovação Sustentável • Novo Material</span>
            <h3>Compósito Plástico + Tecido</h3>
            <p>
              União de plástico reciclado com retalhos de tecidos descartados, gerando um material estrutural de <strong>alta resistência à água (impermeável)</strong> com acabamento visual semelhante à <strong>pedra de granito</strong>.
            </p>
            <ul class="workshop-tags">
              <li>100% Impermeável</li>
              <li>Estética de granito</li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <!-- ================= 6. JOGOS EDUCATIVOS INTERATIVOS ================= -->
    <section class="section" id="jogos-educativos">
      <div class="container">
        <div class="section-header">
          <span class="section-eyebrow">Aprendizagem Ativa</span>
          <h2>Jogos Educativos EcoHelper</h2>
          <p>Pratique o descarte correto, os ecopontos especiais e os processos da oficina escolar com dois desafios interativos.</p>
        </div>

        <div class="games-tabs" role="tablist">
          <button class="game-tab-btn active" data-target="gameQuizPanel" role="tab" aria-selected="true">
            ⚡ Desafio da Reciclagem (Quiz Cronometrado)
          </button>
          <button class="game-tab-btn" data-target="gameMemoryPanel" role="tab" aria-selected="false">
            🧠 Jogo da Memória EcoHelper (6 Pares)
          </button>
        </div>

        <!-- JOGO 2: DESAFIO DA RECICLAGEM -->
        <div class="game-panel active" id="gameQuizPanel" role="tabpanel">
          <div class="quiz-screen" id="quizStartScreen">
            <div class="quiz-intro-box">
              <span class="quiz-badge">10 Perguntas Aleatórias • 10s por Questão</span>
              <h3>Desafio da Reciclagem</h3>
              <p>
                Responda 10 perguntas sorteadas sem repetição dentre 14 materiais, alternando entre <strong>onde descartar</strong> (incluindo ecopontos especiais para pilhas, óleo e pneus) e <strong>como reciclar</strong>.
              </p>
              <div class="scoring-legend">
                <span><strong>≤ 2s:</strong> 100 pts</span>
                <span><strong>3–4s:</strong> 80 pts</span>
                <span><strong>5–6s:</strong> 60 pts</span>
                <span><strong>7–8s:</strong> 40 pts</span>
                <span><strong>9–10s:</strong> 20 pts</span>
              </div>
              <button class="btn btn-primary btn-lg" id="startQuizBtn">Jogar agora</button>
            </div>
          </div>

          <div class="quiz-screen hidden" id="quizPlayScreen">
            <div class="quiz-hud">
              <div class="hud-item">
                <span class="hud-label">Questão</span>
                <strong id="quizProgressText">1 / 10</strong>
              </div>
              <div class="hud-timer-box">
                <div class="timer-top">
                  <span>Tempo restante</span>
                  <strong id="quizTimerText">10s</strong>
                </div>
                <div class="timer-bar-track">
                  <div class="timer-bar-fill" id="quizTimerBar"></div>
                </div>
              </div>
              <div class="hud-item">
                <span class="hud-label">Pontuação</span>
                <strong id="quizScoreText">0 pts</strong>
              </div>
            </div>

            <div class="quiz-question-card">
              <div class="quiz-visual-column">
                <div class="quiz-svg-frame" id="quizMaterialImage"></div>
                <span class="quiz-material-label" id="quizMaterialName">Material</span>
              </div>

              <div class="quiz-content-column">
                <span class="quiz-type-tag" id="quizQuestionType">Onde descartar?</span>
                <h4 class="quiz-question-title" id="quizQuestionTitle">Pergunta</h4>
                <div class="quiz-options" id="quizOptionsContainer"></div>

                <div class="quiz-feedback hidden" id="quizFeedbackBox" role="status">
                  <p id="quizFeedbackText"></p>
                  <button class="btn btn-primary" id="nextQuestionBtn">Próxima pergunta</button>
                </div>
              </div>
            </div>
          </div>

          <div class="quiz-screen hidden" id="quizEndScreen">
            <div class="quiz-result-box">
              <span class="quiz-badge">Partida Concluída</span>
              <h3>Resultado do Desafio</h3>
              <div class="final-score-circle">
                <strong id="finalTotalScore">0</strong>
                <span>pontos totais</span>
              </div>

              <div class="result-stats-grid">
                <div class="res-stat res-hit"><strong id="finalHits">0</strong><span>Acertos</span></div>
                <div class="res-stat res-miss"><strong id="finalMisses">0</strong><span>Erros</span></div>
                <div class="res-stat res-timeout"><strong id="finalUnanswered">0</strong><span>Não respondidas</span></div>
                <div class="res-stat res-pct"><strong id="finalAccuracy">0%</strong><span>Aproveitamento</span></div>
              </div>

              <p class="result-message" id="finalEncouragementMsg"></p>
              <button class="btn btn-primary btn-lg" id="restartQuizBtn">Jogar novamente</button>
            </div>
          </div>
        </div>

        <!-- JOGO 1: JOGO DA MEMÓRIA ECOHELPER -->
        <div class="game-panel hidden" id="gameMemoryPanel" role="tabpanel">
          <div class="memory-header">
            <div>
              <h3>Jogo da Memória EcoHelper</h3>
              <p>Associe cada material ou processo da oficina escolar ao seu destino ou aplicação correta (6 pares).</p>
            </div>
            <div class="memory-controls">
              <div class="memory-stat"><span>Jogadas:</span> <strong id="memoryMoves">0</strong></div>
              <div class="memory-stat"><span>Pares:</span> <strong id="memoryPairs">0 / 6</strong></div>
              <button class="btn btn-secondary btn-sm" id="restartMemoryBtn">Reiniciar Tabuleiro</button>
            </div>
          </div>

          <div class="memory-win-banner hidden" id="memoryWinBanner">
            Parabéns! Você conectou todos os 6 pares de materiais e processos da oficina em <strong id="memoryWinMoves">0</strong> jogadas.
          </div>

          <div class="memory-board" id="memoryBoard"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- ================= FOOTER ================= -->
  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <a href="#topo" class="brand footer-brand">
          <span aria-hidden="true">♻️</span>
          <span class="brand-name">EcoHelper</span>
        </a>
        <p class="footer-desc">
          Guia Inteligente de Reciclagem e Reaproveitamento Escolar. Baseado em levantamento de campo anônimo e boas práticas de manufatura circular.
        </p>
      </div>
      <div class="footer-links">
        <h4>Navegação</h4>
        <a href="#guia-materiais">Guia de Materiais</a>
        <a href="#cores-lixeiras">Lixeiras CONAMA nº 275</a>
        <a href="#pesquisa-campo">Pesquisa de Campo (10 Indicadores)</a>
        <a href="#oficina-plasticos">Oficina de Plásticos</a>
        <a href="#jogos-educativos">Jogos Educativos</a>
      </div>
    </div>
    <div class="container footer-bottom">
      <p>EcoHelper — Projeto Educacional de Sustentabilidade Escolar. Conteúdo 100% anônimo.</p>
    </div>
  </footer>

  <!-- ================= JAVASCRIPT EMBUTIDO ================= -->
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      initMobileNav();
      initMaterialsGuide();
      initResearchCharts();
      initGameTabs();
      initMemoryGame();
      initRecyclingQuiz();
    });

    function initMobileNav() {
      const toggle = document.getElementById('navToggle');
      const menu = document.getElementById('navMenu');
      if (!toggle || !menu) return;

      toggle.addEventListener('click', () => {
        const isOpen = menu.classList.toggle('open');
        toggle.setAttribute('aria-expanded', String(isOpen));
      });

      menu.querySelectorAll('a').forEach((link) => {
        link.addEventListener('click', () => {
          menu.classList.remove('open');
          toggle.setAttribute('aria-expanded', 'false');
        });
      });
    }

    const SVG_LIBRARY = {
      plastico: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FEE2E2"/>
          <rect x="48" y="18" width="24" height="10" rx="3" fill="#DC2626"/>
          <path d="M44 34C44 30 48 28 52 28H68C72 28 76 30 76 34L80 48V92C80 97.5 75.5 102 70 102H50C44.5 102 40 97.5 40 92V48L44 34Z" fill="#EF4444" fill-opacity="0.2" stroke="#DC2626" stroke-width="3.5"/>
          <rect x="42" y="56" width="36" height="18" rx="3" fill="#DC2626" fill-opacity="0.25"/>
          <path d="M48 84H72" stroke="#DC2626" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      papel: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#DBEAFE"/>
          <path d="M26 46L60 30L94 46V82L60 98L26 82V46Z" fill="#3B82F6" fill-opacity="0.2" stroke="#2563EB" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M26 46L60 62L94 46" stroke="#2563EB" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M60 62V98" stroke="#2563EB" stroke-width="3.5"/>
        </svg>`,
      eletronicos: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FFEDD5"/>
          <path d="M32 82C32 54 54 66 54 42C54 30 68 30 68 44C68 68 88 54 88 80" stroke="#EA580C" stroke-width="5" stroke-linecap="round"/>
          <rect x="26" y="78" width="12" height="16" rx="2" fill="#9A3412"/>
          <rect x="82" y="76" width="12" height="16" rx="2" fill="#9A3412"/>
          <path d="M30 94V102M34 94V102M86 92V100M90 92V100" stroke="#F59E0B" stroke-width="2.5" stroke-linecap="round"/>
        </svg>`,
      metais: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FEF9C3"/>
          <rect x="38" y="26" width="44" height="68" rx="8" fill="#EAB308" fill-opacity="0.25" stroke="#CA8A04" stroke-width="3.5"/>
          <ellipse cx="60" cy="26" rx="22" ry="6" fill="#FACC15" stroke="#CA8A04" stroke-width="3"/>
          <path d="M38 46H82M38 74H82" stroke="#CA8A04" stroke-width="2.5"/>
          <circle cx="60" cy="60" r="8" stroke="#CA8A04" stroke-width="2.5"/>
        </svg>`,
      vidros: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#DCFCE7"/>
          <rect x="44" y="22" width="32" height="10" rx="3" fill="#16A34A"/>
          <rect x="36" y="34" width="48" height="62" rx="10" fill="#22C55E" fill-opacity="0.22" stroke="#16A34A" stroke-width="3.5"/>
          <path d="M46 46V82" stroke="#15803D" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      texteis: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#E0E7FF"/>
          <path d="M30 34H82L90 54L78 88H30V34Z" fill="#6366F1" fill-opacity="0.2" stroke="#4F46E5" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M38 44H74M38 56H78M38 68H70" stroke="#4F46E5" stroke-width="2.5" stroke-dasharray="5 4"/>
        </svg>`,
      contaminados: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#F1F5F9"/>
          <path d="M60 24L94 86H26L60 24Z" fill="#F59E0B" fill-opacity="0.25" stroke="#DC2626" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M60 48V66" stroke="#DC2626" stroke-width="4" stroke-linecap="round"/>
          <circle cx="60" cy="76" r="3" fill="#DC2626"/>
        </svg>`,
      banana: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FEF3C7"/>
          <path d="M34 82C54 88 84 70 88 34C76 52 54 64 34 82Z" fill="#FACC15" stroke="#CA8A04" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M34 82C46 66 56 46 60 30" stroke="#A16207" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      pilha: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FFEDD5"/>
          <rect x="50" y="20" width="20" height="8" rx="2" fill="#EA580C"/>
          <rect x="40" y="28" width="40" height="68" rx="6" fill="#FB923C" fill-opacity="0.25" stroke="#EA580C" stroke-width="3.5"/>
          <path d="M60 42V54M54 48H66" stroke="#EA580C" stroke-width="3" stroke-linecap="round"/>
          <path d="M54 78H66" stroke="#EA580C" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      oleo: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FEF9C3"/>
          <path d="M60 24C60 24 36 54 36 72C36 85.25 46.75 96 60 96C73.25 96 84 85.25 84 72C84 54 60 24 60 24Z" fill="#F59E0B" fill-opacity="0.35" stroke="#D97706" stroke-width="3.5"/>
          <path d="M48 72C48 78.6 53.4 84 60 84" stroke="#B45309" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      caixaLeite: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#E0F2FE"/>
          <path d="M42 34L60 22L78 34V94H42V34Z" fill="#38BDF8" fill-opacity="0.22" stroke="#0284C7" stroke-width="3.5" stroke-linejoin="round"/>
          <path d="M42 34H78" stroke="#0284C7" stroke-width="3"/>
          <rect x="50" y="52" width="20" height="22" rx="3" fill="#0284C7" fill-opacity="0.25"/>
        </svg>`,
      sacola: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#FEE2E2"/>
          <path d="M44 42V32C44 26 48 24 52 24H68C72 24 76 26 76 32V42" stroke="#DC2626" stroke-width="3.5"/>
          <path d="M34 42H86L90 94H30L34 42Z" fill="#EF4444" fill-opacity="0.22" stroke="#DC2626" stroke-width="3.5" stroke-linejoin="round"/>
        </svg>`,
      jornal: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#DBEAFE"/>
          <rect x="28" y="28" width="64" height="64" rx="6" fill="#FFFFFF" stroke="#2563EB" stroke-width="3.5"/>
          <rect x="38" y="38" width="44" height="12" rx="2" fill="#2563EB"/>
          <path d="M38 60H82M38 70H82M38 80H66" stroke="#64748B" stroke-width="3" stroke-linecap="round"/>
        </svg>`,
      pneu: `
        <svg viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="8" y="8" width="104" height="104" rx="20" fill="#E2E8F0"/>
          <circle cx="60" cy="60" r="34" fill="#1E293B" stroke="#0F172A" stroke-width="4"/>
          <circle cx="60" cy="60" r="16" fill="#CBD5E1" stroke="#475569" stroke-width="3"/>
          <circle cx="60" cy="60" r="5" fill="#0F172A"/>
        </svg>`
    };

    const MATERIALS_DATA = [
      {
        id: 'plasticos-polimeros',
        name: 'Plásticos e Polímeros',
        subtitle: 'Garrafas PET, potes, embalagens e sobras de moldes',
        category: 'plasticos',
        keywords: 'pet garrafa pote embalagem molde rebarba galho polimero oficina injetora',
        binName: 'Lixeira Vermelha (ou Oficina de Plásticos)',
        binColor: '#dc2626',
        alertBadge: '87,5% das sobras escolares',
        svgKey: 'plastico',
        description: 'Polímeros termoplásticos provenientes de embalagens de consumo e sobras limpas das aulas práticas de moldagem (galhos e rebarbas).',
        howToPrepare: 'Esvaziar e enxaguar embalagens; remover rótulos quando possível; amassar garrafas PET. Sobras limpas de moldes devem ser separadas por polímero sem poeira ou óleo.',
        whereToDispose: 'Descartar na lixeira Vermelha ou, se forem sobras limpas de oficina, encaminhar para moagem, injeção ou extrusão na escola.',
        reutilization: [
          'Moagem e reprocessamento na injetora ou extrusora da oficina escolar.',
          'Confecção de organizadores de bancada, vasos e suportes.',
          'Produção de filamentos e novas peças injetadas pigmentadas.'
        ]
      },
      {
        id: 'papel-papelao',
        name: 'Papel e Papelão',
        subtitle: 'Caixas, folhas de rascunho, jornais e moldes',
        category: 'papel',
        keywords: 'caixa folha rascunho jornal molde caderno papelao',
        binName: 'Lixeira Azul (Papel / Papelão)',
        binColor: '#2563eb',
        alertBadge: '25% das sobras nas aulas',
        svgKey: 'papel',
        description: 'Fibras celulósicas secas utilizadas em embalagens, protótipos de modelagem, moldes planos e atividades escritas.',
        howToPrepare: 'Manter secos e limpos; desmontar caixas; nunca misturar papéis engordurados, molhados ou sanitários.',
        whereToDispose: 'Descartar na lixeira Azul da coleta seletiva.',
        reutilization: [
          'Blocos de anotações com folhas usadas de um lado.',
          'Protótipos de modelagem estrutural.',
          'Papel machê e reciclagem artesanal.'
        ]
      },
      {
        id: 'fios-eletronicos',
        name: 'Fios, Cabos e Eletrônicos',
        subtitle: 'Aparas de cobre, cabos, jumpers e conectores',
        category: 'eletronicos',
        keywords: 'fio cabo cobre conector jumper eletronico placa solda',
        binName: 'Ponto de E-lixo / Lixeira Laranja (Especiais)',
        binColor: '#ea580c',
        alertBadge: 'Maior dificuldade para 75% dos alunos',
        svgKey: 'eletronicos',
        description: 'Condutores metálicos encapados, aparas de cobre, cabos danificados e conectores gerados em bancadas de elétrica e eletrônica.',
        howToPrepare: 'Nunca jogar no lixo comum. Enrolar cabos maiores e separar aparas limpas.',
        whereToDispose: 'Entregar em pontos de coleta de lixo eletrônico (E-lixo) / lixeira Laranja (resíduos especiais) para recuperação do cobre e isolamento.',
        reutilization: [
          'Jumpers de prototipagem em protoboard.',
          'Uso em bancadas de eletrônica e treinamento de soldagem.',
          'Recuperação industrial do cobre e do isolamento polimérico.'
        ]
      },
      {
        id: 'metais',
        name: 'Metais',
        subtitle: 'Latas de alumínio, aço, tampas, arames e limalhas limpas',
        category: 'metais',
        keywords: 'lata aluminio aco tampa arame limalha parafuso ferragem',
        binName: 'Lixeira Amarela (Metal)',
        binColor: '#ca8a04',
        alertBadge: '100% reciclável',
        svgKey: 'metais',
        description: 'Ligas ferrosas e não ferrosas limpas oriundas de embalagens metálicas e sobras mecânicas sem contaminação pesada.',
        howToPrepare: 'Limpar resíduos internos, amassar latas com segurança e evitar graxa pesada.',
        whereToDispose: 'Descartar na lixeira Amarela da coleta seletiva.',
        reutilization: [
          'Suportes mecânicos leves e abraçadeiras.',
          'Projetos de robótica educacional.',
          'Fundição didática.'
        ]
      },
      {
        id: 'vidros',
        name: 'Vidros',
        subtitle: 'Frascos, garrafas e potes',
        category: 'vidros',
        keywords: 'frasco garrafa pote vidro caco',
        binName: 'Lixeira Verde (Vidro)',
        binColor: '#16a34a',
        alertBadge: 'Cuidado com cacos e espelhos',
        svgKey: 'vidros',
        description: 'Recipientes vítreos transparentes ou âmbar utilizados para armazenamento de líquidos e insumos.',
        howToPrepare: 'Lavar internamente; se quebrados, embalar em papelão grosso ou garrafa PET cortada para segurança; não misturar espelhos, cerâmica ou lâmpadas.',
        whereToDispose: 'Descartar na lixeira Verde da coleta seletiva.',
        reutilization: [
          'Potes para guardar parafusos, porcas, pigmentos e insumos de oficina.'
        ]
      },
      {
        id: 'retalhos-texteis',
        name: 'Retalhos de Tecido e Sobras Têxteis',
        subtitle: 'Aparas de algodão, poliéster e tecidos de oficina',
        category: 'texteis-contaminados',
        keywords: 'retalho tecido pano algodao poliester composito granito',
        binName: 'Coleta Têxtil / Oficina de Compósitos',
        binColor: '#4f46e5',
        alertBadge: 'Insumo para compósito impermeável',
        svgKey: 'texteis',
        description: 'Sobras limpas de tecidos diversos geradas em atividades de corte, estofaria ou prototipagem.',
        howToPrepare: 'Manter secos e sem produtos químicos, graxas ou óleos.',
        whereToDispose: 'Doar para artesanato/estofaria ou reservar para a oficina de plásticos da escola.',
        reutilization: [
          'Combinar com plástico reciclado na oficina para prensagem de compósitos impermeáveis com visual tipo pedra de granito.',
          'Doação para artesanato e estofaria.'
        ]
      },
      {
        id: 'materiais-contaminados',
        name: 'Materiais Contaminados e Rejeitos',
        subtitle: 'Estopas com graxa, óleo, solventes ou papéis engordurados',
        category: 'texteis-contaminados',
        keywords: 'estopa graxa oleo solvente papel engordurado contaminado rejeito perigoso',
        binName: 'Lixeira Laranja (Perigosos) ou Cinza (Rejeitos)',
        binColor: '#475569',
        alertBadge: 'Não reciclável no fluxo comum',
        svgKey: 'contaminados',
        description: 'Materiais que perderam a reciclabilidade por contato com agentes químicos, lubrificantes ou gordura.',
        howToPrepare: 'Segregar imediatamente dos materiais limpos para não contaminar lotes recicláveis.',
        whereToDispose: 'Resíduos com solventes/químicos vão para coleta de perigosos (Laranja); rejeitos comuns não recicláveis vão para a lixeira Cinza.',
        reutilization: [
          'Não são recicláveis no fluxo comum.',
          'A separação correta protege o reaproveitamento dos materiais limpos.'
        ]
      }
    ];

    function initMaterialsGuide() {
      const listEl = document.getElementById('materialList');
      const detailEl = document.getElementById('materialDetailPanel');
      const searchInput = document.getElementById('materialSearchInput');
      const filterBtns = document.querySelectorAll('#categoryFilters .filter-btn');
      const countText = document.getElementById('materialCountText');
      if (!listEl || !detailEl) return;

      let activeCategory = 'todos';
      let searchQuery = '';
      let selectedId = MATERIALS_DATA[0].id;

      function getFilteredMaterials() {
        return MATERIALS_DATA.filter((item) => {
          const matchesCategory = activeCategory === 'todos' || item.category === activeCategory;
          const q = searchQuery.trim().toLowerCase();
          const matchesSearch =
            !q ||
            item.name.toLowerCase().includes(q) ||
            item.subtitle.toLowerCase().includes(q) ||
            item.keywords.toLowerCase().includes(q);
          return matchesCategory && matchesSearch;
        });
      }

      function renderDetail(material) {
        if (!material) {
          detailEl.innerHTML = `<div class="detail-title"><h3>Nenhum material encontrado</h3><p>Tente outro termo ou limpe os filtros.</p></div>`;
          return;
        }
        const svgMarkup = SVG_LIBRARY[material.svgKey] || SVG_LIBRARY.plastico;
        const reuseItems = material.reutilization.map((tip) => `<li>${tip}</li>`).join('');

        detailEl.innerHTML = `
          <div class="detail-header">
            <div class="detail-svg-box">${svgMarkup}</div>
            <div class="detail-title">
              <div class="detail-badges">
                <span class="bin-pill" style="background-color: ${material.binColor}">${material.binName}</span>
                <span class="alert-pill">${material.alertBadge}</span>
              </div>
              <h3>${material.name}</h3>
              <p>${material.description}</p>
            </div>
          </div>
          <div class="detail-blocks">
            <div class="detail-block">
              <h4>1. Como Preparar e Descartar</h4>
              <p>${material.howToPrepare}</p>
            </div>
            <div class="detail-block">
              <h4>2. Onde Descartar</h4>
              <p>${material.whereToDispose}</p>
            </div>
            <div class="detail-block detail-block-full">
              <h4>3. Formas Gerais e Práticas de Reutilização / Reciclagem</h4>
              <ul>${reuseItems}</ul>
            </div>
          </div>
        `;
      }

      function renderList() {
        const filtered = getFilteredMaterials();
        countText.textContent = `Exibindo ${filtered.length} de ${MATERIALS_DATA.length} grupos`;

        if (filtered.length === 0) {
          listEl.innerHTML = '';
          renderDetail(null);
          return;
        }
        if (!filtered.some((m) => m.id === selectedId)) {
          selectedId = filtered[0].id;
        }

        listEl.innerHTML = filtered
          .map((item) => {
            const isSelected = item.id === selectedId;
            return `
              <button type="button" class="material-item ${isSelected ? 'active' : ''}" data-id="${item.id}" role="option" aria-selected="${isSelected}">
                <div class="material-thumb">${SVG_LIBRARY[item.svgKey] || SVG_LIBRARY.plastico}</div>
                <div class="material-item-info">
                  <strong>${item.name}</strong>
                  <span>${item.subtitle}</span>
                </div>
              </button>`;
          })
          .join('');

        listEl.querySelectorAll('.material-item').forEach((btn) => {
          btn.addEventListener('click', () => {
            selectedId = btn.dataset.id;
            renderList();
          });
        });

        renderDetail(filtered.find((m) => m.id === selectedId));
      }

      searchInput.addEventListener('input', (e) => {
        searchQuery = e.target.value;
        renderList();
      });

      filterBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          filterBtns.forEach((b) => b.classList.remove('active'));
          btn.classList.add('active');
          activeCategory = btn.dataset.category;
          renderList();
        });
      });

      renderList();
    }

    function initResearchCharts() {
      if (typeof Chart === 'undefined') return;
      Chart.defaults.font.family = "'Inter', sans-serif";
      Chart.defaults.color = '#475569';

      const c1 = document.getElementById('chartSobras');
      if (c1) {
        new Chart(c1, {
          type: 'bar',
          data: {
            labels: ['Plástico e embalagens', 'Papel / Papelão', 'Não sei informar'],
            datasets: [{ data: [87.5, 25.0, 12.5], backgroundColor: ['#1b7a43', '#2563eb', '#94a3b8'], borderRadius: 6 }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: { y: { beginAtZero: true, max: 100, ticks: { callback: (v) => v + '%' } } }
          }
        });
      }

      const c2 = document.getElementById('chartDestino');
      if (c2) {
        new Chart(c2, {
          type: 'doughnut',
          data: {
            labels: ['Guardados p/ outras atividades (75%)', 'Reaproveitados na aula (12,5%)', 'Separados p/ reciclagem (12,5%)'],
            datasets: [{ data: [75, 12.5, 12.5], backgroundColor: ['#1b7a43', '#f59e0b', '#2563eb'] }]
          },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom' } } }
        });
      }

      const c3 = document.getElementById('chartDificuldade');
      if (c3) {
        new Chart(c3, {
          type: 'pie',
          data: {
            labels: ['Fios e cabos (75%)', 'Sabem separar todos (25%)'],
            datasets: [{ data: [75, 25], backgroundColor: ['#dc2626', '#1b7a43'] }]
          },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom' } } }
        });
      }

      const c4 = document.getElementById('chartNavegacao');
      if (c4) {
        new Chart(c4, {
          type: 'bar',
          data: {
            labels: ['Pesquisar por nome', 'Consultar por categorias', 'Visualizando imagens'],
            datasets: [{ data: [50.0, 37.5, 12.5], backgroundColor: ['#135930', '#1b7a43', '#f59e0b'], borderRadius: 6 }]
          },
          options: {
            indexAxis: 'y',
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: { x: { beginAtZero: true, max: 100, ticks: { callback: (v) => v + '%' } } }
          }
        });
      }
    }

    function initGameTabs() {
      const tabBtns = document.querySelectorAll('.game-tab-btn');
      const panels = document.querySelectorAll('.game-panel');

      tabBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          tabBtns.forEach((b) => {
            b.classList.remove('active');
            b.setAttribute('aria-selected', 'false');
          });
          panels.forEach((p) => p.classList.add('hidden'));

          btn.classList.add('active');
          btn.setAttribute('aria-selected', 'true');
          const target = document.getElementById(btn.dataset.target);
          if (target) target.classList.remove('hidden');
        });
      });
    }

    function initMemoryGame() {
      const boardEl = document.getElementById('memoryBoard');
      const movesEl = document.getElementById('memoryMoves');
      const pairsEl = document.getElementById('memoryPairs');
      const winBanner = document.getElementById('memoryWinBanner');
      const winMovesEl = document.getElementById('memoryWinMoves');
      const restartBtn = document.getElementById('restartMemoryBtn');
      if (!boardEl) return;

      const PAIRS = [
        { pairId: 1, item: 'Fios e Cabos', match: 'Ponto de E-lixo / Lixeira Laranja' },
        { pairId: 2, item: 'Sobras de Moldes', match: 'Moagem e Injeção na Oficina' },
        { pairId: 3, item: 'Compósito Plástico + Tecido', match: 'Chapa impermeável visual granito' },
        { pairId: 4, item: 'Papelão Limpo', match: 'Desmontar e pôr na Lixeira Azul' },
        { pairId: 5, item: 'Lixeira Vermelha', match: 'Garrafas PET e potes enxaguados' },
        { pairId: 6, item: 'Lixeira Verde', match: 'Frascos e garrafas de vidro' }
      ];

      let flippedCards = [];
      let lockBoard = false;
      let moves = 0;
      let matchedPairs = 0;

      function shuffle(arr) {
        const copy = [...arr];
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [copy[i], copy[j]] = [copy[j], copy[i]];
        }
        return copy;
      }

      function renderBoard() {
        moves = 0;
        matchedPairs = 0;
        flippedCards = [];
        lockBoard = false;
        movesEl.textContent = '0';
        pairsEl.textContent = '0 / 6';
        winBanner.classList.add('hidden');

        const deck = [];
        PAIRS.forEach((p) => {
          deck.push({ pairId: p.pairId, role: 'Material / Processo', text: p.item });
          deck.push({ pairId: p.pairId, role: 'Destino / Aplicação', text: p.match });
        });

        boardEl.innerHTML = shuffle(deck)
          .map(
            (card, i) => `
            <button type="button" class="memory-card" data-pair="${card.pairId}" aria-label="Carta ${i + 1}">
              <div class="memory-card-inner">
                <div class="memory-face memory-front">♻️<span>EcoHelper</span></div>
                <div class="memory-face memory-back"><span class="card-role">${card.role}</span><div>${card.text}</div></div>
              </div>
            </button>`
          )
          .join('');

        boardEl.querySelectorAll('.memory-card').forEach((cardEl) => {
          cardEl.addEventListener('click', () => {
            if (lockBoard || cardEl.classList.contains('flipped') || cardEl.classList.contains('matched')) return;
            cardEl.classList.add('flipped');
            flippedCards.push(cardEl);

            if (flippedCards.length === 2) {
              moves += 1;
              movesEl.textContent = String(moves);
              const [a, b] = flippedCards;
              if (a.dataset.pair === b.dataset.pair) {
                a.classList.add('matched');
                b.classList.add('matched');
                flippedCards = [];
                matchedPairs += 1;
                pairsEl.textContent = `${matchedPairs} / 6`;
                if (matchedPairs === 6) {
                  winMovesEl.textContent = String(moves);
                  winBanner.classList.remove('hidden');
                }
              } else {
                lockBoard = true;
                setTimeout(() => {
                  a.classList.remove('flipped');
                  b.classList.remove('flipped');
                  flippedCards = [];
                  lockBoard = false;
                }, 850);
              }
            }
          });
        });
      }

      restartBtn.addEventListener('click', renderBoard);
      renderBoard();
    }

    function initRecyclingQuiz() {
      const startScreen = document.getElementById('quizStartScreen');
      const playScreen = document.getElementById('quizPlayScreen');
      const endScreen = document.getElementById('quizEndScreen');
      const startBtn = document.getElementById('startQuizBtn');
      const restartBtn = document.getElementById('restartQuizBtn');
      const nextBtn = document.getElementById('nextQuestionBtn');
      if (!startBtn) return;

      const QUIZ_DB = [
        { name: 'Garrafa PET', svgKey: 'plastico', dQ: 'Onde descartar uma Garrafa PET limpa?', dO: ['Lixeira Vermelha (Plástico)', 'Lixeira Verde (Vidro)', 'Lixeira Azul (Papel)', 'Lixeira Marrom (Orgânico)'], dE: 'Garrafas PET pertencem à lixeira Vermelha.', rQ: 'Como a Garrafa PET pode ser reciclada?', rO: ['Moagem para filamentos, fibras têxteis ou peças injetadas', 'Compostagem no solo', 'Fundição metalúrgica', 'Queima comum'], rE: 'O PET triturado vira flocos usados em fibras têxteis e novas peças.' },
        { name: 'Lata de alumínio', svgKey: 'metais', dQ: 'Qual é a lixeira correta para a Lata de alumínio?', dO: ['Lixeira Amarela (Metal)', 'Lixeira Vermelha (Plástico)', 'Lixeira Cinza (Rejeitos)', 'Lixeira Azul (Papel)'], dE: 'Metais vão para a lixeira Amarela.', rQ: 'Como a Lata de alumínio é reaproveitada?', rO: ['Derretida para produzir novas latas infinitas vezes', 'Transformada em adubo orgânico', 'Misturada com papel machê', 'Prensada com solventes'], rE: 'O alumínio é 100% reciclável sem perda de qualidade.' },
        { name: 'Caixa de papelão', svgKey: 'papel', dQ: 'Onde descartar uma Caixa de papelão seca e limpa?', dO: ['Lixeira Azul (Papel / Papelão)', 'Lixeira Amarela (Metal)', 'Lixeira Verde (Vidro)', 'Lixeira Laranja (Perigosos)'], dE: 'Papel e papelão secos vão para a lixeira Azul.', rQ: 'Como a Caixa de papelão pode ser reaproveitada?', rO: ['Desfibramento para novas embalagens ou protótipos escolares', 'Injeção na extrusora de plásticos', 'Compostagem de gordura', 'Recuperação de cobre'], rE: 'As fibras celulósicas geram novas caixas ou servem para protótipos.' },
        { name: 'Garrafa de vidro', svgKey: 'vidros', dQ: 'Onde descartar uma Garrafa de vidro limpa?', dO: ['Lixeira Verde (Vidro)', 'Lixeira Azul (Papel)', 'Lixeira Vermelha (Plástico)', 'Lixeira Cinza (Rejeitos)'], dE: 'Vidros de embalagens vão para a lixeira Verde.', rQ: 'Como a Garrafa de vidro é reciclada?', rO: ['Triturada em cacos e fundida para novos frascos', 'Moída para filamento 3D', 'Decomposta em composteira', 'Dissolvida em água'], rE: 'O vidro é fundido novamente para fabricar novos recipientes.' },
        { name: 'Folha de papel', svgKey: 'papel', dQ: 'Onde descartar uma Folha de papel limpa?', dO: ['Lixeira Azul (Papel)', 'Lixeira Cinza (Rejeitos)', 'Lixeira Marrom (Orgânico)', 'Lixeira Amarela (Metal)'], dE: 'Folhas secas vão para a lixeira Azul.', rQ: 'Como reutilizar Folhas de papel na escola?', rO: ['Blocos de rascunho e papel reciclado artesanal', 'Derreter na injetora', 'Limpar graxa de motores', 'Descartar no ecoponto de pilhas'], rE: 'Folhas usadas de um lado viram blocos de anotações.' },
        { name: 'Casca de banana', svgKey: 'banana', dQ: 'Onde descartar a Casca de banana?', dO: ['Lixeira Marrom (Orgânico)', 'Lixeira Vermelha (Plástico)', 'Lixeira Azul (Papel)', 'Lixeira Verde (Vidro)'], dE: 'Restos de frutas vão para a lixeira Marrom.', rQ: 'Como a Casca de banana é reaproveitada?', rO: ['Compostagem para produção de adubo orgânico', 'Extrusão de perfis', 'Fundição metálica', 'Reciclagem eletrônica'], rE: 'A compostagem transforma resíduos orgânicos em húmus.' },
        { name: 'Pilha', svgKey: 'pilha', dQ: 'Onde descartar uma Pilha usada?', dO: ['Ponto de coleta específico (Ecoponto / Lixeira Laranja)', 'Lixeira Amarela (Metal comum)', 'Lixeira Cinza (Lixo comum)', 'Lixeira Marrom (Orgânico)'], dE: 'Pilhas exigem entrega em coletores específicos ou lixeira Laranja.', rQ: 'Como ocorre a reciclagem de Pilhas?', rO: ['Neutralização química e recuperação de zinco e manganês', 'Trituração com garrafas PET', 'Compostagem biológica', 'Uso sem tratamento'], rE: 'Processos químicos isolam substâncias tóxicas e recuperam metais.' },
        { name: 'Óleo de cozinha usado', svgKey: 'oleo', dQ: 'Onde descartar o Óleo de cozinha usado?', dO: ['Em garrafa PET entregue em ponto de coleta de óleo', 'Diretamente na pia', 'Na lixeira Marrom', 'Na lixeira Azul'], dE: 'Engarrafe o óleo frio e leve a um ponto de coleta.', rQ: 'Como o Óleo de cozinha usado é reciclado?', rO: ['Produção de sabão ecológico e biodiesel', 'Fabricação de papelão', 'Fundição de alumínio', 'Injeção plástica'], rE: 'O óleo filtrado é transformado em sabão ou biocombustível.' },
        { name: 'Caixa de leite', svgKey: 'caixaLeite', dQ: 'Onde descartar a Caixa de leite limpa?', dO: ['Lixeira Azul (Papel) ou Vermelha conforme coleta, sempre enxaguada', 'Lixeira Marrom (Orgânico)', 'Lixeira Verde (Vidro)', 'Lixeira Cinza sem lavar'], dE: 'Embalagens cartonadas limpas vão para a coleta seletiva.', rQ: 'Como a Caixa de leite é reciclada?', rO: ['Separação das fibras de papel e prensagem do plástico/alumínio em placas', 'Compostagem rápida', 'Derretimento como vidro', 'Isolante elétrico'], rE: 'Celulose e polietileno/alumínio são separados para novos produtos.' },
        { name: 'Sacola plástica', svgKey: 'sacola', dQ: 'Onde descartar uma Sacola plástica limpa?', dO: ['Lixeira Vermelha (Plástico)', 'Lixeira Verde (Vidro)', 'Lixeira Marrom (Orgânico)', 'Lixeira Amarela (Metal)'], dE: 'Filmes plásticos limpos vão para a lixeira Vermelha.', rQ: 'Como a Sacola plástica é reaproveitada?', rO: ['Extrusão para fabricar novos sacos e tubulações', 'Compostagem', 'Reciclagem de papelão', 'Fundição metálica'], rE: 'Plásticos flexíveis viram grânulos para conduítes e lonas.' },
        { name: 'Jornal', svgKey: 'jornal', dQ: 'Onde descartar um Jornal velho seco?', dO: ['Lixeira Azul (Papel)', 'Lixeira Vermelha (Plástico)', 'Lixeira Laranja (Perigosos)', 'Lixeira Amarela (Metal)'], dE: 'Jornais secos vão para a lixeira Azul.', rQ: 'Como o Jornal é reaproveitado?', rO: ['Polpa reciclada para papel imprensa e caixas de ovos', 'Injeção em moldes plásticos', 'Recuperação de metais', 'Produção de biodiesel'], rE: 'O jornal passa por destintamento para gerar novas bobinas.' },
        { name: 'Pote de vidro', svgKey: 'vidros', dQ: 'Onde descartar um Pote de vidro lavado?', dO: ['Lixeira Verde (Vidro)', 'Lixeira Azul (Papel)', 'Lixeira Cinza (Rejeitos)', 'Lixeira Amarela (Metal)'], dE: 'Potes de vidro vão para a lixeira Verde.', rQ: 'Como reutilizar um Pote de vidro na oficina?', rO: ['Guardar parafusos, porcas, pigmentos e insumos', 'Usar como martelo', 'Triturar com papelão', 'Derreter no fogão'], rE: 'Potes de vidro são excelentes organizadores transparentes.' },
        { name: 'Pneus usados', svgKey: 'pneu', dQ: 'Onde descartar Pneus usados?', dO: ['Ecopontos municipais ou pontos de logística reversa', 'Lixeira Vermelha', 'Lixeira Cinza', 'Lixeira Marrom'], dE: 'Pneus exigem logística reversa em ecopontos.', rQ: 'Como os Pneus usados são reciclados?', rO: ['Triturados para asfalto-borracha e pisos esportivos', 'Compostados com comida', 'Transformados em papel', 'Dissolvidos na pia'], rE: 'A borracha triturada compõe asfalto ecológico e pisos.' },
        { name: 'Embalagens de plástico', svgKey: 'plastico', dQ: 'Onde descartar Embalagens de plástico limpas?', dO: ['Lixeira Vermelha (Plástico)', 'Lixeira Verde (Vidro)', 'Lixeira Marrom (Orgânico)', 'Lixeira Azul (Papel)'], dE: 'Embalagens plásticas limpas vão para a lixeira Vermelha.', rQ: 'Como Embalagens plásticas podem ser combinadas na oficina?', rO: ['Prensadas com retalhos de tecido formando chapas impermeáveis tipo granito', 'Misturadas com pilhas', 'Usadas na composteira', 'Fundidas com alumínio'], rE: 'Plástico reciclado + tecido gera compósitos impermeáveis.' }
      ];

      let queue = [], idx = 0, score = 0, hits = 0, misses = 0, unanswered = 0;
      let timer = null, startTime = 0, locked = false;

      function shuffle(a) {
        const c = [...a];
        for (let i = c.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [c[i], c[j]] = [c[j], c[i]];
        }
        return c;
      }

      function buildQuestions() {
        return shuffle(QUIZ_DB).slice(0, 10).map((m) => {
          const isD = Math.random() < 0.5;
          const opts = isD ? m.dO : m.rO;
          const correctText = opts[0];
          const shuffledOpts = shuffle(opts);
          return {
            name: m.name,
            svgKey: m.svgKey,
            type: isD ? 'Tipo 1 • Onde descartar?' : 'Tipo 2 • Como pode ser reciclado?',
            question: isD ? m.dQ : m.rQ,
            options: shuffledOpts,
            correctIndex: shuffledOpts.indexOf(correctText),
            explanation: isD ? m.dE : m.rE
          };
        });
      }

      function getPts(sec) {
        if (sec <= 2) return 100;
        if (sec <= 4) return 80;
        if (sec <= 6) return 60;
        if (sec <= 8) return 40;
        if (sec <= 10) return 20;
        return 0;
      }

      function startQuiz() {
        queue = buildQuestions();
        idx = 0; score = 0; hits = 0; misses = 0; unanswered = 0;
        document.getElementById('quizScoreText').textContent = '0 pts';
        startScreen.classList.add('hidden');
        endScreen.classList.add('hidden');
        playScreen.classList.remove('hidden');
        loadQuestion();
      }

      function loadQuestion() {
        clearInterval(timer);
        locked = false;
        const fb = document.getElementById('quizFeedbackBox');
        fb.classList.add('hidden');
        fb.classList.remove('feedback-error');

        const q = queue[idx];
        document.getElementById('quizProgressText').textContent = `${idx + 1} / 10`;
        document.getElementById('quizMaterialName').textContent = q.name;
        document.getElementById('quizQuestionType').textContent = q.type;
        document.getElementById('quizQuestionTitle').textContent = q.question;

        const imgBox = document.getElementById('quizMaterialImage');
        imgBox.innerHTML = SVG_LIBRARY[q.svgKey] || `<svg viewBox="0 0 120 120"><circle cx="60" cy="60" r="40" fill="#1b7a43"/></svg>`;

        const optBox = document.getElementById('quizOptionsContainer');
        optBox.innerHTML = q.options.map((o, i) => `<button type="button" class="quiz-option-btn" data-i="${i}">${o}</button>`).join('');
        optBox.querySelectorAll('.quiz-option-btn').forEach((b) => {
          b.addEventListener('click', () => answer(Number(b.dataset.i)));
        });

        startTime = performance.now();
        const bar = document.getElementById('quizTimerBar');
        const tText = document.getElementById('quizTimerText');
        bar.style.width = '100%';
        bar.classList.remove('warning', 'danger');
        tText.textContent = '10s';

        timer = setInterval(() => {
          const el = (performance.now() - startTime) / 1000;
          const rem = Math.max(0, 10 - el);
          tText.textContent = `${Math.ceil(rem)}s`;
          bar.style.width = `${(rem / 10) * 100}%`;
          if (rem <= 3) bar.classList.add('danger');
          else if (rem <= 6) bar.classList.add('warning');

          if (rem <= 0) {
            clearInterval(timer);
            timeout();
          }
        }, 100);
      }

      function reveal(sel) {
        const q = queue[idx];
        document.querySelectorAll('#quizOptionsContainer .quiz-option-btn').forEach((b, i) => {
          b.disabled = true;
          if (i === q.correctIndex) b.classList.add('correct');
          else if (i === sel) b.classList.add('wrong');
        });
      }

      function answer(sel) {
        if (locked) return;
        locked = true;
        clearInterval(timer);
        const el = (performance.now() - startTime) / 1000;
        const q = queue[idx];
        reveal(sel);

        const fb = document.getElementById('quizFeedbackBox');
        const fbText = document.getElementById('quizFeedbackText');
        if (sel === q.correctIndex) {
          const pts = getPts(el);
          score += pts;
          hits += 1;
          document.getElementById('quizScoreText').textContent = `${score} pts`;
          fbText.innerHTML = `<strong>Correto! (+${pts} pts em ${el.toFixed(1)}s)</strong> — ${q.explanation}`;
        } else {
          misses += 1;
          fb.classList.add('feedback-error');
          fbText.innerHTML = `<strong>Incorreto (0 pts).</strong> ${q.explanation}`;
        }
        nextBtn.textContent = idx === 9 ? 'Ver resultado final' : 'Próxima pergunta';
        fb.classList.remove('hidden');
      }

      function timeout() {
        if (locked) return;
        locked = true;
        unanswered += 1;
        const q = queue[idx];
        reveal(-1);
        const fb = document.getElementById('quizFeedbackBox');
        fb.classList.add('feedback-error');
        document.getElementById('quizFeedbackText').innerHTML = `<strong>Tempo esgotado! (0 pts).</strong> ${q.explanation}`;
        nextBtn.textContent = idx === 9 ? 'Ver resultado final' : 'Próxima pergunta';
        fb.classList.remove('hidden');
      }

      function finish() {
        playScreen.classList.add('hidden');
        endScreen.classList.remove('hidden');
        const pct = Math.round((hits / 10) * 100);
        document.getElementById('finalTotalScore').textContent = String(score);
        document.getElementById('finalHits').textContent = String(hits);
        document.getElementById('finalMisses').textContent = String(misses);
        document.getElementById('finalUnanswered').textContent = String(unanswered);
        document.getElementById('finalAccuracy').textContent = `${pct}%`;
        document.getElementById('finalEncouragementMsg').textContent =
          pct >= 80
            ? 'Excelente domínio! Você está pronto para liderar a separação técnica na escola.'
            : pct >= 50
            ? 'Bom desempenho! Consulte os ecopontos no Guia de Materiais para alcançar 100%.'
            : 'Continue praticando! Explore o Guia das Lixeiras e tente novamente.';
      }

      startBtn.addEventListener('click', startQuiz);
      restartBtn.addEventListener('click', startQuiz);
      nextBtn.addEventListener('click', () => {
        idx += 1;
        if (idx < 10) loadQuestion();
        else finish();
      });
    }
  </script>
</body>
</html>
