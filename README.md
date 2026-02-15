# nft-mini-app
[nft.html](https://github.com/user-attachments/files/25321968/nft.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Подключаем SDK Telegram Web App -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <title>NFT P2P</title>
    <style>
        /* Стили, подстраивающиеся под тему Telegram */
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: var(--tg-theme-bg-color, #f5f5f5);
            color: var(--tg-theme-text-color, #000);
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 400px;
            margin: 0 auto;
        }
        .card {
            background: var(--tg-theme-secondary-bg-color, #fff);
            border-radius: 14px;
            padding: 20px;
            margin-bottom: 16px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }
        h1 {
            font-size: 24px;
            margin: 0 0 20px 0;
            color: var(--tg-theme-text-color, #000);
        }
        .btn {
            display: block;
            width: 100%;
            padding: 16px;
            margin: 8px 0;
            background: var(--tg-theme-button-color, #40a7e3);
            color: var(--tg-theme-button-text-color, #fff);
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 500;
            text-align: center;
            cursor: pointer;
            transition: opacity 0.2s;
        }
        .btn:active {
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h1>🖼 NFT P2P</h1>
            <p>Безопасный обмен NFT с гарантом</p>
            <button class="btn" onclick="sendCommand('newtrade')">➕ Создать сделку</button>
            <button class="btn" onclick="sendCommand('my_trades')">📋 Мои сделки</button>
            <button class="btn" onclick="sendCommand('rates')">💰 Курсы валют</button>
            <button class="btn" onclick="sendCommand('help')">❓ Помощь</button>
        </div>
    </div>

    <script>
        // Инициализация Telegram WebApp
        const tg = window.Telegram.WebApp;
        tg.expand(); // Растягиваем на весь экран
        tg.ready();  // Сообщаем Telegram, что приложение готово

        // Функция отправки команды боту
        function sendCommand(cmd) {
            tg.sendData('/' + cmd); // Отправляем команду боту
            tg.close(); // Закрываем мини-приложение
        }
    </script>
</body>
</html>
