# JarvisAI

Windows desktop-assistant foundation. Use Python 3.12 on Windows for microphone support. Activate the environment with `./venv/Scripts/Activate.ps1`, copy `.env.example` to `.env`, then run `python main.py`.

Jarvis listens automatically. Say **Hey Jarvis**, wait for the acknowledgement, then say a command such as “Open Chrome” or “What time is it?”.

Install voice support with `pip install -r requirements.txt`. If `PyAudio` fails under Python 3.14, create the environment with Python 3.12 instead.

Power commands always ask for an explicit `confirm` before execution.
