
Aaron Asch <30aasch@kidsrsu.org>
7:43 PM (0 minutes ago)
to me

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Basketball Stat Tracker</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
.court-bg {
background: #e28743;
position: relative;
border: 4px solid white;
}
.court-line {
position: absolute;
border: 2px solid white;
}
.shot-marker {
position: absolute;
transform: translate(-50%, -50%);
font-weight: bold;
font-size: 12px;
width: 18px;
height: 18px;
border-radius: 50%;
display: flex;
align-items: center;
justify-content: center;
}
</style>
</head>
<body class="bg-gray-900 text-white min-h-screen">
<div id="app" class="p-4 max-w-7xl mx-auto">
<!-- Header Controls -->
<header class="flex flex-wrap justify-between items-center mb-6 border-b border-gray-700 pb-4 gap-4">
<h1 class="text-2xl font-bold text-orange-500 flex items-center">
<i class="fa-solid fa-basketball mr-2"></i>Basketball Film Stat Tracker
</h1>
<div class="flex space-x-2">
<button onclick="saveGame()" class="bg-green-600 px-3 py-1.5 rounded font-semibold text-sm hover:bg-green-500 flex items-center">
<i class="fa-solid fa-floppy-disk mr-1.5"></i>Save Game
</button>
<button onclick="newGame()" class="bg-blue-600 px-3 py-1.5 rounded font-semibold text-sm hover:bg-blue-500 flex items-center">
<i class="fa-solid fa-plus mr-1.5"></i>New Game
</button>
</div>
</header>

<div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
<!-- Player Selection & Quick Stat Logger -->
<div class="bg-gray-800 p-4 rounded-lg shadow">
<h2 class="text-lg font-bold mb-3 border-b border-gray-700 pb-2">1. Select Active Player</h2>
<select id="playerSelect" onchange="selectPlayer(this.value)" class="w-full bg-gray-700 text-white p-2.5 rounded mb-4 font-medium focus:ring-2 focus:ring-orange-500 outline-none">
<!-- Populated by JS -->
</select>

<h2 class="text-lg font-bold mb-3 border-b border-gray-700 pb-2">2. Quick Action Counters</h2>
<div class="grid grid-cols-2 gap-2 mb-2">
<button onclick="addStat('ast')" class="bg-indigo-600 hover:bg-indigo-500 p-3 rounded font-bold text-sm text-center shadow">+1 Assist</button>
<button onclick="addStat('to')" class="bg-red-600 hover:bg-red-500 p-3 rounded font-bold text-sm text-center shadow">+1 Turnover</button>
<button onclick="addStat('def')" class="bg-purple-600 hover:bg-purple-500 p-3 rounded font-bold text-sm text-center shadow">+1 Deflection</button>
<button onclick="addStat('rebAtt')" class="bg-yellow-600 hover:bg-yellow-500 p-3 rounded font-bold text-sm text-center shadow">+1 Rebound Att</button>
<button onclick="addStat('oreb')" class="bg-teal-600 hover:bg-teal-500 p-3 rounded font-bold text-sm text-center shadow">+1 Off Reb</button>
<button onclick="addStat('dreb')" class="bg-cyan-600 hover:bg-cyan-500 p-3 rounded font-bold text-sm text-center shadow">+1 Def Reb</button>
<button onclick="addStat('stl')" class="bg-emerald-600 hover:bg-emerald-500 p-3 rounded font-bold text-sm text-center shadow">+1 Steal</button>
<button onclick="addStat('blk')" class="bg-rose-600 hover:bg-rose-500 p-3 rounded font-bold text-sm text-center shadow">+1 Block</button>
<button onclick="addStat('pf')" class="bg-gray-600 hover:bg-gray-500 p-3 rounded font-bold text-sm text-center shadow col-span-2">+1 Personal Foul</button>
</div>
</div>

<!-- Interactive Half-Court Shot Board -->
<div class="bg-gray-800 p-4 rounded-lg shadow lg:col-span-2">
<div class="flex justify-between items-center mb-3 border-b border-gray-700 pb-2">
<h2 class="text-lg font-bold">Interactive Shot Board</h2>
<div class="flex items-center space-x-4">
<label class="flex items-center space-x-1.5 cursor-pointer">
<input type="checkbox" id="fadeawayCheck" class="w-4 h-4 rounded bg-gray-700 accent-orange-500">
<span class="text-sm font-medium">Fadeaway</span>
</label>
<label class="flex items-center space-x-1.5 cursor-pointer">
<input type="checkbox" id="contestedCheck" class="w-4 h-4 rounded bg-gray-700 accent-orange-500">
<span class="text-sm font-medium">Contested</span>
</label>
</div>
</div>

