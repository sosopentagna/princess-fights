<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Princess Fighters 👑</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Georgia, serif;
  background: linear-gradient(135deg,#ffe0ef,#e8d7ff,#fff0d9);
  color: #70436c;
  text-align: center;
  min-height: 100vh;
}

header {
  padding: 25px 10px;
  background: #f5c4dc;
  border-bottom: 4px solid #d99abd;
}

h1 {
  margin: 0;
  font-size: clamp(30px,7vw,52px);
  color: #9e4c83;
  text-shadow: 2px 2px white;
}

.subtitle { margin: 8px; }

main { padding: 20px; }

.panel {
  max-width: 650px;
  margin: 20px auto;
  padding: 25px;
  background: #fff9fd;
  border: 3px solid #e9b9d7;
  border-radius: 25px;
  box-shadow: 0 8px 20px #a66b9122;
}

button {
  border: 0;
  border-radius: 15px;
  padding: 13px 22px;
  margin: 7px;
  background: #d98cba;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: .2s;
}

button:hover {
  transform: translateY(-3px);
  background: #bd6da0;
}

button:disabled {
  opacity: .4;
  cursor: not-allowed;
  transform: none;
}

.princesses {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
}

.princess {
  width: 135px;
  padding: 15px 8px;
  background: #fff0f8;
  border: 2px solid #edc4dc;
  border-radius: 18px;
  cursor: pointer;
}

.princess.selected {
  border: 4px solid #b65c9c;
  background: #ffe0f1;
}

.face { font-size: 55px; }

.arena {
  display: flex;
  justify-content: space-around;
  align-items: center;
  gap: 15px;
  padding: 25px 5px;
  background: linear-gradient(#f7d9ef,#e7d8ff);
  border-radius: 20px;
}

.fighter { width: 42%; }

.fighter .face { font-size: 75px; }

.health {
  height: 18px;
  background: #e6cbdc;
  border-radius: 20px;
  overflow: hidden;
  margin: 10px 0;
}

.health-fill {
  height: 100%;
  width: 100%;
  background: #e66b9f;
  transition: width .3s;
}

#message {
  min-height: 45px;
  padding: 12px;
  font-weight: bold;
}

.hidden { display: none; }

#crownCount {
  font-size: 20px;
  font-weight: bold;
  color: #b47b24;
}

footer { padding: 20px; }
</style>
</head>

<body>

<header>
  <h1>👑 PRINCESS FIGHTERS 👑</h1>
  <p class="subtitle">One crown. Many princesses. Who will rule?</p>
  <div id="crownCount">👑 Crowns: 0</div>
</header>

<main>

<section id="selection" class="panel">
  <h2>Choose Your Princess</h2>
  <p>Select your royal fighter!</p>
  <div class="princesses" id="princessList"></div>
  <br>
  <button onclick="startGame()">ENTER THE TOURNAMENT ✨</button>
</section>

<section id="battle" class="panel hidden">
  <h2>THE ROYAL ARENA</h2>

  <div class="arena">
    <div class="fighter">
      <div class="face" id="playerFace">👸</div>
      <h3 id="playerName">You</h3>
      <div class="health">
        <div class="health-fill" id="playerHealth"></div>
      </div>
      <small id="playerHP">100 HP</small>
    </div>

    <div style="font-size:30px">⚔️</div>

    <div class="fighter">
      <div class="face" id="enemyFace">👑</div>
      <h3 id="enemyName">Opponent</h3>
      <div class="health">
        <div class="health-fill" id="enemyHealth"></div>
      </div>
      <small id="enemyHP">100 HP</small>
    </div>
  </div>

  <div id="message">Choose your attack!</div>

  <button id="attackBtn" onclick="attack()">⚔️ ATTACK</button>
  <button id="magicBtn" onclick="magicAttack()">✨ MAGIC POWER</button>
  <button id="healBtn" onclick="heal()">💗 HEAL</button>
  <br>
  <button onclick="backToSelection()">← BACK TO PRINCESSES</button>
</section>

