<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Crazy Fun from RMS – Super Tendência. Absurdamente Viral.</title>
  <meta name="description" content="Crazy Fun from RMS – Mystery Dumplings. Super Tendência. Absurdamente Viral." />

  <!-- Tailwind CSS via CDN (sem build necessária) -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Lucide Icons via CDN -->
  <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>

  <style>
    /* ── Fonte ── */
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap');

    * { font-family: 'Inter', system-ui, sans-serif; box-sizing: border-box; }

    /* ── Animação do sunburst ── */
    @keyframes spin-slow { to { transform: rotate(360deg); } }
    .animate-spin-slow { animation: spin-slow 40s linear infinite; }

    .sunburst {
      background: repeating-conic-gradient(
        from 0deg,
        transparent 0deg,
        transparent 10deg,
        rgba(255,255,255,0.12) 10deg,
        rgba(255,255,255,0.12) 20deg
      );
    }

    /* ── Animação suave do logo ── */
    @keyframes float {
      0%, 100% { transform: rotate(-3deg) translateY(0); }
      50%       { transform: rotate(-3deg) translateY(-5px); }
    }
    .logo-float { animation: float 4s ease-in-out infinite; }
    .logo-float:hover { animation: none; transform: rotate(0deg); transition: transform .3s ease; }

    /* ── Efeito shimmer no banner placeholder ── */
    @keyframes shimmer {
      0%   { background-position: -400px 0; }
      100% { background-position:  400px 0; }
    }
    .shimmer {
      background: linear-gradient(90deg, rgba(255,255,255,0) 0%, rgba(255,255,255,0.07) 50%, rgba(255,255,255,0) 100%);
      background-size: 400px 100%;
      animation: shimmer 2.5s infinite linear;
    }

    /* ── Scrollbar discreta ── */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #1a0b3b; }
    ::-webkit-scrollbar-thumb { background: #9d36d4; border-radius: 3px; }

    /* ── Glow no botão de redes sociais no hover ── */
    .social-icon { transition: color .2s, filter .2s; }
    .social-icon:hover { color: #fff; filter: drop-shadow(0 0 6px #f472b6); }

    /* ── Nav link ativo ── */
    .nav-active { border-bottom: 2px solid #ec4899; color: #fff; padding-bottom: 2px; }
  </style>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              dark:   '#1a0b3b',
              deeper: '#1f0a59',
              mid:    '#2f1385',
              purple: '#6525c9',
              violet: '#9d36d4',
              pink:   '#ec4899',
            }
          }
        }
      }
    }
  </script>
</head>

