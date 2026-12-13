mkdir -p "$HOME/Desktop/wedding-site"
cat > "$HOME/Desktop/wedding-site/index.html" <<'WEDDING_HTML'
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#faf7f1">

  <title>Никита и Любовь — 07.07.2027</title>

  <style>
    /* Файл шрифта должен лежать рядом с index.html */
    @font-face {
      font-family: "July Magic";
      src: url("JulyMagicFont-ExtraBold.ttf") format("truetype");
      font-weight: normal;
      font-style: normal;
      font-display: swap;
    }

    :root {
      --milk: #faf7f1;
      --burgundy: #702b3b;
      --blue: #e8f0f2;
      --dark: #383333;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background: var(--milk);
      color: var(--dark);
      font-family: "July Magic", Georgia, serif;
      line-height: 1.7;
    }

    h1, h2, h3 {
      font-family: inherit;
      font-weight: normal;
      line-height: 1.2;
    }

    .container {
      width: min(100% - 40px, 760px);
      margin: 0 auto;
    }

    .hero {
      min-height: 90vh;
      display: flex;
      align-items: center;
      padding: 80px 0;
      text-align: center;
      background:
        radial-gradient(
          ellipse at top right,
          rgba(202, 219, 227, 0.7),
          transparent 55%
        ),
        var(--milk);
    }

    .eyebrow {
      color: var(--burgundy);
      font-size: 13px;
      letter-spacing: 3px;
      text-transform: uppercase;
    }

    .hero h1 {
      margin: 30px 0;
      color: var(--burgundy);
      font-size: clamp(52px, 11vw, 90px);
    }

    .hero h1 span {
      display: block;
      margin: 10px 0;
      font-size: 0.5em;
    }

    .hero-date {
      font-size: 25px;
      letter-spacing: 4px;
    }

    .hero-place {
      color: #665c5e;
    }

    section {
      padding: 75px 0;
    }

    .section-title {
      margin: 0 0 30px;
      color: var(--burgundy);
      font-size: clamp(34px, 7vw, 46px);
      text-align: center;
    }

    .intro {
      max-width: 590px;
      margin: 0 auto;
      font-size: 18px;
      text-align: center;
    }

    .signature {
      margin-top: 30px;
      color: var(--burgundy);
      font-size: 25px;
    }

    .blue-section {
      background: var(--blue);
    }

    .timeline {
      max-width: 540px;
      margin: 40px auto 0;
    }

    .timeline-item {
      display: grid;
      grid-template-columns: 90px 1fr;
      gap: 20px;
      align-items: center;
      padding: 24px 0;
      border-bottom: 1px solid rgba(112, 43, 59, 0.2);
    }

    .timeline-item:first-child {
      border-top: 1px solid rgba(112, 43, 59, 0.2);
    }

    .time {
      color: var(--burgundy);
      font-size: 28px;
    }

    .event {
      font-size: 18px;
    }

    .place-card {
      max-width: 590px;
      margin: 0 auto;
      padding: 40px 25px;
      border: 1px solid #d5bdc2;
      text-align: center;
    }

    .place-card h3 {
      margin: 0 0 15px;
      color: var(--burgundy);
      font-size: 32px;
    }

    .button {
      display: inline-block;
      margin-top: 18px;
      padding: 14px 26px;
      border: 1px solid var(--burgundy);
      background: var(--burgundy);
      color: #fff;
      font-size: 16px;
      text-decoration: none;
      transition: background 0.2s, color 0.2s;
    }

    .button:hover,
    .button:focus-visible {
      background: transparent;
      color: var(--burgundy);
    }

    .rsvp-text {
      max-width: 570px;
      margin: 0 auto 30px;
      font-size: 17px;
      text-align: center;
    }

    .deadline {
      color: var(--burgundy);
    }

    .form-wrap {
      max-width: 700px;
      margin: 0 auto;
      background: #fff;
    }

    .form-wrap iframe {
      display: block;
      width: 100%;
      height: 1427px;
      border: 0;
    }

    .form-link {
      margin: 25px 0 0;
      font-size: 15px;
      text-align: center;
    }

    .form-link a {
      color: var(--burgundy);
    }

    footer {
      padding: 45px 20px;
      color: var(--burgundy);
      font-size: 22px;
      text-align: center;
    }

    @media (max-width: 480px) {
      section {
        padding: 55px 0;
      }

      .timeline-item {
        grid-template-columns: 75px 1fr;
        gap: 10px;
      }

      .time {
        font-size: 24px;
      }

      .event {
        font-size: 16px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
    }
  </style>
</head>

<body>
  <header class="hero">
    <div class="container">
      <p class="eyebrow">Приглашение на свадьбу</p>

      <h1>
        Никита
        <span>&amp;</span>
        Любовь
      </h1>

      <p class="hero-date">07 · 07 · 2027</p>
      <p class="hero-place">Курган · «Охотник»</p>

      <a class="button" href="#rsvp">
        Подтвердить присутствие
      </a>
    </div>
  </header>

  <main>
    <section>
      <div class="container">
        <h2 class="section-title">Дорогие родные и друзья!</h2>

        <div class="intro">
          <p>
            В нашей жизни скоро произойдёт важное и радостное
            событие — мы станем семьёй!
          </p>

          <p>
            Будем счастливы разделить этот день с вами.
            Приглашаем вас на нашу свадьбу 7 июля 2027 года.
          </p>

          <p class="signature">
            С любовью, Никита и Любовь
          </p>
        </div>
      </div>
    </section>

    <section class="blue-section">
      <div class="container">
        <h2 class="section-title">Программа дня</h2>

        <div class="timeline">
          <div class="timeline-item">
            <div class="time">15:30</div>
            <div class="event">Сбор гостей</div>
          </div>

          <div class="timeline-item">
            <div class="time">16:00</div>
            <div class="event">Праздничный банкет</div>
          </div>

          <div class="timeline-item">
            <div class="time">22:00</div>
            <div class="event">Завершение вечера</div>
          </div>
        </div>
      </div>
    </section>

    <section>
      <div class="container">
        <h2 class="section-title">Место встречи</h2>

        <div class="place-card">
          <h3>«Охотник»</h3>
          <p>Город Курган, Болдинцево</p>

          <a
            class="button"
            href="https://go.2gis.com/xUibD"
            target="_blank"
            rel="noopener noreferrer"
          >
            Открыть карту и построить маршрут
          </a>
        </div>
      </div>
    </section>

    <section class="blue-section" id="rsvp">
      <div class="container">
        <h2 class="section-title">Ждём вашего ответа</h2>

        <p class="rsvp-text">
          Пожалуйста, подтвердите своё присутствие
          <span class="deadline">до 1 июня 2027 года</span>,
          чтобы мы могли всё подготовить.
        </p>

        <div class="form-wrap">
          <iframe
            title="Анкета гостя на свадьбу Никиты и Любови"
            src="https://docs.google.com/forms/d/e/1FAIpQLSeVO6vHlJbaPf-M5I9mbHattFIDDMarxaJT8ucuWPK_8oY_lg/viewform?embedded=true"
            width="640"
            height="1427"
          >Загрузка анкеты…</iframe>
        </div>

        <p class="form-link">
          Если анкета не отображается,
          <a
            href="https://docs.google.com/forms/d/e/1FAIpQLSeVO6vHlJbaPf-M5I9mbHattFIDDMarxaJT8ucuWPK_8oY_lg/viewform"
            target="_blank"
            rel="noopener noreferrer"
          >откройте её в отдельной вкладке</a>.
        </p>
      </div>
    </section>
  </main>

  <footer>
    Никита &amp; Любовь · 07.07.2027
  </footer>
</body>
</html>
WEDDING_HTML
open -a Safari "$HOME/Desktop/wedding-site/index.html"
