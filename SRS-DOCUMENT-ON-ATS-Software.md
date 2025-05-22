# 1. Introduction

## 1.1 Purpose
This SRS describes the requirements for a web-based ATS that allows users to upload resumes and job descriptions to generate an ATS compatibility score.

## 1.2 Document Conventions
- FR = Functional Requirement
- NFR = Non-Functional Requirement
- NLP = Natural Language Processing
- JD = Job Description

## 1.3 Intended Audience
- Developers (backend/frontend)
- ML/NLP engineers
- Recruiters
- Job applicants

## 1.4 Product Scope
This product compares resumes with job descriptions and displays an ATS match score. It serves both recruiters and candidates.

## 1.5 References
- IEEE SRS Standard Template
- Project repo: 

# 2. Overall Description

## 2.1 Product Perspective
The system has three core modules:
- Frontend Web Interface
- Backend API
- ML/NLP Scoring Engine

## 2.2 Product Functions
- User login/register
- Resume upload
- JD paste
- Resume parsing
- JD parsing
- ATS scoring
- Match breakdown display

## 2.3 User Classes
- Recruiters
- Applicants
- Admin (optional)

## 2.4 Operating Environment
- Web: React + Node/Flask
- DB: MongoDB / PostgreSQL
- ML: Python (spaCy, scikit-learn, transformers)

## 2.5 Constraints
- Resume file size limit: 5MB
- Response time: ≤ 5 seconds

## 2.6 User Documentation
- User Guide (Markdown or PDF)
- README with instructions

## 2.7 Assumptions
- Resume format: PDF or DOCX
- English-only documents (initially)

# 3. Specific Requirements

## 3.1 Functional Requirements

**FR1**: The system shall allow users (students and recruiters) to register by providing a username, email, password, and role, and shall securely store their credentials.

**FR2**: The system shall allow registered users to log in and log out securely, with proper session management and access control based on user roles.

**FR3**: The system shall allow users to upload resumes in PDF or DOCX formats, with a file size limit of 5 MB.

**FR4**: The system shall allow users to paste job descriptions into a text area or upload them as plain text files for analysis.

**FR5**: The system shall parse uploaded resumes using NLP to extract structured information such as name, contact, education, work experience, and skills.

**FR6**: The system shall extract relevant keywords and skill requirements from the job description using natural language processing.

**FR7**: The system shall compare the parsed resume data with the job description and calculate an overall ATS compatibility score based on skills, experience, and education.

**FR8**: The system shall display matched and missing keywords/skills in a user-friendly format and provide insights into what areas need improvement.

**FR9**: The system shall analyze the resume text for grammar and spelling issues using a grammar checking tool and assign a grammar quality score.

**FR10**: The system shall use AI to generate an improved version of the resume, correcting grammar, rephrasing weak content, and incorporating missing relevant keywords based on the job description.

**FR11**: The system shall allow users to preview and download the AI-enhanced resume in an editable format such as `.docx`.

**FR14**: The system shall allow recruiters to upload a recorded interview video for each shortlisted candidate.

**FR15**: The system shall analyze the video to detect visual cues (such as facial expressions, hand gestures, posture) and assess candidate confidence and engagement level.

**FR16**: The system shall perform speech-to-text transcription of the interview to verify answers against the job requirements.

**FR17**: The system shall generate an interview analysis report summarizing gesture confidence, emotional tone, and answer relevance.


---

## 3.2 Non-Functional Requirements

- **NFR1**: Score generation and resume improvement must be completed within 5 seconds of upload and submission.
- **NFR2**: The system should support at least 1,000 concurrent users without significant performance degradation.
- **NFR3**: The system must accept resume files up to 5MB in size in either PDF or DOCX formats.
- **NFR4**: The web application interface must be responsive and accessible on both desktop and mobile devices.
- **NFR5**: All user data, including uploaded documents and profile information, must be securely encrypted in transit and at rest.


# 4. External Interfaces

## 4.1 User Interface
- Resume upload form
- Text box for job description
- Result display: score, skill match,feedback
- Login/register pages

## 4.2 Software Interfaces
- Python APIs for NLP/ML (TF-IDF, BERT)
- Frontend connects via REST endpoints
- SMTP service for email notifications

## 4.3 Communication Interfaces
- HTTPS for all requests
- JWT for session handling

# 5. System Architecture

This section provides a visual representation of the internal and external components of the ATS system using Data Flow Diagrams and a Use Case Diagram and a flowchart

---

## 5.1 Data Flow Diagram (Level 0)

The Level 0 DFD (Context Diagram) gives a high-level overview of the interaction between external entities (Student and Recruiter) and the ATS system.

![DFD Level 0](https://github.com/user-attachments/assets/57b9ba4f-f0d5-4ecf-a772-e09d14d996ae)

---

## 5.2 Data Flow Diagram (Level 1)

The Level 1 DFD breaks the ATS system into multiple sub-processes including resume parsing, grammar checking, JD analysis, scoring, feedback, and AI-based resume generation.

![DFD Level 1](https://github.com/user-attachments/assets/88365d0b-57eb-4150-86dc-433f49bc472c)
---

## 5.3 Use Case Diagram

The Use Case Diagram shows how actors (Student and Recruiter) interact with the system through key actions like uploading resumes, viewing scores, and downloading improved resumes.
![Use Case](https://github.com/user-attachments/assets/a7771e80-825b-4483-a6cd-38f0481c1933)

## 5.4 Flow Chart Diagram
It is a pictorial representation of the algorithm that increases the readability of the program
![Screenshot 2025-05-22 142613](https://github.com/user-attachments/assets/c4f13644-26c7-48bb-8af7-a2013d7d9651)