<p class="text-xs text-gray-400 mb-2">Click anywhere on the court below to record a shot attempt for the active player:</p>

<div id="court" onclick="logShot(event)" class="court-bg w-full h-80 rounded cursor-pointer overflow-hidden relative">
<!-- Key / Paint Area -->
<div class="court-line w-36 h-44 border-white" style="top: 0; left: 50%; transform: translateX(-50%);"></div>
<!-- Free Throw Circle -->
<div class="court-line w-36 h-36 rounded-full border-white" style="top: 28%; left: 50%; transform: translateX(-50%);"></div>
<!-- 3-Point Line -->
<div class="court-line w-80 h-72 rounded-b-full border-white" style="top: 0; left: 50%; transform: translateX(-50%); border-top: none;"></div>
<!-- Container for Shot Markers -->
<div id="shotMarkers"></div>
</div>
</div>
</div>

<!-- Fully Editable Box Score Table -->
<div class="mt-6 bg-gray-800 p-4 rounded-lg shadow overflow-x-auto">
<div class="flex justify-between items-center mb-3 border-b border-gray-700 pb-2">
<h2 class="text-lg font-bold">Editable Box Score & Team Metrics</h2>
<span class="text-xs text-gray-400">Change any number directly inside the table cells below:</span>
</div>
<table class="w-full text-sm text-left border-collapse">
<thead class="bg-gray-700 text-xs uppercase text-gray-300">
<tr>
<th class="p-2 border border-gray-600">#</th>
<th class="p-2 border border-gray-600">Player Name</th>
<th class="p-2 border border-gray-600">Minutes</th>
<th class="p-2 border border-gray-600">PTS</th>
<th class="p-2 border border-gray-600">FGM</th>
<th class="p-2 border border-gray-600">FGA</th>
<th class="p-2 border border-gray-600">3PM</th>
<th class="p-2 border border-gray-600">3PA</th>
<th class="p-2 border border-gray-600">AST</th>
<th class="p-2 border border-gray-600">TO</th>
<th class="p-2 border border-gray-600">REB Att</th>
<th class="p-2 border border-gray-600">OREB</th>
<th class="p-2 border border-gray-600">DREB</th>
<th class="p-2 border border-gray-600">STL</th>
<th class="p-2 border border-gray-600">BLK</th>
<th class="p-2 border border-gray-600">DEF</th>
<th class="p-2 border border-gray-600">PF</th>
</tr>
</thead>
<tbody id="boxScoreBody">
<!-- Populated by JS -->
</tbody>
</table>
</div>
</div>

<script>
let players = Array.from({ length: 12 }, (_, i) => ({
id: i + 1,
num: i + 1,
name: `Player ${i + 1}`,
min: '00:00',
pts: 0, fgm: 0, fga: 0, tpm: 0, tpa: 0,
ast: 0, to: 0, rebAtt: 0, oreb: 0, dreb: 0,
stl: 0, blk: 0, def: 0, pf: 0, shots: []
}));
let selectedPlayerId = 1;

