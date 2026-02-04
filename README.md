# geografijos-zaidimai-pusiasaliai
Geo pusiasaliai
<!DOCTYPE html>
<html lang="lt">
<head>
<meta charset="UTF-8">
<title>Pusiasaliai – geografijos žaidimas</title>
<style>
body { font-family: Arial; text-align: center; background:#f5f5f5; }
#question { font-size: 24px; margin: 20px; }
#result { font-size: 20px; margin: 10px; }
img { width: 95%; max-width: 1100px; cursor: crosshair; border:1px solid #444; }
</style>
</head>
<body>

<h1>Pusiasaliai</h1>
<div id="question"></div>
<img id="map" src="https://upload.wikimedia.org/wikipedia/commons/8/80/World_map_-_low_resolution.svg">
<div id="result"></div>

<script>
const objects = [
 {name:"Skandinavijos pusiasalis", x:530, y:130, r:50},
 {name:"Kolos pusiasalis", x:580, y:120, r:35},
 {name:"Jutlandijos pusiasalis", x:510, y:165, r:35},
 {name:"Bretanės pusiasalis", x:470, y:195, r:35},
 {name:"Pirėnų pusiasalis", x:470, y:225, r:45},
 {name:"Apeninų pusiasalis", x:510, y:240, r:40},
 {name:"Balkanų pusiasalis", x:540, y:235, r:45},
 {name:"Mažosios Azijos pusiasalis", x:580, y:245, r:45},
 {name:"Arabijos pusiasalis", x:610, y:280, r:55},
 {name:"Indostano pusiasalis", x:660, y:300, r:55},
 {name:"Indokinijos pusiasalis", x:690, y:290, r:45},
 {name:"Malakos pusiasalis", x:700, y:320, r:35},
 {name:"Korėjos pusiasalis", x:740, y:240, r:35},
 {name:"Kamčiatkos pusiasalis", x:800, y:180, r:40},
 {name:"Čiukčių pusiasalis", x:810, y:140, r:40},
 {name:"Jamalo pusiasalis", x:600, y:140, r:35},
 {name:"Gydano pusiasalis", x:620, y:140, r:35},
 {name:"Taimyro pusiasalis", x:650, y:135, r:45},
 {name:"Somalio pusiasalis", x:620, y:330, r:45},
 {name:"Keip Jorko pusiasalis", x:770, y:370, r:40},
 {name:"Aliaskos pusiasalis", x:120, y:210, r:50},
 {name:"Labradoro pusiasalis", x:260, y:210, r:45},
 {name:"Floridos pusiasalis", x:260, y:300, r:35},
 {name:"Jukatano pusiasalis", x:230, y:320, r:40},
 {name:"Kalifornijos pusiasalis", x:170, y:290, r:45},
 {name:"Antarktidos pusiasalis", x:500, y:470, r:60}
];

let current;

function nextQuestion(){
 current = objects[Math.floor(Math.random()*objects.length)];
 document.getElementById("question").innerText = "Surask: " + current.name;
 document.getElementById("result").innerText = "";
}

document.getElementById("map").onclick = e => {
 const rect = e.target.getBoundingClientRect();
 const x = e.clientX - rect.left;
 const y = e.clientY - rect.top;
 const d = Math.hypot(x-current.x, y-current.y);
 document.getElementById("result").innerText =
  d < current.r ? "✅ Teisingai!" : "❌ Neteisingai";
 setTimeout(nextQuestion, 1300);
};

nextQuestion();
</script>

</body>
</html>
