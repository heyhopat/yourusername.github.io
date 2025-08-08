<!DOCTYPE html><html>
<head>
  <title>Space Flappy Ship</title>
  <style>
    body {
      margin: 0;
      background-color: black;
      overflow: hidden;
    }
    canvas {
      display: block;
      margin: auto;
      background: url('https://upload.wikimedia.org/wikipedia/commons/9/95/The_Earth_seen_from_Apollo_17.jpg') repeat-x;
      background-size: cover;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas" width="480" height="640"></canvas>
  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");let shipImg = new Image();
shipImg.src = "https://upload.wikimedia.org/wikipedia/commons/6/6b/UFO_icon.png";

let planets = [
  "https://upload.wikimedia.org/wikipedia/commons/c/c7/Mercury_in_true_color.jpg",
  "https://upload.wikimedia.org/wikipedia/commons/e/e5/Venus-real_color.jpg",
  "https://upload.wikimedia.org/wikipedia/commons/9/97/The_Earth_seen_from_Apollo_17.jpg",
  "https://upload.wikimedia.org/wikipedia/commons/0/02/OSIRIS_Mars_true_color.jpg",
  "https://upload.wikimedia.org/wikipedia/commons/7/71/Jupiter_by_Cassini-Huygens.jpg",
  "https://upload.wikimedia.org/wikipedia/commons/2/29/Saturn_by_Cassini-Huygens.jpg"
];

let rocks = [];
let frame = 0;
let score = 0;
let gameOver = false;

let ship = {
  x: 50,
  y: 150,
  width: 40,
  height: 40,
  gravity: 0.3,
  lift: -6,
  velocity: 0
};

function drawBackground() {
  let planetImg = new Image();
  planetImg.src = planets[Math.floor(frame / 300) % planets.length];
  ctx.drawImage(planetImg, 0, 0, canvas.width, canvas.height);
}

function drawShip() {
  ctx.drawImage(shipImg, ship.x, ship.y, ship.width, ship.height);
}

function Rock(x) {
  this.x = x;
  this.width = 50;
  this.gap = 150;
  this.top = Math.random() * (canvas.height - this.gap - 100) + 50;
  this.bottom = canvas.height - (this.top + this.gap);

  this.draw = function() {
    ctx.fillStyle = "#888";
    ctx.fillRect(this.x, 0, this.width, this.top);
    ctx.fillRect(this.x, canvas.height - this.bottom, this.width, this.bottom);
  }

  this.update = function() {
    this.x -= 2;
    this.draw();
  }
}

function handleRocks() {
  if (frame % 100 === 0) {
    rocks.push(new Rock(canvas.width));
  }
  rocks.forEach((rock, index) => {
    rock.update();

    // Collision detection
    if (
      ship.x < rock.x + rock.width &&
      ship.x + ship.width > rock.x &&
      (ship.y < rock.top || ship.y + ship.height > canvas.height - rock.bottom)
    ) {
      gameOver = true;
    }

    if (rock.x + rock.width < 0) {
      rocks.splice(index, 1);
      score++;
    }
  });
}

function drawScore() {
  ctx.fillStyle = "white";
  ctx.font = "20px Arial";
  ctx.fillText("Score: " + score, 10, 30);
}

function update() {
  if (gameOver) {
    ctx.fillStyle = "white";
    ctx.font = "40px Arial";
    ctx.fillText("Game Over", canvas.width / 2 - 100, canvas.height / 2);
    return;
  }

  frame++;
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawBackground();
  handleRocks();
  drawShip();
  drawScore();

  ship.velocity += ship.gravity;
  ship.y += ship.velocity;

  if (ship.y + ship.height > canvas.height || ship.y < 0) {
    gameOver = true;
  }

  requestAnimationFrame(update);
}

document.addEventListener("keydown", function(e) {
  if (e.code === "Space") {
    ship.velocity = ship.lift;
  }
});

update();

  </script>
</body>
</html>
