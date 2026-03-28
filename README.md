<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>House of GODMYHXND</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<canvas id="stars"></canvas>

<div class="center">
  <h1>House of Iwalandxury</h1>

  <div class="logo-text">
    Iwalandxury<br>
    NeverBroke<br>
    Never Give Up
  </div>

  <div class="menu">
    <button>FOUNDER Iwalandxury</button>
    <button>NEVERBROKE Iwalandxury</button>
    <button>LEADER Iwalandxury</button>
    <button>MEMBER Iwalandxury</button>
  </div>
</div>

<div class="music-player">
  <p>[ PLAYING: your song ]</p>
  <div class="controls">
    <button onclick="prev()">PREV</button>
    <button onclick="toggle()">PAUSE</button>
    <button onclick="next()">NEXT</button>
  </div>
  <input type="range" min="0" max="100" value="50">
</div>

<audio id="audio" src="your-music.mp3" autoplay loop></audio>

<script src="script.js"></script>
</body>
</html>
