# JArvis
import os
import re
import time
import datetime
import threading
import subprocess
import webbrowser
from queue import Queue, Empty

import requests
import speech_recognition as sr
from dotenv import load_dotenv  # type: ignore


# ================== ENV ==================
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
load_dotenv(os.path.join(BASE_DIR, ".env"))

OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
OPENWEATHER_API_KEY = os.getenv("OPENWEATHER_API_KEY")

try:
    from openai import OpenAI
except Exception:
    OpenAI = None

client = OpenAI() if (OpenAI and OPENAI_API_KEY) else None


# ================== CONFIG ==================
DEBUG = True

VOICE_NAME = "Alex"
VOICE_SPEED = "205"
LANGUAGE = "en-US"

# Wake phrases
WAKE_PATTERNS = [
    r"\bjarvis\b",
    r"\bhey\s+jarvis\b",
    r"\bok\s+jarvis\b",
    r"\bwake\s+up\s+jarvis\b",
]

# Sleep latch: once awake, stay awake until user sleeps it
# Chat latch: once chat enabled, stay in chat until disabled

# Listening behavior
WAKE_TIMEOUT = 0.8
WAKE_PHRASE_LIMIT = 1.3

AWAKE_LISTEN_TIMEOUT = 1.2     # when awake, short polling listen
AWAKE_PHRASE_LIMIT = 6.0

CHAT_LISTEN_TIMEOUT = 1.2      # when in chat mode, short polling listen
CHAT_PHRASE_LIMIT = 10.0

# Turn-taking control (prevents switching between commands)
POST_SPEAK_COOLDOWN = 0.35     # ignore tail audio right after TTS
MIN_UTTERANCE_CHARS = 3        # ignore tiny fragments

# Recognition stability
USE_DYNAMIC_ENERGY = False
FIXED_ENERGY_THRESHOLD = 320   # tweak 260-450 if needed
AMBIENT_CALIBRATION_SECONDS = 0.6

PAUSE_THRESHOLD = 0.6
NON_SPEAKING_DURATION = 0.2
RECAL_EVERY_SECONDS = 180


# ================== SPEAKER (blocking + speaking flag) ==================
class Speaker:
    def __init__(self):
        self.q = Queue()
        self._proc = None
        self._lock = threading.Lock()
        self.is_speaking = threading.Event()
        threading.Thread(target=self._loop, daemon=True).start()

    def say(self, text: str, interrupt: bool = False, block: bool = True):
        if not text:
            return
        if interrupt:
            self.stop()
        print(f"JARVIS: {text}")
        self.q.put(text)
        if block:
            # Wait until speech starts
            while not self.is_speaking.is_set():
                time.sleep(0.01)
            # Wait until speech ends
            while self.is_speaking.is_set():
                time.sleep(0.02)

    def stop(self):
        with self._lock:
            if self._proc and self._proc.poll() is None:
                try:
                    self._proc.terminate()
                except Exception:
                    pass
            self._proc = None
        # Drain queue
        try:
            while True:
                _ = self.q.get_nowait()
        except Empty:
            pass
        self.is_speaking.clear()

    def _loop(self):
        while True:
            text = self.q.get()
            with self._lock:
                self.is_speaking.set()
                self._proc = subprocess.Popen(
                    ["say", "-v", VOICE_NAME, "-r", VOICE_SPEED, text],
                    stdout=subprocess.DEVNULL,
                    stderr=subprocess.DEVNULL,
                )
            try:
                self._proc.wait()
            except Exception:
                pass
            finally:
                with self._lock:
                    self._proc = None
                    self.is_speaking.clear()


speaker = Speaker()


# ================== HELPERS ==================
def greeting_time() -> str:
    h = datetime.datetime.now().hour
    if h < 12:
        return "Good morning"
    if h < 18:
        return "Good afternoon"
    return "Good evening"


def normalize_text(t: str) -> str:
    if not t:
        return ""
    t = t.lower().strip()
    t = t.replace("jar vice", "jarvis").replace("jar viz", "jarvis")
    t = re.sub(r"\s+", " ", t)
    return t


def is_wake_text(t: str) -> bool:
    t = normalize_text(t)
    return any(re.search(p, t) for p in WAKE_PATTERNS)


def strip_wake_prefix(t: str) -> str:
    t = normalize_text(t)
    t = re.sub(r"^(hey\s+jarvis|ok\s+jarvis|wake\s+up\s+jarvis|jarvis)\s*", "", t).strip()
    return t


