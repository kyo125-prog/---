
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Little Something For You</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-rose: #b85d67;
      --bg-rose-dark: #9e4953;
      --bear-color: #9c4a53;
      --bear-highlight: #c9727b;
      --cream: #fff7f7;
      --cream-soft: rgba(255, 247, 247, 0.88);
      --text-light: #fff9f9;
      --text-muted: rgba(255, 244, 245, 0.85);
      --accent-pink: #ff8fa3;
      --shadow-soft: 0 12px 30px rgba(68, 18, 25, 0.22);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background-color: var(--bg-rose);
      color: var(--text-light);
      font-family: 'Cormorant Garamond', Georgia, serif;
      overflow-x: hidden;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 28px 18px;
    }

    /* Scattered Teddy Bear Pattern Background */
    .bear-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .bg-bear {
      position: absolute;
      opacity: 0.42;
      filter: drop-shadow(0 4px 10px rgba(65, 16, 23, 0.12));
      user-select: none;
    }

    /* App Container & Screen Transitions */
    .app-shell {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 780px;
      min-height: 76vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .screen {
      display: none;
      width: 100%;
      flex-direction: column;
      align-items: center;
      text-align: center;
      animation: fadeSlideIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .screen.active {
      display: flex;
    }

    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(14px) scale(0.985);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    /* Typography */
    .script-title {
      font-family: 'Caveat', cursive;
      font-size: clamp(2.8rem, 6.5vw, 4.4rem);
      font-weight: 600;
      line-height: 1.05;
      color: var(--text-light);
      text-shadow: 0 3px 14px rgba(72, 18, 25, 0.22);
    }

    .subtitle {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1rem, 2.2vw, 1.3rem);
      color: var(--text-muted);
      margin-top: 6px;
      letter-spacing: 0.02em;
    }

    /* Welcome Screen */
    .tap-btn {
      margin-top: 12px;
      background: none;
      border: none;
      color: var(--text-light);
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.95rem;
      letter-spacing: 0.06em;
      cursor: pointer;
      padding: 8px 18px;
      border-radius: 999px;
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .tap-btn:hover {
      background: rgba(255, 255, 255, 0.12);
      transform: translateY(-2px);
    }

    .hero-cat {
      width: clamp(190px, 34vw, 250px);
      height: auto;
      margin: 14px 0 4px;
      cursor: pointer;
      transition: transform 0.25s ease;
      animation: gentleFloat 3.2s ease-in-out infinite;
    }

    .hero-cat:hover {
      transform: scale(1.04);
    }

    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }

    /* Menu Screen */
    .menu-grid {
      margin-top: 42px;
      width: 100%;
      display: grid;
      grid-template-columns: repeat(3, minmax(150px, 1fr));
      gap: 24px;
      align-items: end;
    }

    @media (max-width: 600px) {
      .menu-grid {
        grid-template-columns: 1fr;
        gap: 28px;
        max-width: 280px;
      }
    }

    .menu-card {
      background: transparent;
      border: none;
      color: var(--text-light);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      transition: transform 0.25s ease;
    }

    .menu-card:hover {
      transform: translateY(-7px);
    }

    .menu-card svg {
      width: 128px;
      height: 128px;
      filter: drop-shadow(0 10px 18px rgba(64, 15, 22, 0.22));
    }

    .menu-card span {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.25rem;
      font-weight: 600;
      color: var(--text-light);
    }

    /* Realistic Flowers Screen */
    .flower-stage {
      width: 235px;
      height: 235px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 18px auto 14px;
      border-radius: 26px;
      overflow: hidden;
      position: relative;
      box-shadow: 0 16px 34px rgba(54, 11, 18, 0.32);
      border: 2px solid rgba(255, 244, 245, 0.38);
      background: #a44d57;
    }

    .flower-stage img,
    .flower-stage svg {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      animation: popIn 0.45s ease;
    }

    .flower-vignette {
      position: absolute;
      inset: 0;
      pointer-events: none;
      box-shadow: inset 0 0 28px rgba(138, 62, 71, 0.45);
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(1.05); }
      to { opacity: 1; transform: scale(1); }
    }

    .flower-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.55rem;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .flower-caption {
      max-width: 460px;
      font-size: clamp(1.15rem, 2.5vw, 1.45rem);
      line-height: 1.45;
      color: var(--cream);
    }

    /* Circular Nav Arrows */
    .nav-controls {
      margin-top: 26px;
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .circle-btn {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      border: none;
      background: rgba(255, 240, 242, 0.78);
      color: var(--bg-rose-dark);
      font-size: 1.15rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 16px rgba(60, 12, 18, 0.2);
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .circle-btn:hover {
      background: #ffffff;
      transform: scale(1.08);
    }

    /* Song Screen with YouTube Embed & Links */
    .song-showcase {
      position: relative;
      margin: 26px auto 12px;
      width: 100%;
      max-width: 480px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }

    .yt-embed-wrap {
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: 14px;
      overflow: hidden;
      box-shadow: var(--shadow-soft);
      border: 2px solid rgba(255, 255, 255, 0.25);
      background: #1a1214;
    }

    .yt-embed-wrap iframe {
      width: 100%;
      height: 100%;
      border: 0;
    }

    .song-meta-box {
      width: 100%;
      background: rgba(255, 247, 247, 0.14);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-radius: 14px;
      padding: 14px 18px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
    }

    .song-title-main {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-light);
    }

    .song-artist {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .yt-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin-top: 4px;
    }

    .yt-link-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 9px 16px;
      border-radius: 999px;
      background: #ff0033;
      color: #ffffff;
      text-decoration: none;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.85rem;
      font-weight: 600;
      box-shadow: 0 6px 14px rgba(45, 8, 14, 0.28);
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .yt-link-btn:hover {
      background: #e0002c;
      transform: translateY(-2px);
    }

    .song-switch-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
    }

    .song-chip {
      border: 1px solid rgba(255, 255, 255, 0.35);
      background: rgba(255, 247, 247, 0.12);
      color: var(--text-light);
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.78rem;
      padding: 6px 12px;
      border-radius: 999px;
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease;
    }

    .song-chip.active,
    .song-chip:hover {
      background: var(--cream);
      color: var(--bg-rose-dark);
      font-weight: 600;
    }

    /* Love Letter Screen */
    .letter-body {
      max-width: 560px;
      margin-top: 22px;
      display: flex;
      flex-direction: column;
      gap: 18px;
      font-size: clamp(1.08rem, 2.2vw, 1.28rem);
      line-height: 1.55;
      color: var(--cream);
      text-align: center;
    }

    .continue-link {
      margin-top: 24px;
      background: none;
      border: none;
      color: var(--text-light);
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.35rem;
      cursor: pointer;
      padding: 6px 16px;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }

    .continue-link:hover {
      transform: translateY(-2px);
      opacity: 0.85;
    }

    /* Dramatic Confession / Question Screen */
    .dramatic-line {
      font-size: clamp(2rem, 5vw, 3.2rem);
      font-weight: 600;
      line-height: 1.25;
      color: var(--text-light);
      text-shadow: 0 4px 16px rgba(64, 15, 22, 0.22);
      max-width: 620px;
    }

    .choice-row {
      margin-top: 28px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 18px;
      flex-wrap: wrap;
      position: relative;
      min-height: 90px;
      width: 100%;
    }

    .choice-btn {
      min-width: 132px;
      padding: 12px 26px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.65);
      background: linear-gradient(180deg, #f3e6e8 0%, #c7b2b6 100%);
      color: #4f2b31;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.95rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(58, 13, 19, 0.24);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .choice-btn:hover {
      transform: translateY(-3px) scale(1.03);
      box-shadow: 0 12px 24px rgba(58, 13, 19, 0.32);
    }

    .or-badge {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: rgba(255, 214, 220, 0.55);
      color: #6c2731;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.8rem;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .back-text-btn {
      margin-top: 28px;
      background: none;
      border: none;
      color: var(--text-muted);
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      cursor: pointer;
      transition: color 0.2s ease;
    }

    .back-text-btn:hover {
      color: var(--text-light);
    }

    .yes-celebration {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
    }

    .yes-celebration .script-title {
      font-size: clamp(3rem, 7vw, 4.6rem);
    }

    .yes-celebration svg {
      width: 195px;
      height: 195px;
      animation: gentleFloat 2.6s ease-in-out infinite;
    }

    .thank-you-text {
      font-size: 1.45rem;
      color: var(--cream);
    }
  </style>
