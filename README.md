<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Gaming Hub</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0f0f0f;
      color: #fff;
    }
    header {
      background: #1a1a1a;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      color: #00ff99;
    }
    nav {
      background: #222;
      padding: 10px;
      text-align: center;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }
    nav a:hover {
      color: #00ff99;
    }
    .games {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .game-card {
      background: #1f1f1f;
      padding: 15px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,255,153,0.3);
    }
    .game-card h2 {
      margin: 10px 0;
      color: #00ff99;
    }
    .game-card p {
      font-size: 14px;
      color: #ccc;
    }
    .download-btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 20px;
      background: #00ff99;
      color: #000;
      font-weight: bold;
      border-radius: 5px;
      text-decoration: none;
      transition: 0.3s;
    }
    .download-btn:hover {
      background: #00cc77;
    }
    footer {
      background: #111;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
      font-size: 14px;
      color: #888;
    }
  </style>
</head>
<body>

  <header>
    <h1>My Gaming Hub</h1>
    <p>Download and play awesome games!</p>
  </header>

  <nav>
    <a href="#">Home</a>
    <a href="#">Games</a>
    <a href="#">About</a>
  </nav>

  <section class="games">
    <div class="game-card">
      <h2>Game 1</h2>
      <p>A cool action-packed game. Fight, survive, and win!</p>
      <a href="YOUR_GAME_LINK_HERE" class="download-btn">Download</a>
    </div>

    <div class="game-card">
      <h2>Game 2</h2>
      <p>An adventure game with mystery and thrill!</p>
      <a href="YOUR_GAME_LINK_HERE" class="download-btn">Download</a>
    </div>

    <div class="game-card">
      <h2>Game 3</h2>
      <p>Fast-paced racing game. Speed up and beat your friends!</p>
      <a href="YOUR_GAME_LINK_HERE" class="download-btn">Download</a>
    </div>
  </section>

  <footer>
    <p>&copy; 2025 My Gaming Hub | Made with ❤️</p>
  </footer>

</body>
</html>