<body class="min-h-screen bg-[#1a0b3b] flex items-center justify-center p-2 md:p-6 text-white antialiased">

  <!-- ─── Container Principal ─── -->
  <div class="w-full max-w-7xl bg-gradient-to-br from-[#2f1385] via-[#6525c9] to-[#9d36d4]
              rounded-2xl md:rounded-[2rem] shadow-2xl relative overflow-hidden flex flex-col min-h-[90vh]">

    <!-- Sunburst de fundo -->
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2
                w-[200%] h-[200%] sunburst animate-spin-slow pointer-events-none opacity-50"></div>

    <!-- Overlay suavizador -->
    <div class="absolute inset-0 bg-gradient-to-t from-transparent via-[#6525c9]/25 to-[#2f1385]/80
                pointer-events-none"></div>

    <!-- ─── Header / Navegação ─── -->
    <header class="relative z-30 flex items-center justify-between
                   bg-[#1f0a59] mx-4 mt-4 px-5 py-4 rounded-xl shadow-lg">

      <!-- Logo + Tagline -->
      <div class="flex items-center gap-4">

        <!-- Logo SVG (com fallback elegante) -->
        <img
          id="logo-img"
          src="logo.svg"
          alt="Crazy Fun from RMS"
          class="h-14 md:h-18 w-auto logo-float drop-shadow-lg cursor-pointer select-none"
          onerror="handleLogoError()"
        />

        <!-- Fallback quando logo.svg não existe -->
        <div id="logo-fallback" style="display:none;"
          class="flex items-center gap-2 bg-purple-900/50 border border-dashed border-white/30
                 px-4 py-2 rounded-lg logo-float cursor-default select-none">
          <span class="text-pink-300 font-mono text-xs font-bold tracking-wider">logo.svg</span>
        </div>

        <!-- Tagline (só desktop) -->
        <div class="hidden lg:block border-l border-purple-400/30 pl-4">
          <p class="text-pink-300 font-bold text-[10px] uppercase tracking-[.2em]">Super Tendência.</p>
          <p class="text-white   font-bold text-[10px] uppercase tracking-[.2em]">Absurdamente Viral.</p>
        </div>
      </div>

      <!-- Nav + Sociais + Menu mobile -->
      <div class="flex items-center gap-5">

        <!-- Nav links (desktop) -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-bold tracking-wide">
          <a href="#" class="nav-active hover:text-pink-400 transition-colors">INÍCIO</a>
          <a href="#" class="text-gray-300 hover:text-white transition-colors">OS DUMPLINGS</a>
          <a href="#" class="text-gray-300 hover:text-white transition-colors">NOVIDADES</a>
        </nav>

        <!-- Ícones sociais -->
        <div class="flex items-center gap-4 text-pink-400">
          <a href="#" aria-label="TikTok"    class="social-icon"><i data-lucide="music-2"   class="w-5 h-5"></i></a>
          <a href="#" aria-label="Instagram" class="social-icon"><i data-lucide="instagram" class="w-5 h-5"></i></a>
          <a href="#" aria-label="YouTube"   class="social-icon"><i data-lucide="youtube"   class="w-5 h-5"></i></a>
        </div>

        <!-- Botão menu mobile -->
        <button
          id="menu-btn"
          aria-label="Abrir menu"
          aria-expanded="false"
          class="md:hidden text-white hover:text-pink-400 transition-colors"
          onclick="toggleMenu()"
        >
          <i data-lucide="menu" class="w-6 h-6"></i>
        </button>
      </div>
    </header>

    <!-- Menu Mobile (dropdown) -->
    <div id="mobile-menu"
         class="relative z-30 hidden flex-col gap-3 bg-[#1f0a59]/95 mx-4 mt-1 px-6 py-5
                rounded-xl shadow-lg text-sm font-bold tracking-wide md:hidden">
      <a href="#" class="text-pink-400 border-b border-purple-700/40 pb-3">INÍCIO</a>
      <a href="#" class="text-gray-300 hover:text-white transition-colors border-b border-purple-700/40 pb-3">OS DUMPLINGS</a>
      <a href="#" class="text-gray-300 hover:text-white transition-colors">NOVIDADES</a>
    </div>

    <!-- ─── Área Principal do Banner ─── -->
    <main class="relative z-20 flex-1 flex flex-col items-center justify-center p-4 md:p-10 w-full min-h-[500px]">

      <!-- Banner (imagem real) -->
      <img
        id="banner-img"
        src="banner01.png"
        alt="Banner Mystery Dumplings"
        class="w-full h-auto max-h-[780px] object-contain relative z-10 drop-shadow-2xl
               rounded-2xl"
        onerror="handleBannerError()"
      />

      <!-- Placeholder quando banner01.png não existe -->
      <div id="banner-fallback" style="display:none;"
           class="relative w-full min-h-[400px] md:min-h-[550px] flex flex-col items-center justify-center
                  border-2 border-dashed border-white/20 rounded-3xl bg-white/5 backdrop-blur-sm
                  text-white/80 text-center p-8 overflow-hidden">

        <!-- shimmer decorativo -->
        <div class="absolute inset-0 shimmer rounded-3xl pointer-events-none"></div>

        <!-- Ícone upload -->
        <svg class="w-16 h-16 mb-5 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
                d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/>
        </svg>

        <h2 class="font-black text-2xl md:text-4xl mb-3 tracking-tight">Área do Banner</h2>
        <p class="text-base md:text-lg font-medium max-w-md mb-5 opacity-80">
          Salve a arte final no repositório com o nome exato:
        </p>
        <span class="font-mono bg-purple-900/60 border border-purple-400/30 px-6 py-2 rounded-xl
                     text-pink-300 text-xl md:text-2xl font-bold tracking-tight shadow-inner">
          banner01.png
        </span>
      </div>

    </main>

  </div><!-- /container -->

  <!-- ─── Scripts ─── -->
  <script>
    // Inicializa ícones Lucide
    lucide.createIcons();

    // ── Fallback: Logo ──
    function handleLogoError() {
      document.getElementById('logo-img').style.display = 'none';
      document.getElementById('logo-fallback').style.display = 'flex';
    }

    // ── Fallback: Banner ──
    function handleBannerError() {
      document.getElementById('banner-img').style.display = 'none';
      document.getElementById('banner-fallback').style.display = 'flex';
    }

    // ── Menu Mobile ──
    function toggleMenu() {
      const menu = document.getElementById('mobile-menu');
      const btn  = document.getElementById('menu-btn');
      const open = menu.classList.toggle('hidden');
      menu.classList.toggle('flex', !open);
      btn.setAttribute('aria-expanded', String(!open));
    }

    // Fecha menu ao clicar em qualquer link dentro dele
    document.querySelectorAll('#mobile-menu a').forEach(link => {
      link.addEventListener('click', () => {
        document.getElementById('mobile-menu').classList.add('hidden');
        document.getElementById('mobile-menu').classList.remove('flex');
        document.getElementById('menu-btn').setAttribute('aria-expanded', 'false');
      });
    });
  </script>

</body>
</html>