</head>
<body>
  <!-- Scattered Background Teddy Bears -->
  <div class="bear-bg" id="bearBg" aria-hidden="true"></div>

  <main class="app-shell">
    <!-- 1. Landing Screen -->
    <section class="screen active" id="screen-welcome">
      <h1 class="script-title">A little something for you</h1>
      <p class="subtitle">When secrets are meant to be known</p>

      <svg class="hero-cat" id="heroCat" viewBox="0 0 240 230" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Cute white cat">
        <path d="M56 98L46 38L102 68Z" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5" stroke-linejoin="round"/>
        <path d="M62 88L55 50L90 70Z" fill="#F6B8C4"/>
        <path d="M184 98L194 38L138 68Z" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5" stroke-linejoin="round"/>
        <path d="M178 88L185 50L150 70Z" fill="#F6B8C4"/>
        <ellipse cx="120" cy="118" rx="68" ry="56" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5"/>
        <ellipse cx="73" cy="128" rx="14" ry="8.5" fill="#FF9EB5" opacity="0.8"/>
        <ellipse cx="167" cy="128" rx="14" ry="8.5" fill="#FF9EB5" opacity="0.8"/>
        <circle cx="94" cy="114" r="7" fill="#3C242A"/>
        <circle cx="92" cy="111.5" r="2.2" fill="#FFFFFF"/>
        <circle cx="146" cy="114" r="7" fill="#3C242A"/>
        <circle cx="144" cy="111.5" r="2.2" fill="#FFFFFF"/>
        <path d="M115 123C115 126 125 126 125 123" stroke="#3C242A" stroke-width="3.5" stroke-linecap="round"/>
        <path d="M112 131C115 135 120 135 120 130C120 135 125 135 128 131" stroke="#3C242A" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
        <ellipse cx="86" cy="176" rx="18" ry="13" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5"/>
        <ellipse cx="154" cy="176" rx="18" ry="13" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5"/>
        <circle cx="48" cy="122" r="7" fill="#FFD166"/>
        <circle cx="41" cy="117" r="6" fill="#FFFDF9"/>
        <circle cx="55" cy="117" r="6" fill="#FFFDF9"/>
        <circle cx="41" cy="127" r="6" fill="#FFFDF9"/>
        <circle cx="55" cy="127" r="6" fill="#FFFDF9"/>
        <circle cx="48" cy="122" r="4.5" fill="#FF9F1C"/>
        <path d="M192 94C192 89 199 87 202 91C205 87 212 89 212 94C212 100 202 106 202 106C202 106 192 100 192 94Z" fill="#FF758F"/>
        <path d="M184 146C184 142 189 140 191 143C193 140 198 142 198 146C198 150 191 154 191 154C191 154 184 150 184 146Z" fill="#90E0EF"/>
      </svg>

      <button class="tap-btn" id="tapHereBtn" type="button">Tap here</button>
    </section>

    <!-- 2. Main Menu Screen -->
    <section class="screen" id="screen-menu">
      <h2 class="script-title">A little something for you</h2>
      <p class="subtitle">When secrets are meant to be known</p>

      <div class="menu-grid">
        <button class="menu-card" id="openFlowersBtn" type="button">
          <svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M46 86L70 124L94 86Z" fill="#F8E1E7" stroke="#E5B8C3" stroke-width="2"/>
            <path d="M54 88L70 116L86 88Z" fill="#FFF5F7"/>
            <circle cx="52" cy="64" r="16" fill="#FF9EBB"/>
            <circle cx="88" cy="64" r="16" fill="#FF9EBB"/>
            <circle cx="70" cy="46" r="17" fill="#FFC2D1"/>
            <circle cx="70" cy="70" r="16" fill="#FFB3C6"/>
            <circle cx="70" cy="58" r="6" fill="#FFE5EC"/>
            <path d="M36 74C30 62 42 52 50 62" stroke="#588157" stroke-width="5" stroke-linecap="round"/>
            <path d="M104 74C110 62 98 52 90 62" stroke="#588157" stroke-width="5" stroke-linecap="round"/>
            <path d="M63 88C67 93 73 93 77 88" stroke="#D88C9A" stroke-width="4" stroke-linecap="round"/>
          </svg>
          <span>Flowers for you</span>
        </button>

        <button class="menu-card" id="openLetterBtn" type="button">
          <svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="24" y="42" width="92" height="60" rx="8" fill="#F7EAE4" stroke="#DFC3B8" stroke-width="2.5"/>
            <path d="M26 45L70 76L114 45" stroke="#DFC3B8" stroke-width="2.5" stroke-linejoin="round"/>
            <path d="M26 100L58 72" stroke="#DFC3B8" stroke-width="2"/>
            <path d="M114 100L82 72" stroke="#DFC3B8" stroke-width="2"/>
            <path d="M84 82C84 78 90 76 93 80C96 76 102 78 102 82C102 88 93 93 93 93C93 93 84 88 84 82Z" fill="#E63946"/>
          </svg>
          <span>My love letter</span>
        </button>

        <button class="menu-card" id="openSongBtn" type="button">
          <svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="44" cy="36" r="14" fill="#D8A48F" stroke="#B57F6A" stroke-width="3"/>
            <circle cx="96" cy="36" r="14" fill="#D8A48F" stroke="#B57F6A" stroke-width="3"/>
            <circle cx="70" cy="64" r="30" fill="#E3B5A4" stroke="#B57F6A" stroke-width="3"/>
            <ellipse cx="70" cy="102" rx="26" ry="24" fill="#E3B5A4" stroke="#B57F6A" stroke-width="3"/>
            <circle cx="60" cy="60" r="3.5" fill="#4A2E35"/>
            <circle cx="80" cy="60" r="3.5" fill="#4A2E35"/>
            <ellipse cx="70" cy="67" rx="5" ry="3.5" fill="#4A2E35"/>
            <path d="M58 92H82V104H58V92Z" fill="#FFF8F8" opacity="0.85"/>
          </svg>
          <span>A song for you</span>
        </button>
      </div>
    </section>

    <!-- 3. Realistic Flowers Screen -->
    <section class="screen" id="screen-flowers">
      <div class="flower-stage">
        <div id="flowerMedia" style="width:100%;height:100%;"></div>
        <div class="flower-vignette"></div>
      </div>
      <div class="flower-name" id="flowerName"></div>
      <p class="flower-caption" id="flowerCaption"></p>
      <div class="nav-controls">
        <button class="circle-btn" id="flowerPrevBtn" type="button" aria-label="Previous flower">←</button>
        <button class="circle-btn" id="flowerNextBtn" type="button" aria-label="Next flower">→</button>
      </div>
    </section>

    <!-- 4. Song Screen (YouTube Links & Player) -->
    <section class="screen" id="screen-song">
      <h2 class="script-title">This song is for you!</h2>

      <div class="song-showcase">
        <div class="song-switch-row" id="songChips"></div>

        <div class="yt-embed-wrap">
          <iframe
            id="ytFrame"
            src=""
            title="YouTube song player"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
          ></iframe>
        </div>

        <div class="song-meta-box">
          <div class="song-title-main" id="songTitle"></div>
          <div class="song-artist" id="songArtist"></div>
          <div class="yt-actions">
            <a
              id="ytWatchLink"
              class="yt-link-btn"
              href="https://www.youtube.com"
              target="_blank"
              rel="noopener noreferrer"
            >
              ▶ Open on YouTube
            </a>
          </div>
        </div>
      </div>

      <div class="nav-controls">
        <button class="circle-btn" id="songBackBtn" type="button" aria-label="Back to menu">←</button>
      </div>
    </section>

    <!-- 5. Love Letter Screen -->
    <section class="screen" id="screen-letter">
      <h2 class="script-title">A little something for you</h2>
      <p class="subtitle">When secrets are meant to be known</p>

      <div class="letter-body">
        <p>
          I wanted to take some time to put my thoughts into words, because what I have to tell you is incredibly important to me. Over the past moments, you have become such a meaningful part of my world. Every conversation we share and every moment I get to spend with you has quickly become a favorite part of my day.
        </p>
        <p>
          The truth is, my feelings for you have grown into something much deeper than just a simple crush. I admire the person you are—your kindness, your energy, and the effortless way you bring a smile to my face without even trying. You mean more to me than you might realize, and I can't keep these feelings to myself anymore.
        </p>
        <p>
          Because you are so special to me, I want to do things right. I would be honored if you would allow me the chance to court you. There is absolutely no pressure for you to answer right away, but I wanted to be completely honest about where my heart is.
        </p>
      </div>

      <button class="continue-link" id="continueToQuestionBtn" type="button">continue</button>
    </section>

    <!-- 6. Dramatic Question & Answer Screen -->
    <section class="screen" id="screen-question">
      <div id="dramaticStage" class="dramatic-line"></div>

      <div id="choiceStage" style="display: none; width: 100%; flex-direction: column; align-items: center;">
        <h2 class="dramatic-line">What will be the answer...?</h2>
        <div class="choice-row" id="choiceRow">
          <button class="choice-btn" id="yesBtn" type="button">YES!</button>
          <span class="or-badge">OR</span>
          <button class="choice-btn" id="noBtn" type="button">NO..</button>
        </div>
        <button class="back-text-btn" id="questionBackBtn" type="button">Back</button>
      </div>

      <div id="yesStage" class="yes-celebration" style="display: none;">
        <h2 class="script-title" id="yesHeadline">YESS!!</h2>
        <svg viewBox="0 0 220 210" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M58 92L48 40L98 66Z" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5" stroke-linejoin="round"/>
          <path d="M162 92L172 40L122 66Z" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5" stroke-linejoin="round"/>
          <ellipse cx="110" cy="112" rx="60" ry="50" fill="#FFF8F8" stroke="#4A2E35" stroke-width="5"/>
          <ellipse cx="70" cy="120" rx="12" ry="7.5" fill="#FF9EB5" opacity="0.8"/>
          <ellipse cx="150" cy="120" rx="12" ry="7.5" fill="#FF9EB5" opacity="0.8"/>
          <path d="M84 106C88 101 94 101 98 106" stroke="#3C242A" stroke-width="4" stroke-linecap="round"/>
          <path d="M122 106C126 101 132 101 136 106" stroke="#3C242A" stroke-width="4" stroke-linecap="round"/>
          <path d="M104 122C107 126 113 126 116 122" stroke="#3C242A" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M76 144C76 135 89 131 96 139C103 131 116 135 116 144C116 156 96 168 96 168C96 168 76 156 76 144Z" fill="#FF758F" stroke="#4A2E35" stroke-width="4"/>
          <ellipse cx="74" cy="154" rx="14" ry="10" fill="#FFF8F8" stroke="#4A2E35" stroke-width="4.5"/>
          <ellipse cx="136" cy="154" rx="14" ry="10" fill="#FFF8F8" stroke="#4A2E35" stroke-width="4.5"/>
        </svg>
        <p class="thank-you-text">Thank you so much!</p>
        <button class="circle-btn" id="yesBackBtn" type="button" style="margin-top: 12px;" aria-label="Back to menu">←</button>
      </div>
    </section>
  </main>

  <script>
    // 1. Populate Scattered Teddy Bears in Background
    (function renderBackgroundBears() {
      const container = document.getElementById('bearBg');
      const placements = [
        { top: '3%', left: '4%', size: 125, rot: -16 },
        { top: '6%', left: '34%', size: 110, rot: 14 },
        { top: '5%', left: '68%', size: 130, rot: -12 },
        { top: '28%', left: '16%', size: 120, rot: 22 },
        { top: '31%', left: '52%', size: 115, rot: -24 },
        { top: '26%', left: '84%', size: 125, rot: 12 },
        { top: '58%', left: '5%', size: 130, rot: 10 },
        { top: '60%', left: '36%', size: 120, rot: -18 },
        { top: '57%', left: '72%', size: 115, rot: 20 },
        { top: '82%', left: '18%', size: 125, rot: -10 },
        { top: '80%', left: '55%', size: 130, rot: 15 },
        { top: '83%', left: '86%', size: 110, rot: -20 }
      ];

      const bearSvg = (size, rot) => `
        <svg class="bg-bear" style="top:0;left:0;width:${size}px;height:${size}px;transform:rotate(${rot}deg);" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="34" cy="28" r="14" fill="#9A454F"/>
          <circle cx="86" cy="28" r="14" fill="#9A454F"/>
          <circle cx="34" cy="28" r="7" fill="#B55C67" opacity="0.65"/>
          <circle cx="86" cy="28" r="7" fill="#B55C67" opacity="0.65"/>
          <circle cx="60" cy="52" r="27" fill="#9A454F"/>
          <ellipse cx="60" cy="90" rx="24" ry="22" fill="#9A454F"/>
          <ellipse cx="32" cy="84" rx="9" ry="15" transform="rotate(24 32 84)" fill="#9A454F"/>
          <ellipse cx="88" cy="84" rx="9" ry="15" transform="rotate(-24 88 84)" fill="#9A454F"/>
          <ellipse cx="42" cy="109" rx="10" ry="7" fill="#9A454F"/>
          <ellipse cx="78" cy="109" rx="10" ry="7" fill="#9A454F"/>
          <circle cx="51" cy="48" r="3" fill="#6D2831"/>
          <circle cx="69" cy="48" r="3" fill="#6D2831"/>
          <ellipse cx="60" cy="55" rx="5" ry="3.5" fill="#6D2831"/>
        </svg>
      `;

      container.innerHTML = placements
        .map((p) => bearSvg(p.size, p.rot).replace('top:0;left:0;', `top:${p.top};left:${p.left};`))
        .join('');
    })();

    // 2. Screen Navigation Helper
    const screens = document.querySelectorAll('.screen');
    function showScreen(id) {
      screens.forEach((s) => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    document.getElementById('tapHereBtn').addEventListener('click', () => showScreen('screen-menu'));
    document.getElementById('heroCat').addEventListener('click', () => showScreen('screen-menu'));

    // 3. Realistic Flowers Carousel Data & Logic
    // Replace `imageUrl` with your own photo paths (e.g., './tulips.jpg') if hosting locally.
    const flowers = [
      {
        name: 'Tulips',
        caption: 'These white tulips make me think of your genuine soul',
        imageUrl: 'image_generation_content/5698951675269545070',
        fallbackSvg: `
          <svg viewBox="0 0 240 240" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="tulipBg" cx="50%" cy="45%" r="65%">
                <stop offset="0%" stop-color="#c96d77"/>
                <stop offset="100%" stop-color="#8c3d46"/>
              </radialGradient>
              <linearGradient id="whitePetal" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#ffffff"/>
                <stop offset="65%" stop-color="#f7ecee"/>
                <stop offset="100%" stop-color="#dec4c9"/>
              </linearGradient>
              <linearGradient id="stemGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#3f6b47"/>
                <stop offset="50%" stop-color="#68996e"/>
                <stop offset="100%" stop-color="#2e5235"/>
              </linearGradient>
            </defs>
            <rect width="240" height="240" fill="url(#tulipBg)"/>
            <path d="M120 115 C118 160 116 195 114 235" stroke="url(#stemGrad)" stroke-width="7" fill="none" stroke-linecap="round"/>
            <path d="M82 126 C86 168 92 200 96 235" stroke="url(#stemGrad)" stroke-width="6" fill="none" stroke-linecap="round"/>
            <path d="M158 124 C150 166 140 200 134 235" stroke="url(#stemGrad)" stroke-width="6" fill="none" stroke-linecap="round"/>
            <path d="M116 185 C86 165 62 175 48 205 C78 205 102 198 116 185 Z" fill="#54825b"/>
            <path d="M120 175 C152 155 178 166 192 196 C162 196 136 188 120 175 Z" fill="#46704d"/>
            <path d="M120 52 C142 66 150 96 138 120 C126 126 114 126 102 120 C90 96 98 66 120 52 Z" fill="url(#whitePetal)"/>
            <path d="M120 52 C128 74 128 100 120 122 C112 100 112 74 120 52 Z" fill="#fffefe" opacity="0.85"/>
            <path d="M82 68 C100 80 106 104 96 126 C85 131 74 130 64 124 C56 102 64 78 82 68 Z" fill="url(#whitePetal)"/>
            <path d="M158 66 C176 78 182 102 172 124 C161 129 150 128 140 122 C132 100 140 76 158 66 Z" fill="url(#whitePetal)"/>
          </svg>
        `
      },
      {
        name: 'Roses',
        caption: 'Red roses show how deeply I love you',
        imageUrl: 'image_generation_content/16335574804206881734',
        fallbackSvg: `
          <svg viewBox="0 0 240 240" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="roseBg" cx="50%" cy="45%" r="65%">
                <stop offset="0%" stop-color="#c96d77"/>
                <stop offset="100%" stop-color="#8c3d46"/>
              </radialGradient>
              <radialGradient id="crimsonPetal" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#ff2e4c"/>
                <stop offset="55%" stop-color="#b80f28"/>
                <stop offset="100%" stop-color="#610412"/>
              </radialGradient>
            </defs>
            <rect width="240" height="240" fill="url(#roseBg)"/>
            <path d="M120 120 L118 235" stroke="#365c3b" stroke-width="7" stroke-linecap="round"/>
            <path d="M84 132 L92 235" stroke="#2d4f31" stroke-width="5.5" stroke-linecap="round"/>
            <path d="M156 130 L146 235" stroke="#2d4f31" stroke-width="5.5" stroke-linecap="round"/>
            <ellipse cx="86" cy="176" rx="24" ry="11" transform="rotate(-24 86 176)" fill="#4b7851"/>
            <ellipse cx="154" cy="174" rx="24" ry="11" transform="rotate(24 154 174)" fill="#3f6644"/>
            <circle cx="120" cy="94" r="38" fill="url(#crimsonPetal)"/>
            <circle cx="84" cy="112" r="28" fill="url(#crimsonPetal)"/>
            <circle cx="156" cy="110" r="28" fill="url(#crimsonPetal)"/>
            <path d="M102 86 C112 72 128 72 138 86 C142 102 130 114 120 114 C110 114 98 102 102 86 Z" fill="#d91633"/>
            <path d="M111 88 C117 80 123 80 129 88 C130 98 124 104 120 104 C116 104 110 98 111 88 Z" fill="#850719"/>
          </svg>
        `
      },
      {
        name: 'Delphiniums',
        caption: 'Delphiniums match your bright, unforgettable energy. Just a little reminder of how much you mean to me',
        imageUrl: 'image_generation_content/4679025901075235963',
        fallbackSvg: `
          <svg viewBox="0 0 240 240" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="delphBg" cx="50%" cy="45%" r="65%">
                <stop offset="0%" stop-color="#c96d77"/>
                <stop offset="100%" stop-color="#8c3d46"/>
              </radialGradient>
              <radialGradient id="pinkBloom" cx="35%" cy="30%" r="70%">
                <stop offset="0%" stop-color="#ff85b3"/>
                <stop offset="65%" stop-color="#e62e73"/>
                <stop offset="100%" stop-color="#991144"/>
              </radialGradient>
            </defs>
            <rect width="240" height="240" fill="url(#delphBg)"/>
            <path d="M120 42 C118 105 116 170 115 235" stroke="#47734c" stroke-width="7" fill="none" stroke-linecap="round"/>
            <path d="M116 176 C86 160 64 172 52 198 C80 198 102 190 116 176 Z" fill="#598a5f"/>
            <path d="M118 152 C148 136 170 148 182 174 C154 174 132 166 118 152 Z" fill="#47734c"/>
            <circle cx="120" cy="48" r="13" fill="url(#pinkBloom)"/>
            <circle cx="106" cy="70" r="16" fill="url(#pinkBloom)"/>
            <circle cx="134" cy="72" r="16" fill="url(#pinkBloom)"/>
            <circle cx="104" cy="98" r="18" fill="url(#pinkBloom)"/>
            <circle cx="136" cy="100" r="18" fill="url(#pinkBloom)"/>
            <circle cx="120" cy="124" r="19" fill="url(#pinkBloom)"/>
            <circle cx="120" cy="124" r="5" fill="#fff0f5"/>
            <circle cx="104" cy="98" r="4.5" fill="#fff0f5"/>
            <circle cx="136" cy="100" r="4.5" fill="#fff0f5"/>
          </svg>
        `
      }
    ];

    let flowerIndex = 0;
    function renderFlower() {
      const item = flowers[flowerIndex];
      const mediaEl = document.getElementById('flowerMedia');
      mediaEl.innerHTML = `
        <img
          src="${item.imageUrl}"
          alt="${item.name}"
          onerror="this.outerHTML = \`${item.fallbackSvg.replace(/`/g, '\\`')}\`;"
        />
      `;
      document.getElementById('flowerName').textContent = item.name;
      document.getElementById('flowerCaption').textContent = item.caption;
    }

    document.getElementById('openFlowersBtn').addEventListener('click', () => {
      flowerIndex = 0;
      renderFlower();
      showScreen('screen-flowers');
    });

    document.getElementById('flowerPrevBtn').addEventListener('click', () => {
      if (flowerIndex === 0) {
        showScreen('screen-menu');
      } else {
        flowerIndex -= 1;
        renderFlower();
      }
    });

    document.getElementById('flowerNextBtn').addEventListener('click', () => {
      flowerIndex = (flowerIndex + 1) % flowers.length;
      renderFlower();
    });

    // 4. Song Screen — YouTube Links & Embed Player
    const songs = [
      {
        label: 'Song 1',
        title: 'Libu-Libong Buwan (Uwian)',
        artist: 'Kyle Raphael',
        youtubeUrl: 'https://www.youtube.com/results?search_query=Libu-Libong+Buwan+Uwian+Kyle+Raphael',
        embedUrl: 'https://www.youtube.com/embed?listType=search&list=Libu-Libong+Buwan+Uwian+Kyle+Raphael'
      },
      {
        label: 'Song 2',
        title: 'Aphrodite',
        artist: 'The Ridleys',
        youtubeUrl: '[https://www.youtube.com/watch?v=dQw4w9WgXcQ](https://youtu.be/g3577JpVLZw?si=Jz3w1SvDbtmg_5LF)',
        embedUrl: '[https://www.youtube.com/embed/dQw4w9WgXcQ](https://youtu.be/g3577JpVLZw?si=Jz3w1SvDbtmg_5LF)'
      }
    ];

    let activeSongIdx = 0;

    function renderSongChips() {
      const chipsEl = document.getElementById('songChips');
      chipsEl.innerHTML = songs
        .map(
          (s, idx) => `
          <button
            type="button"
            class="song-chip ${idx === activeSongIdx ? 'active' : ''}"
            data-song-idx="${idx}"
          >
            ${s.label}
          </button>
        `
        )
        .join('');

      chipsEl.querySelectorAll('.song-chip').forEach((btn) => {
        btn.addEventListener('click', () => {
          activeSongIdx = Number(btn.dataset.songIdx);
          renderSongView();
        });
      });
    }

    function renderSongView(loadIframe = true) {
      const song = songs[activeSongIdx];
      document.getElementById('songTitle').textContent = song.title;
      document.getElementById('songArtist').textContent = song.artist;
      document.getElementById('ytWatchLink').href = song.youtubeUrl;

      const iframe = document.getElementById('ytFrame');
      iframe.src = loadIframe ? song.embedUrl : '';
      renderSongChips();
    }

    document.getElementById('openSongBtn').addEventListener('click', () => {
      renderSongView(true);
      showScreen('screen-song');
    });

    document.getElementById('songBackBtn').addEventListener('click', () => {
      document.getElementById('ytFrame').src = '';
      showScreen('screen-menu');
    });

    // 5. Love Letter Screen
    document.getElementById('openLetterBtn').addEventListener('click', () => showScreen('screen-letter'));

    // 6. Dramatic Question Sequence
    const dramaticLines = [
      'A question still remains unanswered...',
      'May',
      'I',
      'court',
      'you...?'
    ];
    let dramaticTimeouts = [];
    let noClicks = 0;

    function clearDramaticTimers() {
      dramaticTimeouts.forEach((t) => clearTimeout(t));
      dramaticTimeouts = [];
    }

    function startQuestionSequence() {
      clearDramaticTimers();
      noClicks = 0;
      showScreen('screen-question');

      const dramaticStage = document.getElementById('dramaticStage');
      const choiceStage = document.getElementById('choiceStage');
      const yesStage = document.getElementById('yesStage');
      const noBtn = document.getElementById('noBtn');

      noBtn.style.transform = '';
      dramaticStage.style.display = 'block';
      choiceStage.style.display = 'none';
      yesStage.style.display = 'none';

      dramaticLines.forEach((line, i) => {
        const t = setTimeout(() => {
          dramaticStage.style.animation = 'none';
          void dramaticStage.offsetWidth;
          dramaticStage.style.animation = 'fadeSlideIn 0.35s ease forwards';
          dramaticStage.textContent = line;
        }, i * 1150);
        dramaticTimeouts.push(t);
      });

      const endT = setTimeout(() => {
        dramaticStage.style.display = 'none';
        choiceStage.style.display = 'flex';
      }, dramaticLines.length * 1150 + 600);
      dramaticTimeouts.push(endT);
    }

    document.getElementById('continueToQuestionBtn').addEventListener('click', startQuestionSequence);

    document.getElementById('yesBtn').addEventListener('click', () => {
      document.getElementById('choiceStage').style.display = 'none';
      document.getElementById('yesHeadline').textContent = noClicks > 0 ? 'Still a YES!' : 'YESS!!';
      document.getElementById('yesStage').style.display = 'flex';
    });

    document.getElementById('noBtn').addEventListener('click', (e) => {
      noClicks += 1;
      const dx = (Math.random() - 0.5) * 140;
      const dy = (Math.random() - 0.5) * 60;
      e.currentTarget.style.transform = `translate(${dx}px, ${dy}px)`;
    });

    document.getElementById('questionBackBtn').addEventListener('click', () => {
      clearDramaticTimers();
      showScreen('screen-menu');
    });

    document.getElementById('yesBackBtn').addEventListener('click', () => {
      showScreen('screen-menu');
    });
  </script>
</body>
</html>
