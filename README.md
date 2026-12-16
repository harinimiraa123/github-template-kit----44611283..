# My AI Portfolio
**Name:** Harinimiraa  
**Course:** T.I.M.E. Generative AI Module  
**Batch / Year:** 2024–2028 Batch | 3rd Year  

---

## About Me
I am Harinimiraa, a third-year B.E. CSE with Data Science student at Sathyabama Institute of Science and Technology.  

I am interested in Python, Data Science, Artificial Intelligence, and Generative AI. Through this course, I learned to use AI tools and build practical applications.

---

## Skills I Learned
* Python Programming
* Generative AI and Large Language Models (LLMs)
* Prompt Engineering
* Streamlit Application Development
* Data Analysis using Pandas
* Data Visualization
* Groq API Integration
* AI-assisted Application Development

---

## My Work
| Day | Folder | What is inside |
| :--- | :--- | :--- |
| 1 | `day1` | Hallucination log, tool comparison |
| 2 | `1-prompt-templates` | 5 best prompts, before and after, score sheet |
| 3–4 | `2-ai-coding` | Code written with AI, a bug I found and fixed |
| 4 | `3-productivity` | Summary, email, slide outline |
| 5 | `4-mini-project` | AI-55: App Review Feature-Request Miner project |
| 5 | `5-reflection.md` | What AI did well, where it failed |

---

## Mini Project: AI-55: App Review Feature-Request Miner

### Project Description
**AI-55: App Review Feature-Request Miner** is a Python-based web application developed using Streamlit, Pandas, and Generative AI. The application enables users to upload app-store reviews, validate the dataset, classify each review using the Groq API into categories (Bug, Feature Request, Praise, or Other), group actionable reviews into backlog items, and compute verified request counts and analytics using Pandas.

### Objectives
* Validate uploaded app-store review datasets against strict schema and quality checks.
* Sanitize review text by removing personal identifiable information such as emails and `@username` patterns.
* Classify reviews into Bug, Feature Request, Praise, or Other using the Groq API.
* Group actionable reviews into normalized backlog titles with short user stories.
* Calculate verified request counts, averages, filters, and version/device splits using Pandas.
* Provide an interactive backlog display and downloadable CSV output[cite: 1].

### Technologies Used
* **Python** (3.10+)
* **Streamlit**
* **Pandas**
* **Groq API** (`llama-3.3-70b-versatile`)
* **Python-dotenv**
* **CSV**[cite: 1]

### Features
* **CSV Upload & Validation:** Verifies that uploaded files contain at least 150 rows, all mandatory columns, valid star ratings (1–5), valid dates, non-empty review text, unique review IDs, and valid device values (`Android`/`iOS`)[cite: 1].
* **PII Cleaning:** Automatically strips common email addresses and `@username` patterns before sending review text to the Groq API[cite: 1].
* **AI Review Classification & Backlog Grouping:** Uses Groq LLMs to classify each review and generate normalized backlog titles and user stories[cite: 1].
* **Pandas Analytics & Verification:** Independently verifies request counts using assigned review IDs and computes averages, filters, and splits across app versions and devices[cite: 1].
* **CSV Export:** Allows users to view the structured backlog and download results as a CSV file[cite: 1].

### Processing Workflow
`CSV Upload` → `CSV Validation` → `Username/Email Cleaning` → `Groq Classification` → `Grouping by Normalized Backlog Title` → `Pandas Verification of Request Counts` → `Backlog Display & CSV Download`[cite: 1]

### How to Run the Project

**Step 1: Set up a virtual environment and install dependencies**
```bash
pip install -r requirements.txt
