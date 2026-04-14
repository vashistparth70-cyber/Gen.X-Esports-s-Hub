# Gen.X-Esports-s-Hub
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gen.X Esports Hub</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Orbitron', sans-serif;
    background: #050505;
    color: white;
}

.hero {
    text-align: center;
    padding: 50px;
}
.hero h1 {
    font-size: 45px;
    text-shadow: 0 0 20px #00f7ff;
}

.section {
    padding: 30px;
    text-align: center;
}

.card {
    background: #111;
    padding: 20px;
    margin: 15px auto;
    max-width: 400px;
    border-radius: 15px;
    box-shadow: 0 0 10px #00f7ff33;
}

.btn {
    padding: 10px 20px;
    border: 2px solid #00f7ff;
    color: #00f7ff;
    border-radius: 20px;
    background: none;
    cursor: pointer;
}
.btn:hover {
    background: #00f7ff;
    color: black;
}

input, select {
    padding: 10px;
    margin: 5px;
    width: 200px;
}

table {
    margin: auto;
    border-collapse: collapse;
}
td, th {
    padding: 10px;
    border: 1px solid #00f7ff;
}
</style>
</head>

<body>

<div class="hero">
<h1>Gen.X Esports Hub</h1>
<p>Join. Compete. Win.</p>
</div>

<!-- TOURNAMENT INFO -->
<div class="section">
<h2>🏆 Brawl Stars Tournament</h2>

<div class="card">
👤 Solo Entry: ₹50<br>
👥 Team Entry: ₹100<br>
📅 Date: 25 April<br>
🏆 Prize Pool: ₹<span id="prize">0</span>
</div>
</div>

<!-- REGISTRATION -->
<div class="section">
<h2>📝 Register</h2>

<input id="name" placeholder="Player Name"><br>

<select id="type">
<option value="50">Solo - ₹50</option>
<option value="100">Team - ₹100</option>
</select><br>

<button class="btn" onclick="register()">Register</button>

<p id="msg"></p>
</div>

<!-- LEADERBOARD -->
<div class="section">
<h2>🏅 Players</h2>

<table id="table">
<tr><th>Name</th><th>Type</th></tr>
</table>
</div>

<!-- CONTACT -->
<div class="section">
<h2>💬 Join Discord</h2>
<a href="#" class="btn">Join Server</a>
</div>

<script>
let total = 0;

function register(){
    let name = document.getElementById("name").value;
    let type = document.getElementById("type").value;
    let typeText = type == 50 ? "Solo" : "Team";

    if(name == ""){
        alert("Enter name");
        return;
    }

    total += parseInt(type);
    document.getElementById("prize").innerText = total;

    let table = document.getElementById("table");
    let row = table.insertRow();
    row.insertCell(0).innerText = name;
    row.insertCell(1).innerText = typeText;

    document.getElementById("msg").innerText = "Registered Successfully 🔥";
}
</script>

</body>
</html>
