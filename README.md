<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Guia MiMo — Como Diluir e Ver na Seringa</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #F7F7FA;
      --card: #FFFFFF;
      --text: #1E1E24;
      --muted: #5A5A68;
      --gold: #D4A843;
      --gold-light: #F5D77F;
      --gold-bg: #FCF8EC;
      --red: #D80621;
      --red-soft: #FDF2F3;
      --border: #E5E5EC;
      --shadow: 0 8px 24px rgba(30, 30, 36, 0.06);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.45;
      padding: 14px 12px 48px;
    }

    .container {
      max-width: 680px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      margin-bottom: 18px;
      padding: 22px 16px 20px;
      background: linear-gradient(145deg, #FFFFFF 0%, #FAF8F2 100%);
      border: 1.5px solid var(--gold);
      border-radius: 16px;
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }

    header::after {
      content: "";
      display: block;
      height: 5px;
      background: linear-gradient(90deg, var(--gold) 0%, var(--gold-light) 50%, var(--gold) 100%);
      position: absolute;
      bottom: 0; left: 0; right: 0;
    }

    .brand-badge {
      display: inline-block;
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 1.4px;
      text-transform: uppercase;
      color: var(--red);
      background: var(--red-soft);
      border: 1px solid rgba(216, 6, 33, 0.25);
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    h1 {
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 1.45rem;
      color: var(--text);
      margin-bottom: 6px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.9rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: var(--shadow);
    }

    .section-title {
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--text);
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 8px;
    }

    .section-title span.accent {
      display: inline-block;
      width: 5px;
      height: 18px;
      background: var(--gold);
      border-radius: 3px;
    }

    .presets {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .preset-btn {
      background: #FFFFFF;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 12px 10px;
      text-align: left;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .preset-btn.full {
      grid-column: span 2;
      text-align: center;
    }

    .preset-btn.active {
      border-color: var(--red);
      background: var(--red-soft);
      box-shadow: 0 4px 12px rgba(216, 6, 33, 0.08);
    }

    .preset-btn .p-name {
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--text);
      display: block;
    }

    .preset-btn .p-meta {
      font-size: 0.76rem;
      color: var(--muted);
      margin-top: 2px;
      display: block;
    }

    .preset-btn.active .p-name {
      color: var(--red);
    }

    .syringe-selector-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 6px;
      display: block;
    }

    .syringe-pills {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .syr-btn {
      background: #F7F7FA;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 10px 6px;
      text-align: center;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .syr-btn .syr-main {
      display: block;
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--text);
    }

    .syr-btn .syr-sub {
      display: block;
      font-size: 0.72rem;
      color: var(--muted);
    }

    .syr-btn.active {
      background: var(--gold-bg);
      border-color: var(--gold);
      box-shadow: 0 3px 10px rgba(212, 168, 67, 0.2);
    }

    .syr-btn.active .syr-main {
      color: var(--red);
    }

    .grid-controls {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .field label {
      display: block;
      font-size: 0.74rem;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 4px
