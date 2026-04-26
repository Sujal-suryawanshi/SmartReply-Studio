# 📧 SmartReply Studio

An AI-powered email reply generator built with **Spring Boot**, **React**, and **Google Gemini API**. It comes with a **React web app** and a **Chrome browser extension** that works directly inside Gmail — no copy-pasting needed!

---

## ✨ Features

- 🤖 **AI-powered replies** using Google Gemini
- 🎭 **Tone selection** — Professional, Casual, or Friendly
- 🌐 **React Web App** — paste any email and get an instant reply
- 🔌 **Chrome Extension** — adds an "AI Reply" button directly inside Gmail
- 📋 **One-click copy** to clipboard
- ⚡ Fast responses via Spring Boot REST API

---

## 🏗️ Project Structure

```
email-writer-sb/           ← Spring Boot Backend (Java)
├── src/main/java/...
│   ├── EmailGeneratorController.java   ← REST API endpoint
│   ├── EmailGeneratorService.java      ← Gemini API integration
│   └── EmailRequest.java              ← Request model
│
email-writer-react/        ← React Frontend (Vite + MUI)
├── src/
│   └── App.jsx                        ← Main UI component
│
email-writer-ext/          ← Chrome Browser Extension
├── manifest.json                      ← Extension config
├── content.js                         ← Gmail injection script
└── content.css                        ← Extension styles
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.5, WebFlux |
| Frontend | React 19, Vite, Material UI (MUI) |
| AI | Google Gemini API |
| Extension | Chrome Manifest V3 |
| Build Tool | Maven |

---

## 🚀 Getting Started

### Prerequisites

- Java 21+
- Node.js 18+
- Maven
- A **Google Gemini API Key** → [Get one here](https://aistudio.google.com/app/apikey)
- Google Chrome (for the extension)

---

### Step 1 — Configure the Backend

Open `src/main/resources/application.properties` and add your Gemini credentials:

```properties
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
gemini.api.key=YOUR_GEMINI_API_KEY_HERE
server.port=8089
```

> ⚠️ **Never commit your API key to GitHub!** Add `application.properties` to `.gitignore` or use environment variables.

---

### Step 2 — Run the Backend

```bash
# From the root of the project (email-writer-sb/)
./mvnw spring-boot:run
```

The backend will start at **http://localhost:8089**

---

### Step 3 — Run the React Frontend

```bash
cd email-writer-react
npm install
npm run dev
```

Open your browser and go to **http://localhost:5173**

---

### Step 4 — Load the Chrome Extension

1. Open Chrome and go to `chrome://extensions/`
2. Enable **Developer Mode** (top right toggle)
3. Click **"Load unpacked"**
4. Select the `email-writer-ext/` folder
5. Open **Gmail** — you'll see an **"AI Reply"** button in the compose toolbar!

---

## 📡 API Reference

### `POST /api/email/generate`

Generates an AI email reply.

**Request Body:**
```json
{
  "emailContent": "Hi, can we schedule a meeting tomorrow?",
  "tone": "professional"
}
```

**Response:**
```
Sure! I'd be happy to schedule a meeting tomorrow. Please let me know...
```

**Available tones:** `professional`, `casual`, `friendly`

---

## 🔒 Environment Variables (Recommended)

Instead of hardcoding your API key, use environment variables:

```properties
# application.properties
gemini.api.key=${GEMINI_API_KEY}
```

Then set the variable in your system or in a `.env` file (never commit this).

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Sujal Suryawanshi**  
Built with ❤️ using Spring Boot + React + Gemini AI
