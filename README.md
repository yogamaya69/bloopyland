<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bloopy Fun Squishy | Em Construção</title>

  <style>
    :root {
      --yellow: #ffc400;
      --orange: #ff9f1c;
      --cream: #fff7e6;
      --brown: #7a4a1f;
      --dark: #1d1d1d;
      --pink: #ff8fb3;
      --blue: #bfe9ff;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      font-family: Arial, Helvetica, sans-serif;
      background:
        radial-gradient(circle at top left, #d8f4ff 0%, transparent 35%),
        radial-gradient(circle at bottom right, #ffe1a8 0%, transparent 35%),
        linear-gradient(180deg, #fffdf8 0%, #fff3d8 100%);
      color: var(--dark);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 32px 18px;
      overflow-x: hidden;
    }

    .page {
      width: 100%;
      max-width: 1100px;
      text-align: center;
      position: relative;
    }

    .badge {
      display: inline-block;
      background: #ffffff;
      color: var(--brown);
      padding: 10px 20px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 14px;
      letter-spacing: 1px;
      text-transform: uppercase;
      box-shadow: 0 8px 22px rgba(122, 74, 31, 0.12);
      margin-bottom: 28px;
    }

    .logo {
      margin-bottom: 30px;
      line-height: 0.9;
      user-select: none;
    }

    .logo .mystery {
      display: block;
      font-size: clamp(54px, 10vw, 130px);
      font-weight: 900;
      color: #ffffff;
      letter-spacing: -4px;
      text-transform: uppercase;
      text-shadow:
        0 4px 0 #f4dfb8,
        0 8px 0 #e7c06a,
        0 16px 30px rgba(0, 0, 0, 0.22);
      transform: rotate(-2deg);
    }

    .logo .dumpling {
      display: block;
      font-size: clamp(42px, 7vw, 90px);
      font-weight: 900;
      color: var(--yellow);
      letter-spacing: -2px;
      text-transform: uppercase;
      text-shadow:
        0 4px 0 #e89a00,
        0 8px 0 #c87800,
        0 16px 26px rgba(0, 0, 0, 0.20);
      margin-top: 8px;
    }

    .card {
      background: rgba(255, 255, 255, 0.82);
      backdrop-filter: blur(14px);
      border-radius: 36px;
      padding: clamp(28px, 5vw, 58px);
      box-shadow:
        0 30px 80px rgba(122, 74, 31, 0.16),
        inset 0 0 0 2px rgba(255, 255, 255, 0.7);
      position: relative;
      overflow: hidden;
    }

    .card::before {
      content: "";
      position: absolute;
      width: 260px;
      height: 260px;
      background: radial-gradient(circle, rgba(255, 196, 0, 0.35), transparent 70%);
      top: -90px;
      right: -80px;
      border-radius: 50%;
    }

    .card::after {
      content: "";
      position: absolute;
      width: 220px;
      height: 220px;
      background: radial-gradient(circle, rgba(255, 143, 179, 0.25), transparent 70%);
      bottom: -90px;
      left: -80px;
      border-radius: 50%;
    }

    .content {
      position: relative;
      z-index: 2;
    }

    h1 {
      font-size: clamp(30px, 5vw, 56px);
      color: var(--brown);
      margin-bottom: 18px;
      font-weight: 900;
    }

    p {
      max-width: 780px;
      margin: 0 auto;
      font-size: clamp(17px, 2.2vw, 22px);
      line-height: 1.55;
      color: #3b2b1f;
    }

    .highlight {
      color: var(--orange);
      font-weight: 900;
    }

    .soon {
      margin: 34px auto 0;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: var(--yellow);
      color: #3b2600;
      padding: 16px 28px;
      border-radius: 999px;
      font-weight: 900;
      font-size: clamp(16px, 2vw, 20px);
      box-shadow:
        0 8px 0 #d98a00,
        0 18px 28px rgba(216, 138, 0, 0.22);
    }

    .dumpling-character {
      width: 150px;
      height: 120px;
      margin: 38px auto 0;
      background: linear-gradient(180deg, #ffd35b 0%, #ffad19 100%);
      border-radius: 55% 55% 48% 48%;
      box-shadow:
        inset -12px -16px 20px rgba(186, 103, 0, 0.18),
        inset 10px 12px 22px rgba(255, 255, 255, 0.35),
        0 18px 32px rgba(122, 74, 31, 0.22);
      position: relative;
    }

    .dumpling-character::before {
      content: "";
      position: absolute;
      top: -8px;
      left: 50%;
      width: 52px;
      height: 28px;
      transform: translateX(-50%);
      border-radius: 50%;
      background:
        radial-gradient(circle at 50% 0%, #ffe38a 0 35%, transparent 36%),
        linear-gradient(90deg, transparent 0 15%, rgba(168, 92, 0, 0.14) 16% 18%, transparent 19% 31%, rgba(168, 92, 0, 0.14) 32% 34%, transparent 35% 100%);
    }

    .eye {
      position: absolute;
      top: 48px;
      width: 22px;
      height: 22px;
      background: #1d1d1d;
      border-radius: 50%;
      box-shadow: inset 5px 5px 0 rgba(255,255,255,0.85);
    }

    .eye.left {
      left: 38px;
    }

    .eye.right {
      right: 38px;
    }

    .smile {
      position: absolute;
      left: 50%;
      top: 66px;
      width: 28px;
      height: 16px;
      border-bottom: 4px solid #9c5a00;
      border-radius: 0 0 30px 30px;
      transform: translateX(-50%);
    }

    .cheek {
      position: absolute;
      top: 72px;
      width: 24px;
      height: 12px;
      background: var(--pink);
      border-radius: 50%;
      opacity: 0.8;
    }

    .cheek.left {
      left: 20px;
    }

    .cheek.right {
      right: 20px;
    }

    footer {
      margin-top: 28px;
      font-size: 14px;
      color: #7a4a1f;
      font-weight: 700;
    }

    @media (max-width: 600px) {
      .logo .mystery {
        letter-spacing: -2px;
      }

      .card {
        border-radius: 28px;
      }

      .soon {
        width: 100%;
        justify-content: center;
      }
    }
  </style>
</head>

<body>
  <main class="page">
    <div class="badge">Bloopy Fun Squishy</div>

    <div class="logo" aria-label="Mystery Dumpling">
      <span class="mystery">Mystery</span>
      <span class="dumpling">Dumpling</span>
    </div>

    <section class="card">
      <div class="content">
        <h1>Estamos preparando algo especial!</h1>

        <p>
          O site da <strong>Bloopy Fun Squishy</strong> ainda está em construção.
          Estamos cuidando de cada detalhe para trazer uma experiência divertida,
          fofa e cheia de surpresas para você conhecer o universo
          <span class="highlight">Mystery Dumpling</span>.
        </p>

        <div class="soon">🥟 Em breve no Brasil ✨</div>

        <div class="dumpling-character">
          <span class="eye left"></span>
          <span class="eye right"></span>
          <span class="cheek left"></span>
          <span class="cheek right"></span>
          <span class="smile"></span>
        </div>
      </div>
    </section>

    <footer>
      © Bloopy Fun Squishy — Todos os direitos reservados.
    </footer>
  </main>
</body>
</html>
