<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Wife ❤️</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-color: #fff0f3;
            font-family: 'Arial', sans-serif;
            overflow: hidden;
            text-align: center;
        }

        h1 {
            color: #c9184a;
            font-size: 2.5rem;
            margin-bottom: 30px;
        }

        .container {
            position: relative;
            width: 100%;
            height: 100px;
        }

        button {
            padding: 15px 30px;
            font-size: 1.5rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s;
            position: absolute;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
            left: calc(50% - 100px);
        }

        #noBtn {
            background-color: #333;
            color: white;
            left: calc(50% + 20px);
        }

        #message {
            display: none;
            font-size: 1.8rem;
            color: #c9184a;
            font-weight: bold;
            padding: 20px;
        }
    </style>
</head>
<body>

    <div id="quiz">
        <h1>Will you be my Valentine?</h1>
        <div class="container">
            <button id="yesBtn">❤️ Yes</button>
            <button id="noBtn">🖤 No</button>
        </div>
    </div>

    <div id="message">
        You're not just mine, but Joel's too! 👶❤️
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const quiz = document.getElementById('quiz');
        const message = document.getElementById('message');

        // Move the "No" button when hovered
        noBtn.addEventListener('mouseover', () => {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            
            noBtn.style.position = 'absolute';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        });

        // Show the message when "Yes" is clicked
        yesBtn.addEventListener('click', () => {
            quiz.style.display = 'none';
            message.style.display = 'block';
        });
    </script>
</body>
</html>
