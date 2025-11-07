# 🏆 Hackathon Submission Guide - HTF25-Team-113

## 📋 Submission Steps

Follow these steps to submit your **SachAI** project to the hackathon repository.

---

## Step 1: Fork the Hackathon Repository

### **Manual Steps (Do this in browser):**

1. **Go to the hackathon repository:**
   - URL: `https://github.com/[hackathon-org]/HTF25-Team-113`
   - (Replace `[hackathon-org]` with actual organization name)

2. **Click Fork** (top-right corner)

3. **Repository Name:** `HTF25-Team-113`

4. **Click "Create Fork"** (leave other fields as default)

5. **Wait** - Your fork is ready!

---

## Step 2: Clone Your Fork

Once you've forked the repository, copy the URL of YOUR fork:

```
https://github.com/YOUR-GITHUB-USERNAME/HTF25-Team-113
```

Then run these commands:

```bash
# Navigate to parent directory
cd D:\Hackathons

# Clone YOUR fork
git clone https://github.com/YOUR-GITHUB-USERNAME/HTF25-Team-113.git

# Enter the directory
cd HTF25-Team-113
```

---

## Step 3: Create a New Branch

```bash
# Create and switch to new branch
git checkout -b team-113-sachai-submission
```

---

## Step 4: Add Your Project Files

### **Option A: Copy Entire Project**

```bash
# Copy all files from your Hacktober directory
xcopy /E /I /Y D:\Hackathons\Hacktober\* .
```

### **Option B: Copy Selectively (Recommended)**

Create a clean submission structure:

```bash
# Create directories
mkdir backend
mkdir frontend
mkdir docs

# Copy backend files
xcopy /E /I /Y D:\Hackathons\Hacktober\backend\* backend\

# Copy frontend files  
xcopy /E /I /Y D:\Hackathons\Hacktober\Frontend\unified-frontend\* frontend\

# Copy documentation
copy D:\Hackathons\Hacktober\README.md README.md
copy D:\Hackathons\Hacktober\*.md docs\
```

---

## Step 5: Create Team README

Create a file called `TEAM_README.md` with your team info:

```markdown
# Team 113 - SachAI

## 🏆 Project: AI-Powered Fake News Detection System

### 👥 Team Members
- Member 1 Name - Role
- Member 2 Name - Role
- Member 3 Name - Role

### 🎯 Problem Statement
Fake news spreads rapidly on social media and can cause significant harm. We need an intelligent system to verify news authenticity.

### 💡 Solution
SachAI is a multi-modal fake news detection system that:
- Accepts text, URL, image, and voice inputs
- Uses ML (96.25% accuracy) + Gemini AI
- Verifies across 8 sources (Twitter, Reddit, News API, etc.)
- Provides detailed analysis in 11-18 seconds

### 🛠️ Tech Stack
- **Backend:** Python, FastAPI, Scikit-learn, Gemini AI
- **Frontend:** React, Vite, Shadcn UI, Aceternity UI
- **APIs:** Twitter, Reddit, News API, Google Fact Check, ElevenLabs

### 📊 Key Features
- Multi-modal input (Text, URL, Image, Voice)
- Parallel verification pipeline
- Real-time processing (15-25s)
- 96.25% ML model accuracy
- Voice recording with STT/TTS
- WhatsApp sharing

### 🚀 Setup Instructions
See `README.md` for complete setup guide.

### 📺 Demo Video
[Add your demo video link here]

### 🔗 GitHub Repository
https://github.com/AadiGS/SachAI

### 📸 Screenshots
[Add screenshots if required]
```

---

## Step 6: Stage Your Changes

```bash
# Stage all files
git add .

# Check status
git status
```

---

## Step 7: Commit Your Changes

```bash
git commit -m "Team 113: SachAI - AI-Powered Fake News Detection System

- Multi-modal input support (Text, URL, Image, Voice)
- ML model with 96.25% accuracy
- Gemini AI integration for intelligent verdict
- Parallel verification across 8 sources
- React frontend with modern UI
- FastAPI backend with async processing
- Complete documentation and setup guides"
```

---

## Step 8: Push to Your Fork

```bash
git push origin team-113-sachai-submission
```

