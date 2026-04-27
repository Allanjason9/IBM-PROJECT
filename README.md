# 🛡️ PolicyAI — AI-Powered E-commerce Compliance Summarizer

A full-stack web application that extracts 5 key points from any e-commerce
policy or compliance document using NLP (sumy / LSA).

---

## 📁 Project Structure

```
project/
├── backend/
│   ├── app.py           # Flask app + API routes
│   ├── summarizer.py    # NLP summarization engine (sumy LSA)
│   ├── requirements.txt
│   └── render.yaml      # Render.com deployment config
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.js
    │   │   ├── InputPanel.js
    │   │   ├── OutputPanel.js
    │   │   └── HistoryPanel.js
    │   ├── App.js
    │   ├── api.js        # Axios API helper
    │   └── index.css     # Tailwind + custom styles
    ├── package.json
    ├── tailwind.config.js
    └── .env.example
```

---

## ⚙️ Local Setup

### 1. Backend (Flask + Python)

```bash
cd backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Download NLTK data (one-time)
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab'); nltk.download('stopwords')"

# Run the server
python app.py
# → http://localhost:5000
```

---

### 2. Frontend (React + Tailwind)

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env → set REACT_APP_API_URL=http://localhost:5000

# Start dev server
npm start
# → http://localhost:3000
```

---

## 🔌 API Reference

### `POST /summarize`

**Request**
```json
{
  "text": "Your e-commerce policy text here (min 100 words)"
}
```

**Response (200)**
```json
{
  "summary": [
    "Key point one extracted from the text.",
    "Key point two extracted from the text.",
    "Key point three extracted from the text.",
    "Key point four extracted from the text.",
    "Key point five extracted from the text."
  ],
  "original_word_count": 1200,
  "summary_word_count": 87
}
```

**Error responses**
- `400` — Missing `text` field
- `422` — Text under 100 words
- `500` — Summarization failure

---

## 🚀 Deployment

### Backend → Render.com

1. Push `backend/` folder to a GitHub repo
2. New Web Service on Render → connect repo
3. Build: `pip install -r requirements.txt`
4. Start: `gunicorn app:app --bind 0.0.0.0:$PORT`
5. Copy the public URL (e.g. `https://policyai.onrender.com`)

### Frontend → Vercel

1. Push `frontend/` folder to a GitHub repo
2. Import project on Vercel
3. Add env variable: `REACT_APP_API_URL=https://policyai.onrender.com`
4. Deploy — Vercel auto-detects Create React App

---

## 🎨 Features

| Feature | Details |
|---|---|
| Text input | Textarea + .txt file upload |
| Validation | Minimum 100 words enforced |
| NLP Engine | sumy LSA / TextRank — 5 extractive sentences |
| Stats | Original & summary word count + reduction % |
| Copy | One-click copy to clipboard |
| Download | Export summary as .txt |
| History | Last 10 summaries saved in localStorage |
| Dark mode | Toggle persisted in localStorage |
| Responsive | Mobile / tablet / desktop |
| Animations | Framer Motion fade-in, skeleton loader |

---

## 🧪 Test Documents

Try with:
- Amazon seller policy (https://sellercentral.amazon.in/help/hub/reference)
- Flipkart return policy (https://www.flipkart.com/pages/returnpolicy)
- Any terms-of-service or compliance PDF converted to .txt

---

## 📦 Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React 18, Tailwind CSS, Framer Motion, Axios |
| Backend | Python 3.11, Flask, flask-cors |
| NLP | sumy (LSA), nltk |
| Deployment | Vercel (frontend), Render (backend) |
# IBM-PROJECT
