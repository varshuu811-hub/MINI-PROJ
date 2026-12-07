1. Project Goal

The Course Feedback Summarizer is a Generative AI application that analyzes student feedback and generates meaningful summaries to help faculty improve teaching quality.

*Users:* Faculty members and academic administrators.

*Input:* Student feedback CSV file.

*Main Purpose:*
- Analyze student feedback.
- Calculate faculty and content ratings.
- Identify common feedback themes.
- Summarize teaching strengths and issues.
- Suggest improvements using Generative AI.

2. Project Output

The application generates the following outputs:

1. Average faculty rating.
2. Average content rating.
3. Percentage of low ratings.
4. Common feedback themes.
5. Three major strengths.
6. Three major issues.
7. Two actionable improvement suggestions.
8. AI-generated natural-language summary.

*Final Output:* An interactive Streamlit dashboard with visualizations and a downloadable Markdown summary.


https://github.com/user-attachments/assets/f8fc1c22-bfb3-4a7a-b3b6-553684208247


3. Mandatory Rules Checklist

- [ ] Accept CSV uploads.
- [ ] Validate all required columns.
- [ ] Require at least 100 feedback records.
- [ ] Calculate ratings using Pandas.
- [ ] Use Groq API for AI analysis.
- [ ] Validate AI-generated quotes against original comments.
- [ ] Handle API errors and invalid AI responses.
- [ ] Protect student privacy.
- [ ] Remove student names before sending feedback to Groq.
- [ ] Exclude abusive comments from AI analysis.
- [ ] Provide a downloadable summary.

 4. Dataset Design

*Dataset Source:* Synthetic dataset generated for this project.

*Dataset Size:* 120 rows.

*File Name:* course_feedback.csv

*Courses Included:*
- Python
- Java
- DBMS
- Operating Systems
- Computer Networks

 Dataset Columns

| Column | Description |
|---|---|
| response_id | Unique feedback ID |
| course | Course name |
| faculty_rating | Faculty rating (1–5) |
| content_rating | Content rating (1–5) |
| comment | Student feedback |

Sample Dataset

| response_id | course | faculty_rating | content_rating | comment |
|---|---|---:|---:|---|
| 1 | Python | 4 | 5 | Teaching was clear and helpful |
| 2 | Java | 3 | 4 | More practical examples needed |
| 3 | DBMS | 5 | 5 | Excellent teaching methods |
| 4 | Python | 2 | 3 | Need more hands-on sessions |
| 5 | Java | 4 | 4 | Good explanation of concepts |

5. System Architecture and Data Flow

The system uses Streamlit for the frontend, Pandas for data processing and Groq API for Generative AI analysis.

Step-by-Step Data Flow

1. Faculty uploads the student feedback CSV.
2. Streamlit displays a preview of the uploaded dataset.
3. Pandas validates the dataset and required columns.
4. Pandas calculates rating averages and low-rating percentages.
5. Student names are removed and abusive comments are excluded before sending text to Groq.
6. Groq AI identifies feedback themes and generates a summary.
7. Python checks that every displayed example quote exists word-for-word in the original comments.
8. Streamlit displays the results and provides a Markdown download.

 6. Architecture Diagram

text
       Student Feedback CSV
                |
                v
        Streamlit Frontend
                |
                v
        Pandas Validation
                |
                v
           Data Cleaning
                |
          +-----+------+
          |            |
          v            v
    Privacy Filter   Pandas
          |         Calculations
          v            |
       Groq API        |
          |            |
          v            |
      AI JSON Response |
          |            |
          v            |
     Quote Validation  |
          |            |
          +------+-----+
                 |
                 v
          Streamlit Dashboard
                 |
                 v
          Summary Download



          <img width="402" height="1280" alt="WhatsApp Image 2026-12-07 at 9 49 48 PM" src="https://github.com/user-attachments/assets/75fb66d0-6351-471c-a252-666782f00349" />



 7. Components and Tools

| Component | Tool | Purpose |
|---|---|---|
| Frontend | Streamlit | User interface |
| Data Processing | Pandas | CSV validation and calculations |
| AI Analysis | Groq API | Feedback summarization |
| AI Model | openai/gpt-oss-120b | Generative AI analysis |
| Programming | Python | Application logic |
| Environment | python-dotenv | API key management |
| Visualization | Streamlit Charts | Display feedback insights |



 8. Python vs Groq AI Responsibilities

Python / Pandas

- Validate CSV files.
- Identify missing columns.
- Calculate average ratings.
- Calculate low-rating percentages.
- Clean feedback data.
- Remove student names.
- Filter abusive comments.
- Validate AI-generated quotes.

 Groq AI

- Identify common feedback themes.
- Summarize student comments.
- Identify teaching strengths.
- Identify teaching issues.
- Suggest improvements.
- Generate natural-language summaries.