function render() {
const select = document.getElementById('playerSelect');
select.innerHTML = players.map(p => `
<option value="${p.id}" ${p.id === selectedPlayerId ? 'selected' : ''}>
#${p.num} ${p.name} (${p.pts} PTS, ${p.ast} AST, ${p.to} TO)
</option>
`).join('');

const tbody = document.getElementById('boxScoreBody');
tbody.innerHTML = players.map(p => `
<tr class="border-b border-gray-700 hover:bg-gray-750">
<td class="p-1 border border-gray-700">
<input type="number" value="${p.num}" onchange="updatePlayer(${p.id}, 'num', +this.value)" class="bg-gray-700 p-1 rounded w-10 text-center text-white"/>
</td>
<td class="p-1 border border-gray-700">
<input type="text" value="${p.name}" onchange="updatePlayer(${p.id}, 'name', this.value)" class="bg-gray-700 p-1 rounded w-32 text-white font-medium"/>
</td>
<td class="p-1 border border-gray-700">
<input type="text" value="${p.min}" onchange="updatePlayer(${p.id}, 'min', this.value)" class="bg-gray-700 p-1 rounded w-16 text-center text-white"/>
</td>
<td class="p-1 border border-gray-700 text-center font-bold text-orange-400">${p.pts}</td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.fgm}" onchange="updatePlayerStat(${p.id}, 'fgm', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.fga}" onchange="updatePlayerStat(${p.id}, 'fga', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.tpm}" onchange="updatePlayerStat(${p.id}, 'tpm', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.tpa}" onchange="updatePlayerStat(${p.id}, 'tpa', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.ast}" onchange="updatePlayer(${p.id}, 'ast', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.to}" onchange="updatePlayer(${p.id}, 'to', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.rebAtt}" onchange="updatePlayer(${p.id}, 'rebAtt', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.oreb}" onchange="updatePlayer(${p.id}, 'oreb', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.dreb}" onchange="updatePlayer(${p.id}, 'dreb', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.stl}" onchange="updatePlayer(${p.id}, 'stl', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.blk}" onchange="updatePlayer(${p.id}, 'blk', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.def}" onchange="updatePlayer(${p.id}, 'def', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
<td class="p-1 border border-gray-700"><input type="number" value="${p.pf}" onchange="updatePlayer(${p.id}, 'pf', +this.value)" class="bg-gray-700 p-1 rounded w-12 text-center text-white"/></td>
</tr>
`).join('');

renderShots();
}

function selectPlayer(id) {
selectedPlayerId = parseInt(id);
render();
}

function updatePlayer(id, key, val) {
const p = players.find(x => x.id === id);
if (p) {
p[key] = val;
render();
}
}

function updatePlayerStat(id, key, val) {
const p = players.find(x => x.id === id);
if (p) {
p[key] = val;
const twoptMakes = Math.max(0, p.fgm - p.tpm);
p.pts = (twoptMakes * 2) + (p.tpm * 3);
render();
}
}

function addStat(stat) {
const p = players.find(x => x.id === selectedPlayerId);
if (p) {
p[stat]++;
render();
}
}

function logShot(e) {
const court = document.getElementById('court');
const rect = court.getBoundingClientRect();
const x = ((e.clientX - rect.left) / rect.width) * 100;
const y = ((e.clientY - rect.top) / rect.height) * 100;

const make = confirm("Did they MAKE the shot?\n\nPress OK for MADE shot, Cancel for MISSED shot.");
const isFadeaway = document.getElementById('fadeawayCheck').checked;
const isContested = document.getElementById('contestedCheck').checked;
const is3 = y > 50 || x < 20 || x > 80;

const p = players.find(x => x.id === selectedPlayerId);
if (p) {
p.fga++;
if (is3) p.tpa++;
if (make) {
p.fgm++;
if (is3) {
p.tpm++;
p.pts += 3;
} else {
p.pts += 2;
}
}
p.shots.push({ x, y, make, is3, isFadeaway, isContested });
render();
}
}

function renderShots() {
const container = document.getElementById('shotMarkers');
const activePlayer = players.find(x => x.id === selectedPlayerId);
if (!container || !activePlayer) return;

container.innerHTML = activePlayer.shots.map(s => `
<div class="shot-marker ${s.make ? 'bg-green-500 text-black' : 'bg-red-600 text-white'}" style="left: ${s.x}%; top: ${s.y}%;">
${s.isFadeaway ? 'F' : (s.make ? 'O' : 'X')}
</div>
`).join('');
}

function saveGame() {
localStorage.setItem('basketballGameStats', JSON.stringify(players));
alert('Game statistics successfully saved!');
}

function newGame() {
if (confirm('Start a new game session? Unsaved progress will be reset.')) {
players.forEach(p => {
p.min = '00:00'; p.pts = 0; p.fgm = 0; p.fga = 0; p.tpm = 0; p.tpa = 0;
p.ast = 0; p.to = 0; p.rebAtt = 0; p.oreb = 0; p.dreb = 0;
p.stl = 0; p.blk = 0; p.def = 0; p.pf = 0; p.shots = [];
});
render();
}
}

const saved = localStorage.getItem('basketballGameStats');
if (saved) {
try { players = JSON.parse(saved); } catch (e) {}
}
render();
</script>
</body>
</html>
