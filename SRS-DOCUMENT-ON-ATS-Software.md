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

- FR1: Users can register/login/logout.
- FR2: Users can upload resume files.
- FR3: Users can paste a job description.
- FR4: System parses resumes using NLP.
- FR5: System parses JD for key skills.
- FR6: System compares resume & JD and calculates score.
- FR7: System displays matched/missing keywords.
- FR8: Users can view/download feedback.
- FR9: The system shall analyze the resume text for grammar and spelling issues.
- FR10: The system shall display Downloadable feedback report in pdf format.

## 3.2 Non-Functional Requirements

- NFR1: Score generation must finish in ≤ 5s.
- NFR2: System should support up to 1,000 concurrent users.
- NFR3: Resume file must be ≤ 5MB.
- NFR4: The web UI must be mobile-friendly.
- NFR5: User data must be encrypted and secure.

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
