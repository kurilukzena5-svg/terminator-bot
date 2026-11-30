import os
import asyncio
import random
import threading
import time
from flask import Flask, render_template_string, jsonify
from telethon import TelegramClient
from telethon.tl.functions.contacts import ResolveUsernameRequest
from telethon.tl.functions.account import UpdateUsernameRequest
from telethon.errors import UsernameNotOccupiedError, FloodWaitError

app = Flask(__name__)

API_ID = 38949536
API_HASH = '2a99d1afbb7feeba5a3bcf94e4f923f0'
MIN_SCORE = 7
MODE = "2"
IS_RUNNING = False
LOGS = []

# Код для работы с сессиями в облаке
client1 = TelegramClient('session_1', API_ID, API_HASH)
client2 = TelegramClient('session_2', API_ID, API_HASH)

def add_log(text):
    global LOGS
    timestamp = time.strftime("%H:%M:%S")
    LOGS.insert(0, f"[{timestamp}] {text}")
    if len(LOGS) > 50: LOGS.pop()

PREFIXES = ['lux', 'nex', 'vox', 'aur', 'sol', 'vyn', 'kry', 'zen', 'val', 'cyb', 'nov', 'aet', 'vel', 'mag', 'cry', 'syn', 'pyx', 'tor', 'dor', 'fal', 'gal', 'ion', 'jor', 'kal', 'lor', 'mor', 'nor', 'pol', 'ros', 'sar', 'tal', 'vor', 'xan', 'yor', 'zal']
SUFFIXES = ['um', 'us', 'or', 'ix', 'on', 'en', 'ia', 'is', 'ar', 'os', 'ex', 'al', 'yn', 'ax', 'el', 'im', 'io', 'ox', 'ur', 'ym']

def generate_name():
    name = random.choice(PREFIXES) + random.choice(SUFFIXES)
    return name[:6] if len(name) > 6 else name

def evaluate(name):
    score = 5
    if len(name) == 5: score += 2
    elif len(name) == 6: score += 0
    if sum(1 for c in name if c in 'aeiouy') < 1: score -= 4
    if any(c in name for c in 'xzq'): score += 1
    return min(10, max(1, score))

async def scan_worker():
    global IS_RUNNING
    add_log("▶️ Подключение к Telegram...")
    
    try:
        await client1.start()
        await client2.start()
        add_log("✅ Успешно подключено к обоим аккаунтам.")
    except Exception as e:
        add_log(f"❌ Ошибка подключения: {e}")
        IS_RUNNING = False
        return

    add_log("🚀 Сканер запущен. Ищу от 7/10...")

    while IS_RUNNING:
        name = generate_name()
        
        try:
            await client1(ResolveUsernameRequest(name))
            
        except UsernameNotOccupiedError:
            score = evaluate(name)
            if score >= MIN_SCORE:
                add_log(f"💎 Найдено: @{name} ({score}/10)")
                
                if MODE == "1":
                    try:
                        await client1(UpdateUsernameRequest(username=name))
                        add_log(f"🔥 УСПЕХ! @{name} ЗАХВАЧЕН!")
                        await asyncio.sleep(3600)
                    except Exception as e:
                        if "nobody is using" in str(e).lower():
                            add_log(f"⛔ @{name} в резерве Fragment.")
                            
        except FloodWaitError as e:
            wait_secs = e.seconds
            add_log(f"🛑 Бан Telegram! Ждем {wait_secs} сек. (~{round(wait_secs/60)} мин.)")
            for _ in range(wait_secs):
                if not IS_RUNNING: break
                await asyncio.sleep(1)
                
        except Exception:
            pass
            
        if IS_RUNNING:
            await asyncio.sleep(random.uniform(3.0, 5.0))
        
    add_log("⏹ Сканер остановлен.")

def start_async_loop():
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    loop.run_until_complete(scan_worker())

HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Username Terminator</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { background-color: #121212; color: #00ff00; font-family: monospace; padding: 20px; }
        h1 { text-align: center; color: #00ff00; text-shadow: 0 0 10px #00ff00; }
        .controls { display: flex; justify-content: center; gap: 20px; margin: 20px 0; }
        button { padding: 15px 30px; font-size: 18px; font-weight: bold; border: none; border-radius: 5px; cursor: pointer; }
        .start { background-color: #00aa00; color: white; }
        .stop { background-color: #aa0000; color: white; }
        .log-box { background: #000; border: 1px solid #333; height: 400px; overflow-y: auto; padding: 10px; border-radius: 5px; font-size: 14px; }
        .log-entry { margin-bottom: 5px; border-bottom: 1px solid #222; padding-bottom: 5px; }
    </style>
</head>
<body>
    <h1>👾 TERMINATOR CLOUD</h1>
    <div class="controls">
        <button class="start" onclick="fetch('/start')">ЗАПУСТИТЬ</button>
        <button class="stop" onclick="fetch('/stop')">СТОП</button>
    </div>
    <div class="log-box" id="logs"></div>

    <script>
        setInterval(function() {
            fetch('/get_logs').then(response => response.json()).then(data => {
                let logBox = document.getElementById('logs');
                logBox.innerHTML = data.logs.map(log => `<div class="log-entry">${log}</div>`).join('');
            });
        }, 2000);
    </script>
</body>
</html>
"""

@app.route('/')
def index():
    return render_template_string(HTML_TEMPLATE)

@app.route('/start')
def start():
    global IS_RUNNING
    if not IS_RUNNING:
        IS_RUNNING = True
        threading.Thread(target=start_async_loop, daemon=True).start()
    return "Started"

@app.route('/stop')
def stop():
    global IS_RUNNING
    IS_RUNNING = False
    return "Stopped"

@app.route('/get_logs')
def get_logs():
    return jsonify({"logs": LOGS})

if __name__ == '__main__':
    port = int(os.environ.get('PORT', 5000))
    app.run(host='0.0.0.0', port=port)
