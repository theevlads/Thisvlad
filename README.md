<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NeuralWorkstation — Локальный ИИ-инструмент</title>
    <style>
        :root {
            --bg-app: #0f1115;
            --bg-panel: #171a21;
            --bg-input: #111318;
            --border: #282d37;
            --accent: #3b82f6;
            --accent-hover: #2563eb;
            --text-main: #f3f4f6;
            --text-dim: #9ca3af;
            --success: #10b981;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background-color: var(--bg-app);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .topbar {
            background: var(--bg-panel);
            border-bottom: 1px solid var(--border);
            padding: 14px 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .logo {
            font-weight: 700;
            font-size: 16px;
            letter-spacing: 0.5px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .engine-status {
            font-size: 12px;
            padding: 4px 10px;
            border-radius: 6px;
            background: #1f242d;
            color: var(--text-dim);
            border: 1px solid var(--border);
        }

        .engine-status.ready {
            color: var(--success);
            border-color: rgba(16, 185, 129, 0.3);
            background: rgba(16, 185, 129, 0.1);
        }

        .init-btn {
            background: var(--accent);
            color: #fff;
            border: none;
            padding: 8px 16px;
            border-radius: 6px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s;
        }

        .init-btn:hover {
            background: var(--accent-hover);
        }

        .init-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .progress-container {
            display: none;
            background: var(--bg-panel);
            border-bottom: 1px solid var(--border);
            padding: 10px 24px;
        }

        .progress-info {
            display: flex;
            justify-content: space-between;
            font-size: 12px;
            color: var(--text-dim);
            margin-bottom: 6px;
            font-family: monospace;
        }

        .progress-track {
            width: 100%;
            height: 6px;
            background: #222630;
            border-radius: 3px;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            width: 0%;
            background: var(--accent);
            transition: width 0.15s;
        }

        .toolbar {
            padding: 16px 24px 0 24px;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .mode-btn {
            background: var(--bg-panel);
            border: 1px solid var(--border);
            color: var(--text-dim);
            padding: 10px 16px;
            border-radius: 8px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .mode-btn:hover {
            color: var(--text-main);
            border-color: #3e4554;
        }

        .mode-btn.active {
            background: rgba(59, 130, 246, 0.15);
            border-color: var(--accent);
            color: #fff;
        }

        .workspace {
            flex: 1;
            max-width: 1200px;
            width: 100%;
            margin: 0 auto;
            padding: 16px 24px 24px 24px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .pane {
            background: var(--bg-panel);
            border: 1px solid var(--border);
            border-radius: 10px;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            min-height: 420px;
        }

        .pane-header {
            padding: 12px 16px;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-dim);
            background: rgba(0, 0, 0, 0.15);
        }

        textarea {
            flex: 1;
            background: var(--bg-input);
            border: none;
            color: var(--text-main);
            padding: 16px;
            font-size: 14px;
            line-height: 1.6;
            resize: none;
            outline: none;
        }

        .output-box {
            flex: 1;
            background: var(--bg-input);
            padding: 16px;
            font-size: 14px;
            line-height: 1.6;
            overflow-y: auto;
            white-space: pre-wrap;
            font-family: 'Consolas', 'Monaco', monospace;
            color: #e2e8f0;
        }

        .pane-footer {
            padding: 12px 16px;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--bg-panel);
        }

        .action-btn {
            background: var(--accent);
            color: #fff;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
        }

        .action-btn:hover {
            background: var(--accent-hover);
        }

        .action-btn:disabled {
            background: #2b313e;
            color: #6b7280;
            cursor: not-allowed;
        }

        .secondary-btn {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-dim);
            padding: 6px 12px;
            border-radius: 6px;
            font-size: 12px;
            cursor: pointer;
        }

        .secondary-btn:hover {
            color: var(--text-main);
            border-color: var(--text-dim);
        }

        @media (max-width: 800px) {
            .workspace {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

<div class="topbar">
    <div class="logo">
        <span>⚙️ NEURAL WORKSTATION</span>
        <span class="engine-status" id="statusBadge">Ядро не загружено</span>
    </div>
    <button class="init-btn" id="loadModelBtn">Загрузить нейросеть (~380 МБ)</button>
</div>

<div class="progress-container" id="progressContainer">
    <div class="progress-info">
        <span id="progressLabel">Подготовка файлов модели...</span>
        <span id="progressPercent">0%</span>
    </div>
    <div class="progress-track">
        <div class="progress-bar" id="progressBar"></div>
    </div>
</div>

<div class="toolbar" id="modeToolbar">
    <button class="mode-btn active" data-mode="code">💻 Генератор кода</button>
    <button class="mode-btn" data-mode="translate">🌐 Переводчик (RU ↔ EN)</button>
    <button class="mode-btn" data-mode="summary">📝 Краткий пересказ</button>
    <button class="mode-btn" data-mode="math">🧮 Решатель задач</button>
    <button class="mode-btn" data-mode="qa">📌 Ответ на вопрос</button>
</div>

<div class="workspace">
    <div class="pane">
        <div class="pane-header">
            <span id="inputTitle">ЗАДАЧА НА НАПИСАНИЕ КОДА</span>
            <button class="secondary-btn" id="clearInputBtn">Очистить</button>
        </div>
        <textarea id="sourceInput" placeholder="Опишите, какой код нужно написать (например: функция на Python для сортировки списка чисел)..."></textarea>
        <div class="pane-footer">
            <span style="font-size: 12px; color: var(--text-dim);" id="modeHint">Выдаёт чистый код без лишних слов</span>
            <button class="action-btn" id="runBtn" disabled>Выполнить</button>
        </div>
    </div>

    <div class="pane">
        <div class="pane-header">
            <span>РЕЗУЛЬТАТ ОБРАБОТКИ</span>
            <button class="secondary-btn" id="copyBtn">Копировать</button>
        </div>
        <div class="output-box" id="resultOutput">Сначала нажмите кнопку «Загрузить нейросеть» в правом верхнем углу. После загрузки весов инструмент будет работать полностью автономно.</div>
    </div>
</div>

<script type="module">
    import { pipeline, env } from 'https://jsdelivr.net';

    env.allowLocalModels = false;

    const loadModelBtn = document.getElementById('loadModelBtn');
    const statusBadge = document.getElementById('statusBadge');
    const progressContainer = document.getElementById('progressContainer');
    const progressLabel = document.getElementById('progressLabel');
    const progressPercent = document.getElementById('progressPercent');
    const progressBar = document.getElementById('progressBar');

    const modeButtons = document.querySelectorAll('.mode-btn');
    const inputTitle = document.getElementById('inputTitle');
    const modeHint = document.getElementById('modeHint');
    const sourceInput = document.getElementById('sourceInput');
    const runBtn = document.getElementById('runBtn');
    const resultOutput = document.getElementById('resultOutput');
    const clearInputBtn = document.getElementById('clearInputBtn');
    const copyBtn = document.getElementById('copyBtn');

const text = sourceInput.value.trim();
if (!text || !generator) return;
runBtn.disabled = true;
runBtn.textContent = 'Обработка...';
resultOutput.textContent = 'Выполняется генерация...';
const messages = [
{ role: 'system', content: toolsConfig[currentMode].systemPrompt },
{ role: 'user', content: text }
];
try {
const output = await generator(messages, {
max_new_tokens: 400,
temperature: currentMode === 'code' || currentMode === 'math' ? 0.2 : 0.5,
do_sample: true
});
const answer = output[0].generated_text.at(-1).content;
resultOutput.textContent = answer.trim();
} catch (err) {
resultOutput.textContent = 'Ошибка при обработке: ' + err.message;
}
runBtn.disabled = false;
runBtn.textContent = 'Выполнить';
});
clearInputBtn.addEventListener('click', () => {
sourceInput.value = '';
sourceInput.focus();
});
copyBtn.addEventListener('click', () => {
navigator.clipboard.writeText(resultOutput.textContent);
const oldText = copyBtn.textContent;
copyBtn.textContent = 'Скопировано!';
setTimeout(() => copyBtn.textContent = oldText, 1500);
});
</script>
</body>
</html>
