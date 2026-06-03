# 🤖 Simple AI Chatbot (Groq + LLaMA 3.3)

A lightweight command-line chatbot powered by [Groq](https://groq.com/) and Meta's **LLaMA 3.3 70B** model. It runs in your terminal and responds to your messages in real time using one of the fastest LLM inference APIs available.

---

## 📸 Demo

```
Simple AI Chatbot
Type 'exit' to quit.

You: What is the capital of France?

Bot: The capital of France is Paris.

You: exit
Goodbye!
```

---

## 🚀 Features

- 💬 Real-time conversational AI in your terminal
- ⚡ Powered by Groq's ultra-fast inference engine
- 🧠 Uses Meta's LLaMA 3.3 70B Versatile model
- 🛑 Simple `exit` command to quit
- 🔧 Easy to customize (model, temperature, system prompt)

---

## 🛠️ Requirements

- Python 3.7+
- A [Groq API key](https://console.groq.com/)

---

## 📦 Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

2. **Install dependencies**

```bash
pip install groq
```

3. **Set your API key**

Open `chatbot.py` and replace the placeholder with your actual Groq API key:

```python
API_KEY = "your_groq_api_key_here"
```

> ⚠️ **Security tip:** Avoid hardcoding your API key. Use environment variables instead:
> ```python
> import os
> API_KEY = os.environ.get("GROQ_API_KEY")
> ```
> Then set it in your terminal:
> ```bash
> export GROQ_API_KEY="your_groq_api_key_here"
> ```

---

## ▶️ Usage

```bash
python chatbot.py
```

Type your message and press Enter. Type `exit` to quit.

---

## ⚙️ Configuration

You can tweak the following parameters in `chatbot.py`:

| Parameter | Default | Description |
|---|---|---|
| `model` | `llama-3.3-70b-versatile` | The Groq model to use |
| `temperature` | `0.7` | Controls response creativity (0 = focused, 1 = creative) |
| `max_tokens` | `1024` | Maximum length of the bot's reply |
| `system content` | `"You are a helpful AI assistant."` | Sets the bot's personality/role |

---

## 📁 Project Structure

```
your-repo-name/
│
├── chatbot.py       # Main chatbot script
└── README.md        # Project documentation
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- [Groq](https://groq.com/) for the blazing-fast inference API
- [Meta AI](https://ai.meta.com/) for the LLaMA 3.3 model
