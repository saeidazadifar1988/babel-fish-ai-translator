# babel-fish-ai-translator

An AI-powered multilingual voice translation assistant built with **IBM Watsonx**, **IBM Watson Speech-to-Text**, **IBM Watson Text-to-Speech**, **Flask**, **HTML**, **CSS**, and **JavaScript**.

The application allows users to speak or type text, translates it into a target language using a Large Language Model (LLM), and plays back the translated response using natural-sounding speech.

---

## ✨ Features

- 🎤 Speech-to-Text (STT)
- 🤖 AI-powered translation using IBM Watsonx (Mistral)
- 🔊 Text-to-Speech (TTS)
- 🌍 Multilingual translation
- 💬 Text and voice input
- 🔈 Natural voice output
- 🌙 Light and Dark mode
- 📱 Responsive web interface

---

## 🛠️ Technologies

- Python
- Flask
- IBM Watsonx AI
- IBM Watson Speech-to-Text
- IBM Watson Text-to-Speech
- HTML5
- CSS3
- JavaScript
- Bootstrap
- jQuery

---

## 📂 Project Structure

```
babel-fish-ai-translator/
│
├── server.py
├── worker.py
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/babel-fish-ai-translator.git

cd babel-fish-ai-translator
```

Create a virtual environment:

```bash
python -m venv my_env
```

Activate it.

Linux/macOS

```bash
source my_env/bin/activate
```

Windows

```bash
my_env\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python server.py
```

Open your browser:

```
http://127.0.0.1:8000
```

---

## 🧠 Architecture

```
Browser
    │
    ▼
Flask Server
    │
    ├────────► IBM Watson Speech-to-Text
    │
    ├────────► IBM Watsonx (Mistral LLM)
    │
    └────────► IBM Watson Text-to-Speech
```

---



## 👨‍💻 Author

**Saeid Azadifar**

Data Scientist / ML, Gen AI Engineer, Postdoctoral Researcher  
University of Oulu

GitHub: https://github.com/saeidazadifar1988
LinkedIn: www.linkedin.com/in/saeidazadifar



