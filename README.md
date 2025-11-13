<!DOCTYPE html>
<html lang="sv">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechTiden – Nyheter om framtiden</title>
  <style>
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      display: grid;
      grid-template-areas:
        "navbar navbar"
        "sidebar main"
        "footer footer";
      grid-template-columns: 250px 1fr;
      grid-template-rows: auto 1fr auto;
      min-height: 100vh;
      background-color: #fafafa;
    }

    /* --- Navbar --- */
    nav {
      grid-area: navbar;
      background-color: #1f2937;
      color: white;
      padding: 1em 2em;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav .logo {
      font-weight: bold;
      font-size: 1.3em;
      letter-spacing: 1px;
    }

    nav ul {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      gap: 20px;
    }

    nav a {
      color: white;
      text-decoration: none;
      font-weight: 500;
    }

    nav a:hover {
      text-decoration: underline;
    }

    /* --- Sidebar --- */
    aside {
      grid-area: sidebar;
      background-color: #f1f1f1;
      padding: 1.5em;
      border-right: 1px solid #ccc;
    }

    aside h3 {
      margin-top: 0;
      color: #333;
    }

    aside ul {
      list-style: none;
      padding: 0;
    }

    aside li {
      margin-bottom: 10px;
    }

    aside a {
      text-decoration: none;
      color: #0077cc;
    }

    aside a:hover {
      text-decoration: underline;
    }

    /* --- Main content --- */
    main {
      grid-area: main;
      padding: 2em;
    }

    article {
      margin-bottom: 2.5em;
      background: white;
      padding: 1.5em;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    article h2 {
      margin-top: 0;
      color: #1f2937;
    }

    article p {
      line-height: 1.6;
      color: #333;
    }

    .date {
      color: gray;
      font-size: 0.9em;
      margin-bottom: 0.8em;
    }

    /* --- Footer --- */
    footer {
      grid-area: footer;
      background-color: #1f2937;
      color: white;
      text-align: center;
      padding: 1em;
    }

    footer a {
      color: white;
      text-decoration: none;
      margin: 0 10px;
    }

    footer a:hover {
      text-decoration: underline;
    }

    @media (max-width: 800px) {
      body {
        grid-template-areas:
          "navbar"
          "main"
          "sidebar"
          "footer";
        grid-template-columns: 1fr;
      }

      aside {
        border-right: none;
        border-top: 1px solid #ccc;
      }
    }
  </style>
</head>
<body>

  <!-- NAVBAR -->
  <nav>
    <div class="logo">TechTiden</div>
    <ul>
      <li><a href="#">Hem</a></li>
      <li><a href="#">Nyheter</a></li>
      <li><a href="#">Teknik</a></li>
      <li><a href="#">Kultur</a></li>
      <li><a href="#">Kontakt</a></li>
    </ul>
  </nav>

  <!-- SIDEBAR -->
  <aside>
    <h3>Populära artiklar</h3>
    <ul>
      <li><a href="#">AI förändrar skolan – igen</a></li>
      <li><a href="#">Elbilar dominerar marknaden 2025</a></li>
      <li><a href="#">Nya spelkonsolen slår rekord</a></li>
      <li><a href="#">Svensk startup utmanar Google</a></li>
    </ul>
  </aside>

  <!-- MAIN CONTENT -->
  <main>
    <article>
      <h2>Ny AI-lag i Sverige: “En milstolpe för teknikbranschen”</h2>
      <p class="date">Publicerad: 13 november 2025</p>
      <p>Regeringen presenterade idag ett nytt lagförslag som ska reglera användningen av artificiell intelligens. Lagen väntas träda i kraft under 2026 och syftar till att öka transparensen kring automatiserade beslut. Flera företag har redan välkomnat initiativet, medan vissa varnar för att innovation kan bromsas.</p>
    </article>

    <article>
      <h2>Elflygplan testas mellan Stockholm och Göteborg</h2>
      <p class="date">Publicerad: 12 november 2025</p>
      <p>Det första kommersiella elflyget lyfte från Arlanda i morse. Flygplanet ska under hösten testas på flera inrikesrutter. Enligt företaget bakom projektet kan tekniken minska utsläppen med upp till 90% jämfört med traditionella flyg.</p>
    </article>

    <article>
      <h2>Ny svensk spelstudio hyllas internationellt</h2>
      <p class="date">Publicerad: 10 november 2025</p>
      <p>Den Göteborgsbaserade studion <strong>PixelFox</strong> har släppt sitt första spel, <em>Echoes of Tomorrow</em>, som redan har fått toppbetyg i internationell press. Spelet kombinerar tidsresor med ett känsloladdat berättande och har jämförts med titlar som <em>Life is Strange</em> och <em>Cyberpunk 2077</em>.</p>
    </article>
  </main>

  <!-- FOOTER -->
  <footer>
    <p>© 2025 TechTiden – Alla rättigheter reserverade</p>
    <div class="socials">
      <a href="#">Facebook</a> |
      <a href="#">Twitter</a> |
      <a href="#">Instagram</a>
    </div>
  </footer>

</body>
</html>
