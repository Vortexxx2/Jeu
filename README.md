<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Jeu de Voiture</title>
<style>
body {
    margin: 0;
    overflow: hidden;
    background: #333;
}

#game {
    position: relative;
    width: 400px;
    height: 600px;
    margin: auto;
    background: #555;
    overflow: hidden;
    border: 4px solid white;
}

.ligne {
    position: absolute;
    width: 10px;
    height: 80px;
    background: white;
    left: 195px;
}

#player {
    position: absolute;
    width: 50px;
    height: 90px;
    background: red;
    bottom: 20px;
    left: 175px;
    border-radius: 10px;
}

.enemy {
    position: absolute;
    width: 50px;
    height: 90px;
    background: blue;
    border-radius: 10px;
}

#score {
    color: white;
    text-align: center;
    font-size: 24px;
    margin-top: 10px;
}
</style>
</head>
<body>

<div id="score">Score : 0</div>

<div id="game">
    <div id="player"></div>
</div>

<script>
const game = document.getElementById("game");
const player = document.getElementById("player");
const scoreText = document.getElementById("score");

let playerX = 175;
let score = 0;
let gameOver = false;

document.addEventListener("keydown", (e) => {
    if (gameOver) return;

    if (e.key === "ArrowLeft" && playerX > 25) {
        playerX -= 75;
    }

    if (e.key === "ArrowRight" && playerX < 325) {
        playerX += 75;
    }

    player.style.left = playerX + "px";
});

// Lignes de route
for (let i = 0; i < 8; i++) {
    let ligne = document.createElement("div");
    ligne.classList.add("ligne");
    ligne.style.top = (i * 100) + "px";
    game.appendChild(ligne);
}

const lignes = document.querySelectorAll(".ligne");

function moveRoad() {
    lignes.forEach(ligne => {
        let top = parseInt(ligne.style.top);
        top += 5;

        if (top > 600) {
            top = -80;
        }

        ligne.style.top = top + "px";
    });
}

function createEnemy() {
    if (gameOver) return;

    let enemy = document.createElement("div");
    enemy.classList.add("enemy");

    const lanes = [25, 100, 175, 250, 325];
    enemy.style.left = lanes[Math.floor(Math.random() * lanes.length)] + "px";
    enemy.style.top = "-100px";

    game.appendChild(enemy);

    let interval = setInterval(() => {
        if (gameOver) {
            clearInterval(interval);
            return;
        }

        let top = parseInt(enemy.style.top);
        top += 6;
        enemy.style.top = top + "px";

        let enemyRect = enemy.getBoundingClientRect();
        let playerRect = player.getBoundingClientRect();

        if (
            enemyRect.left < playerRect.right &&
            enemyRect.right > playerRect.left &&
            enemyRect.top < playerRect.bottom &&
            enemyRect.bottom > playerRect.top
        ) {
            gameOver = true;
            alert("Game Over ! Score : " + score);
            location.reload();
        }

        if (top > 600) {
            score++;
            scoreText.textContent = "Score : " + score;
            enemy.remove();
            clearInterval(interval);
        }
    }, 20);
}

setInterval(() => {
    if (!gameOver) moveRoad();
}, 20);

setInterval(createEnemy, 1200);
</script>

</body>
</html>
