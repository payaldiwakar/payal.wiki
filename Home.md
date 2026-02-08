
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy Valentine's Day ❤️</title>

    <style>
        body {
            background-color: #ffe6eb;
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 60px;
        }

        h1 {
            color: #d6336c;
            font-size: 48px;
        }

        p {
            font-size: 22px;
            color: #333;
        }

        .question-box {
            margin: 30px;
        }

        button {
            background-color: #ff4d6d;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 25px;
            margin: 6px;
            cursor: pointer;
        }

        button:hover {
            background-color: #d6336c;
        }

        #response {
            font-size: 26px;
            margin-top: 30px;
            color: #6a0572;
        }

        .heart {
            font-size: 70px;
            animation: pulse 1s infinite;
            margin-top: 20px;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
    </style>
</head>

<body>

    <h1>Happy Valentine's Day 💕</h1>
    <p>Answer these questions for me 😘</p>

    <div class="question-box">
        <p>💖 Do you like me?</p>
        <button onclick="showAnswer('Yay! That makes me so happy 🥰')">Yes</button>
        <button onclick="showAnswer('Aww 😢 but I still like you!')">No</button>
    </div>

    <div class="question-box">
        <p>🌹 Will you be my Valentine?</p>
        <button onclick="showAnswer('Best decision ever 💘')">Yes, of course!</button>
        <button onclick="showAnswer('I’ll wait 😏')">Maybe</button>
    </div>

    <div class="question-box">
        <p>🍫 What do you want on Valentine’s Day?</p>
        <button onclick="showAnswer('Chocolate date it is 🍫😍')">Chocolate</button>
        <button onclick="showAnswer('Movie night sounds perfect 🎬❤️')">Movie</button>
        <button onclick="showAnswer('Romantic dinner coming up 🍷💕')">Dinner</button>
    </div>

    <p id="response"></p>
    <div class="heart">❤️</div>

    <script>
        function showAnswer(message) {
            document.getElementById("response").innerText = message;
        }
    </script>

</body>
</html>