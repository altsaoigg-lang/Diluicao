# Diluicao
informações de diluição
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Guia MiMo — Como Diluir e Ver na Seringa</title>

  <!-- Google Fonts: Cinzel (títulos e números de destaque) e Inter (textos e leitura) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            mimo: {
              bg: '#F7F7FA',
              gold: '#D4A843',
              goldLight: '#F5D77F',
              goldBg: '#FCF8EC',
              goldDark: '#9A7422',
              red: '#D80621',
              redSoft: '#FDF2F3',
              ink: '#1E1E24',
              muted: '#5A5A68',
              border: '#E5E5EC'
            }
          },
          fontFamily: {
            cinzel: ['Cinzel', 'serif'],
            inter: ['Inter', 'sans-serif'],
          },
          boxShadow: {
            mimo: '0 8px 24px rgba(30, 30, 36, 0.06)',
          }
        }
      }
    }
  </script>

  <style>
    /* Estilização global complementar e refinamento mobile */
    * {
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: #F7F7FA;
      color: #1E1E24;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    /* Faixa metálica dourada inferior do cabeçalho */
    .mimo-gold-bar {
      height: 5px;
      background: linear-gradient(90deg, #D4A843 0%, #F5D77F 50%, #D4A843 100%);
    }

    /* Barra de rolagem discreta para a seringa em telas muito estreitas */
    .scroll-clean::-webkit-scrollbar {
      height: 5px;
    }
    .scroll-clean::-webkit-scrollbar-thumb {
      background: rgba(212, 168, 67, 0.45);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen px-3 py-4 antialiased sm:px-4 sm:py-6">

  <!-- Container centralizado mobile-first (max-width: 680px) -->
  <div class="mx-auto max-w-[680px]">

    <!-- 1. Cabeçalho elegante com borda dourada e faixa inferior dourada metálica -->
    <header class="relative mb-4 overflow-hidden rounded-2xl border-[1.5px] border-mimo-gold bg-gradient-to-br from-white to-[#FAF8F2] px-4 pb-6 pt-5 text-center shadow-mimo sm:mb-5">
      <div class="mb-2 inline-block rounded-full border border-mimo-red/25 bg-mimo-redSoft px-3 py-1 text-[11px] font-bold tracking-[1.4px] text-mimo-red uppercase">
        GUIA MIMO • SERINGA U-100
      </div>
      <h1 class="font-cinzel text-2xl font-bold leading-snug text-mimo-ink sm:text-[1.75rem]">
        Como Diluir e Ver na Seringa
      </h1>
      <p class="mt-1.5 text-sm text-mimo-muted">
        Escolha o frasco, digite a dose em mg e veja exatamente até que número puxar na seringa.
      </p>
      <div class="mimo-gold-bar absolute inset-x-0 bottom-0"></div>
    </header>

    <!-- 2. Calculadora Interativa -->
    <section class="mb-4 rounded-2xl border border-mimo-border bg-white p-4 shadow-mimo sm:p-5">
      <h2 class="mb-3 flex items-center gap-2 border-b border-mimo-border pb-2 font-cinzel text-base font-bold text-mimo-ink sm:text-lg">
        <span class="inline-block h-[18px] w-[5px] rounded-full bg-mimo-gold"></span>
        1. Escolha seu Frasco
      </h2>

      <!-- Botões rápidos (grid 2 colunas no celular) -->
      <div id="presetButtons" class="mb-4 grid grid-cols-2 gap-2.5">
        <button type="button"
          class="preset-btn rounded-xl border-[1.5px] p-3 text-left transition active:scale-[0.98]"
          data-mg="15" data-ml="0.5" data-syr="50" data-name="Tirzepatida 15 mg">
          <span class="p-name block text-sm font-bold leading-tight">Tirzepatida 15 mg</span>
          <span class="p-meta mt-1 block text-xs text-mimo-muted">Água: 0,5 mL (50 UI)</span>
          <span class="mt-0.5 block text-[11px] font-semibold text-mimo-goldDark">30 mg/mL</span>
        </button>

        <button type="button"
          class="preset-btn rounded-xl border-[1.5px] p-3 text-left transition active:scale-[0.98]"
          data-mg="30" data-ml="1" data-syr="50" data-name="Tirzepatida 30 mg">
          <span class="p-name block text-sm font-bold leading-tight">Tirzepatida 30 mg</span>
          <span class="p-meta mt-1 block text-xs text-mimo-muted">Água: 1,0 mL (100 UI)</span>
          <span class="mt-0.5 block text-[11px] font-semibold text-mimo-goldDark">30 mg/mL</span>
        </button>

        <button type="button"
          class="preset-btn rounded-xl border-[1.5px] p-3 text-left transition active:scale-[0.98]"
          data-mg="60" data-ml="2" data-syr="50" data-name="Tirzepatida 60 mg">
          <span class="p-name block text-sm font-bold leading-tight">Tirzepatida 60 mg</span>
          <span class="p-meta mt-1 block text-xs text-mimo-muted">Água: 2,0 mL (200 UI)</span>
          <span class="mt-0.5 block text-[11px] font-semibold text-mimo-goldDark">30 mg/mL</span>
        </button>

        <button type="button"
          class="preset-btn rounded-xl border-[1.5px] p-3 text-left transition active:scale-[0.98]"
          data-mg="15" data-ml="2" data-syr="100" data-name="Retatrutida 15 mg">
          <span class="p-name block text-sm font-bold leading-tight">Retatrutida 15 mg</span>
          <span class="p-meta mt-1 block text-xs text-mimo-muted">Água: 2,0 mL (200 UI)</span>
          <span class="mt-0.5 block text-[11px] font-semibold text-mimo-goldDark">7,5 mg/mL</span>
        </button>

        <button type="button"
          class="preset-btn col-span-2 rounded-xl border-[1.5px] p-3 text-center transition active:scale-[0.98]"
          data-custom="true" data-name="Outro Frasco (Personalizado)">
          <span class="p-name block text-sm font-bold">Outro Frasco (Personalizado)</span>
          <span class="p-meta mt-0.5 block text-xs text-mimo-muted">Toque para digitar mg e mL manualmente</span>
        </button>
      </div>

      <!-- Campos numéricos e seleção -->
      <div class="mb-3 grid grid-cols-2 gap-3">
        <div class="col-span-2">
          <label class="mb-1.5 block text-xs font-semibold text-mimo-muted">Escolha sua Seringa (U-100)</label>
          <div id="syringeButtons" class="grid grid-cols-3 gap-2">
            <button type="button" data-syr="30"
              class="syr-btn rounded-xl border-[1.5px] border-mimo-border bg-white px-2 py-2.5 text-center transition active:scale-[0.98]">
              <span class="syr-title block text-sm font-bold text-mimo-ink">30 UI</span>
              <span class="syr-sub block text-[11px] text-mimo-muted">0,3 mL</span>
            </button>
            <button type="button" data-syr="50"
              class="syr-btn rounded-xl border-[1.5px] border-mimo-gold bg-mimo-goldBg px-2 py-2.5 text-center shadow-sm transition active:scale-[0.98]">
              <span class="syr-title block text-sm font-bold text-mimo-ink">50 UI</span>
              <span class="syr-sub block text-[11px] text-mimo-muted">0,5 mL</span>
            </button>
            <button type="button" data-syr="100"
              class="syr-btn rounded-xl border-[1.5px] border-mimo-border bg-white px-2 py-2.5 text-center transition active:scale-[0.98]">
              <span class="syr-title block text-sm font-bold text-mimo-ink">100 UI</span>
              <span class="syr-sub block text-[11px] text-mimo-muted">1,0 mL</span>
            </button>
          </div>
          <!-- Select oculto sincronizado para manter compatibilidade -->
          <select id="syringeSize" class="hidden" aria-hidden="true">
            <option value="30">0,3 mL (30 UI)</option>
            <option value="50" selected>0,5 mL (50 UI)</option>
            <option value="100">1,0 mL (100 UI)</option>
          </select>
        </div>

        <div class="col-span-2">
          <label for="doseMg" class="mb-1 block text-xs font-semibold text-mimo-muted">Dose desejada (mg)</label>
          <input id="doseMg" type="number" inputmode="decimal" value="2.5" min="0.1" step="0.5"
            class="w-full rounded-xl border-[1.5px] border-mimo-border bg-white px-3 py-2.5 text-base font-bold text-mimo-ink outline-none transition focus:border-mimo-gold" />
        </div>

        <div>
          <label for="vialMg" class="mb-1 block text-xs font-semibold text-mimo-muted">Total no frasco (mg)</label>
          <input id="vialMg" type="number" inputmode="decimal" value="15" min="0.5" step="0.5"
            class="w-full rounded-xl border-[1.5px] border-mimo-border bg-white px-3 py-2.5 text-base font-bold text-mimo-ink outline-none transition focus:border-mimo-gold" />
        </div>

        <div>
          <label for="waterMl" class="mb-1 block text-xs font-semibold text-mimo-muted">Água adicionada (mL)</label>
          <input id="waterMl" type="number" inputmode="decimal" value="0.5" min="0.1" step="0.1"
            class="w-full rounded-xl border-[1.5px] border-mimo-border bg-white px-3 py-2.5 text-base font-bold text-mimo-ink outline-none transition focus:border-mimo-gold" />
        </div>
      </div>

      <!-- Alerta vermelho automático caso ultrapasse a seringa -->
      <div id="alertBox" class="mb-3 hidden rounded-xl border-[1.5px] border-mimo-red bg-[#FFF3F4] px-3.5 py-2.5 text-xs font-bold text-[#9E0418] sm:text-sm"></div>

      <!-- Card de destaque principal em vermelho -->
      <div class="mb-3 rounded-2xl border-2 border-mimo-red bg-mimo-redSoft px-4 py-4 text-center">
        <div class="text-xs font-bold tracking-wider text-mimo-red uppercase">
          Puxe até o número:
        </div>
        <div id="resUiRounded" class="my-1 font-cinzel text-4xl font-bold leading-none text-mimo-red sm:text-5xl">
          8 UI
        </div>
        <div id="resUiExact" class="mt-1 text-xs font-medium text-mimo-muted sm:text-sm">
          Valor arredondado (exato: 8,3 UI)
        </div>
      </div>

      <!-- 3 mini cards em dourado claro -->
      <div class="mb-4 grid grid-cols-3 gap-2">
        <div class="rounded-xl border border-mimo-gold/45 bg-mimo-goldBg px-2 py-2.5 text-center">
          <div class="text-[10px] font-bold tracking-wide text-mimo-muted uppercase">Volume</div>
          <div id="resMl" class="mt-0.5 text-sm font-bold text-mimo-ink sm:text-base">0,08 mL</div>
        </div>
        <div class="rounded-xl border border-mimo-gold/45 bg-mimo-goldBg px-2 py-2.5 text-center">
          <div class="text-[10px] font-bold tracking-wide text-mimo-muted uppercase">Concentração</div>
          <div id="resConc" class="mt-0.5 text-sm font-bold text-mimo-ink sm:text-base">30 mg/mL</div>
        </div>
        <div class="rounded-xl border border-mimo-gold/45 bg-mimo-goldBg px-2 py-2.5 text-center">
          <div class="text-[10px] font-bold tracking-wide text-mimo-muted uppercase">Doses/Frasco</div>
          <div id="resDoses" class="mt-0.5 text-sm font-bold text-mimo-ink sm:text-base">6 doses</div>
        </div>
      </div>

      <!-- Desenho interativo em SVG da seringa de insulina U-100 -->
      <div class="scroll-clean mb-4 overflow-x-auto rounded-xl border border-mimo-border bg-[#FBFBFE] px-2 pb-2 pt-3 text-center">
        <svg id="syringeSvg" class="mx-auto h-auto w-full min-w-[460px]" viewBox="0 0 640 138" role="img" aria-label="Desenho da seringa de insulina U-100"></svg>
        <p id="syringeCaption" class="mt-1 text-xs text-mimo-muted sm:text-sm">
          Pare a borracha preta na seta vermelha (<strong class="text-mimo-red">8 UI</strong>).
        </p>
      </div>

      <!-- Botão verde Copiar resumo para o WhatsApp -->
      <button type="button" id="copyBtn"
        class="flex w-full items-center justify-center gap-2 rounded-xl bg-[#1FA855] px-4 py-3.5 text-sm font-bold text-white shadow-sm transition hover:bg-[#188B46] active:scale-[0.98] sm:text-base">
        <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
        </svg>
        <span id="copyBtnText">Copiar resumo para o WhatsApp</span>
      </button>
    </section>

    <!-- 2.5 NOVO: Guia Rápido de Doses Iniciais Semanais -->
    <section class="mb-4 rounded-2xl border border-mimo-border bg-white p-4 shadow-mimo sm:p-5">
      <h2 class="mb-3 flex items-center gap-2 border-b border-mimo-border pb-2 font-cinzel text-base font-bold text-mimo-ink sm:text-lg">
        <span class="inline-block h-[18px] w-[5px] rounded-full bg-mimo-gold"></span>
        2. Guia Rápido de Doses Iniciais Semanais
      </h2>

      <div class="grid grid-cols-1 gap-3 sm:grid-cols-2">
        <!-- Card Tirzepatida -->
        <div class="rounded-xl border-[1.5px] border-mimo-gold/60 bg-mimo-goldBg p-3.5">
          <div class="mb-2.5 flex items-center justify-between gap-2">
            <h3 class="font-cinzel text-sm font-bold text-mimo-ink">Tirzepatida</h3>
            <span class="rounded-full bg-white px-2.5 py-0.5 text-[10px] font-bold text-mimo-goldDark border border-mimo-gold/40">30 mg/mL</span>
          </div>

          <div class="space-y-2.5">
            <div class="rounded-xl border border-mimo-border bg-white p-2.5">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold uppercase tracking-wide text-mimo-muted">Semanas 1 e 2</span>
                <span class="rounded-full bg-mimo-redSoft px-2.5 py-0.5 text-xs font-bold text-mimo-red">8 UI</span>
              </div>
              <p class="mt-0.5 text-sm font-bold text-mimo-ink">2,5 mg por semana</p>
              <p class="text-[11px] text-mimo-muted">Valor exato: 8,3 UI</p>
              <button type="button"
                class="apply-dose-btn mt-2 w-full rounded-lg border border-mimo-gold bg-mimo-goldBg px-3 py-1.5 text-xs font-bold text-mimo-ink transition hover:bg-mimo-goldLight/40 active:scale-[0.98]"
                data-preset-name="Tirzepatida 15 mg" data-mg="15" data-ml="0.5" data-dose="2.5" data-syr="50">
                Aplicar na calculadora
              </button>
            </div>

            <div class="rounded-xl border border-mimo-border bg-white p-2.5">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold uppercase tracking-wide text-mimo-muted">A partir da Semana 3</span>
                <span class="rounded-full bg-mimo-redSoft px-2.5 py-0.5 text-xs font-bold text-mimo-red">17 UI</span>
              </div>
              <p class="mt-0.5 text-sm font-bold text-mimo-ink">5,0 mg por semana</p>
              <p class="text-[11px] text-mimo-muted">Valor exato: 16,7 UI</p>
              <button type="button"
                class="apply-dose-btn mt-2 w-full rounded-lg border border-mimo-gold bg-mimo-goldBg px-3 py-1.5 text-xs font-bold text-mimo-ink transition hover:bg-mimo-goldLight/40 active:scale-[0.98]"
                data-preset-name="Tirzepatida 15 mg" data-mg="15" data-ml="0.5" data-dose="5" data-syr="50">
                Aplicar na calculadora
              </button>
            </div>
          </div>
        </div>

        <!-- Card Retatrutida -->
        <div class="rounded-xl border-[1.5px] border-mimo-gold/60 bg-mimo-goldBg p-3.5">
          <div class="mb-2.5 flex items-center justify-between gap-2">
            <h3 class="font-cinzel text-sm font-bold text-mimo-ink">Retatrutida 15 mg</h3>
            <span class="rounded-full bg-white px-2.5 py-0.5 text-[10px] font-bold text-mimo-goldDark border border-mimo-gold/40">2 mL • 7,5 mg/mL</span>
          </div>

          <div class="space-y-2.5">
            <div class="rounded-xl border border-mimo-border bg-white p-2.5">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold uppercase tracking-wide text-mimo-muted">Semanas 1 e 2</span>
                <span class="rounded-full bg-mimo-redSoft px-2.5 py-0.5 text-xs font-bold text-mimo-red">13 UI</span>
              </div>
              <p class="mt-0.5 text-sm font-bold text-mimo-ink">1,0 mg por semana</p>
              <p class="text-[11px] text-mimo-muted">Valor exato: 13,3 UI</p>
              <button type="button"
                class="apply-dose-btn mt-2 w-full rounded-lg border border-mimo-gold bg-mimo-goldBg px-3 py-1.5 text-xs font-bold text-mimo-ink transition hover:bg-mimo-goldLight/40 active:scale-[0.98]"
                data-preset-name="Retatrutida 15 mg" data-mg="15" data-ml="2" data-dose="1" data-syr="100">
                Aplicar na calculadora
              </button>
            </div>

            <div class="rounded-xl border border-mimo-border bg-white p-2.5">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-bold uppercase tracking-wide text-mimo-muted">A partir da Semana 3</span>
                <span class="rounded-full bg-mimo-redSoft px-2.5 py-0.5 text-xs font-bold text-mimo-red">27 UI</span>
              </div>
              <p class="mt-0.5 text-sm font-bold text-mimo-ink">2,0 mg por semana</p>
              <p class="text-[11px] text-mimo-muted">Valor exato: 26,7 UI</p>
              <button type="button"
                class="apply-dose-btn mt-2 w-full rounded-lg border border-mimo-gold bg-mimo-goldBg px-3 py-1.5 text-xs font-bold text-mimo-ink transition hover:bg-mimo-goldLight/40 active:scale-[0.98]"
                data-preset-name="Retatrutida 15 mg" data-mg="15" data-ml="2" data-dose="2" data-syr="100">
                Aplicar na calculadora
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Tabela Rápida com duas abas -->
    <section class="mb-4 rounded-2xl border border-mimo-border bg-white p-4 shadow-mimo sm:p-5">
      <h2 class="mb-3 flex items-center gap-2 border-b border-mimo-border pb-2 font-cinzel text-base font-bold text-mimo-ink sm:text-lg">
        <span class="inline-block h-[18px] w-[5px] rounded-full bg-mimo-gold"></span>
        3. Tabela Rápida (UI Arredondadas)
      </h2>

      <!-- Botões das abas -->
      <div class="mb-3 grid grid-cols-2 gap-2">
        <button type="button" id="tabTirz"
          class="rounded-xl border-[1.5px] border-mimo-gold bg-mimo-goldBg px-2.5 py-2.5 text-xs font-bold text-mimo-ink transition sm:text-sm">
          Tirzepatida (30 mg/mL)
        </button>
        <button type="button" id="tabReta"
          class="rounded-xl border-[1.5px] border-mimo-border bg-mimo-bg px-2.5 py-2.5 text-xs font-bold text-mimo-muted transition sm:text-sm">
          Retatrutida 15 mg (2 mL)
        </button>
      </div>

      <!-- Aba 1: Tirzepatida -->
      <div id="tableTirz" class="overflow-x-auto">
        <p class="mb-2 text-xs text-mimo-muted">
          Padrão: <strong class="text-mimo-ink">1 mL para cada 30 mg</strong> (15 mg em 0,5 mL • 30 mg em 1,0 mL • 60 mg em 2,0 mL).
        </p>
        <table class="w-full border-collapse text-sm">
          <thead>
            <tr class="bg-[#FAF8F2] text-left text-[11px] font-bold tracking-wide text-mimo-ink uppercase">
              <th class="border-b border-mimo-border px-3 py-2.5">Dose</th>
              <th class="border-b border-mimo-border px-3 py-2.5">Exato</th>
              <th class="border-b border-mimo-border px-3 py-2.5 text-right">Puxar na Seringa</th>
            </tr>
          </thead>
          <tbody id="bodyTirz" class="divide-y divide-mimo-border"></tbody>
        </table>
      </div>

      <!-- Aba 2: Retatrutida -->
      <div id="tableReta" class="hidden overflow-x-auto">
        <p class="mb-2 text-xs text-mimo-muted">
          Padrão: <strong class="text-mimo-ink">Diluir 15 mg em 2,0 mL</strong> (7,5 mg/mL). Use seringa de 100 UI para doses maiores.
        </p>
        <table class="w-full border-collapse text-sm">
          <thead>
            <tr class="bg-[#FAF8F2] text-left text-[11px] font-bold tracking-wide text-mimo-ink uppercase">
              <th class="border-b border-mimo-border px-3 py-2.5">Dose</th>
              <th class="border-b border-mimo-border px-3 py-2.5">Exato</th>
              <th class="border-b border-mimo-border px-3 py-2.5 text-right">Puxar na Seringa</th>
            </tr>
          </thead>
          <tbody id="bodyReta" class="divide-y divide-mimo-border"></tbody>
        </table>
      </div>
    </section>

    <!-- 4. Passo a passo de diluição ilustrado em SVG (grid 2x2) -->
    <section class="mb-4 rounded-2xl border border-mimo-border bg-white p-4 shadow-mimo sm:p-5">
      <h2 class="mb-3 flex items-center gap-2 border-b border-mimo-border pb-2 font-cinzel text-base font-bold text-mimo-ink sm:text-lg">
        <span class="inline-block h-[18px] w-[5px] rounded-full bg-mimo-gold"></span>
        4. Como Diluir (Passo a Passo Ilustrado)
      </h2>

      <div class="grid grid-cols-2 gap-3">
        <!-- Passo 1 -->
        <div class="rounded-xl border border-mimo-border border-t-[3px] border-t-mimo-gold bg-[#FBFBFE] p-3 text-center">
          <svg class="mx-auto mb-1.5 h-[76px] w-[76px]" viewBox="0 0 100 100" aria-hidden="true">
            <rect x="34" y="42" width="32" height="44" rx="5" fill="#FFFFFF" stroke="#1E1E24" stroke-width="2.5"/>
            <rect x="39" y="34" width="22" height="8" rx="2" fill="#D4A843" stroke="#1E1E24" stroke-width="2"/>
            <rect x="36" y="72" width="28" height="12" rx="2" fill="#F5D77F" opacity="0.75"/>
            <circle cx="52" cy="21" r="11" fill="#E6F4FF" stroke="#3B82F6" stroke-width="2"/>
            <path d="M47 21 L51 25 L57 17" stroke="#3B82F6" stroke-width="2.4" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <div class="font-cinzel text-[11px] font-bold tracking-widest text-mimo-red">PASSO 1</div>
          <h3 class="my-0.5 text-sm font-bold text-mimo-ink">Limpar a tampa</h3>
          <p class="text-xs leading-relaxed text-mimo-muted">Passe álcool 70% na borracha dos dois frascos e espere secar.</p>
        </div>

        <!-- Passo 2 -->
        <div class="rounded-xl border border-mimo-border border-t-[3px] border-t-mimo-gold bg-[#FBFBFE] p-3 text-center">
          <svg class="mx-auto mb-1.5 h-[76px] w-[76px]" viewBox="0 0 100 100" aria-hidden="true">
            <rect x="18" y="44" width="28" height="42" rx="4" fill="#E6F4FF" stroke="#1E1E24" stroke-width="2.2"/>
            <rect x="22" y="36" width="20" height="8" rx="2" fill="#3B82F6"/>
            <text x="32" y="69" font-size="9" font-weight="700" fill="#1E3A8A" text-anchor="middle">BAC3</text>
            <line x1="57" y1="62" x2="72" y2="30" stroke="#8C8C9A" stroke-width="2.4" stroke-linecap="round"/>
            <g transform="rotate(24 73 32)">
              <rect x="66" y="16" width="14" height="30" rx="2" fill="#FFFFFF" stroke="#1E1E24" stroke-width="2"/>
              <rect x="68" y="29" width="10" height="14" fill="#D4A843" opacity="0.65"/>
              <rect x="70" y="10" width="6" height="6" fill="#1E1E24"/>
            </g>
          </svg>
          <div class="font-cinzel text-[11px] font-bold tracking-widest text-mimo-red">PASSO 2</div>
          <h3 class="my-0.5 text-sm font-bold text-mimo-ink">Puxar a água</h3>
          <p class="text-xs leading-relaxed text-mimo-muted">Aspire o volume certo de Água Bacteriostática (0,5 / 1,0 / 2,0 mL).</p>
        </div>

        <!-- Passo 3 -->
        <div class="rounded-xl border border-mimo-border border-t-[3px] border-t-mimo-gold bg-[#FBFBFE] p-3 text-center">
          <svg class="mx-auto mb-1.5 h-[76px] w-[76px]" viewBox="0 0 100 100" aria-hidden="true">
            <g transform="rotate(-18 46 60)">
              <rect x="30" y="36" width="32" height="48" rx="5" fill="#FFFFFF" stroke="#1E1E24" stroke-width="2.5"/>
              <rect x="35" y="28" width="22" height="8" rx="2" fill="#D4A843" stroke="#1E1E24" stroke-width="2"/>
              <rect x="33" y="70" width="26" height="12" fill="#F5D77F" opacity="0.75"/>
              <path d="M56 38 Q59 54 55 68" stroke="#3B82F6" stroke-width="3" fill="none" stroke-linecap="round"/>
            </g>
            <line x1="70" y1="15" x2="54" y2="36" stroke="#D80621" stroke-width="2.6" stroke-linecap="round"/>
          </svg>
          <div class="font-cinzel text-[11px] font-bold tracking-widest text-mimo-red">PASSO 3</div>
          <h3 class="my-0.5 text-sm font-bold text-mimo-ink">Injetar na parede</h3>
          <p class="text-xs leading-relaxed text-mimo-muted">Incline o frasco e solte a água bem devagar pela lateral do vidro.</p>
        </div>

        <!-- Passo 4 -->
        <div class="rounded-xl border border-mimo-border border-t-[3px] border-t-mimo-gold bg-[#FBFBFE] p-3 text-center">
          <svg class="mx-auto mb-1.5 h-[76px] w-[76px]" viewBox="0 0 100 100" aria-hidden="true">
            <rect x="34" y="38" width="32" height="44" rx="5" fill="#FFFFFF" stroke="#1E1E24" stroke-width="2.5"/>
            <rect x="39" y="30" width="22" height="8" rx="2" fill="#D4A843" stroke="#1E1E24" stroke-width="2"/>
            <rect x="36" y="60" width="28" height="20" rx="2" fill="#D4A843" opacity="0.38"/>
            <path d="M21 50 A30 30 0 0 1 79 50" fill="none" stroke="#D80621" stroke-width="2.5" stroke-linecap="round"/>
            <polygon points="79,50 72,44 72,54" fill="#D80621"/>
            <path d="M79 69 A30 30 0 0 1 21 69" fill="none" stroke="#D4A843" stroke-width="2.5" stroke-linecap="round"/>
            <polygon points="21,69 28,63 28,73" fill="#D4A843"/>
          </svg>
          <div class="font-cinzel text-[11px] font-bold tracking-widest text-mimo-red">PASSO 4</div>
          <h3 class="my-0.5 text-sm font-bold text-mimo-ink">Girar sem agitar</h3>
          <p class="text-xs leading-relaxed text-mimo-muted">Não chacoalhe! Gire suavemente até o pó dissolver por completo.</p>
        </div>
      </div>
    </section>

    <!-- 5. Onde Guardar ilustrado em SVG (grid 2 colunas) -->
    <section class="mb-4 rounded-2xl border border-mimo-border bg-white p-4 shadow-mimo sm:p-5">
      <h2 class="mb-3 flex items-center gap-2 border-b border-mimo-border pb-2 font-cinzel text-base font-bold text-mimo-ink sm:text-lg">
        <span class="inline-block h-[18px] w-[5px] rounded-full bg-mimo-gold"></span>
        5. Onde Guardar (Armazenamento)
      </h2>

      <div class="grid grid-cols-2 gap-3">
        <!-- Geladeira -->
        <div class="rounded-xl border border-mimo-gold/45 bg-mimo-goldBg p-3 text-center">
          <svg class="mx-auto mb-1 h-16 w-16" viewBox="0 0 80 80" aria-hidden="true">
            <rect x="20" y="10" width="40" height="60" rx="6" fill="#FFFFFF" stroke="#1E1E24" stroke-width="2.5"/>
            <line x1="20" y1="30" x2="60" y2="30" stroke="#1E1E24" stroke-width="2"/>
            <line x1="28" y1="18" x2="28" y2="25" stroke="#3B82F6" stroke-width="3" stroke-linecap="round"/>
            <line x1="28" y1="38" x2="28" y2="54" stroke="#3B82F6" stroke-width="3" stroke-linecap="round"/>
            <circle cx="46" cy="50" r="10" fill="#E6F4FF" stroke="#3B82F6" stroke-width="2"/>
            <text x="46" y="53" font-size="8" font-weight="700" fill="#1E3A8A" text-anchor="middle">2-8°C</text>
          </svg>
          <h3 class="text-sm font-bold text-mimo-ink">Geladeira (2 °C a 8 °C)</h3>
          <p class="mt-0.5 text-xs leading-relaxed text-mimo-muted">Depois de misturado, guarde sempre refrigerado. Não congele.</p>
        </div>

        <!-- Longe da luz e calor -->
        <div class="rounded-xl border border-mimo-gold/45 bg-mimo-goldBg p-3 text-center">
          <svg class="mx-auto mb-1 h-16 w-16" viewBox="0 0 80 80" aria-hidden="true">
            <circle cx="40" cy="40" r="14" fill="#F5D77F" stroke="#D4A843" stroke-width="2.5"/>
            <line x1="40" y1="12" x2="40" y2="20" stroke="#D4A843" stroke-width="3" stroke-linecap="round"/>
            <line x1="40" y1="60" x2="40" y2="68" stroke="#D4A843" stroke-width="3" stroke-linecap="round"/>
            <line x1="12" y1="40" x2="20" y2="40" stroke="#D4A843" stroke-width="3" stroke-linecap="round"/>
            <line x1="60" y1="40" x2="68" y2="40" stroke="#D4A843" stroke-width="3" stroke-linecap="round"/>
            <line x1="16" y1="16" x2="64" y2="64" stroke="#D80621" stroke-width="4" stroke-linecap="round"/>
          </svg>
          <h3 class="text-sm font-bold text-mimo-ink">Longe da Luz e Calor</h3>
          <p class="mt-0.5 text-xs leading-relaxed text-mimo-muted">Mantenha na caixinha ou recipiente fechado para proteger o líquido.</p>
        </div>
      </div>
    </section>

    <!-- 6. Aviso educativo discreto no rodapé -->
    <footer class="border-t border-mimo-border px-2 pb-4 pt-3 text-center text-[11px] leading-relaxed text-mimo-muted">
      <strong>Aviso educativo:</strong> Este guia é uma ferramenta de cálculo de proporção e leitura em seringa U-100 (1 mL = 100 UI).
      As unidades (UI) são arredondadas para números inteiros para facilitar a visualização. Confirme sempre as doses e orientações de uso com um profissional de saúde qualificado.
    </footer>
  </div>

  <!-- Textarea invisível para cópia segura compatível com iFrame e dispositivos móveis -->
  <textarea id="copyFallback" class="fixed -left-[9999px] top-0 opacity-0" aria-hidden="true"></textarea>

  <script>
    // Dados das tabelas rápidas
    const TIRZ_DATA = [
      { mg: '2,5 mg', exact: '8,3 UI', ui: 8 },
      { mg: '5,0 mg', exact: '16,7 UI', ui: 17 },
      { mg: '7,5 mg', exact: '25,0 UI', ui: 25 },
      { mg: '10,0 mg', exact: '33,3 UI', ui: 33 },
      { mg: '12,5 mg', exact: '41,7 UI', ui: 42 },
      { mg: '15,0 mg', exact: '50,0 UI', ui: 50 },
    ];

    const RETA_DATA = [
      { mg: '1,0 mg', exact: '13,3 UI', ui: 13 },
      { mg: '1,5 mg', exact: '20,0 UI', ui: 20 },
      { mg: '2,0 mg', exact: '26,7 UI', ui: 27 },
      { mg: '2,5 mg', exact: '33,3 UI', ui: 33 },
      { mg: '3,0 mg', exact: '40,0 UI', ui: 40 },
      { mg: '4,0 mg', exact: '53,3 UI', ui: 53 },
      { mg: '5,0 mg', exact: '66,7 UI', ui: 67 },
      { mg: '6,0 mg', exact: '80,0 UI', ui: 80 },
    ];

    // Referências dos elementos
    const presetButtons = document.querySelectorAll('.preset-btn');
    const syringeButtons = document.querySelectorAll('.syr-btn');
    const applyDoseButtons = document.querySelectorAll('.apply-dose-btn');
    const vialMgInput = document.getElementById('vialMg');
    const waterMlInput = document.getElementById('waterMl');
    const doseMgInput = document.getElementById('doseMg');
    const syringeSelect = document.getElementById('syringeSize');

    const resUiRounded = document.getElementById('resUiRounded');
    const resUiExact = document.getElementById('resUiExact');
    const resMl = document.getElementById('resMl');
    const resConc = document.getElementById('resConc');
    const resDoses = document.getElementById('resDoses');
    const alertBox = document.getElementById('alertBox');
    const syringeSvg = document.getElementById('syringeSvg');
    const syringeCaption = document.getElementById('syringeCaption');

    const copyBtn = document.getElementById('copyBtn');
    const copyBtnText = document.getElementById('copyBtnText');
    const copyFallback = document.getElementById('copyFallback');

    const tabTirz = document.getElementById('tabTirz');
    const tabReta = document.getElementById('tabReta');
    const tableTirz = document.getElementById('tableTirz');
    const tableReta = document.getElementById('tableReta');

    let currentName = 'Tirzepatida 15 mg';

    function formatBR(num, decimals = 1) {
      return Number(num).toFixed(decimals).replace('.', ',');
    }

    // Preenche as tabelas rápidas
    function renderTables() {
      const renderRows = (rows) => rows.map(r => `
        <tr>
          <td class="px-3 py-2.5 font-bold text-mimo-ink">${r.mg}</td>
          <td class="px-3 py-2.5 text-mimo-muted">${r.exact}</td>
          <td class="px-3 py-2.5 text-right">
            <span class="inline-block rounded-full bg-mimo-redSoft px-3 py-0.5 text-xs font-bold text-mimo-red">${r.ui} UI</span>
          </td>
        </tr>
      `).join('');

      document.getElementById('bodyTirz').innerHTML = renderRows(TIRZ_DATA);
      document.getElementById('bodyReta').innerHTML = renderRows(RETA_DATA);
    }

    // Aplica estilo visual ao botão de frasco ativo
    function setActivePreset(activeBtn) {
      presetButtons.forEach(btn => {
        const isActive = btn === activeBtn;
        btn.classList.toggle('border-mimo-red', isActive);
        btn.classList.toggle('bg-mimo-redSoft', isActive);
        btn.classList.toggle('shadow-sm', isActive);
        btn.classList.toggle('border-mimo-border', !isActive);
        btn.classList.toggle('bg-white', !isActive);

        const title = btn.querySelector('.p-name');
        if (title) {
          title.classList.toggle('text-mimo-red', isActive);
          title.classList.toggle('text-mimo-ink', !isActive);
        }
      });
    }

    // Aplica estilo visual ao botão segmentado da seringa ativa
    function setActiveSyringe(size) {
      const target = String(size);
      syringeSelect.value = target;
      syringeButtons.forEach(btn => {
        const isActive = btn.dataset.syr === target;
        btn.classList.toggle('border-mimo-gold', isActive);
        btn.classList.toggle('bg-mimo-goldBg', isActive);
        btn.classList.toggle('shadow-sm', isActive);
        btn.classList.toggle('border-mimo-border', !isActive);
        btn.classList.toggle('bg-white', !isActive);

        const title = btn.querySelector('.syr-title');
        if (title) {
          title.classList.toggle('text-mimo-red', isActive);
          title.classList.toggle('text-mimo-ink', !isActive);
        }
      });
    }

    // Desenha a seringa de insulina U-100 em SVG
    function drawSyringe(maxUi, targetUi) {
      const startX = 72;
      const barrelWidth = 490;
      const endX = startX + barrelWidth;
      const clampedUi = Math.max(0, Math.min(targetUi, maxUi));
      const fillWidth = (clampedUi / maxUi) * barrelWidth;
      const majorStep = maxUi === 30 ? 5 : 10;
      const minorStep = maxUi === 100 ? 2 : 1;

      let ticks = '';
      for (let i = 0; i <= maxUi; i += minorStep) {
        const x = startX + (i / maxUi) * barrelWidth;
        const isMajor = i % majorStep === 0;
        const isMid = !isMajor && (i % 5 === 0);
        const h = isMajor ? 22 : (isMid ? 14 : 8);
        ticks += `<line x1="${x}" y1="42" x2="${x}" y2="${42 + h}" stroke="#1E1E24" stroke-width="${isMajor ? 2 : 1}" />`;
        if (isMajor) {
          ticks += `<text x="${x}" y="110" font-size="14" font-weight="700" fill="#1E1E24" text-anchor="middle">${i}</text>`;
        }
      }

      const markerX = startX + fillWidth;
      const arrowColor = targetUi > maxUi ? '#9E0418' : '#D80621';

      syringeSvg.innerHTML = `
        <!-- Agulha -->
        <line x1="12" y1="68" x2="54" y2="68" stroke="#8C8C9A" stroke-width="3" stroke-linecap="round"/>
        <!-- Bico -->
        <rect x="54" y="58" width="18" height="20" rx="3" fill="#D8D8E0" stroke="#A0A0B0" stroke-width="1.5"/>
        <!-- Corpo da seringa -->
        <rect x="${startX}" y="40" width="${barrelWidth}" height="56" rx="4" fill="#FFFFFF" stroke="#2D2D36" stroke-width="2.2"/>
        <!-- Líquido preenchido em dourado translúcido -->
        ${fillWidth > 0 ? `<rect x="${startX + 1}" y="42" width="${Math.max(0, fillWidth - 1)}" height="52" fill="rgba(212, 168, 67, 0.40)"/>` : ''}
        <!-- Escala numérica -->
        ${ticks}
        <!-- Haste do êmbolo -->
        <rect x="${markerX}" y="62" width="${Math.max(30, endX - markerX + 42)}" height="12" fill="#E6E6EE" stroke="#A0A0B0" stroke-width="1.2"/>
        <rect x="${Math.max(endX + 35, markerX + 42)}" y="38" width="12" height="60" rx="4" fill="#D4A843" stroke="#9A7422" stroke-width="1.5"/>
        <!-- Borracha preta do êmbolo -->
        <rect x="${markerX}" y="42" width="12" height="52" rx="2" fill="#1E1E24"/>
        <!-- Seta vermelha indicadora -->
        <line x1="${markerX}" y1="20" x2="${markerX}" y2="40" stroke="${arrowColor}" stroke-width="2.6"/>
        <polygon points="${markerX - 6},20 ${markerX + 6},20 ${markerX},29" fill="${arrowColor}"/>
        <text x="${markerX}" y="14" font-size="14" font-weight="700" fill="${arrowColor}" text-anchor="middle">${Math.round(targetUi)} UI</text>
        <text x="${startX + barrelWidth / 2}" y="131" font-size="11.5" font-weight="500" fill="#5A5A68" text-anchor="middle">Seringa U-100 (${maxUi} UI / ${formatBR(maxUi / 100, 1)} mL)</text>
      `;
    }

    // Cálculo principal e atualização da interface
    function calculate() {
      const vialMg = parseFloat(vialMgInput.value) || 0;
      const waterMl = parseFloat(waterMlInput.value) || 0;
      const doseMg = parseFloat(doseMgInput.value) || 0;
      const maxUi = parseInt(syringeSelect.value, 10) || 50;

      if (vialMg <= 0 || waterMl <= 0 || doseMg <= 0) return;

      const conc = vialMg / waterMl;
      const mlNeeded = doseMg / conc;
      const uiExact = mlNeeded * 100;
      const uiRounded = Math.round(uiExact);
      const totalDoses = vialMg / doseMg;

      resUiRounded.textContent = `${uiRounded} UI`;
      resUiExact.textContent = `Valor arredondado (exato: ${formatBR(uiExact, 1)} UI)`;
      resMl.textContent = `${formatBR(mlNeeded, 2)} mL`;
      resConc.textContent = `${formatBR(conc, conc % 1 === 0 ? 0 : 1)} mg/mL`;
      resDoses.textContent = `${formatBR(totalDoses, totalDoses % 1 === 0 ? 0 : 1)} doses`;

      if (uiRounded > maxUi) {
        alertBox.classList.remove('hidden');
        alertBox.textContent = maxUi < 100
          ? `Atenção: ${uiRounded} UI passa da seringa de ${maxUi} UI. Troque para a seringa de 100 UI.`
          : `Atenção: ${uiRounded} UI ultrapassa a capacidade máxima da seringa de 100 UI. Divida a aplicação.`;
      } else {
        alertBox.classList.add('hidden');
      }

      syringeCaption.innerHTML = `Pare a borracha preta na seta vermelha (<strong class="text-mimo-red">${uiRounded} UI</strong>).`;
      drawSyringe(maxUi, uiRounded);
    }

    // Eventos dos botões rápidos
    presetButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        setActivePreset(btn);
        currentName = btn.dataset.name;
        if (!btn.dataset.custom) {
          vialMgInput.value = btn.dataset.mg;
          waterMlInput.value = btn.dataset.ml;
          if (btn.dataset.syr) setActiveSyringe(btn.dataset.syr);
          setActiveTab(currentName.includes('Retatrutida') ? 'reta' : 'tirz');
        }
        calculate();
      });
    });

    // Eventos dos botões segmentados de seringa (30, 50, 100 UI)
    syringeButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        setActiveSyringe(btn.dataset.syr);
        calculate();
      });
    });

    // Eventos dos botões "Aplicar na calculadora" do Guia Rápido de Doses Iniciais
    applyDoseButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        const targetPreset = Array.from(presetButtons).find(p => p.dataset.name === btn.dataset.presetName);
        if (targetPreset) setActivePreset(targetPreset);

        currentName = btn.dataset.presetName;
        vialMgInput.value = btn.dataset.mg;
        waterMlInput.value = btn.dataset.ml;
        doseMgInput.value = btn.dataset.dose;
        setActiveSyringe(btn.dataset.syr);
        setActiveTab(currentName.includes('Retatrutida') ? 'reta' : 'tirz');
        calculate();

        // Rola suavemente até o resultado da seringa no celular
        document.getElementById('resUiRounded').scrollIntoView({ behavior: 'smooth', block: 'center' });
      });
    });

    // Quando o usuário altera mg ou mL manualmente, marca Personalizado
    [vialMgInput, waterMlInput].forEach(el => {
      el.addEventListener('input', () => {
        const customBtn = document.querySelector('.preset-btn[data-custom="true"]');
        setActivePreset(customBtn);
        currentName = 'Outro Frasco (Personalizado)';
        calculate();
      });
    });

    [doseMgInput, syringeSelect].forEach(el => {
      el.addEventListener('input', calculate);
      el.addEventListener('change', calculate);
    });

    tabTirz.addEventListener('click', () => setActiveTab('tirz'));
    tabReta.addEventListener('click', () => setActiveTab('reta'));

    // Copiar resumo para o WhatsApp usando execCommand('copy') para compatibilidade total
    copyBtn.addEventListener('click', () => {
      const msg =
        `*Guia MiMo — Resumo*\n` +
        `• Frasco: ${currentName}\n` +
        `• Água adicionada: ${waterMlInput.value.replace('.', ',')} mL\n` +
        `• Dose desejada: ${doseMgInput.value.replace('.', ',')} mg\n` +
        `• Puxar na seringa (U-100): *${resUiRounded.textContent}*\n` +
        `• Guardar na geladeira (2 °C a 8 °C), longe da luz.`;

      try {
        copyFallback.value = msg;
        copyFallback.select();
        copyFallback.setSelectionRange(0, 99999);
        document.execCommand('copy');
        copyBtnText.textContent = 'Resumo copiado!';
        setTimeout(() => {
          copyBtnText.textContent = 'Copiar resumo para o WhatsApp';
        }, 2000);
      } catch (e) {
        copyBtnText.textContent = 'Não foi possível copiar';
        setTimeout(() => {
          copyBtnText.textContent = 'Copiar resumo para o WhatsApp';
        }, 2000);
      }
    });

    // Inicialização
    renderTables();
    setActivePreset(presetButtons[0]);
    setActiveSyringe(50);
    calculate();
  </script>
</body>
</html>