def calibrate(r: sr.Recognizer, source: sr.AudioSource):
    r.adjust_for_ambient_noise(source, duration=AMBIENT_CALIBRATION_SECONDS)
    if not USE_DYNAMIC_ENERGY:
        r.dynamic_energy_threshold = False
        r.energy_threshold = FIXED_ENERGY_THRESHOLD


def wait_if_speaking():
    while speaker.is_speaking.is_set():
        time.sleep(0.02)


# ================== WEATHER ==================
def get_weather(city: str) -> bool:
    if not OPENWEATHER_API_KEY:
        speaker.say("Weather is not configured. Set OPENWEATHER_API_KEY in your .env file.")
        return True

    city = (city or "").strip()
    if not city:
        speaker.say("Please specify a city. For example: weather in Jersey City.")
        return True

    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": city, "appid": OPENWEATHER_API_KEY, "units": "imperial"}

    try:
        r = requests.get(url, params=params, timeout=6)
        data = r.json()
        desc = data["weather"][0]["description"]
        temp = round(data["main"]["temp"])
        speaker.say(f"In {city}, it is {desc}, around {temp} degrees Fahrenheit.")
        time.sleep(POST_SPEAK_COOLDOWN)
        return True
    except Exception:
        speaker.say("Weather service is unavailable.")
        time.sleep(POST_SPEAK_COOLDOWN)
        return True


# ================== CHAT (OpenAI) ==================
def chat_reply(user_text: str, history: list) -> str:
    if not client:
        return "Chat is not configured. Add OPENAI_API_KEY and install the openai package."

    trimmed = history[-14:]
    try:
        resp = client.responses.create(
            model="gpt-4.1-mini",
            input=[
                {
                    "role": "system",
                    "content": (
                        "You are Jarvis. Be concise, practical, and accurate. "
                        "Address the user as Sir. Ask at most one clarifying question when needed."
                    ),
                },
                *trimmed,
                {"role": "user", "content": user_text},
            ],
            temperature=0.3,
        )
        out = (resp.output_text or "").strip()
        return out if out else "Understood, Sir."
    except Exception:
        return "Chat service is unavailable."


# ================== INTENTS ==================
def is_sleep_cmd(t: str) -> bool:
    t = normalize_text(t)
    return any(x in t for x in ["go to sleep", "sleep", "standby", "stand by"])


def is_enable_chat_cmd(t: str) -> bool:
    t = normalize_text(t)
    return any(x in t for x in ["enable chat mode", "chat mode", "talk to me", "lets talk", "let's talk"])


def is_disable_chat_cmd(t: str) -> bool:
    t = normalize_text(t)
    return any(x in t for x in ["disable chat mode", "exit chat mode", "stop chatting", "close chat mode", "shut chat mode"])


# ================== COMMANDS ==================
def execute_command(cmd: str) -> bool:
    cmd = normalize_text(cmd)
    if not cmd:
        return False

    if "time" in cmd:
        speaker.say(datetime.datetime.now().strftime("%I:%M %p"))
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    if "date" in cmd:
        speaker.say(datetime.date.today().strftime("%B %d, %Y"))
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    if "weather" in cmd:
        if "weather in" in cmd:
            return get_weather(cmd.split("weather in", 1)[1])
        speaker.say("Say: weather in <city>.")
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    if cmd.startswith("open "):
        app = cmd.replace("open ", "", 1).strip()
        if app:
            subprocess.call(["open", "-a", app])
            speaker.say(f"Opening {app}.")
            time.sleep(POST_SPEAK_COOLDOWN)
            return True
        speaker.say("Which application should I open?")
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    if cmd.startswith("search "):
        q = cmd.replace("search ", "", 1).strip()
        if q:
            webbrowser.open(f"https://www.google.com/search?q={q.replace(' ', '+')}")
            speaker.say(f"Searching for {q}.")
            time.sleep(POST_SPEAK_COOLDOWN)
            return True
        speaker.say("What should I search for?")
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    if cmd in {"stop", "quiet", "silence"}:
        speaker.stop()
        time.sleep(POST_SPEAK_COOLDOWN)
        return True

    return False


# ================== LISTEN ==================
def recognize_audio(r: sr.Recognizer, audio: sr.AudioData) -> str:
    try:
        return normalize_text(r.recognize_google(audio, language=LANGUAGE))
    except Exception:
        return ""


def listen_once(r: sr.Recognizer, source: sr.AudioSource, timeout: float, phrase_limit: float) -> str:
    """
    Strict single-utterance capture: listen once, process once, then speak, then listen again.
    """
    wait_if_speaking()
    try:
        audio = r.listen(source, timeout=timeout, phrase_time_limit=phrase_limit)
    except sr.WaitTimeoutError:
        return ""
    return recognize_audio(r, audio)


