# 🚀 **Saarthi AI – Voice Controlled Desktop Assistant (Python)**

Saarthi AI is a smart voice-based personal assistant built using Python.
It listens to voice commands, speaks responses using Windows SAPI, opens websites, answers questions using **Google Gemini AI**, gives time, and saves AI responses into organized files.

This assistant is fully offline except when AI responses are required.

---

## ✨ **Features**

### 🎤 **Voice Input**

* Uses `SpeechRecognition` + Google Speech API
* Listens continuously
* Recognizes commands in **English (India)**

### 🗣️ **Text-to-Speech**

* Uses **Windows SAPI Voice (win32com)**
* Auto-detects available voices
* Speaks natural responses

### 🌐 **Smart Website Opener**

Say things like:

```
open youtube
open instagram
open linkedin
```

and it will instantly open the website in the browser.

### 🤖 **AI-Powered Chat (Gemini API)**

Two modes:

1. **Artificial Intelligence →** Saves AI response in folder + speaks it
2. **Tell me →** Speaks answer only (no file saved)

### 💾 **Automatic Response Saving**

Whenever you say something with **Artificial Intelligence**,
Saarthi AI will:

* Generate a timestamp
* Create folder `SaarthiAI` (if missing)
* Save AI output as `.txt` file automatically

### 🕒 **Time Telling**

Just say:

```
time
```

and Saarthi will speak current hour and minutes.

### 🛑 **Stop Command**

Say:

```
stop yourself
```

and Saarthi will shut down safely.

### 🧾 **Built-in Identity Q&A**

You can ask:

* Identity
* Title
* Creator Name
* Nationality
* Purpose
* Development Year
* City
* Skills
* and many more

And Saarthi will speak the stored responses instantly.

---

## 📦 **Dependencies**

Install required packages:

```bash
pip install pypiwin32
pip install SpeechRecognition
pip install google-generativeai
```

Also install **PyAudio**:

```bash
pip install pipwin
pipwin install pyaudio
```

---

## ▶️ **How to Run**

1. Clone or download the project
2. Put your **Gemini API Keys** inside the code
3. Run:

```bash
python main.py
```

4. Speak when it says **“Listening…”**

---

## 📁 **Project Structure**

```
📂 SaarthiAI/
📜 main.py
📄 saved AI response files (auto-generated)
```

---

## 🔐 **Important Notes**

* Requires **Windows** (because of SAPI voice engine)
* Requires **microphone access**
* Internet required for:

  * Speech recognition
  * Gemini AI responses

---

## 👨‍💻 **Developer**

This project is created by:

**Sanjeev Kumar**
*1st Year, Poornima College of Engineering, Jaipur*
Computer Science Engineering

---

## ⭐ **Future Improvements**

* Add offline TTS engine
* Add more voice commands
* Add system control features (shutdown, restart, brightness, volume, etc.)
* GUI version
* Hotword activation (“Hey Saarthi”)

---
