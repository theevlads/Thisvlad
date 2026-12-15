<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aether AI — Автономный Веб-Интеллект</title>
    <style>
        :root {
            --bg-gradient: radial-gradient(circle at 15% 15%, #0f292e 0%, #090d16 55%, #05070c 100%);
            --glass-bg: rgba(255, 255, 255, 0.04);
            --glass-border: rgba(255, 255, 255, 0.09);
            --accent: #10b981;
            --accent-glow: rgba(16, 185, 129, 0.25);
            --text-primary: #f1f5f9;
            --text-secondary: #94a3b8;
            --user-bubble: linear-gradient(135deg, #059669, #0d9488);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background: var(--bg-gradient);
            color: var(--text-primary);
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        header {
            padding: 16px 28px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--glass-border);
            background: rgba(9, 13, 22, 0.7);
            backdrop-filter: blur(12px);
            z-index: 10;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            font-size: 18px;
        }

        .status-dot {
            width: 9px;
            height: 9px;
            background-color: var(--accent);
            border-radius: 50%;
            box-shadow: 0 0 10px var(--accent);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.5; transform: scale(1.2); }
        }

        .clear-btn {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            color: var(--text-secondary);
            padding: 7px 14px;
            border-radius: 20px;
            font-size: 13px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .clear-btn:hover {
            color: var(--text-primary);
            border-color: var(--accent);
        }

        .chat-viewport {
            flex: 1;
            overflow-y: auto;
            padding: 24px 16px 120px 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .chat-stream {
            width: 100%;
            max-width: 740px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .hero {
            text-align: center;
            margin-top: 10vh;
            padding: 20px;
        }

        .hero-icon {
            width: 56px;
            height: 56px;
            margin: 0 auto 18px;
            border-radius: 16px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 26px;
            box-shadow: 0 8px 32px var(--accent-glow);
        }

        .hero h1 {
            font-size: 28px;
            font-weight: 600;
            margin-bottom: 10px;
        }

        .hero p {
            color: var(--text-secondary);
            font-size: 15px;
            max-width: 480px;
            margin: 0 auto 24px;
            line-height: 1.5;
        }

        .pills {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
        }

        .pill {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            color: var(--text-primary);
            padding: 9px 16px;
            border-radius: 24px;
            font-size: 13px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .pill:hover {
            background: rgba(16, 185, 129, 0.12);
            border-color: var(--accent);
            transform: translateY(-1px);
        }

        .msg-wrapper {
            display: flex;
            flex-direction: column;
            width: 100%;
        }

        .msg-user {
            align-self: flex-end;
            background: var(--user-bubble);
            color: #fff;
            padding: 12px 18px;
            border-radius: 20px 20px 4px 20px;
            max-width: 78%;
            font-size: 15px;
            line-height: 1.5;
        }

        .msg-ai {
            align-self: flex-start;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(10px);
            padding: 18px 22px;
            border-radius: 4px 20px 20px 20px;
            width: 100%;
            font-size: 15px;
            line-height: 1.65;
        }

        .ai-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 12px;
            color: var(--accent);
            font-weight: 600;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        .msg-ai h4 {
            color: #fff;
            margin: 12px 0 6px;
            font-size: 16px;
        }

        .msg-ai p {
            margin-bottom: 10px;
            color: #e2e8f0;
        }

        .msg-ai ul {
            margin-left: 20px;
            margin-bottom: 12px;
            color: #cbd5e1;
        }

        .msg-ai li {
            margin-bottom: 5px;
        }

        .source-footer {
            margin-top: 14px;
            padding-top: 10px;
            border-top: 1px solid var(--glass-border);
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .source-link {
            font-size: 12px;
            color: var(--accent);
            text-decoration: none;
            background: rgba(16, 185, 129, 0.1);
            padding: 4px 12px;
            border-radius: 12px;
        }

        .dock-container {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 16px;
            background: linear-gradient(to top, #05070c 60%, transparent);
            display: flex;
            justify-content: center;
        }

        .search-bar {
            width: 100%;
            max-width: 740px;
            background: rgba(20, 27, 41, 0.85);
            backdrop-filter: blur(16px);
            border: 1px solid var(--glass-border);
            border-radius: 28px;
            padding: 6px 8px 6px 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
        }

        .search-bar:focus-within {
            border-color: var(--accent);
        }

        .search-bar input {
            flex: 1;
            background: transparent;
            border: none;
            color: #fff;
            font-size: 15px;
            outline: none;
        }

        .ask-btn {
            background: var(--accent);
            color: #042f2e;
            border: none;
            border-radius: 22px;
            padding: 10px 20px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
        }

        .ask-btn:hover {
            background: #34d399;
        }
    </style>
</head>
<body>

<header>
    <div class="brand">
        <div class="status-dot"></div>
        <span>Aether Web AI</span>
    </div>
    <button class="clear-btn" onclick="clearDialog()">Очистить чат</button>
</header>

<div class="chat-viewport" id="viewport">
    <div class="chat-stream" id="stream">
        <div class="hero" id="heroScreen">
            <div class="hero-icon">🌐</div>
            <h1>Что вы хотите узнать?</h1>
            <p>Я автоматически ищу информацию в открытых базах интернета, анализирую факты и формирую ответ без ручных настроек.</p>
            <div class="pills">
                <div class="pill" onclick="quickAsk('Что такое квантовый компьютер?')">⚛️ Квантовый компьютер</div>
                <div class="pill" onclick="quickAsk('Кто такой Леонардо да Винчи?')">🎨 Леонардо да Винчи</div>
                <div class="pill" onclick="quickAsk('Как устроена Солнечная система?')">🪐 Солнечная система</div>
                <div class="pill" onclick="quickAsk('Сколько будет (480 / 6) * 15?')">🧮 Решить пример</div>
            </div>
        </div>
    </div>
</div>

<div class="dock-container">
    <div class="search-bar">
        <input type="text" id="promptInput" placeholder="Задайте любой вопрос для поиска в сети..." autocomplete="off">
        <button class="ask-btn" id="submitBtn">Спросить</button>
    </div>
</div>

<script>
    const viewport = document.getElementById('viewport');
    const stream = document.getElementById('stream');
    const promptInput = document.getElementById('promptInput');
    const submitBtn = document.getElementById('submitBtn');
    const heroScreen = document.getElementById('heroScreen');

    let lastContextTopic = "";

    function quickAsk(question) {
        promptInput.value = question;
        handleQuery();
    }

    function clearDialog() {
        lastContextTopic = "";
        stream.innerHTML = '';
        stream.appendChild(heroScreen);
        heroScreen.style.display = 'block';
    }

    function solveMathIfPresent(text) {
        const cleaned = text.replace(/сколько будет|посчитай|реши|вычисли|[?=]/gi, '').trim();
        if (/^[0-9+\-*/().\s]+$/.test(cleaned) && /[0-9]/.test(cleaned) && /[+\-*/]/.test(cleaned)) {
            try {
                const answer = Function('"use strict";return (' + cleaned + ')')();
if (sources.length > 1) {
const secondary = sources[1];
const secFirst = (secondary.text.match(/[^.!?]+[.!?]+/) || [secondary.text])[0];
html += <h4>Связанная тема: ${secondary.title}</h4><p>${secFirst}</p>;
}
html += <div class="source-footer">;
sources.forEach(src => {
html += <a class="source-link" href="${src.url}" target="_blank" rel="noopener">Источник: ${src.title} ↗</a>;
});
html += </div>;
return html;
}
async function handleQuery() {
const text = promptInput.value.trim();
if (!text) return;
if (heroScreen) heroScreen.style.display = 'none';
promptInput.value = '';
const userWrap = document.createElement('div');
userWrap.className = 'msg-wrapper';
userWrap.innerHTML = <div class="msg-user">${text}</div>;
stream.appendChild(userWrap);
const aiWrap = document.createElement('div');
aiWrap.className = 'msg-wrapper';
aiWrap.innerHTML = <div class="msg-ai"><div class="ai-badge">⚡ Поиск в сети...</div><div class="ai-content"><p style="color: var(--text-secondary);">Анализирую запрос и загружаю данные...</p></div></div>;
stream.appendChild(aiWrap);
viewport.scrollTop = viewport.scrollHeight;
const badge = aiWrap.querySelector('.ai-badge');
const contentBox = aiWrap.querySelector('.ai-content');
const mathResult = solveMathIfPresent(text);
if (mathResult) {
badge.textContent = "⚡ Вычислено";
contentBox.innerHTML = mathResult;
viewport.scrollTop = viewport.scrollHeight;
return;
}
const greetingCheck = text.toLowerCase().replace(/[?!.,]/g, '').trim();
if (['привет', 'здравствуй', 'хай', 'добрый день'].includes(greetingCheck)) {
badge.textContent = "⚡ Aether AI";
contentBox.innerHTML = <p>Привет! Задайте любой вопрос — я найду актуальную информацию в интернете и структурирую ответ.</p>;
return;
}
const topic = prepareSearchTopic(text);
let foundSources = await fetchFromWikipedia(topic);
if (!foundSources) {
foundSources = await fetchFromDuckDuckGo(topic);
}
badge.textContent = "⚡ Ответ из интернета";
contentBox.innerHTML = buildFormattedAnswer(text, foundSources);
viewport.scrollTop = viewport.scrollHeight;
}
submitBtn.addEventListener('click', handleQuery);
promptInput.addEventListener('keypress', (e) => {
if (e.key === 'Enter') handleQuery();
});
