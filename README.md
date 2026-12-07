# Dhiraj-Gaming-Zone.-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f4f8ff">
<title>Dhiraj Gaming Zone | Play Free Games</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --blue: #1769ff;
    --purple: #7655f7;
    --dark: #17233d;
    --muted: #77849c;
    --bg: #f4f7ff;
    --white: #ffffff;
}

body {
    font-family: Arial, sans-serif;
    background: var(--bg);
    color: var(--dark);
}

/* HEADER */

header {
    background: #ffffff;
    padding: 17px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 3px 20px #1b3b7510;
    position: sticky;
    top: 0;
    z-index: 50;
}

.brand {
    font-size: 22px;
    font-weight: 900;
    letter-spacing: -1px;
    color: var(--blue);
}

.brand span {
    color: var(--purple);
}

nav {
    display: flex;
    align-items: center;
    gap: 25px;
}

nav a {
    text-decoration: none;
    color: #52617b;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
}

nav a:hover {
    color: var(--blue);
}

.menu-btn {
    display: none;
    border: 0;
    background: #edf3ff;
    padding: 9px 13px;
    border-radius: 9px;
    font-size: 20px;
}

/* HERO */

.hero {
    margin: 35px auto;
    width: 86%;
    max-width: 1150px;
    padding: 65px 35px;
    text-align: center;
    border-radius: 28px;
    background: linear-gradient(120deg,#e4efff,#f1eaff);
    position: relative;
    overflow: hidden;
}

.hero:before {
    content: "🎮";
    position: absolute;
    font-size: 170px;
    opacity: .07;
    right: 30px;
    bottom: -40px;
}

.tag {
    display: inline-block;
    background: white;
    color: var(--blue);
    padding: 9px 17px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 1px;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: clamp(34px,6vw,58px);
    line-height: 1.15;
    margin-bottom: 15px;
    font-weight: 900;
}

.hero h1 span {
    color: var(--blue);
}

.hero p {
    color: #68758d;
    max-width: 540px;
    margin: 0 auto 27px;
    line-height: 1.7;
}

.primary-btn {
    background: linear-gradient(110deg,#1769ff,#7655f7);
    color: white;
    border: none;
    padding: 15px 30px;
    border-radius: 12px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 8px 22px #1769ff40;
    transition: .2s;
}

.primary-btn:hover {
    transform: translateY(-3px);
}

/* SECTIONS */

.section {
    width: 86%;
    max-width: 1150px;
    margin: 65px auto;
}

.section-title {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 25px;
    gap: 10px;
}

.section-title h2 {
    font-size: 27px;
}

.section-title p {
    color: var(--muted);
    font-size: 13px;
    margin-top: 6px;
}

.available {
    color: #079b67;
    background: #dff9ed;
    padding: 9px 14px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: bold;
}

/* GAME CARD */

.games-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(240px,1fr));
    gap: 22px;
}

.game-card {
    background: white;
    border-radius: 20px;
    padding: 15px;
    box-shadow: 0 7px 30px #243e7010;
    transition: .25s;
    border: 1px solid #e9eef8;
}

.game-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 15px 35px #243e7020;
}

.game-art {
    height: 175px;
    background: linear-gradient(135deg,#dfeeff,#ece5ff);
    border-radius: 14px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 70px;
    margin-bottom: 17px;
}

.game-card h3 {
    font-size: 20px;
    margin-bottom: 8px;
}

.game-card p {
    color: var(--muted);
    font-size: 13px;
    line-height: 1.6;
    margin-bottom: 15px;
}

.card-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.card-bottom span {
    color: #079b67;
    font-size: 11px;
    font-weight: bold;
}

.play-btn {
    background: #1769ff;
    color: white;
    border: 0;
    padding: 11px 18px;
    border-radius: 9px;
    font-weight: bold;
    cursor: pointer;
}

/* COMING SOON */

.coming {
    border: 2px dashed #d4dff0;
    border-radius: 18px;
    padding: 30px 15px;
    text-align: center;
    background: #ffffff80;
}

.coming .emoji {
    font-size: 35px;
    margin-bottom: 12px;
}

.coming h3 {
    margin-bottom: 8px;
}

.coming p {
    color: var(--muted);
    font-size: 13px;
}

/* GAME PAGE */

#gamePage {
    display: none;
    width: 100%;
    max-width: 1150px;
    margin: 40px auto 70px;
    padding: 0 20px;
}

