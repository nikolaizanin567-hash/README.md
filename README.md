<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Волшебное лето!</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Comic Sans MS', cursive, sans-serif;
            background: linear-gradient(to bottom, #87CEEB, #98FB98);
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }
        header {
            padding: 30px 0;
        }
        h1 {
            color: #FF6347;
            font-size: 2.5em;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        .summer-img {
            width: 100%;
            max-width: 400px;
            border-radius: 20px;
            box-shadow: 0 8px 15px rgba(0,0,0,0.1);
            margin: 20px auto;
        }
        .activities {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        .activity-card {
            background-color: rgba(255, 255, 255, 0.8);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        button {
            background-color: #FFD700;
            color: #8B4513;
            border: none;
            padding: 12px 25px;
            font-size: 1.1em;
            border-radius: 30px;
            cursor: pointer;
            margin: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            font-weight: bold;
        }
        button:hover {
            background-color: #FFC107;
        }
        footer {
            margin-top: 40px;
            color: #fff;
            font-size: 0.9em;
            padding: 20px;
            background-color: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
        }
        @media (max-width: 600px) {
            h1 { font-size: 2em; }
            .activities { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>☀️ Волшебное лето! ☀️</h1>
            <p>Самое тёплое и весёлое время года!</p>
        </header>

        <div>
            <img src="https://via.placeholder.com/400x250/FFD700/333333?text=☀️+Лето+☀️"
                 alt="Летнее солнце" class="summer-img">
        </div>

        <section>
            <h2>Чем заняться летом?</h2>
            <div class="activities">
                <div class="activity-card">
                    <h3>🏖️ Купание в море</h3>
                    <p>Плавать, нырять и строить замки из песка!</p>
                </div>
                <div class="activity-card">
                    <h3>🍦 Мороженое</h3>
                    <p>Пробовать разные вкусы — ванильное, шоколадное, клубничное!</p>
                </div>
                <div class="activity-card">
                    <h3>🌾 Прогулки в парке</h3>
                    <p>Дышать свежим воздухом и кормить уточек!</p>
                </div>
                <div class="activity-card">
                    <h3>⛹️ Игры с друзьями</h3>
                    <p>Играть в футбол, догонялки и прятки!</p>
                </div>
            </div>
        </section>

        <section>
            <h2>Летние загадки</h2>
            <button onclick="alert('Правильный ответ: Солнце! ☀️')">Загадка 1: Что светит днём и греет нас?</button>
            <button onclick="alert('Правильный ответ: Радуга! 🌈')">Загадка 2: После дождя в небе появляется...</button>
        </section>

        <footer>
            <p>Наслаждайтесь летом! Создано с любовью.</p>
        </footer>
    </div>
</body>
</html># README.md
