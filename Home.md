``Welcome to the newtonslawsvera wiki!

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Newton's Law Frogger</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background: #14213d;
    color: white;
    text-align: center;
  }
  h1 { margin: 12px 0 4px; }
  #instructions { margin: 0 10px 10px; font-size: 15px; }
  #gameWrap {
    width: min(760px, 96vw);
    margin: auto;
    position: relative;
  }
  canvas {
    width: 100%;
    max-width: 720px;
    border: 4px solid white;
    border-radius: 10px;
    background: #333;
    display: block;
    margin: auto;
  }
  #hud {
    display: flex;
    justify-content: space-between;
    gap: 8px;
    max-width: 720px;
    margin: 8px auto;
    flex-wrap: wrap;
  }
  .stat {
    background: #253858;
    padding: 8px 12px;
    border-radius: 8px;
    flex: 1;
    min-width: 130px;
  }
  #questionBox, #startBox, #endBox {
    background: white;
    color: #111;
    max-width: 650px;
    margin: 10px auto;
    padding: 18px;
    border-radius: 12px;
    box-shadow: 0 4px 14px rgba(0,0,0,.35);
  }
  #questionBox { display: none; }
  #question {
    font-size: 22px;
    font-weight: bold;
    margin-bottom: 12px;
  }
  input {
    font-size: 22px;
    width: 180px;
    padding: 8px;
    text-align: center;
    border: 2px solid #333;
    border-radius: 7px;
  }
  button {
    font-size: 18px;
    padding: 9px 18px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    background: #2a9d8f;
    color: white;
    margin: 5px;
  }
  button:hover { filter: brightness(1.1); }
  #feedback { min-height: 25px; font-weight: bold; margin-top: 8px; }
  #endBox { display: none; }
  .small { font-size: 14px; color: #444; }
</style>
</head>
<body>

<h1>🐸 Newton's Law Frogger</h1>
<p id="instructions">
  Use <b>↑</b> to jump forward, <b>←</b> and <b>→</b> to move sideways.
  Every forward jump requires a Newton's 2nd Law question.
</p>

<div id="gameWrap">
  <div id="hud">
    <div class="stat">Question: <span id="qCount">0</span>/10+</div>
    <div class="stat">Correct: <span id="correct">0</span></div>
    <div class="stat">Mistakes: <span id="wrong">0</span>/3</div>
    <div class="stat">Accuracy: <span id="accuracy">0%</span></div>
  </div>

  <canvas id="game" width="720" height="560"></canvas>

  <div id="startBox">
    <h2>Ready to Cross?</h2>
    <p>Answer a Newton's 2nd Law question correctly to make each forward jump.</p>
    <p><b>Formula:</b> F = m × a</p>
    <button onclick="startGame()">START GAME</button>
  </div>

  <div id="questionBox">
    <div id="question"></div>
    <input id="answer" type="number" step="any" autocomplete="off">
    <br>
    <button onclick="submitAnswer()">SUBMIT ANSWER</button>
    <div id="feedback"></div>
    <p class="small">Enter only the number. Example: 12</p>
  </div>

  <div id="endBox">
    <h2 id="endTitle"></h2>
    <p id="endMessage"></p>
    <h2>Final Accuracy: <span id="finalAccuracy"></span></h2>
    <button onclick="startGame()">PLAY AGAIN</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const rows = 11;
const rowH = canvas.height / rows;
const frog = { x: canvas.width/2 - 18, y: canvas.height-rowH+12, size: 34 };

let cars = [];
let gameRunning = false;
let questionOpen = false;
let currentQuestion = null;
let questionIndex = 0;
let correctCount = 0;
let wrongCount = 0;
let attempts = 0;
let frogRow = rows - 1;
let targetQuestions = 10;
let lastTime = 0;

const questions = [
  {m:2, a:3, ask:"A 2 kg object accelerates at 3 m/s². What is the net force?", answer:6},
  {m:4, a:2, ask:"A 4 kg cart accelerates at 2 m/s². What is the net force?", answer:8},
  {m:5, a:4, ask:"A 5 kg object accelerates at 4 m/s². What is the net force?", answer:20},
  {m:10, a:3, ask:"A 10 kg box accelerates at 3 m/s². What is the net force?", answer:30},
  {m:6, a:2, ask:"A 6 kg sled accelerates at 2 m/s². What is the net force?", answer:12},
  {m:3, a:5, ask:"A 3 kg ball accelerates at 5 m/s². What is the net force?", answer:15},
  {m:8, a:2, ask:"An 8 kg object accelerates at 2 m/s². What is the net force?", answer:16},
  {m:7, a:3, ask:"A 7 kg cart accelerates at 3 m/s². What is the net force?", answer:21},
  {m:12, a:2, ask:"A 12 kg object accelerates at 2 m/s². What is the net force?", answer:24},
  {m:9, a:4, ask:"A 9 kg wagon accelerates at 4 m/s². What is the net force?", answer:36},
  {m:15, a:2, ask:"A 15 kg object accelerates at 2 m/s². What is the net force?", answer:30},
  {m:20, a:3, ask:"A 20 kg cart accelerates at 3 m/s². What is the net force?", answer:60},
  {m:4, a:5, ask:"A 4 kg object accelerates at 5 m/s². What is the net force?", answer:20},
  {m:11, a:2, ask:"An 11 kg object accelerates at 2 m/s². What is the net force?", answer:22},
  {m:6, a:5, ask:"A 6 kg object accelerates at 5 m/s². What is the net force?", answer:30}
];

function shuffle(array) {
  return [...array].sort(() => Math.random() - 0.5);
}

let questionSet = [];

function startGame() {
  gameRunning = true;
  questionOpen = false;
  questionIndex = 0;
  correctCount = 0;
  wrongCount = 0;
  attempts = 0;
  frogRow = rows - 1;
  frog.x = canvas.width/2 - frog.size/2;
  frog.y = frogRow*rowH + 10;

  questionSet = shuffle(questions).slice(0, targetQuestions);
  document.getElementById("startBox").style.display = "none";
  document.getElementById("endBox").style.display = "none";
  document.getElementById("questionBox").style.display = "none";
  updateHUD();
  createCars();
}

function createCars() {
  cars = [];
  for (let r=1; r<rows-1; r++) {
    const count = 2 + (r % 2);
    for (let i=0; i<count; i++) {
      cars.push({
        row:r,
        x: i * (canvas.width/count) + Math.random()*70,
        w: 65 + Math.random()*35,
        h: 30,
        speed: (r % 2 === 0 ? 1 : -1) * (55 + Math.random()*55)
      });
    }
  }
}

function updateHUD() {
  document.getElementById("qCount").textContent = questionIndex;
  document.getElementById("correct").textContent = correctCount;
  document.getElementById("wrong").textContent = wrongCount;
  const acc = attempts ? Math.round(correctCount/attempts*100) : 0;
  document.getElementById("accuracy").textContent = acc + "%";
}

function askQuestion() {
  if (!gameRunning || questionOpen || questionIndex >= questionSet.length) return;

  currentQuestion = questionSet[questionIndex];
  questionOpen = true;
  document.getElementById("question").textContent =
    currentQuestion.ask + "  F = m × a";
  document.getElementById("answer").value = "";
  document.getElementById("feedback").textContent = "";
  document.getElementById("questionBox").style.display = "block";
  document.getElementById("answer").focus();
}

function submitAnswer() {
  if (!questionOpen || !currentQuestion) return;

  const input = Number(document.getElementById("answer").value);
  if (document.getElementById("answer").value.trim() === "" || !Number.isFinite(input)) return;

  attempts++;

  if (Math.abs(input - currentQuestion.answer) < 0.001) {
    correctCount++;
    questionIndex++;
    document.getElementById("feedback").textContent = "✅ Correct! Jump!";
    updateHUD();

    setTimeout(() => {
      document.getElementById("questionBox").style.display = "none";
      questionOpen = false;
      frogRow--;
      frog.y = frogRow*rowH + 10;

      if (frogRow <= 0 || questionIndex >= targetQuestions) {
        finishGame();
      }
    }, 450);
  } else {
    wrongCount++;
    updateHUD();

    if (wrongCount >= 3) {
      document.getElementById("feedback").textContent = "❌ 3 incorrect answers — starting over!";
      setTimeout(() => {
        document.getElementById("questionBox").style.display = "none";
        restartAfterMistakes();
      }, 800);
    } else {
      document.getElementById("feedback").textContent =
        "❌ Not quite. Try again. Mistakes: " + wrongCount + "/3";
    }
  }
}

function restartAfterMistakes() {
  gameRunning = false;
  questionOpen = false;
  setTimeout(startGame, 300);
}

function finishGame() {
  gameRunning = false;
  questionOpen = false;
  document.getElementById("questionBox").style.display = "none";
  const accuracy = attempts ? Math.round(correctCount/attempts*100) : 0;
  document.getElementById("finalAccuracy").textContent = accuracy + "%";

  if (accuracy === 100) {
    document.getElementById("endTitle").textContent = "🏆 You Made It Across!";
    document.getElementById("endMessage").textContent =
      "Amazing! You answered every question correctly on the first try.";
  } else {
    document.getElementById("endTitle").textContent = "🐸 You Made It Across!";
    document.getElementById("endMessage").textContent =
      "You completed all " + targetQuestions + " Newton's 2nd Law questions.";
  }
  document.getElementById("endBox").style.display = "block";
}

function moveSideways(dx) {
  if (!gameRunning || questionOpen) return;
  frog.x += dx;
  frog.x = Math.max(0, Math.min(canvas.width-frog.size, frog.x));
}

document.addEventListener("keydown", e => {
  if (!gameRunning) return;

  if (e.key === "ArrowUp") {
    e.preventDefault();
    askQuestion();
  }
  if (e.key === "ArrowLeft") {
    e.preventDefault();
    moveSideways(-42);
  }
  if (e.key === "ArrowRight") {
    e.preventDefault();
    moveSideways(42);
  }
  if (e.key === "Enter" && questionOpen) {
    submitAnswer();
  }
});

function drawBackground() {
  for (let r=0; r<rows; r++) {
    if (r === 0) {
      ctx.fillStyle = "#4caf50";
    } else if (r === rows-1) {
      ctx.fillStyle = "#4caf50";
    } else if (r % 2 === 0) {
      ctx.fillStyle = "#444";
    } else {
      ctx.fillStyle = "#555";
    }
    ctx.fillRect(0, r*rowH, canvas.width, rowH);

    if (r > 0 && r < rows-1) {
      ctx.strokeStyle = "#ddd";
      ctx.setLineDash([25, 20]);
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(0, r*rowH);
      ctx.lineTo(canvas.width, r*rowH);
      ctx.stroke();
      ctx.setLineDash([]);
    }
  }

  ctx.fillStyle = "white";
  ctx.font = "bold 22px Arial";
  ctx.fillText("FINISH!", 15, 32);
  ctx.fillText("START", 15, canvas.height-15);
}

function drawFrog() {
  ctx.font = "34px Arial";
  ctx.fillText("🐸", frog.x, frog.y+30);
}

function drawCars() {
  cars.forEach(car => {
    ctx.fillStyle = car.speed > 0 ? "#e63946" : "#f4a261";
    ctx.fillRect(car.x, car.row*rowH+18, car.w, car.h);
    ctx.fillStyle = "#bde0fe";
    ctx.fillRect(car.x+10, car.row*rowH+22, car.w-20, 12);
    ctx.fillStyle = "#111";
    ctx.beginPath();
    ctx.arc(car.x+15, car.row*rowH+48, 6, 0, Math.PI*2);
    ctx.arc(car.x+car.w-15, car.row*rowH+48, 6, 0, Math.PI*2);
    ctx.fill();
  });
}

function updateCars(dt) {
  if (!gameRunning) return;
  cars.forEach(car => {
    car.x += car.speed * dt;
    if (car.speed > 0 && car.x > canvas.width + 20) car.x = -car.w - 20;
    if (car.speed < 0 && car.x + car.w < -20) car.x = canvas.width + 20;
  });
}

function checkCollision() {
  if (!gameRunning || questionOpen || frogRow === 0 || frogRow === rows-1) return;

  for (const car of cars) {
    if (car.row !== frogRow) continue;
    const fx = frog.x + 5, fw = frog.size - 10;
    const fy = frog.y + 5, fh = frog.size - 8;
    const cy = car.row*rowH+18;

    if (fx < car.x+car.w && fx+fw > car.x &&
        fy < cy+car.h && fy+fh > cy) {
      frogRow = rows-1;
      frog.x = canvas.width/2 - frog.size/2;
      frog.y = frogRow*rowH + 10;
      document.getElementById("feedback").textContent =
        "🚗 Hit by a car! Back to the start — your questions are still counted.";
      break;
    }
  }
}

function gameLoop(time) {
  const dt = Math.min((time-lastTime)/1000, .05);
  lastTime = time;

  updateCars(dt);
  checkCollision();

  ctx.clearRect(0,0,canvas.width,canvas.height);
  drawBackground();
  drawCars();
  drawFrog();

  requestAnimationFrame(gameLoop);
}

requestAnimationFrame(gameLoop);
</script>
</body>
</html>````
