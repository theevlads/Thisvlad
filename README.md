<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Local Neural Engine — ИИ в браузере</title>
    <style>
        :root {
            --bg: #0c0d10;
            --panel: #16181d;
            --border: #262932;
            --accent: #f59e0b;
            --text: #e5e7eb;
            --muted: #9ca3af;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, sans-serif;
        }
        body {
            background-color: var(--bg);
            color: var(--text);
            height: 100vh;
            display: flex;
            flex-direction: column;
        }
        header {
            padding: 16px 24px;
            background: var(--panel);
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .title {
            font-weight: 700;
            font-size: 17px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .badge {
            font-size: 12px;
            padding: 3px 10px;
            border-radius: 12px;
            background: rgba(245, 158, 11, 0.15);
            color: var(--accent);
            border: 1px solid rgba(245, 158, 11, 0.3);
        }
        /* Панель загрузки нейросети */
        .loader-box {
            max-width: 600px;
            margin: auto;
            background: var(--panel);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 28px;
            text-align: center;
        }
        .loader-box h2 {
            margin-bottom: 10px;
            font-size: 20px;
        }
        .loader-box p {
            color: var(--muted);
            font-size: 14px;
            margin-bottom: 20px;
            line-height: 1.5;
        }
        .start-btn {
            background: var(--accent);
            color: #000;
            border: none;
            padding: 12px 24px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
        }
        .start-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        .progress-wrap {
            display: none;
            margin-top: 20px;
            text-align: left;
        }
        .progress-bar {
            width: 100%;
            height: 8px;
            background: #262932;
            border-radius: 4px;
            overflow: hidden;
            margin-top: 8px;
        }
        .progress-fill {
            height: 100%;
            width: 0%;
            background: var(--accent);
            transition: width 0.2s;
        }
        .status-text {
            font-size: 12px;
            color: var(--muted);
            font-family: monospace;
        }
        /* Чат */
        .chat-area {
            display: none;
            flex: 1;
            flex-direction: column;
            max-width: 800px;
            width: 100%;
            margin: 0 auto;
            overflow: hidden;
        }
        .messages {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }
        .msg {
            padding: 14px 18px;
            border-radius: 14px;
            max-width: 82%;
            line-height: 1.55;
            font-size: 15px;
            white-space: pre-wrap;
        }
        .msg.user {
            align-self: flex-end;
            background: #2563eb;
            color: #fff;
        }
        .msg.ai {
            align-self: flex-start;
            background: var(--panel);
            border: 1px solid var(--border);
        }
        .input-bar {
            padding: 16px;
            display: flex;
            gap: 10px;
            border-top: 1px solid var(--border);
        }
        input {
            flex: 1;
            background: var(--panel);
            border: 1px solid var(--border);
            color: var(--text);
            padding: 12px 16px;
            border-radius: 10px;
            font-size: 15px;
            outline: none;
        }
        input:focus {
            border-color: var(--accent);
        }
        .send-btn {
            background: var(--accent);
            color: #000;
            border: none;
            padding: 0 22px;
            border-radius: 10px;
            font-weight: 700;
            cursor: pointer;
        }
        .send-btn:disabled {
            opacity: 0.5;
        }
    </style>
</head>
<body>

<header>
    <div class="title">🧠 LocalLLM <span class="badge" id="hwBadge">Ожидание запуска</span></div>
</header>

<div class="loader-box" id="loaderBox">
    <h2>Запуск локальной нейросети</h2>
    <p>Модель <b>Qwen2.5-0.5B</b> загрузится в память вашего браузера один раз (~380 МБ). После этого ИИ будет генерировать ответы полностью автономно на вашем устройстве.</p>
    <button class="start-btn" id="initBtn">Загрузить и запустить ИИ</button>

    <div class="progress-wrap" id="progressWrap">
        <div class="status-text" id="statusText">Инициализация движка...</div>
        <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
</div>

<div class="chat-area" id="chatArea">
    <div class="messages" id="messages">
        <div class="msg ai">Привет! Я работаю локально прямо в твоём браузере. Задай мне любой вопрос или попроси что-нибудь придумать.</div>
    </div>
    <div class="input-bar">
        <input type="text" id="promptInput" placeholder="Напишите сообщение нейросети..." autocomplete="off">
        <button class="send-btn" id="sendBtn">Отправить</button>
    </div>
</div>

<script type="module">
    import { pipeline, env } from 'https://jsdelivr.net';

    // Разрешаем загрузку модели с Hugging Face и кэширование в браузере
    env.allowLocalModels = false;

    const initBtn = document.getElementById('initBtn');
    const progressWrap = document.getElementById('progressWrap');
    const progressFill = document.getElementById('progressFill');
    const statusText = document.getElementById('statusText');
    const loaderBox = document.getElementById('loaderBox');
    const chatArea = document.getElementById('chatArea');
    const hwBadge = document.getElementById('hwBadge');
    const messagesDiv = document.getElementById('messages');
    const promptInput = document.getElementById('promptInput');
    const sendBtn = document.getElementById('sendBtn');

    let generator = null;
    let chatHistory = [
        { role: "system", content: "Ты полезный и краткий ИИ-ассистент. Отвечай на русском языке." }
    ];

    initBtn.addEventListener('click', async () => {
        initBtn.disabled = true;
        progressWrap.style.display = 'block';

        // Проверяем поддержку видеокарты (WebGPU) или переключаемся на процессор (WASM)
        const hasWebGPU = !!navigator.gpu;
        const deviceType = hasWebGPU ? 'webgpu' : 'wasm';
        hwBadge.textContent = hasWebGPU ? 'WebGPU (Видеокарта)' : 'CPU (Процессор)';

        try {
            generator = await pipeline('text-generation', 'onnx-community/Qwen2.5-0.5B-Instruct', {
                dtype: 'q4',
                device: deviceType,
                progress_callback: (info) => {
                    if (info.status === 'progress') {
                        const pct = Math.round(info.progress);
                        progressFill.style.width = pct + '%';
                        statusText.textContent = `Загрузка весов (${info.file}): ${pct}%`;
                    } else if (info.status === 'ready') {
                        statusText.textContent = 'Нейросеть готова к работе!';
                    }
                }
            });

            loaderBox.style.display = 'none';
            chatArea.style.display = 'flex';
        } catch (err) {
            statusText.textContent = 'Ошибка загрузки: ' + err.message;
            initBtn.disabled = false;
        }
    });

    async function generateReply() {
        const text = promptInput.value.trim();
        if (!text || !generator) return;

        promptInput.value = '';
        promptInput.disabled = true;
        sendBtn.disabled = true;

        // Выводим сообщение пользователя
        const userMsg = document.createElement('div');
        userMsg.className = 'msg user';
        userMsg.textContent = text;
        messagesDiv.appendChild(userMsg);

        // Заглушка ответа ИИ
        const aiMsg = document.createElement('div');
        aiMsg.className = 'msg ai';
        aiMsg.textContent = 'Думаю...';
        messagesDiv.appendChild(aiMsg);
        messagesDiv.scrollTop = messagesDiv.scrollHeight;

        chatHistory.push({ role: "user", content: text });

        try {
            const output = await generator(chatHistory, {
                max_new_tokens: 256,
                temperature: 0.7,
                do_sample: true
            });

            const reply = output[0].generated_text.at(-1).content;
            aiMsg.textContent = reply;
            chatHistory.push({ role: "assistant", content: reply });
        } catch (e) {
            aiMsg.textContent = 'Ошибка генерации: ' + e.message;
        }

        promptInput.disabled = false;
        sendBtn.disabled = false;
        promptInput.focus();
        messagesDiv.scrollTop = messagesDiv.scrollHeight;
    }

    sendBtn.addEventListener('click', generateReply);
    promptInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') generateReply();
    });
</script>

</body>
</html>
import { pipeline, env } from 'https://jsdelivr.net';
