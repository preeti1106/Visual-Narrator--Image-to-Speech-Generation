# 🖼️ Visual Narrator — Image → Story → Voice

A Generative AI pipeline that transforms an uploaded image into:

1. 📝 **Smart Image Caption** using BLIP
2. 📖 **Mood-Based AI Story** using LLaMA 3.1 via Groq
3. 🔊 **Natural Voice Narration** using HuggingFace VITS + gTTS

Built with an interactive **Gradio UI** for a smooth end-to-end experience.

---

# 🚀 Features

* 📷 AI-powered image understanding using **BLIP Large**
* 🎭 Mood-aware storytelling
* 🌍 Multi-language narration support
* 🔊 Text-to-Speech audio generation
* ⚡ Fast inference using **Groq API**
* 🎨 Clean and interactive **Gradio interface**
* 📜 Generation history logging
* ☁️ Notebook-friendly architecture

---

# 🧠 Tech Stack

| Component         | Technology                                      |
| ----------------- | ----------------------------------------------- |
| Image Captioning  | BLIP (`Salesforce/blip-image-captioning-large`) |
| Story Generation  | LLaMA 3.1 via Groq                              |
| Text-to-Speech    | HuggingFace VITS + gTTS                         |
| Frontend UI       | Gradio                                          |
| Language Handling | langdetect                                      |
| Backend           | Python + Transformers                           |

---

# 🎯 Pipeline Overview

```text
📷 Image
   ↓
🧠 BLIP Caption Generator
   ↓
✨ Scene Enrichment
   ↓
📖 Mood-Based Story Generator (LLaMA 3.1)
   ↓
🔊 AI Voice Narration (VITS / gTTS)
   ↓
🎧 Final Audio Story
```

---

# 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/visual-narrator.git
cd visual-narrator
```

Install dependencies:

```bash
pip install -q \
transformers \
torch \
Pillow \
langchain \
langchain-groq \
groq \
requests \
gradio \
gTTS \
scipy \
langdetect
```

---

# 🔑 API Keys Setup

You need:

* Groq API Key
* HuggingFace Token

Set them as environment variables:

```python
import os

os.environ["GROQ_API_KEY"] = "your_groq_key"
os.environ["HUGGINGFACE_TOKEN"] = "your_huggingface_token"
```

---

# ▶️ Running the Project

Run the notebook:

```bash
jupyter notebook Visual_Narrator.ipynb
```

Or launch directly with Gradio inside Colab/Jupyter.

---

# 🎨 Gradio Interface Features

* 📤 Upload image
* 😊 Select story mood
* 🌍 Choose narration language
* 📏 Adjust story length
* 🔊 Generate AI narration audio
* 📜 View generation history

---

# 🌍 Supported Languages

* English
* Hindi
* French
* Spanish
* German

---

# 🎭 Available Story Moods

* 😊 Happy
* 😢 Sad
* 😨 Horror
* 🧙 Fantasy
* 🚀 Sci-Fi
* ❤️ Romantic

---

# 📂 Project Structure

```text
Visual_Narrator.ipynb
│
├── Dependency Installation
├── API Key Configuration
├── BLIP Caption Generator
├── Story Generator (Groq + LLaMA 3.1)
├── Text-to-Speech Engine
├── Full AI Pipeline
└── Gradio Interface
```

---

# 🛠️ Troubleshooting

| Problem                     | Solution                                     |
| --------------------------- | -------------------------------------------- |
| `GROQ_API_KEY not set`      | Add your API key correctly                   |
| HuggingFace TTS returns 503 | Model warming up — retry after a few seconds |
| No audio generated          | Fallback automatically switches to gTTS      |
| CUDA memory issue           | Use CPU mode or smaller image size           |

---

# 📸 Example Workflow

1. Upload an image
2. AI generates a scene caption
3. User selects a mood
4. LLaMA creates a creative story
5. AI narrates the story in selected language

---

# 🔮 Future Improvements

* 🎥 Video-to-story generation
* 🗣️ Real-time voice cloning
* 🌐 More language support
* 📱 Mobile-friendly deployment
* ☁️ HuggingFace Spaces deployment

---

# 🤝 Contributing

Contributions are welcome.

Fork the repository and submit a pull request with improvements.

---

# 📜 License

This project is licensed under the MIT License.

---

# ⭐ Acknowledgements

* Salesforce BLIP
* Groq
* HuggingFace
* LangChain
* Gradio