.game-container {
    max-width: 460px;
    margin: auto;
    background: white;
    border-radius: 25px;
    padding: 24px;
    box-shadow: 0 10px 40px #1d3c7014;
    text-align: center;
    border: 1px solid #e8eef9;
}

.back-btn {
    display: block;
    margin-bottom: 25px;
    background: #edf3ff;
    border: 0;
    color: var(--blue);
    padding: 10px 15px;
    border-radius: 9px;
    font-weight: bold;
    cursor: pointer;
}

.game-logo {
    color: var(--blue);
    font-size: 27px;
    font-weight: 900;
}

.game-sub {
    color: var(--muted);
    font-size: 11px;
    letter-spacing: 2px;
    margin: 7px 0 22px;
}

.mode {
    display: flex;
    gap: 8px;
    padding: 5px;
    background: #f0f4fc;
    border-radius: 12px;
    margin-bottom: 20px;
}

.mode button {
    flex: 1;
    padding: 12px 5px;
    border: 0;
    border-radius: 9px;
    background: transparent;
    color: #68758d;
    font-weight: bold;
    cursor: pointer;
}

.mode button.active {
    color: white;
    background: linear-gradient(110deg,#1769ff,#7655f7);
}

.scores {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 9px;
    margin-bottom: 18px;
}

.score {
    background: #f4f7ff;
    border-radius: 12px;
    padding: 12px 4px;
}

.score span {
    color: #77849c;
    font-size: 11px;
}

.score strong {
    display: block;
    font-size: 24px;
    margin-top: 5px;
}

.x {color:#1769ff}
.o {color:#ed4c9b}
.d {color:#d89b16}

.status {
    padding: 13px;
    background: #edf3ff;
    color: #1769ff;
    border-radius: 11px;
    font-weight: bold;
    font-size: 14px;
    margin-bottom: 17px;
}

.board {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 10px;
}

.cell {
    aspect-ratio: 1;
    background: #f4f7ff;
    border: 2px solid #e2e9f6;
    border-radius: 15px;
    font-size: 48px;
    font-weight: 900;
    cursor: pointer;
    transition: .2s;
}

.cell:active {
    transform: scale(.93);
}

.cell.x {
    color: #1769ff;
}

.cell.o {
    color: #ed4c9b;
}

.cell.win {
    background: #d9f9eb;
    border-color: #20c98b;
    animation: pulse .5s infinite alternate;
}

@keyframes pulse {
    to {box-shadow: 0 0 15px #20c98b70}
}

.game-actions {
    display: flex;
    gap: 10px;
    margin-top: 20px;
}

.game-actions button {
    flex: 1;
    padding: 13px 5px;
    border: 0;
    border-radius: 10px;
    font-weight: bold;
    cursor: pointer;
}

.restart {
    background: linear-gradient(110deg,#1769ff,#7655f7);
    color: white;
}

.clear {
    background: #edf2fa;
    color: #52617b;
}

.sound-btn {
    width: 100%;
    padding: 11px;
    border: 1px solid #e2e9f6;
    border-radius: 10px;
    background: white;
    margin-top: 12px;
    color: #52617b;
    font-weight: bold;
}

/* POPUP */

.popup {
    position: fixed;
    inset: 0;
    z-index: 100;
    background: #15213bcc;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.popup.show {
    display: flex;
}

.popup-box {
    width: 100%;
    max-width: 330px;
    background: white;
    border-radius: 23px;
    padding: 30px 23px;
    text-align: center;
    animation: pop .3s ease;
}

@keyframes pop {
    from {transform: scale(.6);opacity:0}
    to {transform:scale(1);opacity:1}
}

.trophy {
    font-size: 65px;
    margin-bottom: 12px;
}

.popup-box h2 {
    color: var(--blue);
    margin-bottom: 10px;
}

.popup-box p {
    color: var(--muted);
    margin-bottom: 22px;
}

.popup-box button {
    width: 100%;
    padding: 14px;
    border: 0;
    background: linear-gradient(110deg,#1769ff,#7655f7);
    color: white;
    border-radius: 10px;
    font-weight: bold;
}

/* CONFETTI */

.confetti {
    position: fixed;
    top: -15px;
    z-index: 110;
    width: 9px;
    height: 14px;
    pointer-events: none;
    animation: fall 3s linear forwards;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(700deg);
        opacity: 0;
    }
}

/* FOOTER */

footer {
    background: #ffffff;
    border-top: 1px solid #e8eef8;
    padding: 30px 7%;
    text-align: center;
    color: #77849c;
    font-size: 13px;
    line-height: 2;
}

footer strong {
    color: var(--blue);
}

/* MOBILE */

@media(max-width:650px) {
    header {padding:15px 5%}
    .brand {font-size:18px}
    .menu-btn {display:block}
    nav {
        display:none;
        position:absolute;
        top:65px;
        left:0;
        width:100%;
        background:white;
        padding:22px;
        flex-direction:column;
        box-shadow:0 10px 20px #0001;
    }
    nav.show {display:flex}
    .hero {
        width:92%;
        padding:50px 18px;
        margin:22px auto;
    }
    .hero:before {font-size:100px}
    .section {width:92%;margin:45px auto}
    .section-title h2 {font-size:22px}
    .available {font-size:10px}
    .game-container {padding:18px}
    .cell {font-size:43px}
}
</style>
</head>

<body>

<!-- HEADER -->

<header>
    <div class="brand">DHIRAJ <span>GAMING ZONE</span></div>

    <button class="menu-btn" onclick="toggleMenu()">☰</button>

    <nav id="nav">
        <a onclick="goHome()">HOME</a>
        <a onclick="showGames()">GAMES</a>
        <a onclick="showAbout()">ABOUT</a>
    </nav>
</header>

<!-- HOME PAGE -->

<main id="homePage">

    <section class="hero">
        <div class="tag">🎮 YOUR GAMING DESTINATION</div>

        <h1>PLAY. ENJOY.<br><span>REPEAT.</span></h1>

        <p>
            Welcome to Dhiraj Gaming Zone!
            Discover fun browser games, challenge yourself
            and enjoy gaming anytime, anywhere.
        </p>

        <button class="primary-btn" onclick="showGames()">
            EXPLORE GAMES ↗
        </button>
    </section>

    <section class="section" id="gamesSection">

        <div class="section-title">
            <div>
                <h2>🎮 Our Games</h2>
                <p>Choose your favourite game and start playing.</p>
            </div>
            <div class="available">1 GAME LIVE</div>
        </div>

        <div class="games-grid">

            <div class="game-card">
                <div class="game-art">⭕ ❌</div>

                <h3>Tic Tac Toe</h3>

                <p>
                    Challenge the computer or play
                    with your friends in this classic game.
                </p>

                <div class="card-bottom">
                    <span>● AVAILABLE</span>
                    <button class="play-btn" onclick="openGame()">
                        PLAY NOW ↗
                    </button>
                </div>
            </div>

        </div>

        <div class="section-title" style="margin-top:45px">
            <div>
                <h2>🚀 Coming Soon</h2>
                <p>More exciting games are on the way!</p>
            </div>
        </div>

        <div class="games-grid">

            <div class="coming">
                <div class="emoji">🐍</div>
                <h3>Snake Game</h3>
                <p>Coming Soon</p>
            </div>

            <div class="coming">
                <div class="emoji">🧠</div>
                <h3>Memory Game</h3>
                <p>Coming Soon</p>
            </div>

            <div class="coming">
                <div class="emoji">🧩</div>
                <h3>Puzzle Game</h3>
                <p>Coming Soon</p>
            </div>

        </div>

    </section>

    <section class="section" id="aboutSection">
        <div class="section-title">
            <div>
                <h2>About Us</h2>
                <p>Welcome to Dhiraj Gaming Zone.</p>
            </div>
        </div>

        <div class="game-card">
            <p>
                Dhiraj Gaming Zone is a gaming website
                created to bring fun browser games to everyone.
                Play free games and enjoy exciting challenges.
                More games and features will be added in future updates.
            </p>
            <strong style="color:#1769ff">THANK YOU FOR PLAYING! 💙</strong>
        </div>
    </section>

</main>

<!-- TIC TAC TOE GAME PAGE -->

<section id="gamePage">

    <div class="game-container">

        <button class="back-btn" onclick="goHome()">
            ← BACK TO HOME
        </button>

        <div class="game-logo">TIC TAC TOE</div>
        <div class="game-sub">DHIRAJ GAMING ZONE</div>

        <div class="mode">
            <button id="one" class="active" onclick="setMode(1)">
                1 PLAYER
            </button>
            <button id="two" onclick="setMode(2)">
                2 PLAYERS
            </button>
        </div>

        <div class="scores">
            <div class="score">
                <span>PLAYER X</span>
                <strong class="x" id="sx">0</strong>
            </div>

            <div class="score">
                <span>DRAW</span>
                <strong class="d" id="sd">0</strong>
            </div>

            <div class="score">
                <span id="oLabel">COMPUTER</span>
                <strong class="o" id="so">0</strong>
            </div>
        </div>

        <div class="status" id="status">
            ⚡ Player X's Turn
        </div>

        <div class="board">
            <button class="cell" onclick="play(0)"></button>
            <button class="cell" onclick="play(1)"></button>
            <button class="cell" onclick="play(2)"></button>
            <button class="cell" onclick="play(3)"></button>
            <button class="cell" onclick="play(4)"></button>
            <button class="cell" onclick="play(5)"></button>
            <button class="cell" onclick="play(6)"></button>
            <button class="cell" onclick="play(7)"></button>
            <button class="cell" onclick="play(8)"></button>
        </div>

        <div class="game-actions">
            <button class="restart" onclick="resetGame()">↻ RESTART</button>
            <button class="clear" onclick="resetScores()">RESET SCORE</button>
        </div>

        <button class="sound-btn" id="soundBtn" onclick="toggleSound()">
            🔊 SOUND ON
        </button>

    </div>

</section>

<!-- WINNER POPUP -->

<div class="popup" id="popup">
    <div class="popup-box">
        <div class="trophy" id="trophy">🏆</div>
        <h2 id="result">PLAYER X WINS!</h2>
        <p id="message">Congratulations!</p>
        <button onclick="resetGame()">PLAY AGAIN ↗</button>
    </div>
</div>

<!-- FOOTER -->

<footer>
    <strong>DHIRAJ GAMING ZONE</strong><br>
    Play Free. Have Fun. Keep Gaming!<br>
    © <span id="year"></span> Dhiraj Gaming Zone. All Rights Reserved.
</footer>

<script>

/* WEBSITE NAVIGATION */

function toggleMenu() {
    document.getElementById("nav").classList.toggle("show");
}

function goHome() {
    document.getElementById("homePage").style.display = "block";
    document.getElementById("gamePage").style.display = "none";
    document.getElementById("nav").classList.remove("show");
    document.getElementById("popup").classList.remove("show");
    window.scrollTo(0,0);
}

function showGames() {
    goHome();
    document.getElementById("gamesSection").scrollIntoView({behavior:"smooth"});
}

function showAbout() {
    goHome();
    document.getElementById("aboutSection").scrollIntoView({behavior:"smooth"});
}

function openGame() {
    document.getElementById("homePage").style.display = "none";
    document.getElementById("gamePage").style.display = "block";
    document.getElementById("nav").classList.remove("show");
    resetGame();
    window.scrollTo(0,0);
}

document.getElementById("year").textContent = new Date().getFullYear();


/* TIC TAC TOE GAME */

let cells = Array(9).fill("");
let current = "X";
let mode = 1;
let gameOver = false;
let soundOn = true;

let scores = {X:0,O:0,draw:0};

const board = document.querySelectorAll(".cell");

const combos = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
];


/* SOUND EFFECTS */

let audioContext = null;

function getAudio() {
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) return null;

    if (!audioContext) audioContext = new AC();

    if (audioContext.state === "suspended") {
        audioContext.resume();
    }

    return audioContext;
}

function tone(freq,duration,delay=0,type="sine",volume=.12) {
    const ctx = getAudio();
    if (!ctx) return;

    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.connect(gain);
    gain.connect(ctx.destination);

    const start = ctx.currentTime + delay;

    osc.type = type;
    osc.frequency.setValueAtTime(freq,start);

    gain.gain.setValueAtTime(.0001,start);
    gain.gain.exponentialRampToValueAtTime(volume,start+.02);
    gain.gain.exponentialRampToValueAtTime(.0001,start+duration);

    osc.start(start);
    osc.stop(start+duration+.03);
}

function sound(type) {
    if (!soundOn) return;

    if (type === "click") {
        tone(500,.09,0,"sine",.08);
    }

    if (type === "win") {
        [523,659,784,1047,1319].forEach((n,i) => {
            tone(n,.32,i*.16,"triangle",.16);
        });
        tone(1047,.7,.85,"sine",.10);
    }

    if (type === "draw") {
        tone(350,.2);
        tone(280,.3,.22);
    }
}

function toggleSound() {
    soundOn = !soundOn;

    document.getElementById("soundBtn").textContent =
        soundOn ? "🔊 SOUND ON" : "🔇 SOUND OFF";

    if (soundOn) sound("click");
}


/* GAME MODE */

function setMode(n) {
    mode = n;

    document.getElementById("one").classList.toggle("active",n===1);
    document.getElementById("two").classList.toggle("active",n===2);

    document.getElementById("oLabel").textContent =
        n===1 ? "COMPUTER" : "PLAYER O";

    resetScores();
    resetGame();
}


/* PLAYER MOVE */

function play(i) {
    if (gameOver || cells[i] !== "") return;

    makeMove(i);

    if (!gameOver && mode===1 && current==="O") {
        document.getElementById("status").textContent =
            "🤖 Computer Thinking...";

        setTimeout(computerMove,450);
    }
}

function makeMove(i) {
    cells[i] = current;

    board[i].textContent = current;
    board[i].classList.add(current.toLowerCase());

    sound("click");

    const winning = combos.find(combo =>
        combo.every(index => cells[index]===current)
    );

    if (winning) {
        winning.forEach(index =>
            board[index].classList.add("win")
        );

        endGame(current);
        return;
    }

    if (cells.every(v=>v!=="")) {
        endGame("draw");
        return;
    }

    current = current==="X" ? "O" : "X";

    document.getElementById("status").textContent =
        mode===1 && current==="O"
        ? "🤖 Computer's Turn"
        : "⚡ Player "+current+"'s Turn";
}


/* COMPUTER AI */

function findWinningMove(player) {
    for (let i=0;i<9;i++) {
        if (cells[i]!=="") continue;

        cells[i]=player;

        const wins = combos.some(combo =>
            combo.every(index=>cells[index]===player)
        );

        cells[i]="";

        if (wins) return i;
    }

    return null;
}

function computerMove() {
    if (gameOver) return;

    let move = findWinningMove("O");

    if (move===null) move=findWinningMove("X");

    if (move===null && cells[4]==="") move=4;

    if (move===null) {
        const corners=[0,2,6,8].filter(i=>cells[i]==="
