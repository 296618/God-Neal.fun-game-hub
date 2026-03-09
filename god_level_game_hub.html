<!DOCTYPE html>
<html>
<head>
<title>GOD-LEVEL Game Hub</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{margin:0;font-family:Arial;background:#0f172a;color:white;}
header{background:#020617;padding:20px;text-align:center;}
#search{padding:10px;width:60%;max-width:500px;border-radius:8px;border:none;font-size:16px;}
nav{display:flex;justify-content:center;gap:15px;margin-top:10px;}
nav button{padding:8px 12px;border:none;border-radius:6px;background:#38bdf8;color:white;cursor:pointer;font-weight:bold;}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;padding:30px;}
.card{background:#1e293b;border-radius:14px;overflow:hidden;transition:.2s;box-shadow:0 0 10px rgba(0,0,0,.5);}
.card:hover{transform:scale(1.05);}
.card img{width:100%;height:140px;object-fit:cover;}
.card h3{padding:10px;margin:0;}
.buttons{display:flex;justify-content:space-around;padding:10px;}
button.play{background:#22c55e;}
button.fav{background:#facc15;}
.viewer{padding:20px;}
iframe{width:100%;height:700px;border:none;background:black;}
#favorites-list{margin-top:20px;} 
#favorites-list li{margin:5px 0;}
.category-title{margin-top:30px;font-size:20px;color:#38bdf8;}
</style>
</head>
<body>
<header>
<h1>🎮 GOD-LEVEL Game Hub</h1>
<input id="search" placeholder="Search games..." onkeyup="searchGames()">
<nav>
<button onclick="filterCategory('All')">All</button>
<button onclick="filterCategory('Neal.fun')">Neal.fun</button>
<button onclick="filterCategory('Classic')">Classic Web</button>
<button onclick="filterCategory('Idle')">Idle/Clicker</button>
<button onclick="filterCategory('Puzzle')">Puzzle</button>
</nav>
</header>
<div class="grid" id="grid"></div>
<div class="viewer">
<h2>Game Player</h2>
<button class="play" onclick="fullscreen()">Fullscreen</button>
<iframe id="player"></iframe>
<h3>Your Favorites ⭐</h3>
<ul id="favorites-list"></ul>
</div>
<script>
const games=[
["Infinite Craft","https://neal.fun/infinite-craft/","https://neal.fun/favicon.ico","Neal.fun"],
["The Password Game","https://neal.fun/password-game/","https://neal.fun/favicon.ico","Neal.fun"],
["Stimulation Clicker","https://neal.fun/stimulation-clicker/","https://neal.fun/favicon.ico","Neal.fun"],
["Perfect Circle","https://neal.fun/perfect-circle/","https://neal.fun/favicon.ico","Neal.fun"],
["Absurd Trolley Problems","https://neal.fun/absurd-trolley-problems/","https://neal.fun/favicon.ico","Neal.fun"],
["Deep Sea","https://neal.fun/deep-sea/","https://neal.fun/favicon.ico","Neal.fun"],
["Life Stats","https://neal.fun/life-stats/","https://neal.fun/favicon.ico","Neal.fun"],
["Spend Bill Gates Money","https://neal.fun/spend/","https://neal.fun/favicon.ico","Neal.fun"],
["Earth Reviews","https://neal.fun/earth-reviews/","https://neal.fun/favicon.ico","Neal.fun"],
["Design the Next iPhone","https://neal.fun/design-the-next-iphone/","https://neal.fun/favicon.ico","Neal.fun"],
["2048","https://play2048.co/","https://play2048.co/favicon.ico","Classic"],
["Tetris","https://tetris.com/play-tetris","https://tetris.com/favicon.ico","Classic"],
["Pacman","https://freepacman.org/","https://freepacman.org/favicon.ico","Classic"],
["Flappy Bird","https://flappybird.io/","https://flappybird.io/favicon.ico","Classic"],
["Minesweeper","https://minesweeperonline.com/","https://minesweeperonline.com/favicon.ico","Classic"],
["Cookie Clicker","https://orteil.dashnet.org/cookieclicker/","https://orteil.dashnet.org/cookieclicker/favicon.ico","Idle"],
["Adventure Capitalist","https://www.kongregate.com/games/hyperhippo/adventure-capitalist","https://www.kongregate.com/favicon.ico","Idle"],
["Bloons Tower Defense 5","https://ninjakiwi.com/Games/Tower-Defense/Bloons-Tower-Defense-5.html","https://ninjakiwi.com/favicon.ico","Puzzle"],
["Cut the Rope","https://www.cuttherope.net/play/","https://www.cuttherope.net/favicon.ico","Puzzle"],
["Sudoku Online","https://sudoku.com/","https://sudoku.com/favicon.ico","Puzzle"]
];
let grid=document.getElementById("grid");
let favoritesList=document.getElementById("favorites-list");
let currentCategory='All';
function renderGrid(){grid.innerHTML='';games.forEach(g=>{if(currentCategory==='All'||g[3]===currentCategory){let card=document.createElement("div");card.className="card";card.innerHTML=`<img src="${g[2]}"><h3>${g[0]}</h3><div class="buttons"><button class="play" onclick="play('${g[1]}')">Play</button><button class="fav" onclick="favorite('${g[0]}')">⭐</button></div>`;grid.appendChild(card);}});}
function filterCategory(cat){currentCategory=cat;renderGrid();}
function renderFavorites(){let favs=JSON.parse(localStorage.getItem("favorites")||"[]");favoritesList.innerHTML='';favs.forEach(name=>{let li=document.createElement('li');let game=games.find(g=>g[0]===name);li.innerHTML=`<span>${name}</span> <button class='play' onclick="play('${game[1]}')">Play</button>`;favoritesList.appendChild(li);});}
function play(url){document.getElementById("player").src=url;window.scrollTo(0,document.body.scrollHeight);}
function fullscreen(){let iframe=document.getElementById("player");if(iframe.requestFullscreen){iframe.requestFullscreen();}}
function favorite(name){let favs=JSON.parse(localStorage.getItem("favorites")||"[]");if(!favs.includes(name)){favs.push(name);localStorage.setItem("favorites",JSON.stringify(favs));alert("⭐ Added to favorites");}renderFavorites();}
function searchGames(){let input=document.getElementById("search").value.toLowerCase();let cards=document.querySelectorAll(".card");cards.forEach(card=>{let title=card.innerText.toLowerCase();card.style.display=title.includes(input)?"block":"none";});}
renderGrid();
renderFavorites();
</script>
</body>
</html>
