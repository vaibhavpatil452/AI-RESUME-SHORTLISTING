
# AI-Based Resume Shortlisting System Using NLP

## 📌 Project Overview

The AI-Based Resume Shortlisting System is an NLP-powered application that automatically compares candidate resumes with a job description and ranks applicants based on their relevance.

The system extracts text from PDF resumes, converts text into numerical vectors using TF-IDF (Term Frequency-Inverse Document Frequency), and calculates similarity scores using Cosine Similarity. Recruiters can quickly identify the most suitable candidates without manually reviewing every resume.

---

## 🚀 Features

- Extracts text from PDF resumes
- Reads job descriptions from a text file
- Uses NLP techniques for resume analysis
- Calculates resume-job match scores
- Ranks candidates automatically
- Displays the best-matching candidate
- Simple and easy-to-use Python implementation

---

## 🛠️ Technologies Used

- Python
- PyPDF2
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- Natural Language Processing (NLP)

---

## 📂 Project Structure

```text
AI_Resume_Shortlisting/
│
├── resumes/
│   ├── candidate1.pdf
│   ├── candidate2.pdf
│   └── candidate3.pdf
│
├── job_description.txt
├── resume_shortlisting.py
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/AI_Resume_Shortlisting.git
cd AI_Resume_Shortlisting
```

### Install Required Libraries

```bash
pip install PyPDF2 scikit-learn
```

---

## 📄 Add Job Description

Create a file named:

```text
job_description.txt
```

Example:

```text
Python Developer

Skills Required:
Python
Machine Learning
SQL
Git
Data Analysis
Communication Skills
```

---

## 📑 Add Resumes

Place candidate resumes in PDF format inside the `resumes` folder.

Example:

```text
resumes/
├── candidate1.pdf
├── candidate2.pdf
├── candidate3.pdf
```

---

## ▶️ Run the Project

```bash
python resume_shortlisting.py
```

---

## 📊 Sample Output

```text
==================================================
 AI RESUME SHORTLISTING RESULTS
==================================================

1. candidate2.pdf          Match Score: 87.35%
2. candidate1.pdf          Match Score: 74.12%
3. candidate3.pdf          Match Score: 61.88%

Top Candidate:
candidate2.pdf (87.35%)

Process Completed Successfully!
```

---

## 🔍 How It Works

### Step 1: Resume Text Extraction
The system extracts text from uploaded PDF resumes using PyPDF2.

### Step 2: Job Description Reading
The job description is read from a text file.

### Step 3: Text Vectorization
TF-IDF converts textual information into numerical vectors.

### Step 4: Similarity Calculation
Cosine Similarity measures how closely each resume matches the job description.

### Step 5: Candidate Ranking
Candidates are ranked from highest to lowest matching score.

---

## 📈 Future Enhancements

- Streamlit Web Interface
- Resume Parsing using SpaCy
- Skill Extraction Module
- Candidate Recommendation System
- Automatic Resume Upload
- Excel/PDF Report Generation
- AI Chatbot for HR Screening

---

## 🎯 Learning Outcomes

This project demonstrates:

- Natural Language Processing (NLP)
- Machine Learning Fundamentals
- Text Similarity Analysis
- PDF Data Extraction
- Python Automation
- HR Technology Applications

---

## 👨‍💻 Author
vaibhav patil


AI & Machine Learning Enthusiast

---

## 📜 License

This project is open-source and available under the MIT License.
