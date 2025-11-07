# Team 113 - SachAI

## 🏆 Project: AI-Powered Fake News Detection System

---

## 👥 Team Members

- **Member 1:** [Your Name] - Full Stack Developer & ML Engineer
- **Member 2:** [Name] - Backend Developer
- **Member 3:** [Name] - Frontend Developer
- **Member 4:** [Name] - AI/ML Specialist

*(Update with actual team member names)*

---

## 🎯 Problem Statement

In today's digital age, fake news spreads rapidly across social media platforms, causing widespread misinformation and societal harm. Traditional fact-checking is slow and cannot keep pace with the volume of content being generated. We need an intelligent, automated system that can quickly verify news authenticity across multiple sources.

---

## 💡 Our Solution: SachAI

**SachAI** (सच AI - "Truth AI" in Hindi) is an advanced, multi-modal fake news detection system that combines:

- **Machine Learning** (96.25% accuracy)
- **Generative AI** (Google Gemini 2.0)
- **Real-time verification** across 8 different sources
- **Multi-modal input** support (Text, URL, Image, Voice)

### **How It Works:**

```
User Input (Text/URL/Image/Voice)
        ↓
    OCR/STT Processing
        ↓
    Gemini Summarization
        ↓
Parallel Verification (5-8s)
├── ML Model (96.25%)
├── Google Fact Check
├── Twitter/X Analysis
├── Reddit Discussions
├── News API
└── Web Scraping
        ↓
Gemini Verdict Aggregation
        ↓
Results with Confidence Score
```

**Processing Time:** 11-18 seconds (end-to-end)

---

## 🛠️ Tech Stack

### **Backend:**
- **Python 3.10+**
- **FastAPI** - Async API server
- **Scikit-learn** - ML model (Logistic Regression + TF-IDF)
- **Google Gemini 2.0 Flash** - AI summarization and verdict
- **Tesseract OCR** - Image text extraction
- **ElevenLabs** - Speech-to-Text & Text-to-Speech

### **Frontend:**
- **React 18** - UI framework
- **Vite** - Build tool
- **Shadcn UI** - Component library
- **Aceternity UI** - Animated components
- **Recharts** - Data visualization
- **Framer Motion** - Animations

### **APIs Integrated:**
- Twitter/X API (with fallback scraping)
- Reddit API (PRAW)
- News API
- Google Fact Check API
- Tavily (Web scraping)
- ElevenLabs (Voice)

---

## 📊 Key Features

### **1. Multi-Modal Input**
- 📝 **Text** - Direct news text
- 🔗 **URL** - Web scraping and extraction
- 📷 **Image** - OCR-based text extraction
- 🎤 **Voice** - Speech-to-text with language detection

### **2. Intelligent Verification**
- ML model predicts based on text patterns
- Gemini AI extracts claims and summarizes
- Parallel verification across 8 sources
- Intelligent verdict aggregation

### **3. User Experience**
- Modern, responsive UI
- Real-time progress tracking
- Animated loading screen
- Confidence score pie chart
- WhatsApp sharing
- Dark/light mode support

### **4. Performance**
- **Speed:** 11-18 seconds (end-to-end)
- **Accuracy:** 96.25% (ML model)
- **Parallel Processing:** All verifications run simultaneously
- **Error Handling:** Graceful degradation if APIs fail

---

## 🎯 Innovation & Impact

### **What Makes SachAI Unique:**

1. **Multi-Modal:** Unlike most fake news detectors that only accept text, SachAI handles text, URLs, images, and voice inputs.

2. **AI-Enhanced:** Combines traditional ML with modern Gemini AI for intelligent claim extraction and verdict aggregation.

3. **Comprehensive:** Verifies across 8 different sources, not just one or two.

4. **Fast:** Achieves results in 11-18 seconds through parallel processing.

5. **Voice-Enabled:** Includes speech-to-text and text-to-speech for accessibility.

6. **Social Verification:** Checks Twitter and Reddit for social media sentiment.

### **Real-World Impact:**

- **Journalists:** Quickly verify breaking news
- **Social Media Users:** Check before sharing
- **Educational Institutions:** Teach media literacy
- **Government:** Combat disinformation campaigns
- **Fact-Checkers:** Automate initial screening

---

## 🚀 Setup & Installation

### **Quick Start:**

```bash
# Clone repository
git clone https://github.com/AadiGS/SachAI.git
cd SachAI/Hacktober

# Backend setup
cd backend/api
pip install -r requirements.txt
# Add API keys to .env
python main.py

# Frontend setup (new terminal)
cd Frontend/unified-frontend
npm install
npm run dev
```

**Detailed instructions:** See `README.md`

---

## 📊 Performance Metrics

### **ML Model:**
- **Algorithm:** Logistic Regression + TF-IDF
- **Training Dataset:** WELFake (72,134 articles)
- **Accuracy:** 96.25%
- **Training Time:** ~30 seconds
- **Inference Time:** <100ms

### **System Performance:**
- **Input Processing:** 1-3s
- **Gemini Summarization:** 2-3s
- **Parallel Verification:** 5-8s
- **Final Verdict:** 2-3s
- **Total:** 11-18s ⚡

### **API Success Rates:**
- ML Model: 100%
- Twitter: 85% (rate limits)
- Reddit: 90%
- News API: 95%
- Fact Check: 80% (depends on claim popularity)

---

## 📸 Screenshots

*(Add screenshots if available)*

1. **Landing Page** - Professional hero section with features
2. **Verification Interface** - Multi-tab input (Text/URL/Image/Voice)
3. **Loading Screen** - Real-time progress tracking
4. **Results Page** - Verdict, confidence score, references

---

## 📺 Demo Video

**Video Link:** [Add your demo video here]

**Live Demo:** [Add deployed URL if available]

---

## 🔗 Links

- **GitHub Repository:** https://github.com/AadiGS/SachAI
- **Detailed README:** See `README.md` in repository
- **API Documentation:** Available at `/docs` when backend is running
- **Team GitHub:** https://github.com/AadiGS

---

## 🏆 Hackathon Submission Details

- **Team Number:** 113
- **Team Name:** Team SachAI
- **Hackathon:** HTF25
- **Track/Category:** [Add your track]
- **Submission Date:** October 26, 2025

---

## 🙏 Acknowledgments

- **WELFake Dataset** - Training data
- **Google Gemini API** - AI capabilities
- **ElevenLabs** - Voice processing
- **All open-source libraries** used in this project

---

## 📧 Contact

For questions or collaboration:
- **GitHub:** [@AadiGS](https://github.com/AadiGS)
- **Email:** [Add your email]
- **Repository Issues:** https://github.com/AadiGS/SachAI/issues

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

<div align="center">

**Made with ❤️ by Team 113**

**SachAI - Because Truth Matters! 🔍✨**

</div>