# ================== MAIN ==================
def main():
    r = sr.Recognizer()
    r.pause_threshold = PAUSE_THRESHOLD
    r.non_speaking_duration = NON_SPEAKING_DURATION
    r.dynamic_energy_threshold = USE_DYNAMIC_ENERGY

    mic = sr.Microphone()

    awake = False
    chat_mode = False
    chat_history = []

    with mic as source:
        calibrate(r, source)

        now = datetime.datetime.now().strftime("%I:%M %p")
        speaker.say(f"{greeting_time()}, Sir. The time is {now}. Jarvis is online.", block=True)
        time.sleep(POST_SPEAK_COOLDOWN)

        last_recal = time.time()

        while True:
            if (time.time() - last_recal) > RECAL_EVERY_SECONDS:
                calibrate(r, source)
                last_recal = time.time()

            # ================== SLEEP / WAKE STATE ==================
            if not awake:
                heard = listen_once(r, source, timeout=WAKE_TIMEOUT, phrase_limit=WAKE_PHRASE_LIMIT)
                if DEBUG and heard:
                    print(f"DEBUG: asleep-heard -> {heard}")

                if not heard or len(heard) < MIN_UTTERANCE_CHARS:
                    continue

                if is_wake_text(heard):
                    awake = True
                    speaker.say("Yes, Sir.", interrupt=True, block=True)
                    time.sleep(POST_SPEAK_COOLDOWN)

                    payload = strip_wake_prefix(heard)
                    if payload:
                        if is_enable_chat_cmd(payload):
                            chat_mode = True
                            speaker.say("Chat mode enabled.", block=True)
                            time.sleep(POST_SPEAK_COOLDOWN)
                            continue

                        if is_sleep_cmd(payload):
                            awake = False
                            chat_mode = False
                            speaker.say("Standing by.", block=True)
                            time.sleep(POST_SPEAK_COOLDOWN)
                            continue

                        if execute_command(payload):
                            continue

                        reply = chat_reply(payload, chat_history)
                        chat_history += [{"role": "user", "content": payload}, {"role": "assistant", "content": reply}]
                        speaker.say(reply, block=True)
                        time.sleep(POST_SPEAK_COOLDOWN)
                    continue

                continue  # still asleep

            # ================== AWAKE MODE ==================
            if chat_mode:
                heard = listen_once(r, source, timeout=CHAT_LISTEN_TIMEOUT, phrase_limit=CHAT_PHRASE_LIMIT)
                if DEBUG and heard:
                    print(f"DEBUG: chat-heard -> {heard}")

                if not heard or len(heard) < MIN_UTTERANCE_CHARS:
                    continue

                if is_sleep_cmd(heard):
                    awake = False
                    chat_mode = False
                    speaker.say("Standing by.", block=True)
                    time.sleep(POST_SPEAK_COOLDOWN)
                    continue

                if is_disable_chat_cmd(heard):
                    chat_mode = False
                    speaker.say("Chat mode disabled.", block=True)
                    time.sleep(POST_SPEAK_COOLDOWN)
                    continue

                if execute_command(heard):
                    continue

                reply = chat_reply(heard, chat_history)
                chat_history += [{"role": "user", "content": heard}, {"role": "assistant", "content": reply}]
                speaker.say(reply, block=True)
                time.sleep(POST_SPEAK_COOLDOWN)
                continue

            # Awake but NOT in chat mode
            heard = listen_once(r, source, timeout=AWAKE_LISTEN_TIMEOUT, phrase_limit=AWAKE_PHRASE_LIMIT)
            if DEBUG and heard:
                print(f"DEBUG: awake-heard -> {heard}")

            if not heard or len(heard) < MIN_UTTERANCE_CHARS:
                continue

            if is_sleep_cmd(heard):
                awake = False
                chat_mode = False
                speaker.say("Standing by.", block=True)
                time.sleep(POST_SPEAK_COOLDOWN)
                continue

            if is_enable_chat_cmd(heard):
                chat_mode = True
                speaker.say("Chat mode enabled.", block=True)
                time.sleep(POST_SPEAK_COOLDOWN)
                continue

            if execute_command(heard):
                continue

            # Optional: one-shot AI when awake but not in chat mode
            reply = chat_reply(heard, chat_history)
            chat_history += [{"role": "user", "content": heard}, {"role": "assistant", "content": reply}]
            speaker.say(reply, block=True)
            time.sleep(POST_SPEAK_COOLDOWN)


if __name__ == "__main__":
    main()
