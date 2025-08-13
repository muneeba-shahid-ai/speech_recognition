# 🎤 Audio → AI → Voice Response Pipeline

This repository contains a Jupyter Notebook that processes an audio question from the user, transcribes it to text, queries an AI model for an answer, and returns a spoken version of that answer.

---

## 📚 Overview

**Workflow:**

1. **Audio Input** — User provides an `.mp3` file containing their question.
2. **MP3 → WAV Conversion** — Ensures compatibility for transcription.
3. **Speech-to-Text (STT)** — Transcription is performed using [OpenAI Whisper](https://github.com/openai/whisper).
4. **AI Response Generation** — Text is sent to [OpenRouter](https://openrouter.ai/) for a response.
5. **Text-to-Speech (TTS)** — The AI’s answer is converted back into spoken audio.


---

## 📦 Requirements

- Python **3.9+**
- [ffmpeg](https://ffmpeg.org/) installed and added to system PATH
- Jupyter Notebook
- Python dependencies:

```bash
pip install pydub openai-whisper requests soundfile numpy
```

> If a `requirements.txt` is provided in the repo, you can run:
```bash
pip install -r requirements.txt
```

---

## 🔑 API Keys

This project requires **three API keys**.  
Set them as **environment variables** before running the notebook.

| Variable               | Source                                                                 |
|------------------------|------------------------------------------------------------------------|
| `ARES_API_KEY`         | [Traversaal AI Dashboard](https://api.traversaal.ai/dashboard)         |
| `HF_TOKEN`             | [Hugging Face Tokens](https://huggingface.co/settings/tokens)          |
| `OPEN_ROUTER_API_KEY`  | [OpenRouter API Keys](https://openrouter.ai/)                           |

**Example — macOS / Linux:**
```bash
export ARES_API_KEY="your_traversaal_api_key"
export HF_TOKEN="your_huggingface_token"
export OPEN_ROUTER_API_KEY="your_openrouter_key"
```

**Example — Windows (PowerShell):**
```powershell
setx ARES_API_KEY "your_traversaal_api_key"
setx HF_TOKEN "your_huggingface_token"
setx OPEN_ROUTER_API_KEY "your_openrouter_key"
```

---

## ▶️ How to Run

1. **Clone this repository**
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Install ffmpeg**
- [Download here](https://ffmpeg.org/download.html) and ensure it is accessible from your terminal.

4. **Set API Keys**
- Use the commands above to export your keys.

5. **Run the Jupyter Notebook**
```bash
jupyter notebook
```
- Open the provided `.ipynb` file.
- Follow the steps to:
  - Upload an MP3 file
  - Convert to WAV
  - Transcribe with Whisper
  - Generate an AI response
  - Play the spoken answer

---

## 📜 License
This project is licensed under the **MIT License**.

---

## 🗺 Token Usage Map

| Token                  | Purpose                               |
|------------------------|---------------------------------------|
| `ARES_API_KEY`         | Audio processing / voice synthesis    |
| `HF_TOKEN`             | Whisper model access via Hugging Face |
| `OPEN_ROUTER_API_KEY`  | AI text generation via OpenRouter     |

---