<section id="victory" class="panel hidden">
  <div style="font-size:75px">👑</div>
  <h2 id="resultTitle">YOU WON!</h2>
  <p id="resultMessage"></p>
  <button onclick="nextBattle()">NEXT BATTLE ✨</button>
  <button onclick="backToSelection()">CHOOSE PRINCESS</button>
</section>

</main>

<footer>Made with magic and royal ambition 💗</footer>

<script>
const princesses = [
  {name:"Rosalie",face:"👸",power:"Heart Magic"},
  {name:"Crystal",face:"🧝‍♀️",power:"Ice Magic"},
  {name:"Raven",face:"🧛‍♀️",power:"Shadow Magic"},
  {name:"Aurelia",face:"👑",power:"Sun Magic"}
];

let selected = 0;
let playerHP = 100;
let enemyHP = 100;
let crowns = 0;
let battleNumber = 1;
let healingUsed = false;
let gameOver = false;

const $ = id => document.getElementById(id);

function showScreen(screen) {
  ["selection","battle","victory"].forEach(id =>
    $(id).classList.toggle("hidden",id !== screen)
  );
}

function renderPrincesses() {
  $("princessList").innerHTML = princesses.map((p,i) => `
    <div class="princess ${i===selected?"selected":""}"
      onclick="selectPrincess(${i})">
      <div class="face">${p.face}</div>
      <strong>${p.name}</strong>
      <br><small>${p.power}</small>
    </div>
  `).join("");
}

function selectPrincess(i) {
  selected = i;
  renderPrincesses();
}

function startGame() {
  battleNumber = 1;
  beginBattle();
}

function beginBattle() {
  playerHP = 100;
  enemyHP = 100;
  healingUsed = false;
  gameOver = false;

  const enemy = princesses[(selected + battleNumber) % princesses.length];

  $("playerFace").textContent = princesses[selected].face;
  $("playerName").textContent = princesses[selected].name;
  $("enemyFace").textContent = enemy.face;
  $("enemyName").textContent = enemy.name;

  $("message").textContent = "The royal battle begins! ✨";
  showScreen("battle");
  updateHealth();
}

function updateHealth() {
  $("playerHealth").style.width = playerHP + "%";
  $("enemyHealth").style.width = enemyHP + "%";
  $("playerHP").textContent = playerHP + " HP";
  $("enemyHP").textContent = enemyHP + " HP";
  $("crownCount").textContent = "👑 Crowns: " + crowns;
}

function attack() {
  if(gameOver) return;

  const damage = Math.floor(Math.random()*16)+10;
  enemyHP = Math.max(0,enemyHP-damage);

  $("message").textContent = "You attacked! " + damage + " damage! ⚔️";
  finishTurn();
}

function magicAttack() {
  if(gameOver) return;

  const damage = Math.floor(Math.random()*26)+20;
  enemyHP = Math.max(0,enemyHP-damage);

  $("message").textContent = "MAGIC POWER! " + damage + " damage! ✨";
  finishTurn();
}

function heal() {
  if(gameOver || healingUsed) return;

  playerHP = Math.min(100,playerHP+25);
  healingUsed = true;

  $("message").textContent = "You restored 25 HP! 💗";
  finishTurn();
}

function finishTurn() {
  updateHealth();

  if(enemyHP <= 0) {
    gameOver = true;
    crowns++;
    updateHealth();
    $("resultTitle").textContent = "VICTORY! 👑";
    $("resultMessage").textContent =
      "You defeated the royal opponent and earned a crown!";
    showScreen("victory");
    return;
  }

  const damage = Math.floor(Math.random()*13)+8;
  playerHP = Math.max(0,playerHP-damage);

  updateHealth();

  if(playerHP <= 0) {
    gameOver = true;
    $("resultTitle").textContent = "BATTLE LOST";
    $("resultMessage").textContent =
      "Your opponent won this round. Try again, princess!";
    showScreen("victory");
  }
}

function nextBattle() {
  if(playerHP <= 0) {
    beginBattle();
    return;
  }

  battleNumber++;
  beginBattle();
}

function backToSelection() {
  showScreen("selection");
}

renderPrincesses();
updateHealth();
</script>

</body>
</html>
