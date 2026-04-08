<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<title>Ойлан да Тап!</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Baloo+2:wght@600&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #5f9cff, #9b59b6);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

/* Card */
.card {
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(20px);
    padding: 30px;
    border-radius: 25px;
    text-align: center;
    color: white;
    width: 370px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.3);
}

/* Title */
.title {
    font-family: 'Baloo 2', cursive;
    font-size: 32px;
    margin-bottom: 10px;
}

/* Image */
img {
    width: 170px;
    height: 170px;
    object-fit: contain;
}

/* Question */
.question {
    font-size: 20px;
    margin: 15px 0;
}

/* Buttons */
button {
    padding: 12px 25px;
    margin: 8px;
    border: none;
    border-radius: 15px;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
}

.true { background: #00b894; }
.false { background: #d63031; }

button:hover {
    transform: scale(1.1);
}

/* SCORE */
#score {
    margin-top: 10px;
}

/* RESULT POPUP */
#result {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) scale(0);
    font-size: 42px;
    font-weight: bold;
    padding: 25px 45px;
    border-radius: 20px;
    color: white;
    z-index: 1000;
}

/* ANIMATION */
.show {
    animation: pop 0.6s ease;
    transform: translate(-50%, -50%) scale(1);
}

@keyframes pop {
    0% { transform: translate(-50%, -50%) scale(0.3); }
    50% { transform: translate(-50%, -50%) scale(1.2); }
    100% { transform: translate(-50%, -50%) scale(1); }
}

.correct-bg { background: #00b894; }
.wrong-bg { background: #d63031; }

</style>
</head>

<body>

<div class="card">
    <div class="title">🧠 Ойлан да Тап!</div>

    <img id="image">

    <div class="question" id="question"></div>

    <button class="true" onclick="answer(true)">ИӘ</button>
    <button class="false" onclick="answer(false)">ЖОҚ</button>

    <div id="score">Ұпай: 0</div>
</div>

<div id="result"></div>

<script>

const questions = [
{
    q: "Мысық ұша ма?",
    a: false,
    img: "https://images.unsplash.com/photo-1518791841217-8f162f1e1131"
},
{
    q: "Балық суда өмір сүре ме?",
    a: true,
    img: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e"
},
{
    q: "Құс ұша ма?",
    a: true,
    img: "data:image/jpeg;base64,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"
},
{
    q: "Алма көк пе?",
    a: false,
    img: "https://images.unsplash.com/photo-1567306226416-28f0efdc88ce"
}
];

let current = 0;
let score = 0;

function loadQuestion() {
    document.getElementById("question").innerText = questions[current].q;
    document.getElementById("image").src = questions[current].img;
}

function showResult(text, isCorrect){
    const result = document.getElementById("result");

    result.innerText = text;
    result.className = "show " + (isCorrect ? "correct-bg" : "wrong-bg");

    setTimeout(() => {
        result.className = "";
    }, 900);
}

function answer(userAnswer) {
    let correct = questions[current].a;

    // 🔥 ДҰРЫС ЛОГИКА
    if(userAnswer === correct){
        score++; // тек дұрыс болса ғана қосылады
        showResult("ДҰРЫС ✅", true);
    } else {
        showResult("ҚАТЕ ❌", false);
    }

    document.getElementById("score").innerText = "Ұпай: " + score;

    current++;

    setTimeout(() => {
        if(current < questions.length){
            loadQuestion();
        } else {
            document.querySelector(".card").innerHTML =
            "<h1>🎉 Жарайсың!</h1><p>Ұпай: " + score + "</p>";
        }
    }, 1000);
}

loadQuestion();

</script>

</body>
</html>
