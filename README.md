 Resume Screening System (MERN Stack)

A simple and intelligent Resume Screening Web Application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js). This system allows users to upload a Job Description (JD) and a Resume in PDF format to analyze how well the resume matches the job requirements.

---

## 🎯 Features

* Upload Job Description (PDF)
* Upload Resume (PDF)
* Keyword-based matching system
* Match percentage score (0–100%)
* Matched Skills & Missing Skills detection
* Basic improvement suggestions
* Clean single-page UI (No login, No navbar)

---

## 🏗️ Tech Stack

**Frontend:** React.js, Tailwind CSS
**Backend:** Node.js, Express.js
**Database:** MongoDB
**Libraries:** Multer, pdf-parse

---

## ⚙️ How It Works

1. Upload a Job Description (JD) PDF
2. Click on "Analyze Resume"
3. Upload your Resume (PDF)
4. System extracts text from both files
5. Compares keywords and skills
6. Displays:

   * Match Percentage
   * Matched Skills
   * Missing Skills
   * Suggestions

---

## 📁 Project Structure

```
client/       → React Frontend  
server/       → Node + Express Backend  
models/       → MongoDB Schemas  
controllers/  → Business Logic  
routes/       → API Routes  
utils/        → Matching Logic  
```

---

## 🚀 Getting Started

### 1. Clone Repository

```
git clone https://github.com/your-username/resume-screening-system.git
cd resume-screening-system
```

### 2. Install Dependencies

**Backend**

```
cd server
npm install
```

**Frontend**

```
cd client
npm install
```

---

### 3. Run Project

**Start Backend**

```
npm run server
```

**Start Frontend**

```
npm start
```

---

## 📊 Example Output

* Match Score: 80%
* Matched Skills: JavaScript, React, Node.js
* Missing Skills: Docker, AWS
* Suggestion: Add missing technical skills to improve match

---

## 🔥 Future Improvements

* AI/NLP-based advanced matching
* Resume ranking system
* Multiple resume comparison
* Export results as PDF

---

## 📌 Notes

* No authentication system included
* No navbar (minimal UI design)
* Focused only on Resume vs JD analysis

---

## 👨‍💻 Author

Your Name

---

⭐ Star this repo if you found it useful!