---

## Step 9: Create Pull Request

### **In Browser:**

1. **Go to YOUR fork:**
   - `https://github.com/YOUR-USERNAME/HTF25-Team-113`

2. **You'll see a banner:** "Compare & pull request"
   - Click the green "Compare & pull request" button

3. **Or click "Contribute":**
   - Click "Contribute" → "Open Pull Request"

4. **Fill PR details:**
   - **Title:** "Team 113: SachAI - AI-Powered Fake News Detection"
   - **Description:**
     ```
     ## Team 113 Submission
     
     **Project:** SachAI - AI-Powered Fake News Detection System
     
     **Features:**
     - Multi-modal input (Text, URL, Image, Voice)
     - ML Model: 96.25% accuracy
     - Gemini AI for intelligent verdict aggregation
     - Parallel verification across 8 sources
     - Processing time: 11-18 seconds
     - Modern React UI with voice recording
     - WhatsApp sharing integration
     
     **Tech Stack:**
     - Backend: Python, FastAPI, Scikit-learn, Gemini AI
     - Frontend: React, Vite, Shadcn UI, Aceternity UI
     - APIs: Twitter, Reddit, News API, Fact Check, ElevenLabs
     
     **Repository:** https://github.com/AadiGS/SachAI
     
     **Demo Video:** [Add link if available]
     ```

5. **Click "Create Pull Request"**

6. **Done!** ✅

---

## 📁 Recommended Submission Structure

```
HTF25-Team-113/
├── TEAM_README.md              # Your team info
├── README.md                   # Project documentation
├── .gitignore                  # Git ignore file
│
├── backend/
│   ├── api/
│   │   ├── main.py
│   │   ├── gemini_service.py
│   │   ├── verification_pipeline.py
│   │   ├── requirements.txt
│   │   └── modules/
│   └── model/
│       ├── train_simple_fast.py
│       └── predict.py
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── docs/
│   ├── INTEGRATION_COMPLETE.md
│   ├── SETUP_GUIDE.md
│   └── API_DOCUMENTATION.md
│
└── screenshots/               # Optional
    ├── landing-page.png
    ├── verification-page.png
    └── results-page.png
```

---

## ⚠️ Important Notes

### **Don't Include:**
- ❌ `.env` file (API keys)
- ❌ `node_modules/` folder
- ❌ `.pkl` model files (if too large)
- ❌ `.csv` datasets (if too large)
- ❌ Any sensitive credentials

### **Do Include:**
- ✅ All source code
- ✅ README with setup instructions
- ✅ TEAM_README with team info
- ✅ Documentation
- ✅ Requirements files
- ✅ .gitignore file

### **Before Submitting:**
1. Test that your code works
2. Ensure README has clear setup instructions
3. Add team member names
4. Include demo video link (if required)
5. Add screenshots (if required)
6. Verify all files are committed

---

## 🎯 Quick Command Summary

```bash
# 1. Clone your fork
git clone https://github.com/YOUR-USERNAME/HTF25-Team-113.git
cd HTF25-Team-113

# 2. Create branch
git checkout -b team-113-sachai-submission

# 3. Copy your files
xcopy /E /I /Y D:\Hackathons\Hacktober\backend\* backend\
xcopy /E /I /Y D:\Hackathons\Hacktober\Frontend\unified-frontend\* frontend\
copy D:\Hackathons\Hacktober\README.md README.md

# 4. Create TEAM_README.md (manually)

# 5. Commit
git add .
git commit -m "Team 113: SachAI - AI-Powered Fake News Detection System"

# 6. Push
git push origin team-113-sachai-submission

# 7. Create PR on GitHub (browser)
```

---

## 🎉 After Submission

Once your PR is created:

1. **Monitor your PR** - Check for any comments from organizers
2. **Respond promptly** - If they request changes
3. **Keep your fork updated** - If you need to make updates:
   ```bash
   git add .
   git commit -m "Update: [description]"
   git push origin team-113-sachai-submission
   ```

---

## 📞 Need Help?

If you encounter issues:
1. Check the hackathon Discord/Slack
2. Read the submission guidelines again
3. Ask organizers for clarification

---

**Good luck with your submission! 🚀**

